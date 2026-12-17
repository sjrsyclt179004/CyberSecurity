容器环境识别
========================================

本节导学
----------------------------------------
学完本节能在一分钟内说清"我现在在谁的机器上"：物理机、虚拟机、普通容器、Kubernetes Pod、还是特权容器，并据此选择下一步动作。前置知识是 namespace 与 cgroup 的作用，见 ``docker/virtual``。真实工作中这一步决定权限边界：同样一个 root，在容器里和在宿主上能做的事情差一个数量级。

概念与类比
----------------------------------------
识别环境像进酒店先看门牌：门牌不是装饰，它决定了你能用哪把钥匙、能走哪条走廊。容器的"门牌"由一组痕迹组成，单个痕迹都可能伪造，组合起来才可靠。

因果链：容器是进程加命名空间 → 命名空间会在 ``/proc``、挂载表、网络接口上留下痕迹 → 运行时还会写标记文件（``/.dockerenv``）与挂 cgroup 路径 → 因此"看痕迹"就能反推环境。反过来，加固的一方要尽量消除这些痕迹，攻击方则要找全它们。

关键对象与组件
----------------------------------------
- 网络痕迹：Docker 默认桥接网段的 MAC 前缀是 ``02:42:ac:11:00:00`` 到 ``02:42:ac:11:ff:ff``，网段常为 ``172.17.0.0/16``。
- 文件痕迹：根目录下的 ``/.dockerenv``；Kubernetes 环境常见 ``/var/run/secrets/kubernetes.io/serviceaccount/``。
- 进程痕迹：``ps aux`` 里进程数量极少，pid 1 往往是应用本身而不是 init；Kubernetes 里 pid 1 可能是 ``/pause``。
- cgroup 痕迹：``/proc/1/cgroup`` 里出现 ``docker-``、``kubepods``、``libpod-`` 前缀；cgroup v2 下可能只剩 ``0::/``。
- 挂载痕迹：``mount`` 里出现 ``overlay``、``/var/lib/docker/``、``/var/lib/kubelet/``。
- 权限痕迹：``capsh --print`` 或 ``/proc/self/status`` 的 ``CapEff``；是否为特权容器、有没有挂载 Docker Socket。
- 宿主侧痕迹：``/var/run/docker.sock`` 存在、``2375`` 与 ``2376`` 端口开放，意味着守护进程可被外部或容器内触达。

观察命令
----------------------------------------
容器内先跑这一组，全部只读，不改状态：

::

    cat /.dockerenv; echo "---"
    cat /proc/1/cgroup
    cat /proc/1/comm
    ip -o link show | head
    mount | grep -E 'overlay|docker|kubelet'
    cat /proc/self/status | grep -i -E 'capeff|seccomp'
    ls -l /var/run/docker.sock /run/containerd/containerd.sock 2>/dev/null

宿主或跳板机上确认引擎与编排：

::

    docker version --format '{{.Server.Version}}'
    docker ps --format '{{.Names}}\t{{.Image}}\t{{.Ports}}'
    ss -lntp | grep -E ':2375|:2376|:10250'
    kubectl get pods -A -o wide

应看到：容器内那一组命令里，``/.dockerenv`` 与 cgroup 路径至少有一处命中；宿主那一组里 ``2375`` 通常无监听，``10250`` 是否出现取决于集群是否允许直连 kubelet。

判读
----------------------------------------
- 有 ``/.dockerenv`` 且 ``/proc/1/cgroup`` 带 ``docker-`` 前缀：普通 Docker 容器，root 是容器内 root。
- 只有 ``/proc/1/cgroup`` 的 ``kubepods`` 路径而没有 ``/.dockerenv``：Kubernetes Pod，运行时多半是 containerd。
- ``CapEff`` 接近全 1，且 ``mount`` 里见到宿主块设备或 ``/var/run/docker.sock``：特权容器或危险挂载，实际权限已接近宿主。
- ``ip -o link show`` 的 MAC 以 ``02:42:`` 开头，基本可判定 Docker 默认网络；用 macvlan 或 host 网络时不成立。
- ``ls -l /var/run/docker.sock`` 有结果且当前用户在 ``docker`` 组：等价于宿主 root，可直接 ``docker run -v /:/host`` 读取宿主文件系统。
- ``ss -lntp`` 见到 ``10250``：kubelet API 在监听，未授权时可用 ``/pods``、``/exec`` 接口直接进容器。

分类与判断
----------------------------------------
按"边界在哪"分四类，每类给一句判据：

- 裸金属：``systemd-detect-virt`` 返回 ``none``，``/proc/1/cgroup`` 是干净的 ``0::/``，无容器标记。
- 虚拟机：``systemd-detect-virt`` 返回 ``kvm``、``vmware``、``microsoft``，且无容器标记。
- 普通容器：共享宿主内核，``uname -r`` 与宿主一致，capability 被裁剪。
- 编排内 Pod：额外带 ServiceAccount Token 与集群 DNS，``kubectl`` 可用或 Token 可解出。

常见坑
----------------------------------------
- 只看 ``/.dockerenv``：distroless 或被打过清理脚本的镜像会删掉它，改用 cgroup 与挂载判断。
- 用 cgroup v1 的路径下结论：cgroup v2 下 ``/proc/1/cgroup`` 只有 ``0::/``，会误判成物理机。
- 认为 MAC 前缀可作铁证：MAC 可在启动时指定，也能被 macvlan 改写。
- 忽略 ``/proc/1/comm``：pid 1 是应用还是 ``/pause``，直接区分普通容器与 Pod。
- 在容器里找 ``systemctl`` 或 ``journalctl``：多数精简镜像没有 systemd，日志要走 ``docker logs`` 或节点上的日志目录。

小结
----------------------------------------
识别靠组合痕迹：文件、cgroup、挂载、网络、capability 五处交叉验证；判据落定后再谈提权与横向，否则容易在错误的边界上白费力气。

参考链接
----------------------------------------
- `Docker 官方文档：容器与镜像 <https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/>`_
- `Kubernetes 官方文档：Pod 生命周期 <https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/>`_
- `Linux capabilities 手册 <https://man7.org/linux/man-pages/man7/capabilities.7.html>`_
- `CIS Docker Benchmark <https://www.cisecurity.org/benchmark/docker>`_
