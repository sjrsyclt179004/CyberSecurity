主机取证
========================================

本节导学
----------------------------------------
学完这一节，你能在一台运行中的主机上按易失性顺序完成采集：进程与命令行、网络连接、服务与驱动、登录会话、持久化项、日志，并打包成一份带哈希清单的证据包。
前置知识：``index`` 一节的取证阶段、``memory`` 一节的内存优先原则、Windows 与 Linux 的基本管理命令。
真实工作里，主机取证是响应现场最常做的动作：告警指向某台主机 HOST，你要在两小时内回答“它被怎么进来的、现在还在不在、动了什么”。
本节的命令都在目标机上执行，因此每一条都要先想清楚“会不会改变现场”。

原理
----------------------------------------
主机取证回答的是“这台机器上正在发生什么、之前发生过什么”。它的核心难点不是命令，而是顺序：越容易消失的数据越要先取。
类比：抢救一个正在燃烧的房间。先抱走会烧掉的东西（内存、连接、会话），再搬家具（日志、配置），最后才是拆墙看结构（磁盘镜像）。
因果链：进程退出后命令行与加载模块就没了；连接关闭后五元组只留在日志里；重启会清掉会话与临时文件。所以采集顺序必须与数据寿命成反比。
能回答与不能回答：能回答“谁在跑什么、连到哪、用什么账号登录、加了什么自启动”；不能单凭主机回答“横向到了哪几台”，那需要网络与域内日志。

采集与保全
----------------------------------------
动手前先定三件事：采集范围（哪些目录、哪些日志）、采集目录（统一放到 CASE_ID 下）、谁在操作（记录账号与时间）。

- 顺序固定：内存 → 进程与网络 → 服务与驱动 → 会话与账号 → 持久化项 → 日志 → 磁盘镜像。
- 只读为主：能查就别改，能导出就别打开；不要在目标机上安装分析工具。
- 每件采集物算 SHA-256 并登记到清单，清单本身再算一次哈希。
- 命令原文写进命令记录文件，方便第二个人复现。
- 采集产生的临时文件统一放在 CASE_ID 目录，结束时一并打包并说明其来源。

分步实操
----------------------------------------
**Step 1 建目录与命令记录**

做什么：先让“你做了什么”有地方落笔。

::

    mkdir -p /evidence/CASE_ID/{memory,proc,net,persist,logs,hashes}
    # 每条命令执行前先写一行到命令记录
    echo "$(date -u +%FT%TZ) $(whoami) CMD_START" >> /evidence/CASE_ID/logs/cmd.log
    ps -eo pid,ppid,user,lstart,cmd --forest > /evidence/CASE_ID/proc/ps.txt
    echo "$(date -u +%FT%TZ) $(whoami) ps -eo ... > proc/ps.txt" >> /evidence/CASE_ID/logs/cmd.log

应看到：``cmd.log`` 里时间、账号、命令三列齐全。判读：任何一条采集物都要能追到一行命令记录；缺记录的输出在报告里只能当参考，不能当证据。

**Step 2 进程与命令行**

做什么：拿到“谁拉起了谁、跑的是什么”。

::

    ps -eo pid,ppid,user,etimes,lstart,cmd --forest
    ls -l /proc/PID/exe /proc/PID/cwd
    cat /proc/PID/maps | head -40
    # Windows 侧
    # tasklist /v /fo csv > CASE_ID\proc\tasklist.csv
    # wmic process get ProcessId,ParentProcessId,CommandLine,CreationDate /format:csv > CASE_ID\proc\wmic.csv

应看到：树状父子关系、可执行文件真实路径、内存映射区。判读：``/proc/PID/exe`` 指向 ``(deleted)`` 说明二进制已被删除但仍在运行，这是典型驻留；文档类进程拉起 shell、系统进程命令行里带外网地址或编码参数，都是强信号。

**Step 3 网络连接与解析缓存**

做什么：把连接归到进程，找异常外联与监听。

::

    ss -antp
    ss -uanp
    ip neigh
    cat /etc/resolv.conf
    # Windows 侧
    # netstat -anob > CASE_DIR\net\netstat.txt
    # Get-DnsClientCache | Export-Csv CASE_DIR\net\dns.csv -NoTypeInformation

应看到：本地/对端地址、状态、进程名与 PID，以及 ARP 表与 DNS 缓存。判读：系统目录之外的可执行文件持有对公网地址的 ``ESTABLISHED`` 连接，优先处理；非常规端口处于 ``LISTEN`` 说明可能留了后门；DNS 缓存能还原“曾解析过哪些域名”，即使连接已关闭。

**Step 4 服务、驱动与计划任务**

做什么：找持久化的载体。

::

    systemctl list-units --type=service --all --no-pager
    systemctl list-unit-files --state=enabled --no-pager
    ls -l /etc/cron* /var/spool/cron/crontabs 2>/dev/null
    # Windows 侧
    # Get-CimInstance Win32_Service | Select Name,PathName,StartMode,State | Export-Csv CASE_DIR\persist\svc.csv
    # schtasks /query /fo LIST /v > CASE_DIR\persist\tasks.txt

应看到：服务名、二进制路径、启动类型、cron 条目归属。判读：二进制路径指向 ``/tmp``、``/var/tmp``、用户主目录或带随机名，属于典型持久化；计划任务在非工作时间周期性触发也要标出来。

**Step 5 登录会话与账号**

做什么：确认“谁在线、谁最近来过”。

::

    who -a
    last -n 30
    lastb -n 30
    grep -Ei "Accepted|Failed|session opened" /var/log/auth.log | tail -50
    # Windows 侧
    # wevtutil qe Security /q:"*[System[(EventID=4624 or EventID=4625)]]" /c:50 /f:text > CASE_DIR\logs\logon.txt

应看到：登录用户、来源地址、登录类型、失败次数。判读：成功登录紧跟在大量失败之后，说明口令爆破成功；来源地址是内网其它主机，说明存在横向；新增账号与提权记录要比对 ``/etc/passwd`` 的修改时间。

**Step 6 导出日志**

做什么：把易被删除的部分先复制走。

::

    cp -a /var/log /evidence/CASE_ID/logs/var_log
    sha256sum /evidence/CASE_ID/logs/var_log/* > /evidence/CASE_ID/logs/var_log.sha256
    # Windows 侧
    # wevtutil epl System CASE_DIR\logs\system.evtx
    # wevtutil epl Security CASE_DIR\logs\security.evtx

应看到：日志文件与哈希清单同时存在。判读：日志缺失或时间断档（例如某小时完全空白）本身就是入侵信号；``cp -a`` 保留原始时间戳，便于后续回溯。

**Step 7 打包与清单**

做什么：把采集物收成一个可交付的证据包。

::

    cd /evidence && find CASE_ID -type f -print0 | xargs -0 sha256sum > CASE_ID_manifest.sha256
    tar -czf CASE_ID_host.tar.gz CASE_ID
    sha256sum CASE_ID_manifest.sha256 CASE_ID_host.tar.gz >> CASE_ID/logs/final.sha256

应看到：清单里每行一个文件与哈希，最终包哈希与之同存。判读：交付前再核一次清单，任何 ``FAILED`` 都要说明原因；证据包与命令记录一起交付，缺记录等于无法复现。

分析判读
----------------------------------------
成功判据：能回答“入侵入口、当前是否仍有驻留、被访问过的凭据与数据、横向范围”四件事，且每条都有采集物支撑。
失败时先查三件事：采集是否在重启之后（会丢失运行态）；是否只采了进程没采命令行（无法定性）；日志是否已被攻击者清理（需要从集中日志平台补齐）。
判读次序建议：先异常进程与连接定性，再看持久化判断“会不会复活”，最后用登录与日志还原时间线。

常见坑
----------------------------------------
- 先重启再采集：内存与运行态全丢，只剩磁盘可看。
- 只跑 ``ps`` 不取命令行与 ``/proc/PID/exe``：看到进程名却定不了性。
- 采集脚本本身写了大量临时文件：污染现场，还会被误当攻击痕迹。
- 用本地时间记录：跨设备对齐时找不到对应事件。
- 忘记采集 DNS 缓存与 ARP 表：域名与内网横向的关键线索。
- 证据包不带命令记录：别人无法复现，结论无法被采信。

练习
----------------------------------------
1. 在一台测试机上采集进程与网络，找出三个“路径异常”的进程并说明判据。
2. 列出所有开机自启项，按“可疑程度”排序并写出理由。
3. 从登录日志里找出一次爆破成功的时间点与来源地址。
4. 组合题：进程已退出、连接已关闭、日志被清空。写出你还能取到的三类证据及其局限。

小结
----------------------------------------
原理是“数据寿命决定采集顺序”，判据是命令行、连接归属与持久化项是否自洽，动作是先取运行态、再取持久层、全程记录命令与哈希。

参考链接
----------------------------------------
- `Sysinternals Suite <https://learn.microsoft.com/en-us/sysinternals/>`_
- `Velociraptor <https://docs.velociraptor.app/>`_
- `NIST SP 800-86：电子取证指南 <https://csrc.nist.gov/pubs/sp/800/86/final>`_
- `RFC 3227：证据收集与归档指南 <https://datatracker.ietf.org/doc/html/rfc3227>`_