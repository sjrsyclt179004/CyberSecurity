Docker 加固实操
========================================

本节导学
----------------------------------------
学完本节能把"默认给太多"的容器逐项收紧：谁的身份、有哪些能力、能用哪些系统调用、能用多少资源、能碰哪些文件与网段，并逐条验证收紧是否生效。前置知识是隔离机制四层（见 ``docker/basic``）。工作中这份清单直接对应 CIS Docker Benchmark 与等保、密评里的容器条目，也是应急时判断"这容器能不能被打穿"的依据。

原理
----------------------------------------
加固不是加东西，而是把默认放开的权限一项项收回来。类比：新租的毛坯房默认水电全通、门窗全开，加固就是装门禁、限水压、封掉不用的窗。

因果链：容器默认以 root 启动、自带 shell 与包管理器、没有资源上限、能访问宿主 socket → 应用一旦被拿下，攻击者就得到一个近似宿主的 shell → 因此加固分四个着力点：减小攻击面（少装东西）、降低权限（身份与能力）、限制资源（防耗尽）、保留证据（可观测）。

- 减小攻击面：最小化镜像、删除开发工具与编译器、不装 curl 与 nc、移除依赖构建产物。
- 降低权限：非 root 运行、裁剪 capability、禁止 ``--privileged``、只读根文件系统、``no-new-privileges``。
- 限制资源：CPU 份额与核数、内存、IO、磁盘、设备、单位时间进程数。
- 保留证据：日志落盘到宿主、审计规则、镜像 digest 与签名校验。

分步实操
----------------------------------------
Step 1：先拿到基线
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run --rm --net host --pid host --userns host --cap-add audit_control \
      -v /var/lib:/var/lib:ro -v /var/run/docker.sock:/var/run/docker.sock:ro \
      IMAGE docker/docker-bench-security

应看到：按 CIS 条目编号分组的 ``[PASS]``、``[WARN]``、``[INFO]``。优先处理 4.x 与 5.x 中与运行时相关的 WARN，它们是攻击者最常利用的那几条。

Step 2：非 root 运行与禁止提权
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run --rm --user 1000:1000 --security-opt=no-new-privileges IMAGE id
    docker run --rm --user 1000:1000 --security-opt=no-new-privileges IMAGE cat /proc/self/status | grep -i NoNewPrivs

应看到：``id`` 输出 ``uid=1000`` 而非 ``uid=0``；``NoNewPrivs`` 为 ``1``。这一项堵的是 setuid 提权链，即使镜像里有 setuid 二进制也提不上去。

Step 3：裁剪能力
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run --rm --cap-drop=ALL --cap-add=NET_BIND_SERVICE IMAGE sh -c 'capsh --print | head -4'
    docker run --rm IMAGE sh -c 'capsh --print | head -4'

应看到：第一条的 ``Current`` 能力集只剩 ``cap_net_bind_service`` 等少数项，第二条是默认集（常含 ``cap_chown``、``cap_net_raw`` 等）。要强调的是默认集里 ``cap_net_raw`` 能伪造数据包、``cap_sys_chroot`` 能改根目录，业务不需要就删。

Step 4：系统调用与强制访问控制
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run --rm --security-opt seccomp=default.json IMAGE cat /proc/self/status | grep -i seccomp
    docker run --rm --security-opt apparmor=docker-default IMAGE sh -c 'aa-status 2>/dev/null | head -3'

应看到：``Seccomp`` 值为 ``2``（过滤模式），而不是 ``0``（禁用）。若为 ``0``，说明 profile 被改成 ``unconfined``，容器可直接调 ``ptrace``、``mount`` 一类危险系统调用。

Step 5：限制资源
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run -d --name limited --cpus=0.5 -m 256m --pids-limit=100 \
      --ulimit nofile=1024:1024 --device-read-bps /dev/sda:1mb IMAGE
    docker inspect limited --format '{{.HostConfig.CpuQuota}} {{.HostConfig.Memory}} {{.HostConfig.PidsLimit}}'
    docker stats --no-stream limited

应看到：``CpuQuota`` 为 50000（即 0.5 核）、``Memory`` 为 268435456、``PidsLimit`` 为 100；``docker stats`` 的内存上限列显示 256MiB。这是抵御资源耗尽型拒绝服务的第一道闸。

Step 6：收缩文件系统与网络
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run --rm --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m \
      --network none IMAGE sh -c 'touch /etc/x 2>&1; ip addr'
    docker run -d --name isolated --network isolated-net IMAGE
    docker network inspect isolated-net --format '{{range .Containers}}{{.Name}} {{end}}'

应看到：``touch /etc/x`` 报 ``Read-only file system``；``ip addr`` 只有 ``lo``。只读根文件系统加 ``--tmpfs`` 是"允许写临时目录、不允许改程序"的标准做法，禁止容器间通信则用于隔离同宿主的横向移动。

Step 7：守护进程面
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    ls -l /var/run/docker.sock
    ss -lntp | grep -E ':2375|:2376'
    dockerd --tlsverify --tlscacert=CA.PEM --tlscert=SERVER.PEM --tlskey=SERVER-KEY.PEM -H=0.0.0.0:2376

应看到：socket 属主为 ``root:docker``；``2375`` 不应有监听，远程访问只走 ``2376`` 并强制证书校验。若必须开远程端口，用 ``--tlsverify`` 加客户端证书，否则等价于把宿主 root 暴露在网络上。

Step 8：镜像侧加固
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    docker run --rm --entrypoint sh IMAGE -c 'find / -perm -4000 -type f 2>/dev/null; find / -perm -2000 -type f 2>/dev/null'
    docker scan IMAGE || trivy image IMAGE

应看到：``find`` 列出 setuid 与 setgid 文件；构建阶段应把它们清掉，例如 ``RUN find / -perm +6000 -type f -exec chmod a-s {} \; || true``。扫描结果按 ``CRITICAL``、``HIGH`` 排序，优先修有公开 PoC 的项。

验证与判读
----------------------------------------
逐项对照 ``docker inspect``，五个字段就是验收清单：

::

    docker inspect CONTAINER --format '{{.HostConfig.Privileged}} {{.HostConfig.ReadonlyRootfs}} {{.HostConfig.CapDrop}} {{.HostConfig.SecurityOpt}} {{.HostConfig.Memory}}'

- ``Privileged`` 必须为 ``false``，为 ``true`` 时上面所有加固都失效。
- ``ReadonlyRootfs`` 为 ``true`` 才算只读，仅靠应用层不写文件不算。
- ``CapDrop`` 含 ``ALL`` 再按需 ``CapAdd``，比逐项删除可审计。
- ``SecurityOpt`` 里应有 ``no-new-privileges`` 与 seccomp 或 apparmor profile。
- ``Memory`` 非 0，且与 ``docker stats`` 显示的上限一致。

失败时先查三件事：容器是否以 root 启动（``docker exec id``）、镜像里是否有 setuid 二进制、守护进程是否开了 ``--privileged`` 或未限制的 socket 访问。

常见坑
----------------------------------------
- 只做 ``--user`` 不改文件属主：应用写日志失败就退回 root，整改被回滚。
- 以为 ``--cap-drop=ALL`` 一定安全：容器仍可写 ``/proc/sys`` 的部分项，需要配合只读挂载与 ``--security-opt``。
- 用 ``--tmpfs`` 却给了 ``exec``：临时目录里落地的二进制可被执行，等于开了一个可写可执行的口子。
- 镜像里保留包管理器与编译器：被拿下后可以直接在容器内编译提权工具。
- 只在构建机加固、线上仍用 ``latest``：镜像漂移让所有加固结论失效，必须按 digest 固定。

练习
----------------------------------------
- 用 ``capsh --print`` 对比默认容器与 ``--cap-drop=ALL`` 容器，写出业务确实需要的最小能力集。
- 起一个只读根文件系统容器，让日志写到 ``--tmpfs /tmp``，并解释为什么不用 ``-v /tmp:/tmp``。
- 给容器加 ``--pids-limit=50``，用 ``sh -c 'yes > /dev/null &'`` 造 fork 压力，观察被拒时的现象。
- 组合题：在 ``--read-only``、``--network none``、``--cap-drop=ALL``、``--user 1000`` 四个条件同时成立时，设计一条仍然可行的影响路径，并据此补一条防御。

小结
----------------------------------------
加固就是把默认权限逐项收回：身份、能力、系统调用、资源、文件与网络；验收不看文档看 ``docker inspect`` 的五个字段。

参考链接
----------------------------------------
- `Docker 官方安全文档 <https://docs.docker.com/engine/security/>`_
- `CIS Docker Benchmark <https://www.cisecurity.org/benchmark/docker>`_
- `docker-bench-security <https://github.com/docker/docker-bench-security>`_
- `NIST SP 800-190 容器安全指南 <https://csrc.nist.gov/pubs/sp/800/190/final>`_