域
========================================

本节导学
----------------------------------------

学完本节，你能画出目标环境的域、域树、林三层边界，能用三条命令确认信任关系与复制拓扑，并判断"从 A 域的普通用户到 B 域的资源"这条路径是否存在。前置知识是 ``windows/domain/user`` 的安全主体概念与 ``windows/domain/proto`` 的名称解析。真实工作中，域边界决定了攻击面的大小：一个单向入站信任，往往就是整条横向路径的起点。

原理
----------------------------------------

域是把网络中多台计算机在逻辑上组织到一起、进行集中管理的逻辑环境，是组织与存储资源的核心管理单元。域中至少有一台域控制器，域控里保存着整个域的用户账号和安全数据库。

生活化类比：域像连锁企业的总部制。总部（域控）保存全套员工档案与门禁规则，各门店（成员机）不再自己发工牌，而是拿着总部签发的凭证上班。总部有几套备份系统（多台域控），谁改的档案都会被同步到其它备份上。

因果链：认证集中带来两个直接后果——一是凭证价值极高，一个域用户口令可以在域内任意主机上使用；二是**边界由信任关系定义**，只要两个域之间存在信任，身份就能跨过去，安全性由较弱的那一侧决定。

分类与判断
----------------------------------------

按层级结构分：单个域、域树（多个域共享同一表结构和配置，形成连续命名空间）、林（一个或数个域组成的 AD 实例，每棵域树有自己唯一的名称空间）。判据是"DN 后缀是否连续、是否共享 Schema 与配置分区"。

按复制模型分：多主机复制（可以直接更新任何一台域控内的 AD 对象，再复制到其它域控，大部分数据走这种模式）、单主机复制（由操作主机 Operations Master 统一接收更改请求）。判据是 ``netdom query fsmo`` 给出的五个角色分别落在哪台机器。

按信任类型分：Tree-Root（双向可传递）、Parent-Child（可传递、双向）、Forest（两林互信后林中所有域互相可用，且不会自动扩展到第三个林）、Realm（AD 域与非 Windows 的 Kerberos 域互信）、External（两个林内的域之间单点互信）、Shortcut（缩短身份验证路径）。判据是 ``Get-ADTrust`` 的 ``Direction`` 与 ``TrustType`` 两个字段。

前置知识速查
----------------------------------------

- 找域控：``nltest /dsgetdc:DOMAIN.LOCAL`` 返回当前站点内可用的域控名。
- 查 SRV：``nslookup -type=SRV _ldap._tcp.dc._msdcs.DOMAIN.LOCAL``。
- 域对象：``Get-ADDomain | Select-Object DistinguishedName,ChildDomains``。
- 信任查询：``netdom trust DOMAIN.LOCAL /domain:OTHER.LOCAL /verify``。
- 票据缓存：``klist`` 查看当前会话持有的 TGT 与服务票据。

环境准备
----------------------------------------

- 靶场：Windows Server 2019 两台，分别作 ``DOMAIN.LOCAL`` 与 ``OTHER.LOCAL`` 的域控；两台 Windows 10 作成员机。域控地址记作 ``DC_IP``。
- 信任：在两台域控之间建立双向林信任，用于验证跨域路径；若只有一个域，可先只做单域实验。
- 账户：``DOMAIN\USER`` / ``PASS`` 为普通用户，另备一个域管账户用于对照权限差异。
- 观测：在域控上开启目录服务访问审计，跨域认证应能在安全日志里找到对应事件。

分步实操
----------------------------------------

第一步：定位域控与站点
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    nltest /dsgetdc:DOMAIN.LOCAL
    Get-ADDomainController -Discover -Service PrimaryDC
    Get-ADDomainController -Filter * | Select-Object Name,Site,IsGlobalCatalog

应看到：``nltest`` 返回 ``DC: \\DC01`` 与 ``Address``，以及客户端所属的站点名；``-Filter *`` 列出所有域控及其站点归属、是否为全局编录。

判读：客户端永远优先找同站点的域控。如果所有域控都在同一个站点，跨地域登录会先走广域网再认证，这就是"分部登录慢"的根因。

第二步：枚举域与林边界
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Get-ADDomain | Select-Object Name,DNSRoot,ParentDomain,ChildDomains,Forest
    Get-ADForest | Select-Object Name,RootDomain,Domains,GlobalCatalogs,Sites
    Get-ADTrust -Filter * | Select-Object Name,Direction,TrustType,IntraForest

应看到：``ParentDomain`` 为空表示这是林根域；``Get-ADForest`` 的 ``Domains`` 列出林中所有域；``Get-ADTrust`` 每行给出信任方向与类型，``IntraForest`` 为 ``True`` 表示林内信任。

判读：林内信任是自动的、双向可传递的，所以"域内普通用户"在林内任意域都是真实身份；跨林信任才是需要单独清点的边界，也是最容易被遗忘的一条路径。

第三步：验证信任是否真的可用
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    netdom trust DOMAIN.LOCAL /domain:OTHER.LOCAL /verify
    Get-ADTrust -Filter * | Select-Object Name,Source,Target,TrustDirection

应看到：``/verify`` 输出"命令成功完成"，说明两个域之间能实际建立安全通道；若返回信任关系验证失败，常见原因是 DNS 条件转发器缺失。

判读：信任对象存在不等于信任可用。判据是"能否拿到对方域的票据"，用 ``klist`` 观察是否出现目标域的服务票据，比看配置更可靠。

第四步：复制模型与操作主机
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    netdom query fsmo
    repadmin /showrepl /csv
    Get-ADDomain | Select-Object PDCEmulator,RIDMaster,InfrastructureMaster

应看到：五类 FSMO 角色（Schema Master、Domain Naming Master、PDC Emulator、RID Master、Infrastructure Master）各自归属；``repadmin /csv`` 每行是一对复制伙伴及最近一次成功时间。

判读：多主机复制意味着"改任意一台域控都生效"，这也是攻击者添加后门账户后不需要接触所有域控的原因；PDC 仿真器是口令与时间权威源，拿到它等于拿到最新口令状态。

第五步：OU 结构与委派
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Get-ADOrganizationalUnit -Filter * | Select-Object Name,DistinguishedName
    (Get-Acl "AD:OU=Servers,DC=DOMAIN,DC=LOCAL").Access | Select-Object IdentityReference,ActiveDirectoryRights
    dsacls "OU=Servers,DC=DOMAIN,DC=LOCAL"

应看到：每个 OU 的 DN 与委派条目；``ActiveDirectoryRights`` 中出现 ``GenericAll``、``WriteDacl``、``WriteProperty`` 等，说明该主体对该 OU 有强控制权。

判读：OU 委派是合法的运维手段，也是常见的提权路径——能改 OU 内对象的属性，就能给某个账户加上 SPN 或重置口令。判据是"谁能写、能写到哪一层"。

第六步：跨域可达性
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Enter-PSSession -ComputerName DC_IP -Credential DOMAIN\USER
    klist
    dir \\DC_IP\SYSVOL\DOMAIN.LOCAL\Policies

应看到：跨域会话建立后 ``klist`` 里出现目标域的 TGT 与目标服务的票据；``SYSVOL`` 能列出策略目录，说明共享访问也被授权。

判读：能在对方域拿到票据并访问资源，才说明信任路径打通。仅能 ping 通域控不代表能认证，这一点在分段网络中尤其容易误判。

验证与判读
----------------------------------------

- 成功判据：能列出域、林、信任三层结构，并对每条信任给出"是否可用"的实测结论。
- 失败先查三件事：DNS 条件转发器是否配置（跨域解析靠它）；信任方向是否单向（单向入站只能对方来认证）；时间偏差是否超过 5 分钟（Kerberos 直接拒绝）。
- 交叉验证：配置侧看 ``Get-ADTrust``，运行侧看 ``klist``，两者一致才算结论成立。
- 结构性异常优先：复制失败时间、站点缺失、FSMO 集中在一台机器上，这三类问题比单个账户配置更值得先查。

常见坑
----------------------------------------

- 只 ping 通域控就认为域可用：现象是能连通但认证失败，原因是 DNS 没解析到 SRV 记录。
- 信任对象存在但跨域访问失败：现象是访问被拒，原因是单向信任且方向判断反了。
- 以为所有域控数据完全一致：现象是两台域控查询结果不同，原因是复制延迟或某条链路已断。
- 把 OU 当成分组工具：现象是策略下发范围错乱，原因是 OU 是策略与委派的边界，不是权限组。
- 忽略林内自动信任：现象是"只在一个域做过加固"，原因是林内其它域的身份同样可用。

练习
----------------------------------------

1. 用 ``nltest`` 与 ``Get-ADDomainController`` 分别列出域控，说明两者信息差异。
2. 建立一条单向信任，实测两个方向的认证结果，并解释为什么单向信任仍可能构成横向路径。
3. 用 ``dsacls`` 找出一个"普通用户可写属性"的 OU，说明能被用来做什么。
4. 用 ``repadmin`` 判断复制是否健康，写出三条你会纳入日常巡检的判据。
5. 综合题：在一个双林环境中，设计一条"从 A 林普通用户到 B 林文件服务器"的最短路径，并标注每一步需要的前提条件。

小结
----------------------------------------

原理是"认证集中 + 边界由信任定义"，判据是"票据能不能拿到、复制是否健康"，动作是先画三层结构、再逐条实测信任可用性。

参考链接
----------------------------------------

- `Active Directory 域服务概述 <https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview>`_
- `Active Directory FSMO 角色 <https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/fsmo-roles>`_
- `Repadmin 命令参考 <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/repadmin>`_
- `adsecurity.org <https://adsecurity.org/>`_
