Linux 提权与容器逃逸
========================================

简介
----------------------------------------
拿到一个低权限 shell 之后，Linux 侧的下一步通常是提升到 root，或者从容器逃到宿主机。与 Windows 依赖域信任不同，Linux 的提权面集中在文件权限、服务配置、内核版本和容器运行时配置上。

枚举
----------------------------------------
先建立环境画像，再决定路线：

::

    id; uname -a; cat /etc/os-release
    sudo -l
    find / -perm -4000 -type f 2>/dev/null          # SUID
    find / -perm -2000 -type f 2>/dev/null          # SGID
    getcap -r / 2>/dev/null                          # capabilities
    ls -la /etc/cron* /var/spool/cron 2>/dev/null
    systemctl list-timers --all 2>/dev/null
    cat /proc/1/cgroup; ls -la /.dockerenv           # 是否在容器内
    cat /etc/ld.so.preload 2>/dev/null
    mount | grep -E "nfs|cifs"
    ls -la /var/run/docker.sock 2>/dev/null

常用辅助工具：``linpeas.sh``、``pspy``\ （观察无权限读取的定时任务）、``linux-exploit-suggester``、``deepce``\ （容器场景）。

sudo 配置错误
----------------------------------------
``sudo -l`` 是最值得先看的一条命令。常见可利用形态：

- ``NOPASSWD`` 且命令本身可执行任意代码：``vi``、``less``、``find``、``awk``、``tar``、``env``、``python``、``perl``
- 通配符过宽：``/usr/bin/systemctl restart app*`` 可被替换成其他 unit
- ``SETENV`` / ``env_keep`` 保留 ``LD_PRELOAD``、``PYTHONPATH``、``PERL5LIB`` 等注入点
- ``sudoedit`` 与相对路径结合，写入 ``/etc/sudoers`` 或 root 可执行文件
- 用 ``sudo`` 执行的脚本自身调用相对路径命令，可通过 ``PATH`` 劫持
- sudo 历史漏洞（如 CVE-2019-14287 的 ``-u#-1``、CVE-2021-3156 堆溢出），需要确认版本

::

    sudo -l
    sudo -u#-1 id            # 仅对存在对应漏洞的版本有效
    sudo LD_PRELOAD=/tmp/x.so somecmd

SUID 与 capabilities
----------------------------------------
- SUID 程序若调用 ``system`` / ``exec`` 且未清理环境，可用 ``LD_PRELOAD`` 或自定义 ``PATH`` 劫持
- 常见可利用 SUID：``find``、``vim``、``nmap``（旧版 ``--interactive``）、``cp``、``bash``（``-p``）
- ``cap_setuid``、``cap_setgid``、``cap_dac_read_search``、``cap_sys_admin``、``cap_sys_ptrace`` 这几类 capability 足以完成提权或逃逸
- GTFOBins 收录了主流二进制在 SUID / sudo / capabilities 场景下的利用方式

::

    getcap -r / 2>/dev/null
    # 具备 cap_setuid 的 python 可直接切换 uid
    python3 -c 'import os; os.setuid(0); os.system("/bin/sh")'

计划任务与服务
----------------------------------------
- 可写的 cron 脚本：等待 root 的定时任务执行被篡改的脚本
- ``/etc/cron.d`` 目录可写：直接投放任务
- systemd unit 文件可写：修改 ``ExecStart`` 后 ``systemctl daemon-reload``
- ``logrotate`` 配置可写、``/etc/logrotate.d`` 中的脚本执行
- 包管理器 hook（``apt`` 的 ``DPkg::Pre-Invoke``）、``ifupdown`` 的 ``pre-up`` 脚本
- 通配符注入：``tar`` / ``chown`` / ``rsync`` 在目录内以 ``*`` 展开时可被恶意文件名利用

凭据收集
----------------------------------------
- SSH 私钥与 ``authorized_keys``、``known_hosts``
- 历史命令：``~/.bash_history``、``~/.zsh_history``、``~/.mysql_history``
- 配置文件：``.git-credentials``、``.aws/credentials``、``.docker/config.json``、``.kube/config``
- 进程环境变量：``/proc/PID/environ``（同用户或具备 ``CAP_SYS_PTRACE`` 时可读）
- 内存与 core dump、swap、``/tmp`` 中的临时凭据
- 数据库连接串、应用配置、CI 变量

内核与本地提权
----------------------------------------
- 确认内核版本与发行版补丁级别，比对公开 CVE（如 Dirty Pipe、OverlayFS、polkit 相关问题）
- 内核漏洞利用存在稳定性风险，优先选择配置类问题
- 容器内的内核漏洞同时影响宿主机，属于逃逸路径

利用前先确认：是否存在可用于编译的 gcc/make、目标架构是否匹配、崩溃是否会触发告警或影响业务。

容器逃逸
----------------------------------------
- ``--privileged``：容器内几乎等同宿主机 root，可直接挂载宿主机磁盘
- ``/var/run/docker.sock`` 挂载：通过 Docker API 启动特权容器挂载宿主机根目录
- ``hostPath`` 挂载 ``/``、``/etc``、``/var/lib/kubelet``：直接读写宿主机
- ``CAP_SYS_ADMIN``：可 ``mount``、可操作 cgroup，cgroup v1 的 ``release_agent`` 可执行任意命令
- ``hostPID`` + ``CAP_SYS_PTRACE``：注入宿主机进程
- ``/proc/sys/kernel/core_pattern`` 可写：核心转储触发命令执行
- 用户命名空间 + 内核漏洞：从 user namespace 提升到宿主机 root

::

    # 通过 docker.sock 逃逸
    docker -H unix:///var/run/docker.sock run -v /:/host --privileged -it alpine chroot /host sh

    # 判断 capabilities
    capsh --print
    grep Cap /proc/self/status

持久化
----------------------------------------
- systemd service / timer、``~/.config/systemd/user``
- cron、``/etc/cron.d``、``at``
- ``~/.ssh/authorized_keys``、PAM 模块、``ld.so.preload``
- 动态链接库劫持：替换业务依赖的共享库
- 内核模块（需要 root 与签名策略允许）
- eBPF 程序：以可观测性工具的名义驻留，检测难度较高
- 容器场景：DaemonSet、admission webhook、镜像替换

痕迹与检测
----------------------------------------
- ``auditd`` 记录 ``execve``、文件修改、权限变更；``journald`` 保存服务日志
- ``last`` / ``lastb`` / ``wtmp`` / ``btmp`` 记录登录；清空会留下不一致
- ``~/.bash_history`` 的写入时机与 ``HISTFILE`` 配置
- 文件时间戳（atime/mtime/ctime）不一致是常见破绽
- 检测关注点：非预期的 SUID 新增、capabilities 变更、cron 与 unit 文件改动、容器内出现 ``cap_sys_admin``、宿主机上出现来自容器的进程

加固建议
----------------------------------------
- 最小权限：移除不必要的 SUID、按需授予 capability、限制 sudo 命令白名单
- 目录与文件权限：``/etc/cron*``、``/etc/systemd``、业务脚本目录不可被低权限用户写入
- 容器：禁止 ``privileged``、禁止挂载运行时 socket、只读根文件系统、丢弃全部 capability 后按需添加
- 内核与软件及时打补丁，启用 SELinux / AppArmor
- 集中日志与告警：把 ``auditd`` 与业务日志外送，避免本地被清理

参考链接
----------------------------------------
- `GTFOBins <https://gtfobins.github.io/>`_
- `Linux Privilege Escalation Checklist <https://book.hacktricks.wiki/>`_
- `peass-ng / linpeas <https://github.com/peass-ng/PEASS-ng>`_
- `Kubernetes 容器逃逸参考 <https://kubernetes.io/docs/concepts/security/>`_