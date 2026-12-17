组策略
========================================

本节导学
----------------------------------------

学完本节，你能说清 GPC 与 GPT 为什么分开存放，能在域控上定位一个 GPO 的两半内容并读出其中下发的注册表项，也能判断"某台机器上某条设置为什么没生效"。前置知识是 ``windows/domain/domain`` 的 OU 与委派、``windows/domain/user`` 的账户与组。真实工作中，组策略既是管理员最有效的统一配置工具，也是攻击者一次拿下全域执行权的最短路径。

原理
----------------------------------------

组策略（Group Policy，GP）用于管理网络环境中的用户和设备，定义了系统管理员管理工作所要的各种模板组件，能完成五类事：管理注册表、设置脚本、重定向文件夹、管理应用程序、指定安全选项。

一个 GPO 在物理上分成两半：

- 组策略容器（Group Policy Container，GPC）存储在活动目录中，包含 GPO 属性、配置信息和版本等，可以通过 GPC 找到 GPT。
- 组策略模板（Group Policy Template，GPT）存储在域控的 SYSVOL 共享中，包含所有的组策略信息，包括管理模板、安全设置、脚本、软件安装。

GPC 信息量少、容量小，GPT 信息量大、容量大，所以两部分分开存放，防止活动目录中因存储了过多数据而影响性能。组策略对象（Group Policy Object，GPO）则是包含多种 Windows 组策略设置的集合，逻辑上同时存在于 GPC 与 GPT。

生活化类比：GPC 是图书馆的卡片目录（谁、什么时候、哪个版本），GPT 是书架上的正文（真正的策略内容）。查目录很快，但读内容必须去书架。

因果链：客户端在开机与登录时按"本地、站点、域、OU"的顺序叠加策略，后者覆盖前者。因此**谁能在 OU 上链接 GPO，谁就控制了该 OU 下所有机器与用户的行为**——这就是组策略成为高价值目标的原因。

分类与判断
----------------------------------------

按作用对象分：计算机配置（开机生效，作用于机器）、用户配置（登录生效，作用于账户）。判据是"这条设置该由机器还是由人承担"。

按配置载体分：注册表策略（写入 ``registry.pol``）、安全设置（写入 ``GptTmpl.inf``）、脚本（``scripts.ini`` 指向脚本文件）、软件安装（``.aas`` 与安装包）、文件夹重定向（``fdeploy.ini``）。判据是"这类设置最终落在哪个文件里"。

按粒度分：本地组策略（LGPO）、域 GPO、组策略首选项（Preferences，能力更强但不下发强制策略）。判据是"配置存在本机还是存在 SYSVOL"。

按可滥用性分：可下发脚本与计划任务（最直接）、可改安全选项（放开限制）、可改注册表（植入自启动）、可改权限委派（扩大攻击面）。判据是"这条设置能不能变成一次执行"。

前置知识速查
----------------------------------------

- 刷新与查看：``gpupdate /force`` 立即应用，``gpresult /r`` 查看生效结果。
- 列出 GPO：``Get-GPO -All | Select-Object DisplayName,Id,ModificationTime``。
- SYSVOL 路径：``\\DC_IP\SYSVOL\DOMAIN.LOCAL\Policies\{GPO_GUID}``。
- 版本号：``gpt.ini`` 里的 ``Version`` 与 GPC 的 ``versionNumber`` 属性应一致。
- 强制与阻止继承：GPO 链接上的 ``Enforced`` 与 OU 上的 ``BlockInheritance`` 会改变叠加结果。

环境准备
----------------------------------------

- 靶场：自建实验域 ``DOMAIN.LOCAL``，域控 ``DC_IP``；一台入域 Windows 10 作客户端，放在独立 OU ``Workstations`` 下。
- 工具：域控上安装 GPMC（组策略管理控制台），客户端装 RSAT 以便用 ``Get-GPO``。
- 权限：准备一个只有"链接 GPO"权限的普通账户，用于对照"能改策略"与"能改内容"的区别。
- 观测：开启 SYSVOL 访问审计（5145），后面每一步读文件都会留记录。

分步实操
----------------------------------------

第一步：找到 GPO 的两半
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Get-GPO -All | Select-Object DisplayName,Id,GpoStatus,ModificationTime
    Get-GPO -Name "Default Domain Policy" | Select-Object -ExpandProperty Id

应看到：每个 GPO 有一个 GUID，``GpoStatus`` 为 ``AllSettingsEnabled`` 表示启用；GUID 就是 SYSVOL 里目录名。

判读：GPC 在目录里的对象类是 ``groupPolicyContainer``，可以用 LDAP 直接查；能读到 GPC 就能拿到 GUID，也就拿到了 GPT 的路径。

第二步：读 GPC 属性与版本
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Get-ADObject -LDAPFilter "(objectClass=groupPolicyContainer)" -SearchBase "DC=DOMAIN,DC=LOCAL" -Properties displayName,versionNumber,gPCFileSysPath | Select-Object displayName,versionNumber,gPCFileSysPath

应看到：``gPCFileSysPath`` 直接给出 ``\\DOMAIN.LOCAL\SYSVOL\DOMAIN.LOCAL\Policies\{GUID}``，``versionNumber`` 是高低两段合成的整数。

判读：把 ``versionNumber`` 与 ``gpt.ini`` 里的 ``Version`` 对比，不一致说明 GPC 与 GPT 不同步，客户端会认为策略未更新——这是"改了策略不生效"最常见的原因。

第三步：读 GPT 里的策略正文
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    dir "\\DC_IP\SYSVOL\DOMAIN.LOCAL\Policies\{GPO_GUID}" /s /b
    type "\\DC_IP\SYSVOL\DOMAIN.LOCAL\Policies\{GPO_GUID}\Machine\registry.pol"
    type "\\DC_IP\SYSVOL\DOMAIN.LOCAL\Policies\{GPO_GUID}\Machine\Scripts\scripts.ini"

应看到：``Machine`` 与 ``User`` 两个子目录分别对应计算机与用户配置；``registry.pol`` 是二进制格式，可见的键值以 UTF-16 呈现；``scripts.ini`` 是纯文本，含 ``[Startup]`` 与 ``CmdLine`` 段。

判读：``scripts.ini`` 里指向的脚本路径，就是"开机自动执行"的合法载体。任何能在 SYSVOL 写文件的人，都能通过改脚本获得在所有链接对象上的执行权。

第四步：组策略首选项中的口令
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    dir "\\DC_IP\SYSVOL\DOMAIN.LOCAL\Policies\{GPO_GUID}\Machine\Preferences" /s /b
    findstr /s /i "cpassword" "\\DC_IP\SYSVOL\DOMAIN.LOCAL\Policies\*.xml"

应看到：``Preferences`` 下的 ``Groups.xml``、``Services.xml``、``ScheduledTasks.xml`` 等文件；``cpassword`` 字段是加密后的口令。

判读：首选项里的口令用的是可逆加密，密钥是公开的，因此 ``cpassword`` 等价于明文。这也是"域内任意普通用户读 SYSVOL 就能拿到本地管理员口令"的根源，属于必须清理的历史遗留。

第五步：用组策略下发执行
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    New-GPO -Name TEST_PERSIST | New-GPLink -Target "OU=Workstations,DC=DOMAIN,DC=LOCAL"
    Set-GPRegistryValue -Name TEST_PERSIST -Key "HKLM\Software\Microsoft\Windows\CurrentVersion\Run" -ValueName TEST -Type String -Value "C:\ProgramData\payload.exe"
    gpupdate /force

应看到：客户端刷新后 ``reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"`` 出现 ``TEST`` 项，且该项由策略下发，普通用户无法删除。

判读：这就是"一次改 GPO、全域生效"的形态，与 ``windows/persistence`` 的注册表落点完全对应，只是载体从本地注册表变成了 SYSVOL。检测点是 GPO 的 ``ModificationTime`` 与 5136 目录对象修改事件。

第六步：验证生效与查看归属
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    gpresult /r /scope:computer
    gpresult /h report.html
    Get-GPInheritance -Target "OU=Workstations,DC=DOMAIN,DC=LOCAL"

应看到：``gpresult`` 的"已应用的组策略对象"列表按顺序排列，后应用的覆盖先应用的；``Get-GPInheritance`` 给出链接顺序与是否被阻止继承。

判读：客户端只应用"链接到它所在 OU 及其上级、且它有权读取"的 GPO。因此"策略没生效"通常是三选一：没链接到正确 OU、安全筛选把机器排除了、或版本号不同步。

验证与判读
----------------------------------------

- 成功判据：能在 SYSVOL 里找到目标 GPO 的 ``registry.pol`` 或 ``scripts.ini``，并在客户端 ``gpresult`` 里看到它生效。
- 失败先查三件事：GPO 链接的 OU 是否是目标对象所在的 OU；安全筛选是否包含该对象；``versionNumber`` 与 ``gpt.ini`` 是否一致。
- 时间线判据：GPO 的 ``ModificationTime`` 与客户端 ``gpupdate`` 时间应能对得上，对不上说明有人在中间动过。
- 安全判据：能读 SYSVOL 的人远多于能改 GPO 的人，判据是"谁对 SYSVOL 有写权限"，这一条比 GPO 权限本身更容易被忽略。

常见坑
----------------------------------------

- 改了 GPO 但客户端没变化：现象是 ``gpresult`` 里没有该 GPO，原因是没链接到目标 OU 或被阻止继承。
- 版本号不同步：现象是策略显示已启用却不生效，原因是 GPC 与 GPT 的版本号不一致。
- 用首选项下发口令：现象是看起来更安全，实际 ``cpassword`` 可逆，等于明文。
- 以为删除 GPO 就清理干净：现象是设置仍残留，原因是已下发的注册表项需要"删除"策略才能撤销。
- 忽略 SYSVOL 权限：现象是普通用户能改脚本，原因是共享权限与 NTFS 权限配置不一致。

练习
----------------------------------------

1. 找出域内所有 GPO，按 ``ModificationTime`` 排序，指出最近一次变更是谁在什么时候做的。
2. 在 SYSVOL 里定位一个 ``registry.pol``，读出其中两条键值并说明它们的作用。
3. 用 ``gpresult /h`` 生成报告，指出哪一条 GPO 最后应用、为什么它优先级最高。
4. 检查全域是否存在 ``cpassword``，给出清理与替代方案。
5. 综合题：在一个只给普通用户"链接 GPO"权限的环境中，说明他能否通过组策略获得代码执行，并写出判断依据。

小结
----------------------------------------

原理是"GPC 存目录、GPT 存 SYSVOL、客户端按 OU 顺序叠加"，判据是"链接位置、安全筛选、版本号三者一致"，动作是先定位 GUID 再读正文，最后用 ``gpresult`` 验证。

参考链接
----------------------------------------

- `Group Policy Overview <https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831791(v=ws.11)>`_
- `Group Policy PowerShell 模块 <https://learn.microsoft.com/en-us/powershell/module/grouppolicy/>`_
- `MITRE ATT&CK T1484 Domain Policy Modification <https://attack.mitre.org/techniques/T1484/>`_
- `adsecurity.org <https://adsecurity.org/>`_