Active Directory
========================================

本节导学
----------------------------------------

学完本节，你能说清 ADDS 的逻辑组件与实现组件分别是哪些，能用原生命令观察域控、全局编录、分区与复制状态，并判断哪些配置错误会把目录服务变成单点故障。前置知识是 ``windows/domain/domain`` 的域与信任模型。真实工作中，读不懂目录结构就无法判断权限路径，也很难向客户解释"为什么动一个 OU 会出事"。

概念
----------------------------------------

活动目录（Active Directory，AD）是面向 Windows Server 的目录服务，它存储了有关网络对象的信息，并让管理员和用户能够查找和使用这些信息。提供目录服务的那套组件叫 ADDS（Active Directory Domain Services），负责目录数据库的存储、增删改查，可以用在多种局域网与广域网的场景中。

类比：AD 是一本被全公司共享、且带权限控制的通讯录加花名册。查人在哪、能进哪栋楼、属于哪个部门，都查这一本书；书由多个人同时维护（多台域控），所以必须有版本同步机制。

因果链：把身份与权限集中到一处，管理成本下降，但单点失守的影响面同时放大——读懂了 ADDS 的结构，才知道攻击者会从哪一层进入、防守方该在哪一层加锁。

与 DNS 的关系：客户端不靠广播找域控，而是查 DNS 里的 SRV 记录。``_ldap._tcp.dc._msdcs.DOMAIN.LOCAL`` 指向可提供 LDAP 服务的域控，``_kerberos._tcp.DOMAIN.LOCAL`` 指向 KDC。所以"域控不可达"绝大多数时候先是 DNS 问题。

关键对象与属性
----------------------------------------

逻辑结构组件：

- Partition（也称 naming context）：ADDS 数据库的一部分，是复制的最小单位，常见有域分区、配置分区、架构分区。
- Schema：存储在 ADDS 中数据的定义，规定有哪些对象类、每个类允许哪些属性。
- Domain：一组共享同一目录数据库的对象，是管理与复制的边界。
- Domain tree：多个域共享同一表结构和配置，形成一个连续的命名空间。
- Forest：一个或多个域树组成的 AD 实例，每棵树有自己唯一的名称空间，林是安全边界。
- OU：组织单位，是容器对象，把域内对象组织成逻辑组，便于委派管理与下发组策略。
- Container：为 ADDS 提供组织框架的对象，与 OU 的区别是不接受组策略链接。

实现结构组件：

- Domain controller：承载目录服务，每台域控都有完整的 ADDS 数据，都能处理修改并同步到其它域控。
- Data store：域控上的数据拷贝，默认存放在 ``C:\Windows\NTDS`` 目录，主文件是 ``NTDS.dit``。
- Global catalog server：存储全局编录的域控，以只读方式保存整个多域林的常用属性，用于加速跨域搜索。
- RODC：只读域控，用于分支机构，可按需缓存凭据，缓存哪些账户由口令复制策略决定。
- Site 与 Subnet：把物理网络拓扑映射进目录，决定客户端找哪台域控、复制走哪条链路。

对象与属性：

- ADDS 内的资源都以对象（Object）形式存在，对象用属性（Attribute）描述自身特征。
- 常见对象类：``user``、``computer``、``group``、``organizationalUnit``、``groupPolicyContainer``。
- 高价值属性：``distinguishedName`` 定位对象，``objectSid`` 标识安全主体，``sAMAccountName`` 是登录名，``userAccountControl`` 表示账户状态与类型，``servicePrincipalName`` 绑定服务实例，``memberOf`` 反向记录组成员。

组与作用域：``Domain Local`` 用于给本域资源授权，``Global`` 用于跨域聚合同类角色，``Universal`` 用于跨林表达角色，只能放在 GC 上。判据是"这个组要授权的资源在哪、成员从哪来"。

名称空间：名称空间（namespace）是一块界定好的区域，在区域内可以用名称找到与之相关的信息。``DC=DOMAIN,DC=LOCAL`` 就是这套命名规则的具体表现，DN 从叶到根书写，与 DNS 名称方向相反。

观察命令
----------------------------------------

先确认"我在哪个域、域控是谁"。

::

    Get-ADDomain | Select-Object DNSRoot,DomainMode,PDCEmulator
    Get-ADForest | Select-Object Name,Domains,GlobalCatalogs
    nltest /dsgetdc:DOMAIN.LOCAL
    nslookup -type=SRV _ldap._tcp.dc._msdcs.DOMAIN.LOCAL

应看到：``Get-ADDomain`` 给出域的 DNS 名与 PDC 仿真器所在域控；``nltest`` 返回当前客户端实际使用的域控与站点；``nslookup`` 返回 SRV 记录列表，每条含目标主机与端口。

再看结构与复制。

::

    Get-ADObject -LDAPFilter "(objectClass=organizationalUnit)" -SearchBase "DC=DOMAIN,DC=LOCAL" | Select-Object Name,DistinguishedName
    dsquery partition
    repadmin /showrepl /csv
    repadmin /replsummary

应看到：``dsquery partition`` 列出三个以上命名上下文；``repadmin /csv`` 每行是一对复制伙伴及其最近一次复制结果；``replsummary`` 给出各域控的最大复制延迟。

判读：PDC 仿真器是密码变更与时间同步的权威源，拿到它就等于拿到最新的口令状态；``repadmin`` 里出现连续失败，说明某条站点链路的复制已断，这类结构性异常常被用来隐藏后加的对象。

常见配置错误
----------------------------------------

- 域管理员数量过多或经嵌套组间接授予：判据是递归展开 Administrators 后的成员远超运维实际人数。
- 未启用回收站功能：对象被删后无法还原，只能从备份恢复，恢复窗口以备份周期为限。
- 全局编录只部署在一台域控上：该域控故障后跨域登录与搜索全部失败。
- 站点与子网未正确映射：客户端跨广域网找域控，登录慢且认证流量绕行。
- 目录数据库备份未加密、离线介质无人管理：``NTDS.dit`` 落入他人手中等价于全域凭据泄露。
- 随意扩展 Schema 且无回滚计划：扩展不可撤销，只能靠林恢复回退。

加固与验证
----------------------------------------

- 收敛特权：把域管拆成"日常管理"与"紧急使用"两套账户，日常账户不入 Domain Admins。
- 保护目录数据库：启用回收站，备份加密并异地存放，备份介质访问留审计。
- 提升可用性：每个站点至少一台 GC，并用 ``repadmin /replsummary`` 定期验证复制健康。
- 收紧读取面：普通用户默认可以读大量目录属性，按需审计匿名与低权限读取行为。

验证命令：

::

    Get-ADOptionalFeature -Filter 'Name -like "Recycle Bin Feature"' | Select-Object Name,EnabledScopes
    repadmin /replsummary
    dcdiag /test:dns /v
    Get-ADUser -Filter * -Properties PasswordLastSet,LastLogonDate | Sort-Object LastLogonDate -Descending | Select-Object -First 10

应看到：回收站功能的 ``EnabledScopes`` 非空表示已启用；``replsummary`` 的最大失败时间应在小时级以内；``dcdiag`` 的 DNS 测试全部通过才说明客户端能稳定定位域控。

参考链接
----------------------------------------

- `Active Directory Domain Services 概述 <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview>`_
- `Active Directory Schema <https://learn.microsoft.com/en-us/windows/win32/adschema/active-directory-schema>`_
- `Repadmin 命令参考 <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/repadmin>`_
- `adsecurity.org <https://adsecurity.org/>`_
