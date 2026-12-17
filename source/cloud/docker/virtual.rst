虚拟化与容器技术对比
========================================

本节导学
----------------------------------------
学完本节能讲清"容器为什么轻、轻在哪里、代价是什么"，并能用命令现场证明容器共享宿主内核。前置知识是 Linux 进程与文件系统的基本概念。工作中这条差别决定了内核漏洞的杀伤范围：虚拟机里的内核提权只影响自己，容器里的内核提权影响整台宿主机上的所有容器。

概念与类比
----------------------------------------
传统虚拟化是在硬件上加一层 hypervisor，虚拟出网卡、内存、CPU，再在虚拟硬件上装客户机操作系统。类比：每户人家都有自己的地基和锅炉，互不干扰，但每户都要背一整套设备成本。

容器是操作系统层的虚拟化，在宿主内核上切出多个运行环境。类比：一栋楼里按墙隔开的单间，共享同一套水电，墙就是 namespace，水电表就是 cgroup。盖得快、住得密，但楼里的总水管一炸，所有单间一起遭殃。

因果链：物理资源利用率低 → 加 hypervisor 切分 → 每个客户机带完整内核、启动慢、内存开销大 → 改在操作系统层切分 → 密度与启动速度上去了，共享内核也就成了唯一的隔离面。

关键对象与组件
----------------------------------------
- hypervisor：类型一裸金属（ESX、KVM），类型二跑在宿主系统上（VirtualBox）。
- 客户机内核与宿主内核：虚拟机各有一套，容器只有宿主那一套。
- namespace：pid、mnt、net、uts、ipc、user、cgroup、time 八类，负责"看不见"。
- cgroup v1 与 v2：负责"用不多"，限制 CPU、内存、IO、进程数。
- capability、seccomp、AppArmor 与 SELinux：负责"做不了"，削掉多余的内核权限与系统调用。
- 隔离强度递进：runc（共享内核）→ gVisor（用户态内核拦截 syscall）→ Kata Containers（每容器一虚拟机，真硬件隔离）。
- 编排层：Kubernetes 只认 CRI，底层用哪套运行时对 Pod 定义透明。

分类与判断
----------------------------------------
按"是否自带内核"分两类，这一条决定逃逸难度：

- 不自带内核：docker 默认、containerd 默认运行时，逃逸目标是宿主内核、runc 二进制、挂载进容器的 socket。
- 自带内核：Kata、Firecracker、传统虚拟机，逃逸目标是 hypervisor 与设备模拟，门槛高一档。

按"什么时候创建"分两类：虚拟化在启动时分配资源，容器在进程启动时创建 namespace，因此容器的"重启"实际是新起一个进程树，日志与临时文件默认随容器消失。

性能与开销的差别不用背数字，记住三条：启动时间从分钟级降到毫秒级；单实例内存从几百 MB 降到几 MB；IO 与网络路径多一层命名空间映射，重负载下有额外损耗。

观察命令
----------------------------------------
::

    # 宿主是什么
    systemd-detect-virt
    uname -r
    lscpu | grep -i -E 'hypervisor|virtualization'

    # 同一台机器上，容器看到的内核是谁的
    docker run --rm IMAGE uname -r
    docker run --rm IMAGE cat /proc/self/status | grep -i capeff
    docker run --rm --privileged IMAGE cat /proc/self/status | grep -i capeff

    # 哪些共享把隔离削掉了
    docker inspect CONTAINER --format '{{.HostConfig.PidMode}} {{.HostConfig.NetworkMode}} {{range .Mounts}}{{.Source}}:{{.Destination}} {{end}}'

应看到：容器内 ``uname -r`` 与宿主完全一致，即为共享内核；三组 ``capeff`` 的对比能看出 ``--privileged`` 的跃变；``docker inspect`` 的三个字段直接指出隔离被削在哪一处。

判读
----------------------------------------
- ``docker run --rm IMAGE uname -r`` 的输出与宿主 ``uname -r`` 完全一致，就是共享内核的铁证；若容器内内核版本与宿主不同，说明用了 Kata 或 gVisor 一类强隔离运行时。
- ``capeff`` 行是十六进制能力位图，普通容器明显小于 ``--privileged``；后者几乎是全 1，且额外放开设备访问与 AppArmor 限制。
- ``systemd-detect-virt`` 输出 ``kvm`` 而 ``docker info`` 正常，说明这是"虚拟机里的 Docker 宿主机"，逃逸目标先是虚拟机再是物理机。
- ``PidMode`` 为 ``host``、``NetworkMode`` 为 ``host``、挂载里出现 ``/var/run/docker.sock``，三者任一成立，namespace 隔离就已经被打穿。
- ``SeccompProfile`` 显示 ``unconfined`` 说明系统调用过滤被关掉，容器内可以直接调用危险 syscall，加固时必须改回默认或自定义 profile。
- 容器内 ``df -h`` 看到的是宿主文件系统的挂载视图，磁盘用量与 inode 都是宿主的，别拿它判断"容器磁盘满"。

常见坑
----------------------------------------
- 以为容器启动快就等于安全边界小：启动快来自共享内核，正因共享，内核漏洞即边界漏洞。
- 在容器里执行 ``uname -a`` 判断宿主补丁状态：看到的是宿主内核版本，镜像里的用户态补丁需要另外查。
- 认为容器里 root 不是 root：uid 0 加默认 capability 已足够读大部分宿主可见信息，缺少的是设备与挂载权限，不是身份。
- 把 ``--privileged`` 当作"方便调试"的开关：它同时打开设备访问与全部 capability，等价于交出宿主控制权。
- 只加固容器不加固内核：CVE-2016-5195（Dirty COW）、CVE-2022-0492（cgroup release_agent）都不需要容器配置错误就能提权。
- 忽略 Docker in Docker 与 socket 挂载：两者让容器内的 root 等价于宿主 root，namespace 形同虚设。

小结
----------------------------------------
虚拟机隔离内核，容器共享内核；轻量换来的代价是内核即边界，所以容器的加固重点在 capability、seccomp 与挂载面，而非"多装一个杀毒"。

参考链接
----------------------------------------
- `Docker 官方安全文档 <https://docs.docker.com/engine/security/>`_
- `NIST SP 800-190 容器安全指南 <https://csrc.nist.gov/pubs/sp/800/190/final>`_
- `Kubernetes Pod 安全标准 <https://kubernetes.io/docs/concepts/security/pod-security-standards/>`_
- `Linux capabilities 手册 <https://man7.org/linux/man-pages/man7/capabilities.7.html>`_
