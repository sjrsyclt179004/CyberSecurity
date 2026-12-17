容器标准 OCI 与 CRI
========================================

本节导学
----------------------------------------
学完本节能分清"镜像格式标准"与"运行时标准"各自约束了什么，能在不启动容器的前提下把镜像拆开看结构，并判断某个集群实际用的是 Docker、containerd 还是 CRI-O。前置知识是镜像与容器的关系，见 ``docker/image``。工作中这条标准决定三件事：镜像能否跨平台运行、漏洞扫描器读到的是什么、提权时接管的是哪个进程。

概念与类比
----------------------------------------
OCI 是容器世界的集装箱标准：规定箱子的尺寸与吊装接口，不管船是谁家的。有了它，Docker 构建的镜像可以被 containerd、CRI-O、Podman 运行，扫描器也能按同一套结构读出每一层里装了什么。

因果链：容器不标准化 → 每个引擎自带格式 → 集群无法替换运行时 → 于是拆成三份规范，镜像怎么存、镜像怎么发、容器怎么跑。

三份规范的分工要记牢，排查时先问"问题出在哪一段"：镜像层坏了看 image-spec，拉取失败看 distribution-spec，容器起不来、权限不对看 runtime-spec。

关键对象与组件
----------------------------------------
- runtime-spec：定义 bundle 结构与容器生命周期，bundle 就是 ``config.json`` 加一个 rootfs。
- image-spec：定义 manifest、config、layer 三层结构，镜像由内容寻址的 blob 组成。
- distribution-spec：定义 registry 的 HTTP API，即 pull、push、manifest 三类接口。
- CRI（Container Runtime Interface）：Kubernetes 的容器运行时接口，kubelet 通过 gRPC 调用 CRI 实现，不再直接绑定 Docker。
- 运行时实现：runc 是 OCI runtime 的参考实现，用 namespace 与 cgroup 直接起进程；Kata Containers 为每个容器套一个轻量虚拟机做硬件隔离；gVisor 用用户态内核拦截 syscall；CRI-O 与 containerd 是集群侧常见实现；Docker 早期自带一套，1.24 之后 dockershim 被移除。
- 构建侧：buildkit 是从 ``docker build`` 拆分出来的独立构建器，镜像内容寻址与缓存复用都由它落地。

分类与判断
----------------------------------------
按隔离强度分三类，判据是"谁能看到宿主机内核"：

- 共享内核运行时（runc、containerd 默认）：容器内 ``uname -r`` 与宿主一致，有内核漏洞即逃逸。
- 用户态内核（gVisor）：syscall 被拦截转发，容器内看到的不是真实内核结构，逃逸面在内核实现本身。
- 虚拟机级（Kata、Firecracker）：每个容器一套 guest 内核，``uname -r`` 与宿主不同，代价是启动慢、内存开销大。

按镜像格式分两类：Docker schema v2 与 OCI image manifest。判据是 ``docker save`` 出来的 tar 里有没有 ``manifest.json``，有就是兼容布局，只有 ``index.json`` 与 ``blobs`` 就是 OCI 布局。

观察命令
----------------------------------------
::

    # 集群真正使用的运行时
    kubectl get nodes -o wide
    kubectl describe node NODE_NAME | grep -i -E 'container-runtime|runtime version'
    crictl info | grep -i runtimeType

    # 不启动容器，直接拆镜像
    docker image inspect IMAGE --format '{{.RootFS.Layers}}'
    docker save IMAGE -o IMAGE.tar
    tar -tf IMAGE.tar
    tar -xOf IMAGE.tar manifest.json

    # registry 侧看清单（只读，不落地）
    skopeo inspect docker://IMAGE --raw | head -c 400

应看到：前三条命令给出的运行时一致，以 ``crictl info`` 为准；``docker save`` 之后能解出清单文件；``skopeo`` 返回一段 JSON 而不是 401。

判读
----------------------------------------
- ``Container Runtime Version`` 形如 ``containerd://1.7.x`` 或 ``cri-o://1.29.x``；看到 ``docker://`` 说明集群版本较老。
- ``crictl info`` 走 CRI 端点，不受 dockerd 影响，是判断运行时的最直接证据。
- ``RootFS.Layers`` 是一串 sha256，条数就是层数；同一镜像在不同机器上摘要必须一致，不一致说明被重新打过包。
- ``docker save`` 的 tar 里应有 ``manifest.json``、``repositories`` 与若干 ``<id>/layer.tar``；OCI 布局则出现 ``index.json`` 与 ``blobs/sha256/``，此时不要再去翻 ``layer.tar``。
- ``skopeo inspect --raw`` 拿到的是 registry 里真实的 manifest，若其中 ``config.digest`` 与本地 ``docker image inspect`` 的 Id 不同，说明本地镜像被本地构建覆盖过。
- ``crictl images`` 与 ``docker images`` 结果不一致是正常的：前者读 CRI 的镜像仓库，后者读 dockerd 的仓库，两套存储不共享。
- ``ctr -n k8s.io images ls`` 能列出 containerd 的 ``k8s.io`` 命名空间，集群拉过的镜像基本都在这里，可作为落地取证点。

常见坑
----------------------------------------
- 把"OCI 镜像"与"Docker 镜像"混为一谈：旧 schema v1 需要转换，registry 里两种格式可以共存。
- 认为有 runc 就安全：runc 自身是逃逸重灾区，CVE-2019-5736 通过覆盖宿主 runc 二进制完成逃逸。
- 以为换了运行时镜像就要重打：OCI 镜像与运行时解耦，换运行时影响的是启动方式，不是镜像内容。
- 在 1.24 以上集群继续找 ``dockershim.sock``：路径已不存在，应查 ``/run/containerd/containerd.sock``。
- 用 ``docker save`` 的 tar 判断体积分布：它按层展开，看不到 registry 里压缩后的大小。
- 只看镜像不看 CRI 配置：``/etc/containerd/config.toml`` 里 runtime 类型被改成 Kata 或 runsc 时，行为与镜像完全无关。

小结
----------------------------------------
镜像按 image-spec 存、按 distribution-spec 发、按 runtime-spec 跑；CRI 把编排与运行时解耦，判运行时看 crictl，判镜像结构看 manifest 与层摘要。

参考链接
----------------------------------------
- `OCI Runtime Specification <https://github.com/opencontainers/runtime-spec>`_
- `OCI Image Format <https://github.com/opencontainers/image-spec>`_
- `OCI Distribution Specification <https://github.com/opencontainers/distribution-spec>`_
- `Kubernetes CRI 介绍 <https://kubernetes.io/blog/2016/12/container-runtime-interface-cri-in-kubernetes/>`_
