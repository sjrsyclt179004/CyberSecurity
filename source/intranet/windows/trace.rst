痕迹清理
========================================

本节导学
----------------------------------------

学完本节，你能说清一台 Windows 主机上"操作会留下哪些记录"，能用命令行定位系统日志、注册表痕迹、文件痕迹三处的具体位置，并判断哪些痕迹删得掉、哪些删了反而更显眼。前置知识是 ``windows/info`` 的信息收集与 ``windows/persistence`` 的注册表位置。真实工作中，痕迹清理的正确目标是"让正常运维噪声淹没自己的记录"，而不是把日志清空。

原理
----------------------------------------

Windows 的取证痕迹来自三个层次的记录：系统主动记录的（事件日志、审计策略）、组件为自身功能记录的（Prefetch、Amcache、JumpList、最近访问）、以及文件系统元数据被动留下的（时间戳、USN 日志）。

生活化类比：进出一栋有门禁的楼，监控室有录像（事件日志），电梯里有刷卡记录（Prefetch 与 Amcache），前台有访客登记本（注册表 MRU），大理石地面上还有脚印（时间戳与 USN）。你可以擦掉登记本上的一行，但监控里你的进出时间不会消失，擦的动作本身还会被记录下来。

因果链：Windows 记录这些数据的目的都是提升用户体验或排障（加速启动、恢复最近文档、诊断兼容性），因此它们是**默认开启且用户不可见**的。越是"为用户方便"的功能，留下的痕迹越完整。

分类与判断
----------------------------------------

按存储位置分：事件日志（``.evtx``）、注册表（MRU、BAM、ShimCache）、文件系统（Prefetch、Amcache、JumpList、时间轴）。判据是"用哪条命令能直接读出内容"。

按记录内容分：执行痕迹（程序运行过）、访问痕迹（文件被打开过）、认证痕迹（谁从哪台机器登录）、配置变更痕迹（安装、卸载、更新）。判据是"我关心的动作属于哪一类"。

按可删除性分：可直接删（Prefetch、JumpList、临时文件）、需停服务才能删（事件日志需清空，且清空本身产生 1102 与 104）、删不干净（ShimCache 与 Amcache 有校验和缓存，USN 与时间戳需专门处理）。判据是"删除动作是否留下同等量级的新痕迹"。

按价值分：高价值低噪声（Security 的 4624 登录、4688 进程创建）、高价值高噪声（Sysmon 全量）、低价值（浏览器缓存）。判据是"蓝队默认会不会订阅"。

前置知识速查
----------------------------------------

- 打开日志查看器：``eventvwr``，命令行查询用 ``wevtutil qe Security /c:5 /rd:true /f:text``。
- 日志文件位置：``%SystemRoot%\System32\Winevt\Logs`` 目录下的 ``System.evtx``、``Security.evtx``、``Application.evtx``。
- 读注册表最近项：``reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU"``。
- 列出预读取文件：``dir C:\Windows\Prefetch\*.pf``。
- 查看文件时间：``dir /t:w FILE`` 与 PowerShell 的 ``Get-Item FILE | Select-Object LastWriteTime``。

环境准备
----------------------------------------

- 靶场：Windows 10 虚拟机一台，自建实验域 ``DOMAIN.LOCAL``，域控地址 ``DC_IP``，受害机已入域。
- 账户：本地管理员 ``USER`` / ``PASS``，另备一个域账户用于产生 4624 登录事件。
- 观测：安装 Sysmon 并开启命令行审计，保证"我做了什么"与"日志里能看到什么"能一一对应。
- 前提：所有删除类操作先在快照里执行，并记录执行前后的日志条数，用于对照删除本身的代价。

分步实操
----------------------------------------

第一步：把日志位置全部列出来
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    wevtutil el
    wevtutil gl Security
    dir %SystemRoot%\System32\Winevt\Logs
    reg query "HKLM\SYSTEM\CurrentControlSet\Services\Eventlog" /s

应看到：``wevtutil el`` 列出数百个通道名；``wevtutil gl Security`` 给出该日志的文件路径、最大尺寸与保留策略；``Eventlog`` 分支下每个子键对应一个日志服务的配置，包括文件路径与重定向设置。

判读：默认三个主日志是系统、安全、应用程序，路径分别是 ``System.evtx``、``Security.evtx``、``Application.evtx``。改 ``Eventlog`` 下的 ``File`` 值可以把日志写到别处，这是"改路径"而非"删记录"，同样会留下配置变更事件。服务侧日志另算：IIS 的站点日志在 ``%SystemDrive%\inetpub\logs\LogFiles\W3SVC1\``，浏览器则留下历史记录、缓存与下载清单。

第二步：认证与登录痕迹
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    wevtutil qe Security /q:"*[System[(EventID=4624)]]" /c:10 /rd:true /f:text
    wevtutil qe Security /q:"*[System[(EventID=4625)]]" /c:10 /rd:true /f:text
    qwinsta

应看到：4624 的每条记录含登录类型（2 交互、3 网络、10 远程桌面）、来源地址、目标账户；4625 是失败登录，短时间大量 4625 就是暴力破解的形状。

判读：3389 登录列表由 4624 类型 10 的记录还原，比 ``qwinsta`` 更完整，因为后者只显示当前会话。文件打开与修改记录默认不开，需要在对象访问审计里显式启用，这也是"为什么很多机器查不到文件操作"的原因。

第三步：程序执行痕迹
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    dir C:\Windows\Prefetch\*.pf
    reg query "HKLM\SYSTEM\CurrentControlSet\Services\bam\State\UserSettings" /s
    reg query "HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\MuiCache"
    reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs" /s
    reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Search\RecentApps" /s
    reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Compatibility Assistant\Store"

应看到：Prefetch 目录里每个 ``.pf`` 对应一个执行过的程序，名字里带哈希后缀（开启路径哈希时）；BAM 分支下以 SID 分组，值为程序路径与最后执行时间；MuiCache 记录带界面的程序显示名。

判读：Prefetch 只保留有限条数（默认 1024），会在新程序执行时挤掉旧记录，属于"自然衰减"的痕迹。``RecentApps`` 与 ``RunMRU`` 记录的是用户交互过的程序与运行对话框历史，后者对"攻击者用 Win+R 执行过什么"特别敏感。

第四步：兼容性与安装痕迹
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    dir C:\Windows\AppCompat\Programs
    reg query "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache" /v AppCompatCache

应看到：Windows 7 与 Server 2008 R2 上这里是 ``RecentFileCache.bcf``，包含程序的创建时间、上次修改时间、上次访问时间与文件名；Windows 8、Windows 10、Server 2012 及以后是 ``Amcache.hve``，包含文件大小、版本、SHA1、二进制文件类型等信息。

判读：ShimCache（即 AppCompatCache）与 Amcache 的组合能还原"某个可执行文件是否在本机出现过、什么时候第一次出现"。程序安装、删除、更新记录则分别落在 ``Application`` 日志的 MsiInstaller 事件与 ``Setup`` 通道里，删掉安装包和目录并不等于删掉这些记录。

第五步：文档与时间轴痕迹
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    dir "%APPDATA%\Microsoft\Windows\Recent"
    dir "%APPDATA%\Microsoft\Windows\Recent\AutomaticDestinations"
    reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist" /s

应看到：``Recent`` 目录里的 JumpLists 记录用户最近使用的文档和应用程序，``AutomaticDestinations`` 下的文件是系统自动生成的跳转列表，名字由程序 AppID 加哈希组成。

判读：Windows 时间轴是 Windows 10 1803 引入的特性，会记录访问过的网站、编辑过的文档、运行的程序，数据在用户配置目录下，且与云同步开关有关。UserAssist 用 ROT13 编码存程序路径与运行次数，是"执行过几次"最直接的证据。

第六步：伪造日志的边界
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    eventcreate /T INFORMATION /ID 100 /L APPLICATION /SO TEST /D "normal maintenance record"
    wevtutil qe Application /q:"*[System[(EventID=100)]]" /c:2 /f:text

应看到：新建的事件出现在 Application 日志里，来源为 TEST，内容是给定文本。

判读：``eventcreate`` 只能写应用日志且事件来源受限，适合"补一条看起来正常的运维记录"，但它无法修改已有事件，且 Sysmon 与转发收集器会同时收到这条新记录。日志删除的代价更明确：``wevtutil cl Security`` 会产生 1102，清空 System 会产生 104，这两条本身就是强告警。

第七步：删除与覆写的真实代价
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    wevtutil cl Application
    cipher /w:C:\ProgramData
    format D: /P:3

应看到：清空后日志通道保留但事件数为 0，且立刻新增一条"日志已清除"事件；``cipher /w`` 会对该卷的空闲空间做多次覆写，耗时很长。

判读：``cipher /w:PATH`` 用于多次覆写已删除文件的残留，``format D: /P:COUNT`` 用于对整盘做 COUNT 次覆写。两者都解决"文件内容层"的残留，解决不了事件日志、注册表 MRU、以及被转发到 SIEM 的副本。工程上更现实的做法是控制操作产生的记录量，而不是事后清理。

验证与判读
----------------------------------------

- 成功判据：目标记录确实消失，同时没有产生新的高价值告警（1102、104、1100 审计策略变更）。
- 失败先查三件事：日志是否已转发到收集器（转发副本删不掉）；是否只清了当前通道而没清归档文件；是否触发了 Sysmon 的注册表与进程事件。
- 交叉验证：用一条已知动作（例如运行 calc）做对照，确认"动作发生"与"痕迹出现"的时间差在秒级，再用这个差值判断其它记录是否被删过。
- 时间一致性检查：``$STANDARD_INFORMATION`` 与 ``$FILE_NAME`` 的时间戳不一致，是时间戳篡改的经典判据。

常见坑
----------------------------------------

- 删了 Prefetch 却仍能查到执行记录：现象是 Prefetch 空但 Amcache 有，原因是两者独立记录，删一处不影响另一处。
- 清空安全日志后仍被还原：现象是本地为空、平台有全量，原因是日志已转发或 Sysmon 单独落盘。
- ``cipher /w`` 跑了几个小时：现象是长时间无输出，原因是它覆写整卷空闲空间，几 TB 盘必然很慢。
- 时间戳改了但顺序反常：现象是文件排序错乱，原因是只改了一处时间属性。

练习
----------------------------------------

1. 在同一台机器上分别执行一次 ``calc.exe`` 与一次记事本，用 Prefetch、BAM、MuiCache 三处各找出对应记录。
2. 用 ``wevtutil`` 导出近 24 小时的 4624 记录，统计来源地址，指出哪些属于正常运维。
3. 在快照里执行 ``wevtutil cl Security``，记录由此产生的新事件编号与内容，写一条检测规则。
4. 综合题：设计一次操作，要求在目标主机上执行程序但不产生 Prefetch，同时列出仍会留下的至少三处痕迹。

小结
----------------------------------------

原理是"功能即记录"，判据是"痕迹在哪一层、删它的代价有多大"，动作是先枚举记录点再决定哪些不管、哪些靠噪声掩盖。

参考链接
----------------------------------------

- `MITRE ATT&CK T1070 Indicator Removal <https://attack.mitre.org/techniques/T1070/>`_
- `wevtutil 命令参考 <https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil>`_
- `Windows 安全审计策略 <https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings>`_
- `Sysmon <https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon>`_
