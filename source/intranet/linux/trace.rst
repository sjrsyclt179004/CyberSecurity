Linux 痕迹清理
========================================

本节导学
----------------------------------------

学完本节，你能说清一次 Linux 操作会在哪六个位置留下痕迹，能对每一处给出查看命令与清理命令，并判断"哪些痕迹根本清不掉"。前置知识是 ``linux/info`` 的日志与登录记录枚举、``basic/os`` 的进程与文件系统基础。真实工作中，清理的目的是把自身操作与业务噪音区分开、把暴露面压到最小，而不是假装没来过。

原理
----------------------------------------

Linux 的记录是"多个独立写入者写多个独立文件"：shell 写 ``~/.bash_history``，login 与 sshd 写 ``wtmp``/``btmp``/``lastlog``，syslog 服务写 ``auth.log``/``secure``，内核审计写 ``audit.log``，文件系统写 mtime/ctime。清理只能作用于"我有写权限的那些写入者"。

可以类比成公司门禁：你自己的访客登记本可以撕掉，但前台的门禁系统、园区的车牌识别、保洁的巡查表分别由不同部门保管，撕得掉一本不代表别人没记。

因果链决定了"无痕"是伪命题：日志越集中（journald、rsyslog 转发、SIEM），本地可改的范围越小；而"日志缺失"本身又是一种异常特征——对手看的是"这台机器在这段时间为什么没有记录"。所以正确的目标是控制留痕量、清理自己可控的部分、并把时间线对齐。

分类与判断
----------------------------------------

- 命令历史类：``~/.bash_history``、``~/.zsh_history``、``~/.mysql_history``、vim 的 ``~/.viminfo``。判据是当前 shell 是否写历史、文件是否可写。
- 登录记录类：``/var/log/wtmp``\ （成功登录）、``btmp``\ （失败登录）、``lastlog``\ （最后登录）、``utmp``\ （当前在线）。判据是二进制格式、需专用命令读写。
- 系统日志类：``auth.log``/``secure``、``messages``/``syslog``、``cron``、``kern.log``。判据是 rsyslog 是否本地落盘、是否已转发到远端。
- 审计与内核类：``auditd``、``journald``\ （``journalctl``）、eBPF 类采集。判据是 ``auditctl -l`` 是否为空、``/var/log/audit/`` 是否存在。
- 文件痕迹类：mtime/ctime/atime、``~/.ssh/known_hosts``、``/tmp`` 临时文件。判据是文件系统精度与是否有完整性监控。
- 网络痕迹类：防火墙日志、代理与出口设备日志、DNS 查询记录。判据是这些设备是否在你可控范围内。

前置知识速查
----------------------------------------

- 当前 shell 的历史行为：``echo $HISTFILE $HISTSIZE``，为空表示不写文件。
- 只读命令与写命令的差别：``last`` 读 ``wtmp``，``cat wtmp`` 只会看到乱码。
- 时间戳三件套：``stat 文件`` 里的 Modify、Change、Access 分别对应内容、元数据、读取时间。
- 覆写与删除的差别：``rm`` 只摘目录项，``shred`` 覆写内容，恢复难度天差地别。
- 审计是否开启：``systemctl is-active auditd`` 与 ``auditctl -l``。

环境准备
----------------------------------------

- 靶场：一台 Ubuntu 虚拟机，开启 ``auditd`` 与 ``rsyslog``，另备一台只开 journald 的机器做对照。
- 变量：另开一个 SSH 会话做"旁观者"，随时观察自己的清理动作是否被记录。
- 前提：先记录清理前的状态（``last``、``wc -l /var/log/auth.log``），否则无法验证是否清干净。

::

    export TARGET=TARGET_IP USER=USER PORT=22
    ssh USER@TARGET -p PORT 'last | head; wc -l /var/log/auth.log; stat /etc/passwd'

分步实操
----------------------------------------

第一步：管住命令历史
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    echo $HISTFILE $HISTSIZE
    unset HISTORY HISTFILE HISTSAVE HISTZONE HISTLOG; export HISTFILE=/dev/null
    export HISTSIZE=0 HISTFILESIZE=0
    history -c; kill -9 $$

应看到：``echo`` 输出的路径决定历史落在哪里，Debian 系默认 ``~/.bash_history``；``export HISTFILE=/dev/null`` 之后新开的会话不再落盘；``history -c`` 只清内存中的列表，``kill -9 $$`` 让当前 shell 来不及回写退出。判读：这三条只影响"当前与之后启动的 shell"，之前已落盘的内容仍在文件里，必须单独处理。

第二步：处理已落盘的历史与编辑器痕迹
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    : > ~/.bash_history; : > ~/.zsh_history; : > ~/.mysql_history
    ls -la ~/.viminfo ~/.lesshst 2>/dev/null
    vim -c ':set history=0' -c 'q' /tmp/.keep.sh

应看到：``: > 文件`` 用截断代替删除，目录项与 mtime 都会变但文件仍存在，比 ``rm`` 少一个"文件消失"的信号；``~/.viminfo`` 会记录编辑过的文件名与搜索词，是常被忽略的一处。判读：vim 里 ``:set history=0`` 只影响本次会话，永久生效要写进 ``~/.vimrc``。

第三步：登录记录
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    last | head; lastlog | head; who; lastb 2>/dev/null | head
    : > /var/log/wtmp; : > /var/log/btmp; : > /var/log/lastlog
    rm -f ~/.ssh/known_hosts; : > /var/log/secure 2>/dev/null

应看到：清理前 ``last`` 有你自己的来源 IP，清理后 ``last`` 输出为空或回到更早的记录；``lastlog`` 被清空后所有用户显示 ``**Never logged in**``。判读：``wtmp`` 与 ``btmp`` 里若有系统账号的正常登录记录，一并清空会非常显眼，正确做法是只删自己那几行（用 ``utmpdump`` 导出、编辑、再 ``utmpdump -r`` 回写）。

第四步：系统日志与审计
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    systemctl is-active auditd; auditctl -l 2>/dev/null | head
    ls -la /var/log/audit/ 2>/dev/null; journalctl --disk-usage
    grep -c "$(whoami)" /var/log/auth.log 2>/dev/null
    journalctl --since "-1h" | grep -i "session opened" | tail -5

应看到：``auditctl -l`` 有规则说明审计在采集，这类记录不只落本地，通常还会被转发；``journalctl`` 的日志在 ``/var/log/journal`` 里是二进制，用文本编辑器改会破坏索引。判读：改动 journal 会留下"日志文件被截断"的自身痕迹，且 ``journalctl --verify`` 能发现；正确的态度是接受这部分记录存在，并把精力放在减少高价值行为上。

第五步：文件时间戳与临时文件
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    stat /tmp/.keep.sh; touch -r /etc/passwd /tmp/.keep.sh; stat /tmp/.keep.sh
    rm -rf /tmp/enum /tmp/.keep_alive; ls -la /tmp | head

应看到：``touch -r`` 把参考文件的时间戳整体克隆过来，``stat`` 前后对比可见 mtime 与 atime 变得与 ``/etc/passwd`` 一致。判读：ctime 由内核在元数据变更时写入，用户态改不了，所以"改了 mtime 但 ctime 是刚刚"本身就是可疑信号；``/tmp`` 里遗留的目录名与文件名比内容更容易被记住，清理时优先删目录。

第六步：覆写删除与不可清理项
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    dd if=/dev/urandom of=/tmp/PAYLOAD bs=1M count=1 2>/dev/null
    shred -u -z -n 3 /tmp/PAYLOAD; wipe -f /tmp/PAYLOAD 2>/dev/null
    mount | grep -E " / | /var " ; cat /proc/mounts | grep -E "overlay|nfs"

应看到：``shred -n 3 -z`` 覆写三遍后写零，``-u`` 最后删除；在 overlay、NFS、日志型文件系统上覆写无法保证物理擦除。判读：只要目标盘不是你能直接控制的块设备，覆写的可靠性就存疑；剩下真正清不掉的是网络设备日志、集中日志、备份与快照。

清理的边界
----------------------------------------

- 攻击与入侵很难完全删除痕迹，没有日志记录本身也是一种特征。
- 即使删除本地日志，在网络设备、安全设备、集中化日志系统中仍有记录。
- 留存的后门本身包含攻击者的信息：路径习惯、命名习惯、密钥指纹。
- 使用的代理或跳板可能被反向入侵，成为指向你的证据链。
- 操作前先确认有没有用户在线，``w`` 与 ``ps aux | grep sshd`` 各看一次。
- 删除敏感文件用覆写而不是 ``rm``，并接受覆写在不完全可控的存储上不可靠。
- 尽量让清理后的状态与操作前一致：文件还在、行数接近、时间线合理。

验证与判读
----------------------------------------

- 成功判据：``last``、``lastlog``、``w`` 与清理前的快照相比只少了你自己的记录，业务账号的记录仍在。
- 失败先查三件事：``HISTFILE`` 是否真的指向 ``/dev/null``\ （有些发行版在 ``/etc/bash.bashrc`` 里重新赋值）、日志是否被 rsyslog 立刻重写、是否还有第二个会话在记录。
- 判读方法：清理前后各存一份 ``last``、``wc -l``、``stat`` 输出，差异写进记录，这是判断"到底清掉了什么"的唯一依据。

常见坑
----------------------------------------

- ``history -c`` 之后历史又回来了：现象是重开终端仍有旧命令，原因是退出时 shell 把内存历史回写了文件，需先 ``unset HISTFILE``。
- ``rm`` 掉日志文件后日志立刻出现且更大：现象是文件被重建，原因是 rsyslog 持有文件句柄，正确做法是截断而非删除。
- 清了 ``wtmp`` 却漏了 ``lastlog``：现象是 ``last`` 干净但 ``lastlog`` 显示刚刚登录，原因是两者是不同文件。
- 改了 mtime 仍被判定为可疑：现象是时间线对不上，原因是 ctime 改不了，且目录 mtime 也变了。
- 清掉 ``known_hosts`` 引起注意：现象是下次连接提示主机指纹未知，原因是删除了本该存在的记录。

练习
----------------------------------------

1. 在一台开启 auditd 的机器上执行一条被审计的命令，找出它落在哪个文件、哪些字段。
2. 用 ``utmpdump`` 只删除自己的一条登录记录，保留其他记录，写出完整命令序列。
3. 对比 ``rm``、``shred``、``dd`` 三种方式删除同一个文件后 ``stat`` 与磁盘占用的差异。
4. 在一台只开 journald 的机器上重复第三步，说明为什么这一步做不干净。
5. 综合题：给你一台机器的 ``last``、``auth.log`` 与文件 mtime 三份输出，指出哪些痕迹与"正常运维"矛盾，并给出最合理的解释路径。

小结
----------------------------------------

原理是"多个独立写入者写多个独立文件"；判据是"写入者是否受你控制、记录是否已转发"；动作是管住历史、截断而非删除、接受清不掉的部分。目标是把暴露面压到最小，而不是制造"日志空白"这种更响的信号。

参考链接
----------------------------------------

- `MITRE ATT&CK Indicator Removal <https://attack.mitre.org/techniques/T1070/>`_
- `auditd 手册 <https://man7.org/linux/man-pages/man8/auditd.8.html>`_
- `journalctl 文档 <https://www.freedesktop.org/software/systemd/man/journalctl.html>`_
- `GNU coreutils：shred <https://www.gnu.org/software/coreutils/manual/html_node/shred-invocation.html>`_