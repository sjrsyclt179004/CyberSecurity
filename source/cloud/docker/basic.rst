Docker 基础与安全基线
========================================

本节导学
----------------------------------------
学完本节能从零起一个容器、解释它的隔离靠什么实现、并跑完一遍安全基线检查。前置知识是镜像分层（见 ``docker/image``）与虚拟化对比（见 ``docker/virtual``）。工作中这一段是容器排查的起点：容器起不来、端口不通、权限不够，先在这里判断问题出在引擎层、镜像层还是隔离层。

原理
----------------------------------------
Docker 有三个基本概念：镜像、容器、仓库。镜像是只读模板，由一组文件系统通过 Union FS 组成；容器是从镜像创建的运行实例；仓库是集中存放镜像并用于分发的场所。

镜像与容器的定性：镜像是静态定义，容器是动态运行体。容器的本质是进程，拥有自己独立的命名空间；每个容器相互隔离，可以把它看成一个简易的 Linux 环境（含 root 权限、进程空间、用户空间、网络空间）加上运行在其中的应用。

类比：镜像是菜谱，容器是照菜谱做出来的那道菜，仓库是菜谱库。改菜谱不影响已上桌的菜；同一份菜谱能做很多盘，但每盘的调料碗（可写层）是各自的。

引擎由四个组件串起来，出问题时按这个顺序查：

- Docker Client：与守护进程通信的客户端，走 HTTP 或 Unix socket。
- Docker Daemon：宿主机上的守护进程，负责镜像管理、镜像构建、REST API、身份验证、安全、核心网络与编排；本地 socket 位于 ``/var/run/docker.sock``，非 TLS 端口默认 2375，TLS 端口默认 2376。
- containerd：容器标准化后剥离出来的一层，负责镜像管理与容器执行。
- runc：按 OCI 标准实现的运行时，负责容器启动停止与资源隔离。

数据分两类：持久化数据与临时数据。临时数据随容器自动创建、生命周期与容器相同，删容器即删数据，Linux 下默认位于 ``/var/lib/docker/``。网络架构源自容器网络模型方案，主要由 CNM、Libnetwork 与网络驱动构成本。

隔离机制就是攻击面，四条必须记住：

- namespace：进程、网络、挂载、用户隔离，容器内看不到别的容器的进程与套接字，也拿不到对方的接口特权。
- cgroup：限制 CPU、内存、IO 与进程数，防止单个容器耗尽资源；对多租户平台尤其重要，这也是抵御资源耗尽型拒绝服务的关键。
- capability：默认容器 root 的能力远小于真 root，默认拒绝挂载操作、原始套接字访问、设备节点创建、修改文件属主与不可变标志、内核模块加载。
- seccomp 与 AppArmor、SELinux：限制系统调用与文件访问路径，默认放行白名单而非黑名单。

守护进程本身是最大攻击面：它需要 root 权限，允许在宿主与容器间共享目录；把宿主根目录挂进容器后，容器可以不受限制地修改宿主机文件系统。因此只允许受信任的用户控制守护进程，通过 Web 服务调 Docker API 时必须严格校验参数。

分步实操
----------------------------------------
Step 1：确认引擎与组件
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker version
    docker info --format '{{.ServerVersion}} {{.Driver}} {{.CgroupVersion}} {{.SecurityOptions}}'
    systemctl status docker --no-pager | head -5

应看到：``docker version`` 同时有 Client 与 Server 两段，版本一致；``docker info`` 输出的 ``SecurityOptions`` 含 ``seccomp`` 与 ``apparmor`` 或 ``selinux``。只有 Client 段说明连不上守护进程，先查 socket 与权限。

Step 2：起一个容器并读它的状态
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker pull IMAGE
    docker run -d --name webapi -p PORT:80 IMAGE
    docker ps --format '{{.Names}}\t{{.Status}}\t{{.Ports}}'
    docker logs --tail 20 webapi
    docker inspect webapi --format '{{.State.Status}} {{.State.Pid}} {{.HostConfig.RestartPolicy.Name}}'

应看到：``docker ps`` 里容器状态为 ``Up``，端口映射形如 ``0.0.0.0:PORT->80/tcp``；``docker inspect`` 的 ``State.Pid`` 是宿主上的真实 pid，用它可以在宿主 ``/proc`` 下直接看这个容器（这也是取证思路）。

Step 3：数据与网络
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run -d --name data -v demo-vol:/data IMAGE
    docker volume ls
    docker network ls
    docker network inspect bridge --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'

应看到：``docker volume ls`` 出现 ``demo-vol``；``bridge`` 网络里列出容器名与 ``172.17.x.x/16`` 地址。删掉容器后卷仍在，删掉卷数据才消失——这一步验证"容器无状态"的边界。

Step 4：实测隔离强度
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run --rm IMAGE cat /proc/1/cgroup
    docker run --rm IMAGE cat /proc/self/status | grep -i -E 'capeff|seccomp'
    docker run --rm --privileged IMAGE cat /proc/self/status | grep -i capeff
    docker run --rm IMAGE mount | head -3

应看到：普通容器的 ``CapEff`` 明显小于 ``--privileged`` 的近全 1 值；``mount`` 里出现 ``overlay on /`` 或 ``/var/lib/docker/overlay2/...``。两者差值就是"容器 root 与宿主 root"的差距。

Step 5：守护进程攻击面
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    ls -l /var/run/docker.sock
    ss -lntp | grep -E ':2375|:2376'
    docker -H tcp://TARGET:2375 version
    docker run --rm -v /:/host IMAGE ls /host

应看到：socket 属主通常是 ``root:docker`` 且权限 ``srw-rw----``；``ss`` 无输出说明未开远程端口。最后一条能列出宿主根目录，说明当前身份对守护进程有完全控制权，等价于宿主 root。

Step 6：跑一遍基线检查
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run --rm --net host --pid host --userns host --cap-add audit_control \
      -e DOCKER_CONTENT_TRUST=$DOCKER_CONTENT_TRUST \
      -v /etc:/etc:ro -v /usr/bin/docker-containerd:/usr/bin/docker-containerd:ro \
      -v /var/lib:/var/lib:ro -v /var/run/docker.sock:/var/run/docker.sock:ro \
      IMAGE docker/docker-bench-security

应看到：输出按 CIS 条目编号分组，``[WARN]`` 是要处理项，``[PASS]`` 是已满足项。重点看 2.x 守护进程配置、4.x 镜像与构建、5.x 运行时。

验证与判读
----------------------------------------
四条验收标准，逐条对照：

- 能起容器并读日志：``docker ps`` 有 ``Up`` 且 ``docker logs`` 有业务输出。
- 能说明隔离机制：任意容器内 ``capsh --print`` 的 ``Current`` 能力集与宿主对比，能指出少了哪几项。
- 能定位端口问题：``docker port webapi`` 与宿主 ``ss -lntp | grep PORT`` 对上，说明映射生效；不通则先查宿主防火墙与容器内监听地址。
- 基线有结论：``docker-bench-security`` 的 ``WARN`` 项按"可立即修、需评估、接受风险"三类归档。

失败时先查三件事：容器状态（``docker ps -a`` 与 ``docker logs``）、镜像是否真的拉下来（``docker images`` 的 digest）、宿主机端口与网络（``ss``、``iptables -t nat -L -n``）。

常见坑
----------------------------------------
- 容器起不来只看 ``docker ps``：容器已退出不在列表里，要用 ``docker ps -a`` 加 ``docker logs``。
- 以为 ``-p PORT:80`` 就会监听 80：容器内应用必须监听 ``0.0.0.0``，监听 ``127.0.0.1`` 时映射无效。
- 把数据写进容器可写层：删容器数据即丢，重要数据必须走卷或绑定挂载。
- 用 ``--privileged`` 图省事：同时打开设备访问与全部 capability，等于放弃隔离。
- 在容器里 ``systemctl``：精简镜像没有 systemd，服务管理要走容器入口命令。

练习
----------------------------------------
- 起两个容器，用 ``docker network inspect`` 说明它们如何在同网段互通，再断开网络验证。
- 把 ``CapEff`` 十六进制值换算成能力清单，指出被默认裁掉的挂载与模块加载能力。
- 用 ``--user 1000:1000`` 起同一个镜像，观察哪些目录写入失败，说明为什么"非 root 运行"常需要配套改文件属主。
- 组合题：起一个只读根文件系统、加 ``--tmpfs /tmp``、不给网络的容器，让应用仍能正常响应，并说明这种配置堵住了哪些攻击链。

小结
----------------------------------------
镜像是模具、容器是进程；隔离靠 namespace、cgroup、capability 与 seccomp 四层叠加。判断问题的顺序是引擎、镜像、隔离，判定安全性的依据是基线报告的 WARN 项。

参考链接
----------------------------------------
- `Docker 官方文档：Docker 概述 <https://docs.docker.com/get-started/docker-overview/>`_
- `Docker 官方安全文档 <https://docs.docker.com/engine/security/>`_
- `docker-bench-security <https://github.com/docker/docker-bench-security>`_
- `CIS Docker Benchmark <https://www.cisecurity.org/benchmark/docker>`_