用户
========================================

本节导学
----------------------------------------

学完本节，你能区分本地账户、域用户、机器账户、服务账户与特殊主体五类身份，能读出任意一个安全主体的 SID 并解释它属于哪一层，也能判断某个组成员资格会带来什么实际权限。前置知识是 ``windows/info`` 的账户枚举与 ``windows/domain/domain`` 的域结构。真实工作中，攻击链每一步都落在"某个身份对某个对象有什么权限"上，看不懂身份就看不懂路径。

原理
----------------------------------------

Windows 不认识"用户名"，只认识 **SID**，即 Security Identifier。用户名是给人看的标签，SID 才是内核里用来判断权限的编号。登录时系统根据 SID 生成访问令牌，此后所有授权判断都只看令牌。

生活化类比：身份证号是唯一标识（SID），姓名可以重名、可以改名（sAMAccountName），门禁系统只认号不认名。所以"重建一个同名账户"不会继承原账户的权限，而"把某人加入某个组"等于在他的卡上多印一行通行范围。

因果链：组是权限的容器，用户是组的成员，于是"账户 → 组 → 资源 ACL"构成了三层授权链。攻击者要的不是账户本身，而是链上的某一环：一个能改组成员的权限，等价于一片资源的访问权。没有加入域的计算机则处于工作组（默认名为 workgroup），管理松散、各自为政，只适合规模小且无需严格管理的场景。

分类与判断
----------------------------------------

按身份来源分：

- 本地账户：只存在于本机 SAM，只能在本机认证，跨机使用时无法通过 NTLM 认证。
- 域用户：账户保存在活动目录中，可以在域中任何一台计算机上登录，用 SID 表明身份，用 NTLM 哈希或 Kerberos 验证身份。
- 机器账户（计算机账户）：所有加入域的主机都有一个机器用户，用户名以 ``$`` 结尾，口令由系统自动轮换。
- 服务账户：以域用户身份运行服务，通常注册了 SPN，权限往往高于普通用户。
- 特殊主体：SYSTEM、TrustedInstaller、Everyone、Creator Owner 等，为特定用途设置，不属于任何用户组，是完全独立的账户；其中 SYSTEM 拥有整台计算机的管理权限，一般操作无法获取与它等价的权限。内置组方面，系统默认为用户分了 7 个组并给每组不同权限：Administrators、Power Users、Users、Backup Operators、Replicator、Guests、Authenticated Users；账户加入某组即具备该组权限。

按组的作用域分：本地组（本机授权）、Domain Local（本域资源授权）、Global（跨域聚合同类角色）、Universal（跨林表达角色）。判据是"这个组的成员从哪来、要授权的资源在哪"。

按用途判断优先级：能登录域控的账户 > 有 SPN 的服务账户 > 本地管理员 > 普通域用户。判据是"这个身份能在哪些机器上落地执行"。

前置知识速查
----------------------------------------

- 当前身份：``whoami /user`` 给出 SID，``whoami /all`` 给出组、特权与完整性级别。
- 本地账户：``net user`` 列账户，``net localgroup Administrators`` 列组成员。
- 域账户：``Get-ADUser -Filter * -Properties objectSid | Select-Object -First 5 Name,objectSid``。
- 组成员：``Get-ADGroupMember "Domain Admins" -Recursive``。
- 机器账户：``Get-ADComputer -Filter * | Select-Object Name,objectSid``。

环境准备
----------------------------------------

- 靶场：自建实验域 ``DOMAIN.LOCAL``，域控 ``DC_IP``；一台入域 Windows 10 作成员机。
- 账户：``DOMAIN\USER`` / ``PASS`` 作普通域用户；本地管理员 ``LOCALADMIN``；另建一个带 SPN 的服务账户 ``svc_web``。
- 工具：PowerShell 的 ActiveDirectory 模块、``setspn``，以及带 ``-s`` 参数、以 SYSTEM 身份执行命令的 ``PsExec64.exe``。
- 观测：开启登录审计，便于把"是谁登录的"与"用哪个 SID 授权"对应起来。

分步实操
----------------------------------------

第一步：区分本地账户与域账户
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    whoami /user
    net user
    net localgroup Administrators
    wmic useraccount get name,sid,domain

应看到：``whoami /user`` 输出形如 ``S-1-5-21-……-1105`` 的 SID；``wmic`` 的 ``domain`` 列区分域账户与本地账户，前者值为 ``DOMAIN``，后者为本机名。

判读：SID 前缀 ``S-1-5-21-<域标识>-<RID>`` 是域主体，``S-1-5-32-544`` 是内置管理员组。RID 小于 1000 的一般是系统内置账户，大于 1000 的是创建出来的账户，读 RID 能快速判断"这个账户是新加的还是有历史的"。

第二步：读特殊主体
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    whoami /groups | findstr /i "Everyone Authenticated Users Creator Owner"
    PsExec64.exe -accepteula -s whoami /user
    icacls "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp"

应看到：``whoami /groups`` 里出现 ``Everyone``、``NT AUTHORITY\Authenticated Users``、``Creator Owner``；``PsExec -s`` 后 ``whoami /user`` 返回 ``S-1-5-18``，即 SYSTEM。

判读：``Authenticated Users`` 覆盖所有通过认证的身份（含机器账户），所以"给 Authenticated Users 写权限"实际上等于给全域写权限，这是最常见的过度授权形态。``Creator Owner`` 是占位主体，表示"文件创建者"，出现在 ACL 里意味着"谁建的谁全控"。

第三步：域用户与 SID 历史
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Get-ADUser -Filter * -Properties objectSid,SIDHistory,userAccountControl | Select-Object Name,objectSid,SIDHistory -First 10
    Get-ADUser USER -Properties userAccountControl,PasswordLastSet,LastLogonDate

应看到：``SIDHistory`` 一般为空，非空说明这个账户曾被迁移并保留了旧 SID 的权限；``userAccountControl`` 是位标志，``512`` 为正常启用账户，``514`` 为禁用，``66048`` 表示密码永不过期。

判读：``SIDHistory`` 是迁移遗留，也是最容易被忽略的隐性提权——一个看起来普通的账户，可能因为 SIDHistory 里带着旧域管理员组的 SID 而拥有高权限。

第四步：机器账户
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Get-ADComputer -Filter * -Properties objectSid,OperatingSystem | Select-Object Name,objectSid,OperatingSystem
    setspn -L MACHINE_NAME$

应看到：每台入域主机对应一个以 ``$`` 结尾的账户，其 SID 同样落在域的 SID 前缀下；``setspn -L`` 列出注册在该机器账户下的 SPN，典型有 ``HOST/`` 与 ``RestrictedKrbHost/`` 前缀。

判读：机器账户口令默认 30 天轮换，攻击者往往不靠它长期驻留；但机器账户可作为身份申请票据，配合委派配置就能代表这台机器访问其它服务。

第五步：服务账户与 SPN
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Get-ADUser -Filter { ServicePrincipalName -ne "$null" } -Properties ServicePrincipalName | Select-Object Name,ServicePrincipalName
    setspn -T DOMAIN.LOCAL -Q */*

应看到：带 SPN 的账户列表，SPN 形式为 ``服务类/主机名[:端口]``；若 SPN 注册在普通用户账户下，说明该账户被用作服务身份。

判读：SPN 注册在机器账户下还是用户账户下，决定了票据请求的性质。注册在用户账户下的服务，其口令强度往往由人工决定，这正是 Kerberos 相关攻击的着力点，详见 ``windows/domain/winkerberos``。

第六步：组与嵌套
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Get-ADGroup -Filter * -Properties GroupScope,Member | Select-Object Name,GroupScope
    Get-ADGroupMember "Domain Admins" -Recursive | Select-Object Name,objectClass
    net group "Domain Admins" /domain

应看到：``GroupScope`` 取值 ``DomainLocal``、``Global``、``Universal``；递归展开后可能看到 ``computer`` 或 ``group`` 类成员，这就是嵌套。

判读：嵌套组让"谁是真管理员"变得不直观。判断方法只有一个：递归展开到最底层主体，再看这些主体在哪台机器上能登录。

第七步：本地策略与域策略的归属
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    gpresult /r /scope:computer
    Get-GPO -All | Select-Object DisplayName,ModificationTime
    secedit /export /cfg local_secpol.inf

应看到：``gpresult`` 列出生效的 GPO 名称与来源域控；``secedit`` 导出本地安全策略，内容包含账户锁定阈值、用户权限分配等。

判读：组策略用于控制用户账户和计算机账户的工作环境，提供了操作系统、应用程序与活动目录中用户设置的集中化配置。本地的 LGPO 可以在独立且非域的计算机上管理策略对象，域环境中通常称为 GPO；两者同名项冲突时域策略优先，这条规则决定了"改本地策略为什么可能不生效"。

验证与判读
----------------------------------------

- 成功判据：能对一个账户给出"来源层（本地/域）、SID、所属组、可登录主机、是否有 SPN"五个维度的结论。
- 失败先查三件事：账户是本地还是域（本地账户不能跨机认证）；是否被禁用或密码过期（``userAccountControl`` 与 ``PasswordLastSet``）；组是嵌套授予还是直接授予。
- 交叉验证：``whoami /groups`` 看令牌里的实时组，``Get-ADGroupMember`` 看目录里的配置，两者不一致说明令牌是旧缓存。
- 特别关注：``SIDHistory`` 非空、``Authenticated Users`` 有写权限、``$`` 结尾账户异常增多，这三类都是需要立刻解释的异常。

常见坑
----------------------------------------

- 认为同名账户权限相同：现象是重建账户后权限丢失，原因是权限挂在 SID 上，同名不同号。
- 改了组但权限没生效：现象是仍被拒绝，原因是需要重新登录刷新令牌。
- 用本地账户做远程认证失败：现象是凭据正确却报错，原因是本地账户没有跨机认证能力。
- 把 Everyone 与 Authenticated Users 混为一谈：现象是匿名访问被意外放开，原因是 Everyone 还包含匿名会话。
- 忽略机器账户的权限：现象是某些共享对"计算机"开放，原因是机器账户本身也是安全主体。

练习
----------------------------------------

1. 用 ``whoami /user`` 与 ``wmic useraccount`` 导出本机全部 SID，标出哪些是内置账户。
2. 创建一个账户并加入嵌套组，用递归展开说明它最终获得哪些权限。
3. 找出一个带 SPN 的账户，说明它为什么比普通域用户更值得关注。
4. 用 ``secedit`` 导出本地策略，指出三条与账户安全直接相关的设置。
5. 综合题：在一个账户同时具有 ``SIDHistory`` 与 SPN 的情况下，说明你会先查哪一项、依据是什么。

小结
----------------------------------------

原理是"权限挂在 SID 与组上，不挂在用户名上"，判据是"这个主体能在哪台机器上落地执行"，动作是先读 SID 与组，再递归展开到最底层主体。

参考链接
----------------------------------------

- `Access Tokens <https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens>`_
- `Well-known SIDs <https://learn.microsoft.com/en-us/windows/win32/secauthz/well-known-sids>`_
- `Active Directory PowerShell 模块 <https://learn.microsoft.com/en-us/powershell/module/activedirectory/>`_
- `adsecurity.org <https://adsecurity.org/>`_
