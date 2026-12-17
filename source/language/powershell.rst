PowerShell
========================================

本节导学
----------------------------------------
学完这一节，你能说清执行策略到底管什么、不管什么，能用四种方式在策略受限的机器上跑起自己的脚本，并把编码命令、落文件、计划任务、快捷方式串成一条可验证的链。
前置知识：Windows 命令行基础、Base64 编码、计划任务与注册表的基本概念（见 ``basic`` 的 Windows 部分）。
工作中它出现在：Windows 侧的权限维持与横向排查、钓鱼文档的宏落地、应急响应时的日志判读——攻击与防守读的是同一批命令。

原理
----------------------------------------
PowerShell 是建立在 .NET 上的脚本宿主，命令以对象为输入输出，因此"一段字符串"可以直接变成"一次方法调用"。
执行策略（Execution Policy）是这层宿主的一个配置项，它的定位是"防误触"，不是安全边界：它约束脚本文件的加载方式，不约束你能在命令行里做什么。
类比：它是图书馆门口的"禁止携带食品"告示，不是安检门；换一个入口（把内容读成字符串送进管道）就绕过去了。
因果链：策略只在"按文件加载脚本"这条路径上做检查 → 编码命令、管道输入、字符串求值都不走这条路径 → 于是同一段代码换一种投递方式即可执行。
这也是为什么真正的检测点在日志与脚本块审计，而不是 ``Get-ExecutionPolicy`` 的返回值。

分类与判断
----------------------------------------
按策略分，判据是"谁签过名、脚本从哪来"。
- ``Restricted``：只允许单条命令，不能跑脚本；Windows 8 与 Windows Server 2012 默认用它
- ``AllSigned``：所有脚本必须有数字签名
- ``RemoteSigned``：本地创建的脚本可以直接跑，从网络下载的必须有签名
- ``Unrestricted``：允许未签名脚本，从网络下载的会在运行前提示
- ``Bypass``：完全不限制，也没有提示
- ``Undefined``：未设置，继承上级或使用默认值
按投递方式分，判据是"代码怎么进内存"。
- 文件：``-File script.ps1``，最容易受策略影响
- 编码命令：``-EncodedCommand``，参数里是一段 Base64
- 管道：把脚本内容当标准输入送进去
- 字符串求值：先取到字符串，再交给求值命令执行
按混淆手法分，判据是"命令行长什么样"。
- 参数前缀缩略：``-EC``、``-EncodedComm`` 等写法引擎都认
- 编码：Base64 之后命令行里看不到关键字
- 拼接与替换：把可疑字符串拆开再拼回去

前置知识速查
----------------------------------------
- ``Get-ExecutionPolicy -List`` 看五个作用域各自的取值，``Get-ExecutionPolicy`` 只看最终生效值
- ``-ExecutionPolicy Bypass`` 只影响当前进程，不写注册表
- ``-EncodedCommand`` 期望的是 UTF-16LE 编码后的 Base64，不是 UTF-8
- Base64 构造：``[Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))``
- 日志：PowerShell 操作日志里的 4104 事件记录脚本块内容，进程创建日志是 4688

环境准备
----------------------------------------
- 一台 Windows 实验机，PowerShell 5.1 与 PowerShell 7 各留一个入口做对照
- 实验目录 ``$env:TEMP\lab``，所有落盘文件都放这里，便于清理
- 目标地址一律写 TARGET:PORT，示例域名用 example.com
- 审计侧准备：有权限读取 ``Microsoft-Windows-PowerShell/Operational`` 日志

第一步：先看当前策略
----------------------------------------
::

    Get-ExecutionPolicy -List

应看到：五行输出，作用域分别是 MachinePolicy、UserPolicy、Process、CurrentUser、LocalMachine，取值多为 ``Undefined``。
``Get-ExecutionPolicy`` 单独执行时给的是最终生效值，常见是 ``Restricted``。

第二步：确认受限时的表现
----------------------------------------
用一个最小脚本触发限制：
::

    Set-Content -Path "$env:TEMP\lab\t.ps1" -Value 'Write-Output "RUN_OK"'
    & "$env:TEMP\lab\t.ps1"

应看到：报错形如「无法加载文件 ...\t.ps1，因为在此系统上禁止运行脚本」。错误发生在"加载脚本文件"这一步，命令本身并没有被拒绝。

第三步：换投递方式，不换代码
----------------------------------------
四种写法，效果一致，受策略影响的程度不同：
::

    # 1) 只对当前进程放开
    powershell -NoProfile -ExecutionPolicy Bypass -File "$env:TEMP\lab\t.ps1"

    # 2) 把文件内容当标准输入送进去
    Get-Content "$env:TEMP\lab\t.ps1" -Raw | powershell -NoProfile -

    # 3) 编码命令
    powershell -NoProfile -EncodedCommand $enc

    # 4) 字符串求值
    powershell -NoProfile -Command "Invoke-Expression (Get-Content '$env:TEMP\lab\t.ps1' -Raw)"

应看到：四种都打印 ``RUN_OK``。差别只在命令行长相与日志痕迹，这也是检测要盯命令行与脚本块日志的原因。

第四步：构造编码命令
----------------------------------------
::

    $cmd = 'Write-Output "ENCODED_OK"'
    $enc = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))
    $enc
    powershell -NoProfile -EncodedCommand $enc
    powershell -NoProfile -EncodedComm $enc
    powershell -NoProfile -EC $enc

应看到：先打印 Base64 串，随后三行都输出 ``ENCODED_OK``。参数名可以缩略，只要不产生歧义，``-EC``、``-EncodedComm`` 都能被接受。
判读要点：命令行里出现长 Base64 且紧跟 ``-EncodedCommand`` 一类参数，是最值得优先展开的可疑特征。

第五步：落文件并注册计划任务
----------------------------------------
::

    $Action  = New-ScheduledTaskAction -Execute "calc.exe"
    $Trigger = New-ScheduledTaskTrigger -AtLogon
    $User    = New-ScheduledTaskPrincipal -GroupId "BUILTIN\Administrators" -RunLevel Highest
    $Set     = New-ScheduledTaskSettingsSet
    $object  = New-ScheduledTask -Action $Action -Principal $User -Trigger $Trigger -Settings $Set
    Register-ScheduledTask AtomicTask -InputObject $object
    Unregister-ScheduledTask -TaskName "AtomicTask" -confirm:$false

应看到：``Get-ScheduledTask -TaskName AtomicTask`` 能查到任务，触发器是"登录时"。实验结束必须执行清理那一行，否则下次登录会弹计算器。

第六步：用快捷方式做启动项
----------------------------------------
::

    $Shell  = New-Object -ComObject ("WScript.Shell")
    $ShortCut = $Shell.CreateShortcut("$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\test.lnk")
    $ShortCut.TargetPath = "cmd.exe"
    $ShortCut.WorkingDirectory = "C:\Windows\System32"
    $ShortCut.WindowStyle = 1
    $ShortCut.Description = "test"
    $ShortCut.Save()

应看到：``$env:APPDATA`` 下的 Startup 目录里出现 ``test.lnk``，重启后随登录执行。判读时这个目录本身就是高价值检查点。

第七步：从日志侧回看
----------------------------------------
::

    Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -MaxEvents 50 | Where-Object { $_.Id -eq 4104 } | Select-Object TimeCreated, Message

应看到：事件里出现你刚才执行过的脚本块内容，包括第三步的字符串求值写法。
判读：4104 记录的是"被解析的代码"，而不只是"被执行的文件"，所以上面四种投递方式里，编码命令解出的内容同样会留在日志里。

常用功能速查
----------------------------------------
- 下载与解压：``Invoke-WebRequest "https://example.com/test.zip" -OutFile "$env:TEMP\test.zip"``，随后 ``Expand-Archive $env:TEMP\test.zip $env:TEMP\test -Force``
- 进程与文件：``Start-Process calc``、``Stop-Process -ID $pid``、``New-Item PATH -Force``、``Set-Content -Path PATH -Value CONTENT``、``Copy-Item src dst``、``Remove-Item PATH -Force -ErrorAction Ignore``
- 服务与 WMI：``Get-Service -Name NAME``、``Start-Service``、``Stop-Service``、``Remove-Service``、``Get-WmiObject -list``
- 别名：``alias`` 查看当前会话的别名映射，别名是混淆与检测判读的共同基础

验证与判读
----------------------------------------
- 成功标志：脚本输出出现在控制台；计划任务能在 ``Get-ScheduledTask`` 里查到；Startup 目录出现 ``.lnk``。
- 失败先查三件事：是否用错了 PowerShell 版本入口、编码是否用了 UTF-8 而不是 UTF-16LE、脚本是否被策略在"文件加载"这一步拦住。
- 判读技巧：命令行看参数形态（编码、缩略、拼接），日志看 4104 的脚本块，两条线对上就能确认执行链。

常见坑
----------------------------------------
- 把执行策略当安全边界：它只影响脚本文件加载，不限制命令行能力。
- 编码用 UTF-8：``-EncodedCommand`` 期待 UTF-16LE，编码错了会得到乱码或解析失败。
- 忘了 ``-NoProfile``：配置文件里的别名与函数会改变命令行为，让复现结果不可重复。
- 注册了计划任务不清理：实验机上会反复触发，污染后续判读。
- 只看文件不查内存：编码命令与管道投递没有文件落地，只查磁盘会漏。

练习
----------------------------------------
1. 用 ``Set-ExecutionPolicy -Scope Process`` 在单次会话里放开限制，验证关闭窗口后失效。
2. 写一个把脚本内容拆成三段字符串、运行时拼接后求值的写法，并说明它改变了哪些检测特征。
3. 用 ``Get-WinEvent`` 过滤出包含你实验字符串的 4104 事件，记录查询语句。
4. 把第五步的计划任务改成"每五分钟触发一次"，观察并说明它为什么更容易被巡检发现。
5. 设计一组检测规则：命令行特征、4104 内容特征、启动项路径特征各一条，并说明误报来源。

小结
----------------------------------------
执行策略只管"脚本文件怎么被加载"，不管"代码怎么被执行"。判据是投递方式（文件、编码、管道、求值），动作是转去看命令行与脚本块日志。

参考链接
----------------------------------------
- `about_Execution_Policies <https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.core/about/about_execution_policies>`_
- `PowerShell 官方文档 <https://learn.microsoft.com/zh-cn/powershell/>`_
- `ScheduledTasks 模块 <https://learn.microsoft.com/zh-cn/powershell/module/scheduledtasks/>`_
