Linux 信息收集
========================================

本节导学
----------------------------------------

学完本节，你能对一台刚拿到 shell 的 Linux 主机，按系统、身份、运行、落地、环境五个视角产出一份可直接用于决策的枚举清单，并对每一项写出"看到什么算异常"。前置知识是 ``basic/os`` 的进程与文件权限、``basic/code/shell`` 的管道与重定向。真实工作中，枚举的完整度几乎等于提权与横向的成功率：漏掉一个可写 cron，后面所有努力都是白费。

原理
----------------------------------------

枚举是做"状态快照"：内核与发行版决定有哪些已知漏洞可用，用户与权限决定你能碰到哪些文件，进程与服务决定有哪些以 root 运行的执行者，定时任务与自启动决定下一次触发在什么时候，网络与容器决定你还能往哪走。五个快照单独看都是噪音，叠起来才能看出矛盾点，例如"root 进程在读一个普通用户可写的脚本"。

可以类比成现场勘查：先封现场（把输出存到文件，避免二次命令污染），再按房间逐个拍照（按视角枚举），最后把照片拼成时间线（对照日志与进程启动时间）。

因果链是：所有提权与横向判据都来自枚举结果，而枚举命令本身会创建进程、写入历史与审计日志，所以顺序上要"先读后跑"——能用 ``cat`` 读文件解决的就不要派生新进程，能一次收集的就不要反复登录。

分类与判断
----------------------------------------

- 系统层：内核、发行版、架构、虚拟化特征，判据是内核版本与发行版补丁级别能否双匹配到公开问题。
- 身份层：用户、组、sudo 规则、空口令账号、特权 uid，判据是"是否存在非预期的 uid 0 账号或免密 sudo 规则"。
- 运行层：进程、服务、监听端口、进程打开的文件，判据是"是否有以 root 运行且配置可写的服务"。
- 落地层：定时任务、自启动项、可执行文件、SSH 密钥与凭据文件，判据是"root 会执行的文件是否落在普通用户可写路径"。
- 环境层：网络接口、路由、防火墙、容器与日志，判据是"我在哪一层、能到哪、我的操作会被谁记录"。

前置知识速查
----------------------------------------

- 管道与收集：``命令 > /tmp/out.txt 2>&1`` 把输出落盘，``| tee`` 同时看和存。
- 虚拟文件系统：``/proc/PID/`` 下每个文件都是进程的一个视图，``cmdline`` 是完整命令行。
- 权限位读法：``ls -l`` 第 4 位起是属主权限，第 10 位是特殊位，``s`` 表示 SUID 或 SGID。
- sudo 语义：``sudo -l`` 列出"我能以谁的身份执行什么"，``sudo -n -l`` 只查免密部分。
- find 谓词：``-perm -4000`` 表示"包含 SUID 位"，``-perm +4000`` 是旧写法，语义一致但新版已弃用。

环境准备
----------------------------------------

- 靶场：一台 Ubuntu 目标 ``TARGET``\ （普通用户 ``USER``），另备一台 CentOS 目标用于对照发行版差异。
- 前提：普通用户权限即可完成本节全部操作，遇到"权限不足"要区分是没权限还是对象不存在。
- 原则：所有输出落到同一个目录，后续离线分析，避免反复登录留下多条审计记录。

::

    export TARGET=TARGET_IP USER=USER PORT=22
    ssh USER@TARGET -p PORT && mkdir -p /tmp/enum && cd /tmp/enum

分步实操
----------------------------------------

第一步：系统与虚拟化画像
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    uname -a > sys.txt; uname -r; uname -m; uname -n
    cat /proc/version /proc/cpuinfo | head -40; cat /etc/*-release /etc/issue
    hostname -f; df -a; dmesg | tail -30
    lsmod | grep -Ei "vbox|vmw_|xen-|virtio|hv_"
    cat /proc/1/cgroup; ls -l /.dockerenv 2>/dev/null; mount | head -10
    capsh --print 2>/dev/null | head -5; env | grep -i KUBE; ls -l /run/secrets/kubernetes.io/ 2>/dev/null

应看到：``uname -r`` 与 ``/etc/*-release`` 必须组合判读，只看内核版本会误判（发行版会回移补丁）；``df -a`` 里的 NFS 或 cifs 挂载要单独记下，跨主机共享往往就是横向入口；``lsmod`` 命中任一虚拟化模块即判定为虚机；``/proc/1/cgroup`` 出现 ``docker`` 或 ``kubepods``、``/.dockerenv`` 存在、``mount`` 里有 overlay，三条任一成立就按容器处理，此时 ``capsh --print`` 的能力集决定后续路线。

第二步：身份、sudo 与登录痕迹
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    whoami; id; grep -v nologin /etc/passwd; cat /etc/group
    grep :0 /etc/passwd; ls -l /etc/passwd
    awk -F: 'length($2)==0 {print $1}' /etc/shadow 2>/dev/null
    awk -F: '/\$1|\$6/{print $1}' /etc/shadow 2>/dev/null; head -3 /etc/shadow 2>/dev/null
    grep -v "^#\|^$" /etc/sudoers | grep "ALL=(ALL)"; ls -l /etc/sudoers.d/ 2>/dev/null
    sudo -l; sudo -n -l
    users; who -a; w
    last -a | head -20; lastlog | head -20; strings /var/run/utmp 2>/dev/null | head -5

应看到：``grep :0`` 命中多行说明存在重复的 uid 0 账号；空口令 awk 有输出说明可以无密码 ``su`` 过去；``$1`` 是 MD5、``$6`` 是 SHA-512，能读 shadow 就说明口令可离线破解；``sudo -l`` 里出现 ``NOPASSWD`` 加可逃逸程序（``vi``、``find``、``tar``、``python3``）直接等于 root 路线，详见 ``linux/privilege``；``w`` 的输出决定"现在能不能动手"，有运维在线就先停；``last`` 里出现陌生来源或非常规时间的登录，说明这台机器可能已被别人踩过。

第三步：环境变量与历史命令
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    env; set | head -50; echo $PATH; history; tail -50 ~/.bash_history 2>/dev/null
    cat ~/.zsh_history ~/.mysql_history ~/.psql_history 2>/dev/null; pwd; cat /etc/profile /etc/shells

应看到：``$PATH`` 里出现当前用户可写的目录，就是典型的 PATH 劫持点，配合 ``ls -ld`` 逐个目录看权限即可下结论；历史命令里的 ``mysql -p口令``、``sshpass -p``、``curl -H "Authorization:"`` 是明文凭据最常见的来源；``/etc/shells`` 决定你能把后门账号的 shell 设成什么。

第四步：进程、服务与配置
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    ps aux; top -c -b -n 1 | head -30
    PID=$(pgrep -f sshd | head -1); lsof -c sshd 2>/dev/null | head
    tr '\0' ' ' < /proc/$PID/cmdline; echo; cat /proc/$PID/comm /proc/$PID/environ | tr '\0' '\n'
    ls -l /proc/$PID/cwd /proc/$PID/exe /proc/$PID/fd 2>/dev/null | head
    cat /etc/inetd.conf /etc/xinetd.conf /etc/ssh/sshd_config 2>/dev/null | head -30
    cat /etc/exports 2>/dev/null; tail -20 /var/log/mailog 2>/dev/null
    systemctl list-units --type=service --state=running 2>/dev/null | head -20

应看到：``/proc/$PID/cmdline`` 是唯一不会被截断的命令行来源，``ps aux`` 经常把参数吃掉；``/proc/$PID/environ`` 能读到同用户进程的环境变量，数据库连接串与令牌常在里面；``/proc/$PID/cwd`` 指向可写目录时，就是一个"root 进程在工作于可写路径"的候选点；``/etc/exports`` 里的 ``no_root_squash`` 说明该 NFS 导出可直接利用。

第五步：网络、路由与防火墙
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    ip -br addr show INTERFACE; ip ro show; ip neigh
    cat /etc/network/interfaces /etc/resolv.conf 2>/dev/null
    ss -antp 2>/dev/null || netstat -anltp
    ss -antp 2>/dev/null | grep $PID; iptables -L -n 2>/dev/null

应看到：只监听 ``127.0.0.1`` 的高位端口通常是本机管理面，是未授权访问与本地提权的常见入口；``ip ro show`` 出现多条内网路由说明这台机器是通往其他网段的跳板；``iptables -L`` 输出为空时要区分"确实没有规则"与"没有权限查看"，用 ``sudo -n iptables -L`` 复验。

第六步：定时任务与自启动
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    crontab -l; crontab -l -u USER 2>/dev/null; systemctl list-timers --all 2>/dev/null | head
    ls -la /var/spool/cron/ /var/spool/cron/crontabs/ /var/spool/anacron/ 2>/dev/null; cat /etc/crontab /etc/anacrontab 2>/dev/null
    ls -la /etc/cron.d /etc/cron.daily /etc/cron.hourly 2>/dev/null
    ls -la /etc/rc.d/init.d/ /etc/init.d/ /etc/rc.local 2>/dev/null

应看到：``/etc/crontab`` 与 ``/etc/cron.d/*`` 里出现 root 执行、路径落在 ``/tmp``、``/home``、``/opt`` 这类可写目录的条目，就是最高优先级提权点；``anacron`` 只在开机后补跑，最容易被漏掉；``rc.local`` 在老发行版上仍然生效。判据始终是"执行者身份 + 目标路径可写性"，落点见 ``linux/persistence``。

第七步：软件包、文件、凭据与日志
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    rpm -qa --last 2>/dev/null | head; yum list installed 2>/dev/null | head; ls -l /etc/yum.repos.d/ 2>/dev/null
    dpkg -l 2>/dev/null | head; cat /etc/apt/sources.list 2>/dev/null; pacman -Q 2>/dev/null | head
    find / -xdev -ctime +1 -ctime -5 -type f 2>/dev/null | head -30
    ls -la ~/.ssh /etc/ssh 2>/dev/null
    cat ~/.ssh/id_rsa ~/.ssh/known_hosts ~/.aws/credentials ~/.docker/config.json 2>/dev/null
    ls -l /var/log/ | head -20; ls -l /var/log/secure /var/log/auth.log /var/log/faillog /var/log/wtmp /var/log/lastlog 2>/dev/null

应看到：``~/.ssh/id_rsa`` 无口令时可直接横向到信任该公钥的主机，``known_hosts`` 直接给出内网主机清单；``find -ctime`` 命中的近期文件是"别人刚动过"的证据，也是找落地文件的手段；``/var/log/secure`` 在 RedHat 系、``auth.log`` 在 Debian 系，两者对应同类事件，``wtmp`` 与 ``lastlog`` 是二进制格式，要用 ``last`` 与 ``lastlog`` 读。

验证与判读
----------------------------------------

- 成功判据：不看命令也能回答四个问题——我是谁、这台机器是什么、还有谁能进来、我下一步能碰什么。
- 失败先查三件事：命令是否存在（``command -v``，容器镜像常裁掉 net-tools）、是否有读权限（``2>/dev/null`` 会吞掉真正的报错）、输出是否被截断（``head`` 用多了）。
- 判读方法：可疑项写成"现象—依据—下一步"三列，例如"root cron 调用 /opt/backup.sh，该文件属主为 USER 且组可写，下一步写入命令等待触发"。

常见坑
----------------------------------------

- ``ps aux`` 命令行不全：现象是参数被截断，原因是列宽限制，改用 ``/proc/$PID/cmdline``。
- ``find /`` 跑几分钟无输出：现象像卡死，原因是遍历了 ``/proc`` 与网络挂载，加 ``-xdev`` 限定单文件系统。
- ``netstat`` 提示 command not found：现象是命令不存在，原因是新发行版已移除 net-tools，改用 ``ss``。
- ``lsmod`` 一片空白：现象是没有任何虚拟化模块，原因是容器内看不到宿主内核模块，改用 cgroup 与挂载判据。
- ``sudo -l`` 卡住等输入：现象是要求口令，原因是当前用户口令未知，先跑 ``sudo -n -l`` 判断是否免密。

练习
----------------------------------------

1. 在靶机上完整执行本节七个步骤，把结果整理成一页纸，标注每个可疑项的下一步。
2. 找一个普通用户可写的目录，判断它是否被 root 的 cron 或 systemd 引用，给出结论与依据。
3. 用 ``/proc`` 找出一个以 root 运行、且工作目录在可写路径下的进程，说明它为什么危险。
4. 在容器内与容器外各跑一遍本节，比较 ``lsmod``、``/proc/1/cgroup``、``capsh`` 三处差异。
5. 综合题：只给你一台机器的 ``/tmp/enum`` 输出目录，不给登录权限，判断最可能的提权点并写出推理链。

小结
----------------------------------------

原理是"五个视角各拍快照再叠图找矛盾"；判据是"执行者身份 + 路径可写性 + 可达性"；动作是先读后跑、一次收集、落盘离线分析。枚举质量决定后面所有环节的上限。

参考链接
----------------------------------------

- `MITRE ATT&CK Discovery <https://attack.mitre.org/tactics/TA0007/>`_
- `Linux man-pages：proc(5) <https://man7.org/linux/man-pages/man5/proc.5.html>`_
- `GTFOBins <https://gtfobins.github.io/>`_
- `PEASS-ng / linpeas <https://github.com/peass-ng/PEASS-ng>`_
