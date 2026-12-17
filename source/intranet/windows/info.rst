信息收集
========================================

本节导学
----------------------------------------

学完本节，你能对一台刚拿到 shell 的 Windows 主机做一次完整枚举，并输出三个结论：这台机器是什么、谁能进来、下一步往哪走。前置知识是 ``basic/os`` 里的进程与服务概念、``network/basic`` 里的 ARP 与路由，以及 ``language/powershell`` 的基础管道。真实工作中枚举占内网项目三成以上的时间，它决定了后面每一步是省力还是白费。

原理
----------------------------------------

枚举的本质是给主机建一张"环境画像"：它属于哪个域、在哪个网段、装了哪些软件、跑着哪些服务、谁能登录、凭据放在哪。可以类比搬家前的看房：先看户型（系统与网络），再看家具（服务与软件），最后才翻抽屉（凭据与配置）。跳过前两步直接翻抽屉，拿到的往往是一堆用不上的账号。

一条因果链解释了为什么枚举必须排在最前面：内网里绝大多数提权与横向机会来自"配置与现状不匹配"，例如服务以 SYSTEM 运行却放在用户可写目录，机器同时连接办公网与生产网却只配了一条防火墙规则。只有先知道"现状"是什么，才能发现"不匹配"在哪里。

两个必须分清的概念：

- 本机信息：系统版本、补丁、账号、服务、进程、凭据痕迹，回答"这台机器能给我什么"。
- 域信息：域控是谁、信任关系如何、域管是谁、组策略下发什么，回答"从这台机器能去哪"。

分类与判断
----------------------------------------

- 身份与权限类：``whoami /all``，判据是当前令牌里的组与特权，决定能否读 SAM、能否加载驱动、能否调试进程。
- 网络位置类：``ipconfig /all``、``route print``、``arp -a``，判据是能否直连目标网段、是否存在第二块网卡或第二个网关。
- 软件与补丁类：``systeminfo``、``wmic qfe``，判据是缺失补丁对应的公开漏洞，以及已装的安全产品与 agent。
- 凭据类：``cmdkey /l``、``klist``、无人值守安装文件，判据是能否直接复用现成身份而不必破解。
- 域关系类：``nltest``、``net group /domain``，判据是本机是否入域、域管名单能否被普通用户枚举。

前置知识速查
----------------------------------------

- 令牌与组成员：``whoami /groups`` 列出当前进程令牌里的 SID 与完整性级别。
- 服务与进程的关系：``sc query type= service state= all`` 列出全部服务，``tasklist /svc`` 把服务映射到进程。
- PowerShell 过滤：``Get-Service | Where-Object Status -eq 'Running'`` 是后面所有枚举脚本的基本形态。
- 端口与进程对应：``netstat -ano | findstr LISTENING`` 拿到 PID 后配合 ``tasklist /fi "pid eq PID"`` 定位程序。
- 目录权限：``icacls "C:\ProgramData"`` 能看清谁能写、谁能改所有权。

环境准备
----------------------------------------

- 靶场：一台加入域的 Windows 10 成员机，一台 Windows Server 域控，``GOAD`` 或自建均可。
- 工具：``winPEAS.exe`` 做只读枚举，``PowerView.ps1`` 与 AD 模块查域，``Sysmon`` 与 ``Procmon`` 用来观察自己留下的行为。
- 权限假设：全部命令在普通域用户权限下执行，不需要管理员，这样才符合"刚立足"的真实处境。
- 网络：所有占位符按实际替换，域控记作 ``DC_IP``，域名记作 ``DOMAIN``，目标网段记作 ``TARGET``。

分步实操
----------------------------------------

第一步：确认身份与权限
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

先回答"我是谁"。这一步决定后面能读什么、不能读什么。

::

    whoami
    whoami /groups
    whoami /priv
    net localgroup administrators

应看到：``whoami /priv`` 里如果出现 ``SeImpersonatePrivilege``、``SeBackupPrivilege``、``SeDebugPrivilege``，说明已有可直接利用的令牌能力；如果 ``whoami /groups`` 里显示的是 ``Medium Mandatory Level``，说明即使在管理员组里也没有完整权限，提权先考虑 UAC 而不是内核漏洞。

第二步：拿系统与补丁画像
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    systeminfo
    wmic qfe get HotFixID,InstalledOn /format:csv
    wmic os get caption,osarchitecture
    wmic product get name,version
    ver
    Get-ComputerInfo | Select-Object OsName,OsVersion,CsSystemType

应看到：``systeminfo`` 末尾的补丁列表是判断漏洞的主要依据，尤其注意 ``KB500...`` 系列缺失与 ``MS17-010`` 相关补丁；``wmic product get`` 很慢但能列出 MSI 安装的软件，排查 VPN、堡垒机、运维 agent 常用它。

第三步：账号与会话
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    net user
    net user USERNAME
    net localgroup
    quser
    net config Workstation

应看到：本地账号里是否有残留的运维账号、``quser`` 是否显示其他用户正登录在本机。如果管理员当前也在线，说明这台机器的内存里极可能存在可复用的凭据，优先级要从"提权"改成"抓凭据"。

第四步：网络位置与可达性
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    ipconfig /all
    route print
    arp -a
    netstat -ano
    Get-NetTCPConnection -State Listen
    ipconfig /displaydns
    type C:\Windows\System32\drivers\etc\hosts

应看到：``arp -a`` 是最省事的内网拓扑来源，同一网段的邻居全在里面；``route print`` 里存在多个默认网关说明这台机器是双网卡跳板；``ipconfig /displaydns`` 能暴露近期访问过的内部域名，比扫端口更快画出目标清单。

第五步：服务、进程与计划任务
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    sc query type= service state= all
    Get-CimInstance win32_service | Select-Object Name,PathName,StartName
    tasklist /svc
    wmic process get caption,executablepath,commandline /format:csv
    schtasks /query /fo LIST /v

应看到：服务路径里出现空格且没有引号，就是典型的可劫持点；``StartName`` 为 ``LocalSystem`` 而 ``PathName`` 在用户可写目录，是本机提权的首选目标；计划任务里以 SYSTEM 运行、脚本位于可写目录的任务同样可直接利用。

第六步：防火墙与出网能力
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    netsh advfirewall show allprofiles
    netsh advfirewall firewall show rule name=all
    Test-NetConnection ATTACKER_HOST -Port 443

应看到：``show allprofiles`` 里的 ``State`` 若为 ``ON`` 且入站默认 ``Block``，端口扫描会被本机防火墙吞掉，不能据此判断主机不在线；``Test-NetConnection`` 成功说明有直连出网能力，失败则考虑走隧道。

第七步：凭据与连接痕迹
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    cmdkey /l
    klist
    dir C:\Windows\Panther /s /b
    reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
    type %APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

应看到：``cmdkey /l`` 列出已保存的凭据目标，``klist`` 列出当前会话的 Kerberos 票据；无人值守文件 ``Unattend.xml`` 与 ``sysprep.inf`` 里如果还有 ``<Password>`` 段，说明部署时留下了明文或 Base64 口令。

第八步：域信息
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    nltest /dsgetdc:DOMAIN
    nltest /domain_trusts
    net time /domain
    net group "Domain Admins" /domain
    dsquery user
    Get-NetDomain

应看到：``nltest /dsgetdc:DOMAIN`` 返回域控名称与 IP，这是后续所有域攻击的入口；``net group "Domain Admins" /domain`` 能成功枚举说明本机与域控的 445/389 可达；如果被拒绝，说明需要先找一个允许匿名或已认证 LDAP 查询的位置。

验证与判读
----------------------------------------

枚举做完后不要急着动手，先用下面这张决策清单定位下一步：

- 若 ``whoami /priv`` 有 ``SeImpersonatePrivilege`` 且存在可触发的服务 → 走令牌窃取，见 ``windows/privilege``。
- 若发现服务路径可写或路径含空格未加引号 → 走服务配置错误提权，成功率最高。
- 若本机有域管在线、且当前是本地管理员 → 优先抓内存凭据，横向价值大于本地提权。
- 若本机是双网卡且能直连生产网段 → 先做隧道与代理，把可达范围扩大再谈攻击。
- 若补丁列表缺失多个高危补丁、且系统版本较老 → 才考虑内核漏洞，注意稳定性与蓝屏风险。
- 若域管枚举被拒但 DNS 可解析内部域名 → 转向 DNS 与共享枚举，寻找无需域认证的信息面。

失败时先查三件事：命令是否被 AppLocker 或 Constrained Language 限制；输出是否被 EDR 截断；目标服务是否真的在监听（用 ``netstat`` 而非凭猜测）。

常见坑
----------------------------------------

- ``wmic product get`` 卡住很久：现象是几分钟无输出，原因是它要遍历 MSI 缓存，换 ``Get-ItemProperty`` 读注册表更快。
- ``net view`` 报 6118：现象是列表无法显示，原因是 Computer Browser 服务被禁用，改用 ``arp -a`` 或直接扫 445。
- ``whoami /priv`` 看不到特权却自认管理员：现象是权限"丢失"，原因是 UAC 过滤令牌，需要用完整令牌重新起进程。
- ``systeminfo`` 输出被截断：现象是补丁列表不全，原因是 EDR 或终端限制，改用 ``wmic qfe`` 分页取。
- ``net group /domain`` 返回拒绝访问：现象是无法枚举域管，原因是普通用户默认无读权限，需要换 LDAP 查询凭据。

练习
----------------------------------------

1. 在一台成员机上只用普通用户权限，产出一页纸画像：系统版本、补丁缺口、可写服务目录、在线用户。
2. 用 ``arp -a`` 与 ``route print`` 画出当前网段的拓扑草图，标出至少三个可能的下一跳目标。
3. 找到本机两个"以 SYSTEM 运行且路径在可写目录"的服务，写出利用步骤的前三步。
4. 对比 ``whoami /priv`` 在普通启动与"以管理员身份运行"两种情况下输出的差异，解释原因。
5. 综合题：在一台装有 EDR 的机器上完成同样的枚举，但只允许使用系统自带命令，记录哪几条命令被拦截并给出替代方案。

小结
----------------------------------------

原理是把主机变成画像，判据是"配置与现状不匹配"的地方，动作是按决策清单选择提权、抓凭据还是先建通道。枚举的价值不在于命令多，而在于每条命令都能回答一个具体问题。

参考链接
----------------------------------------

- `Windows 命令参考 <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands>`_
- `Sysinternals 工具集 <https://learn.microsoft.com/en-us/sysinternals/>`_
- `LOLBAS 原生二进制利用清单 <https://lolbas-project.github.io/>`_
- `HackTricks Windows 本地枚举 <https://book.hacktricks.wiki/>`_
