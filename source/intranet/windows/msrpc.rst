MSRPC
========================================

本节导学
----------------------------------------

学完本节，你能解释 MSRPC 为什么是 Windows 内网横向的"总入口"，能用接口 UUID 与命名管道名判断某个远程调用走的是哪条通道，并在实验域里完成用户枚举、服务枚举、远程注册表读取三类操作。前置知识是 ``windows/info`` 的端口与服务识别、``windows/domain/proto`` 的名称解析。真实工作中，MSRPC 相关的告警占了内网横向检测的一大半，会不会判读接口名比会不会用工具更重要。

原理
----------------------------------------

MSRPC（Microsoft Remote Procedure Call）是微软对 DCE/RPC 协议的修改实现，用于支持 Windows 系统中应用程序的远程网络调用。它把"调用远端机器上的一个函数"包装成一次网络请求，调用方不需要关心对方是本地进程还是另一台主机。

生活化类比：MSRPC 像一家公司的总机。你先拨总机（135 端口）报出想找的部门名（接口 UUID），总机告诉你这个部门的分机号（动态端口或命名管道名），之后你直接和分机对话。真正干活的是分机，总机只负责转接，所以只盯 135 端口看不到实际发生了什么。

因果链：Windows 把大量核心管理功能都做成 RPC 接口——账户管理、服务控制、注册表、计划任务、事件日志、目录复制。这些接口本身带着完整的 ACL 与身份校验，但**接口的存在**意味着只要拿到合法凭证（甚至匿名会话），就能用系统自己的管理通道完成枚举与操作。这就是 MSRPC 同时出现在"信息收集"和"横向移动"两章的原因。

MSRPC 使用的端口有 UDP 135 和 TCP 139 / 445，其中 135 是端点映射器（EPM），命名管道类接口复用在 445 的 ``IPC$`` 之上。可完成的操作包括：用户遍历、服务遍历、凭证导出、横向移动、权限提升。

分类与判断
----------------------------------------

按接口分：``samr`` 管账户与组，``lsarpc`` 管策略与信任，``srvsvc`` 管共享与会话，``wkst`` 管工作站信息，``atsvc`` 与 ``ITaskSchedulerService`` 管计划任务，``winreg`` 管注册表，``drsuapi`` 管目录复制，``efsrpc`` 管加密文件系统。判据是"我需要的对象归哪个接口管"。

按传输分：``ncacn_ip_tcp`` 走动态 TCP 端口，``ncacn_np`` 走 ``\pipe\NAME`` 命名管道，``ncacn_http`` 走 RPC over HTTP。判据是"防火墙是否放行高位端口"。

按鉴权分：匿名、协商（NTLM 降级）、NTLM、Kerberos。判据是当前会话有没有可用票据，以及目标是否允许匿名。

按返回值分：``ACCESS_DENIED`` 说明接口在但权限不够，``RPC_S_UNKNOWN_IF`` 说明接口未注册或版本不对，``STATUS_LOGON_FAILURE`` 说明凭证错。判据是错误码，而不是"命令没输出"。

前置知识速查
----------------------------------------

- 端点枚举：``impacket-rpcdump DOMAIN/USER:PASS@DC_IP`` 列出目标注册的全部接口 UUID 与绑定串。
- 命名管道会话：``net use \\DC_IP\IPC$ /user:DOMAIN\USER PASS`` 建立空会话或认证会话。
- 服务枚举：``sc \\DC_IP query`` 走的是服务控制接口，不需要登录到目标桌面。
- 注册表远程读：``reg query \\DC_IP\HKLM\SOFTWARE /v NAME``。
- 本地视角：``Get-Service | Select-Object Name,Status`` 与 ``Get-CimInstance Win32_Service`` 走的是不同通道（后者含 DCOM）。

环境准备
----------------------------------------

- 靶场：Windows Server 2019 作域控，自建实验域 ``DOMAIN.LOCAL``，地址记作 ``DC_IP``；另加一台入域 Windows 10 作成员机。
- 账户：普通域用户 ``DOMAIN\USER`` / ``PASS``，用于验证"普通用户能走多远"；域管理员账户单独保留，用于对照结果差异。
- 工具：Impacket 全套（``rpcdump``、``samrdump``、``services``、``reg``、``wmiexec``）、Samba 的 ``rpcclient``、Sysinternals 的 ``PsExec``。
- 观测：在域控上开启审核与 Sysmon，记录 5140（网络共享访问）、4624 类型 3、以及命名管道相关事件。

分步实操
----------------------------------------

第一步：确认 135 与端点映射器
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    nmap -sV -p 135,139,445 DC_IP
    impacket-rpcdump DOMAIN/USER:PASS@DC_IP | head -40

应看到：135 返回 ``msrpc``，445 返回 ``microsoft-ds``；``rpcdump`` 输出是一串接口，每条形如 ``uuid`` 加 ``Bindings``，其中 ``ncacn_np:\\\\DC_IP[\\pipe\\samr]`` 表示该接口也挂在命名管道上。

判读：能列出接口说明凭证有效且 RPC 可达。如果只有 135 开放而 445 关闭，命名管道类操作全部失败，只剩 ``ncacn_ip_tcp`` 的接口可用。

第二步：用户与组枚举
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    impacket-samrdump DOMAIN/USER:PASS@DC_IP
    rpcclient -U "DOMAIN/USER%PASS" DC_IP -c "enumdomusers"
    rpcclient -U "DOMAIN/USER%PASS" DC_IP -c "enumdomgroups"
    rpcclient -U "DOMAIN/USER%PASS" DC_IP -c "queryuser 0x3e8"

应看到：``samrdump`` 输出 RID、用户名、全名、描述、账户标志；``queryuser`` 给该用户的登录次数、最后登录时间、最后改密时间、账户控制位。

判读：RID 是连续的，缺号往往对应已删除账户或不同创建批次；描述字段常被写成"运维""测试"，是挑选攻击目标最省时的线索。若返回 ``ACCESS_DENIED``，说明目标收紧了 ``samr`` 的匿名与普通用户读权限，改用 LDAP 查询。

第三步：服务枚举与控制
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    impacket-services DOMAIN/USER:PASS@DC_IP list
    sc \\DC_IP query
    sc \\DC_IP qc SERVICE_NAME
    sc \\DC_IP queryex SERVICE_NAME

应看到：服务名、显示名、状态、启动类型；``qc`` 给出二进制路径与启动账户，``queryex`` 额外给进程 ID。

判读：以 ``LocalSystem`` 启动且二进制位于可写目录的服务，是横向移动的首选落点。普通域用户通常能枚举但不能改配置，``sc config`` 返回拒绝访问即说明权限不足，此时应转向计划任务接口。

第四步：远程注册表读取
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    impacket-reg DOMAIN/USER:PASS@DC_IP query -keyName HKLM\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion
    reg query \\DC_IP\HKLM\SYSTEM\CurrentControlSet\Control\Lsa /v LimitBlankPasswordUse

应看到：注册表键值以文本形式返回，与本地 ``reg query`` 输出结构一致。

判读：远程注册表能看到大量"不该给普通用户看"的信息，例如已安装软件、服务配置、自动登录设置、以及某些产品的明文口令。返回拒绝访问的通常是 ``SECURITY`` 与 ``SAM`` 两个分支，它们受单独 ACL 保护。

第五步：凭证导出与目录复制接口
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    impacket-secretsdump DOMAIN/USER:PASS@DC_IP -just-dc-user krbtgt
    impacket-secretsdump DOMAIN/USER:PASS@DC_IP -just-dc-ntlm

应看到：域控上成功时输出 ``krbtgt`` 的 NTLM 哈希与 Kerberos 密钥；普通机器上成功时输出本地 SAM 哈希与 LSA 机密。

判读：域控上的导出走的是目录复制接口（DRSUAPI），等价于"假装成另一台域控同步数据"，因此会留下目录服务访问事件。这一步的成功前提是账户具备复制权限（域管或 ``Replicating Directory Changes``），普通用户会直接失败。

第六步：横向触达
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    impacket-atexec DOMAIN/USER:PASS@DC_IP "whoami"
    impacket-wmiexec DOMAIN/USER:PASS@DC_IP "whoami"
    PsExec64.exe \\DC_IP -u DOMAIN\USER -p PASS cmd /c whoami

应看到：三条命令都返回目标机上的执行身份，区别在通道：``atexec`` 走计划任务接口，``wmiexec`` 走 WMI（DCOM 加 RPC），``PsExec`` 走 ``SVCCTL`` 加 ``\pipe\svcctl`` 并落一个服务。

判读：通道不同，留下的痕迹差别很大。``atexec`` 会创建任务名（默认随机串），``wmiexec`` 留下 ``WmiPrvSE.exe`` 子进程，``PsExec`` 会创建并删除服务。判断"这条横向是否会被发现"，看的就是这三种痕迹哪种与目标环境基线冲突。

验证与判读
----------------------------------------

- 成功判据：接口返回真实数据而非错误码，且命令在目标机上下文执行身份正确。
- 失败先查三件事：445 与 135 是否可达；凭证是本地账户还是域账户（本地账户不能跨机认证）；目标是域控还是成员机（域控默认更严）。
- 错误码优先于输出：``rpc_s_access_denied`` 是权限不足，``rpc_s_unknown_if`` 是接口版本不符，``STATUS_PIPE_NOT_AVAILABLE`` 是管道被禁用。
- 交叉验证：同一条信息用 LDAP 与 SAMR 各取一次，两者不一致时以目录服务为准。

常见坑
----------------------------------------

- ``rpcdump`` 卡住不返回：现象是长时间无输出，原因是目标对 135 做了限速或中间设备丢弃了动态端口。
- 枚举成功但改配置失败：现象是读得到写不了，原因是接口 ACL 对写操作要求更高权限。
- 用本地账户做远程调用失败：现象是凭据正确却认证失败，原因是本地账户没有跨机认证能力。
- ``wmiexec`` 提示缺少依赖：现象是模块导入错误，原因是 Impacket 版本与 Python 环境不匹配。
- 域控上导 hash 报拒绝：现象是 DRSUAPI 返回错误，原因是账户没有复制权限，与管理员身份无关。

练习
----------------------------------------

1. 用 ``rpcdump`` 找出域控上至少五个接口，写出每个接口对应的管理对象。
2. 分别用 ``samrdump`` 与 LDAP 查询列出全部用户，比较两种方式能拿到的字段差异。
3. 用 ``services`` 接口找到一台成员机上以 ``LocalSystem`` 启动的服务，判断其二进制目录是否可写。
4. 用 ``atexec`` 与 ``wmiexec`` 各执行一次 ``whoami``，在 Sysmon 与安全日志里找出两者的痕迹差异。
5. 综合题：在只放行 445、不放行动态端口的网络里，列出仍可用的 MSRPC 通道，并说明判断依据。

小结
----------------------------------------

原理是"总机转分机"：135 只负责定位，真正的操作在各接口自己的通道上；判据是接口名与返回码，动作是按对象选接口、按错误码换路径。

参考链接
----------------------------------------

- `RPC 入门（Microsoft Learn） <https://learn.microsoft.com/en-us/windows/win32/rpc/rpc-start-page>`_
- `服务和网络端口要求 <https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements>`_
- `Impacket <https://github.com/fortra/impacket>`_
- `MITRE ATT&CK T1021 Remote Services <https://attack.mitre.org/techniques/T1021/>`_