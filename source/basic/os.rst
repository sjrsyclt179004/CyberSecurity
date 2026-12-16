操作系统基础
========================================

简介
----------------------------------------

安全工作的对象几乎总是“某个进程、某个用户的权限、某个文件的内容”。同一类漏洞在不同系统上的利用方式差别很大，原因往往不在应用层，而在操作系统的权限模型、文件布局和日志机制。本篇按用户与权限、进程、服务、文件系统、日志、计划任务、注册表的顺序给出 Linux 与 Windows 的对照，最后说明这些机制如何决定提权路径。

Linux 与 Windows 对照
----------------------------------------
- 权限主体：Linux 用 UID/GID 标识，Windows 用 SID 标识；用户名只是别名
- 权限判定：Linux 用属主/属组/rwx 位加 POSIX ACL，Windows 用 DACL 中的 ACE
- 管理员：Linux 是 ``uid=0`` 的 root，Windows 是 Administrators 组成员加高完整性级别
- 配置中心：Linux 以文本文件为主，集中在 ``/etc``；Windows 以注册表为主
- 日志：Linux 用 syslog 与 journald，Windows 用事件日志与事件 ID
- 任务调度：cron 与 systemd timer 对 schtasks 与计划任务服务
- 共同点：两者都存在可写目录、默认配置与旧版本遗留，这些是提权与持久化的土壤

用户与权限
----------------------------------------
- Linux：用户信息在 ``/etc/passwd``，口令哈希在 ``/etc/shadow``，组在 ``/etc/group``；``id`` 与 ``getent passwd USER`` 查看身份
- sudo：``/etc/sudoers`` 与 ``/etc/sudoers.d/`` 定义可执行命令、是否免密、是否保留环境变量；常见问题是授予 ``ALL``、允许编辑脚本、``env_keep`` 保留 ``LD_PRELOAD``
- SUID/SGID：程序以属主权限运行，``find / -perm -4000 -type f 2>/dev/null`` 列出；GTFOBins 收录了可滥用的常见二进制
- capabilities：把 root 特权拆分，``getcap -r / 2>/dev/null`` 查看；``cap_setuid`` 一类能力基本等价于 root
- Windows：SID 形如 ``S-1-5-21-...-500``，内置账户 RID 固定，500 为管理员、501 为 Guest
- UAC：管理员登录后拿到受限令牌，提权需要同意或输入凭据；自动提权的 COM 接口与计划任务是常见绕过面
- ACL：``icacls FILE``、``Get-Acl`` 查看；关注 Everyone 与 Users 的写权限，以及 ``SeImpersonatePrivilege`` 一类特权

进程与线程
----------------------------------------
- Linux：``ps auxf``、``top`` 看全局；``/proc/PID/cmdline``、``/proc/PID/maps``、``/proc/PID/environ``、``/proc/PID/fd`` 是排查与取证的主入口
- ``/proc/PID/maps`` 反映内存映射与加载的库，配合 ``/proc/PID/status`` 可判断进程真实身份与权限
- Linux 线程即共享地址空间的 task，``/proc/PID/task`` 下可见；线程数异常往往是隐藏后门的信号
- Windows：任务管理器看会话与完整性级别；Process Explorer 看命令行、父进程与加载模块
- 句柄：命名管道、文件、注册表键都以句柄存在，``handle.exe`` 一类工具可枚举，注入与横向常依赖句柄继承
- 排查要点：父进程异常（Office 拉起 PowerShell）、路径位于临时目录、命令行含长串编码内容、加载无签名模块

服务与自启动
----------------------------------------
- systemd unit 位于 ``/etc/systemd/system``（管理员写）与 ``/usr/lib/systemd/system``（包管理器写）；``systemctl cat NAME`` 看最终生效配置
- 关注 ``ExecStart``、``User``、``EnvironmentFile`` 与加固项 ``ProtectSystem``、``NoNewPrivileges``、``PrivateTmp``
- 可写 unit 文件或可写 ``ExecStart`` 指向的脚本，等价于以该服务身份执行任意代码
- Windows 服务：``sc qc NAME``、``Get-Service``；未加引号的服务路径、服务目录可写是经典提权路径
- 服务运行账户决定能力：``LocalSystem`` 最高，``NetworkService`` 与 ``LocalService`` 受限但仍可冒充网络身份

文件系统与路径
----------------------------------------
- Linux 单一树，一切从 ``/`` 开始：``/etc`` 配置、``/var`` 可变数据、``/tmp`` 共享临时、``/home`` 用户目录、``/proc`` 与 ``/sys`` 内核接口
- 挂载选项影响可用性：``noexec`` 阻止直接执行，``nosuid`` 忽略 SUID 位，排查落地执行时必须先看 ``findmnt``
- 特殊文件即攻击面：符号链接、硬链接、设备文件、命名管道（FIFO）都可被用于竞态与信息泄露
- Windows 用盘符加目录树，``%SystemRoot%``、``%ProgramData%``、``%TEMP%``、``%APPDATA%`` 是高频落地位置
- 路径细节：反斜杠与正斜杠混用、8.3 短名、保留名 ``CON`` 与 ``NUL``、尾部点与空格、NTFS 备用数据流

日志与审计
----------------------------------------
- Linux 认证日志：Debian 系在 ``/var/log/auth.log``，RedHat 系在 ``/var/log/secure``；``/var/log/syslog`` 或 ``/var/log/messages`` 记录系统事件
- journald：``journalctl -u NAME``、``journalctl -o json`` 结构化查询，``journalctl --since`` 限定时间窗
- 登录痕迹：``last``、``lastb``、``w``；sudo 执行的完整命令会写入认证日志
- Windows 关键事件：4624 登录成功、4625 登录失败、4672 特权登录、4688 进程创建、7045 服务安装
- 审计粒度决定可见性：默认 4688 不含命令行，需开启“审核进程创建”并启用命令行审计，否则大量行为不可见

计划任务
----------------------------------------
- cron：``crontab -l`` 看当前用户，``/etc/crontab``、``/etc/cron.d/``、``/etc/cron.{hourly,daily,weekly}`` 看系统级
- systemd timer：``systemctl list-timers --all``，``OnCalendar`` 定义时间，与同名 ``.service`` 配对
- Windows：``schtasks /query /fo LIST /v``、``Get-ScheduledTask``；关注“以最高权限运行”与登录/空闲触发
- 持久化视角：任何被定时执行的可写文件都是持久化点；排查时对比计划任务与文件修改时间

注册表
----------------------------------------
- 根键：``HKLM``、``HKCU``、``HKCR``（合并视图）、``HKU``、``HKCC``；实际存储在 ``%SystemRoot%\System32\config`` 与各用户 ``NTUSER.DAT``
- 自启动位置：``Run`` 与 ``RunOnce``（HKLM 与 HKCU 都有）、``Winlogon`` 的 ``Shell`` 与 ``Userinit``、``Services`` 下各服务的 ``ImagePath``
- 劫持位置：``IFEO`` 调试器、``AppInit_DLLs``、``COM`` 的 ``InprocServer32``、文件关联的 ``shell\open\command``
- 读取与挂载：``reg query HKLM\... /s``、``Get-ItemProperty``；离线分析用 ``reg load`` 挂载 hive
- 权限：注册表键同样有 ACL，普通用户对 HKCU 全权，因此 HKCU 自启动是低权限用户也能实现的持久化

与安全工作的关系
----------------------------------------
- 提权路径的本质是“当前身份的权限集合”与“目标资源所需权限”之间的差集：SUID、sudo 配置、服务目录可写、内核缺陷都属于这个差集
- 横向移动取决于认证机制（NTLM、Kerberos、SSH 密钥）与特权账户分布，而不是扫描出多少开放端口
- 检测能力取决于审计是否开启：不理解默认日志粒度，就写不出可落地的检测规则
- 取证依赖系统留下的痕迹：``/proc``、事件日志、进程与句柄、文件时间戳

参考链接
----------------------------------------
- `systemd.exec 手册 <https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html>`_
- `Microsoft Learn: 4688 进程创建审计 <https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688>`_
- `GTFOBins <https://gtfobins.github.io/>`_
- `MITRE ATT&CK 持久化战术 <https://attack.mitre.org/tactics/TA0003/>`_
