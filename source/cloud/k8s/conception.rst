Kubernetes 架构与核心对象
========================================

本节导学
----------------------------------------
学完本节能说清控制面与数据面各组件负责什么，能读懂一个 Pod、一个 Service 背后的对象关系，并用 kubectl 现场验证。前置知识是容器与镜像（见 ``docker/basic`` 与 ``docker/image``）。工作中这条对象链决定了攻击面：拿到 Token 能做什么、Pod 被删后为什么自动重建、Service 的 ClusterIP 为什么不通，答案都在对象关系里。

概念与类比
----------------------------------------
Kubernetes 在希腊语里意为"舵手"或"驾驶员"，与 Docker 对应，常简称为 K8s。它由 Google 的 Borg 演化而来，是用于自动部署、扩展和管理容器的开源系统。

类比：Kubernetes 像一家物流公司。控制面是调度中心，负责决定哪个包裹上哪辆车；数据面是司机与货车，真正把货送到；etcd 是总台账，其余组件都是"照台账干活"的执行者。

因果链：容器只能管单机 → 多机需要有人决定"放哪、起几个、挂了怎么办" → 于是拆成"声明期望状态"与"不断向期望状态收敛"两半 → 控制面存期望、数据面做收敛，这也是所有排查思路的起点：先问期望状态对不对，再问收敛卡在哪。

关键对象与组件
----------------------------------------
控制面（Master）的核心组件：

- API Server：唯一入口，所有读写都要过它，鉴权、准入控制、审计都在这里。
- Controller-Manager：一组控制器的集合，负责让实际状态向期望状态收敛。
- Scheduler：决定新 Pod 落到哪个节点，看资源、亲和性与污点。
- etcd：集群唯一的持久化状态存储，拿到 etcd 基本等于拿到集群。

数据面（Worker Node）由三部分组成：

- Kubelet：节点上的"工头"，接收 Pod 定义，调用容器运行时起容器，并上报状态。
- Kube-Proxy：维护 Service 到 Pod 的转发规则，实现 ClusterIP 的访问。
- 容器运行时：真正跑容器的那一层，通过 CRI 对接，常见是 containerd 或 CRI-O。

核心对象，按"谁管谁"记：

- Pod：基本调度单元，一般包含一个或多个容器。每个 Pod 被分配一个集群内唯一的 IP 地址，使应用可以使用同一端口；Pod 可以定义卷（本地目录或网络磁盘）并暴露给其中的容器；Pod 可以通过 API 手动管理，也可以委托给控制器自动管理。
- Service：为一组具有相同功能的容器应用提供统一入口地址，本质是一组协同工作的 Pod 加一条转发规则。
- Deployment 与 StatefulSet：控制 Pod 的数量与版本，负责重建与滚动更新。
- Namespace：逻辑隔离边界，也是 RBAC 的作用域。
- ServiceAccount 与 Secret：Pod 的身份与凭据，Token 默认挂载进容器。
- Ingress：七层入口，把域名与路径映射到 Service。

分步实操
----------------------------------------
Step 1：确认集群与节点
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    kubectl version --output=json
    kubectl get nodes -o wide
    kubectl describe node NODE_NAME | grep -i -E 'container-runtime|taint|capacity'

应看到：节点状态 ``Ready``，``Container Runtime Version`` 形如 ``containerd://1.7.x``；``Capacity`` 里列出 CPU 与内存。节点为 ``NotReady`` 时先看 kubelet 状态与运行时，而不是查 Pod。

Step 2：看对象与它们的关系
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    kubectl get pods -n NAMESPACE -o wide
    kubectl get deploy,rs,svc,endpoints -n NAMESPACE
    kubectl describe pod POD -n NAMESPACE | tail -20

应看到：``deploy`` 下面挂 ``rs``，``rs`` 下面挂 ``pods``；``endpoints`` 里列出被选中 Pod 的 IP 与端口。``endpoints`` 为空是 Service 不通的第一嫌疑，说明标签选择器没匹配上。

Step 3：读一个 Pod 的完整定义
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    kubectl get pod POD -n NAMESPACE -o yaml | grep -n -A6 -E 'securityContext|serviceAccountName|volumes:'
    kubectl exec -n NAMESPACE POD -- cat /var/run/secrets/kubernetes.io/serviceaccount/token | head -c 40

应看到：``securityContext`` 里有 ``privileged``、``runAsUser``、``allowPrivilegeEscalation`` 等字段；Token 存在说明 Pod 带了集群身份。这两处是容器内横向到 API Server 的常见跳板。

Step 4：验证权限边界
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    kubectl auth can-i --list -n NAMESPACE
    kubectl auth can-i create pods -n NAMESPACE
    kubectl get sa -n NAMESPACE

应看到：``can-i --list`` 列出当前身份在各资源上的动作；出现 ``*.*`` 或 ``create pods`` 为 ``yes`` 时，说明可以起 Pod 挂宿主目录，权限等价于节点 root。

Step 5：确认入口链路
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    kubectl get svc -n NAMESPACE -o wide
    kubectl get ingress -n NAMESPACE
    kubectl get endpointslices -n NAMESPACE

应看到：``svc`` 的 ``CLUSTER-IP`` 与 ``PORT(S)``；``ingress`` 的 ``ADDRESS`` 非空才说明入口控制器已接管。链路是 域名 → Ingress → Service → Endpoint → Pod，断在哪一段，现象不同。

Step 6：验证服务发现与出网
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    kubectl exec -n NAMESPACE POD -- cat /etc/resolv.conf
    kubectl get svc -n kube-system kube-dns
    kubectl exec -n NAMESPACE POD -- curl -s -m 3 -o /dev/null -w '%{http_code}\n' http://example.com

应看到：``resolv.conf`` 的 ``nameserver`` 是 kube-dns 的 ClusterIP；``curl`` 对 example.com 返回 ``200`` 说明 DNS 与出网都通，返回 ``000`` 说明网络策略或出网网关拦住了。

判读
----------------------------------------
- ``kubectl get pods`` 的 ``STATUS`` 为 ``CrashLoopBackOff``：容器反复退出，看 ``logs --previous`` 与 ``describe`` 的退出码。
- ``Pending``：调度不成功，看 ``describe pod`` 的 ``Events`` 里是资源不足、污点还是亲和性冲突。
- ``Running`` 但 Service 不通：先看 ``endpoints``，再看 ``readinessProbe`` 是否通过。
- ``describe`` 里 ``Events`` 出现 ``FailedMount``：卷或 Secret 不存在，Pod 起不来与镜像无关。

常见坑
----------------------------------------
- 把 Pod 当虚拟机的替代品：Pod 是一次性调度单元，进程退出即重建，状态要放卷里。
- 忽略 ``serviceAccountName`` 与 RBAC：默认 ServiceAccount 也可能被绑了过宽的角色。
- 在 ``default`` 命名空间排障却查错 Namespace：``kubectl`` 不带 ``-n`` 只看当前上下文。
- 认为 ``ClusterIP`` 从外部可访问：它只在集群内可达，外部访问需要 NodePort、LoadBalancer 或 Ingress。
- 直接用 ``kubectl delete pod`` 修故障：控制器会重建同名新 Pod，症状复现，先看控制器与探针配置。

小结
----------------------------------------
控制面存期望、数据面做收敛；对象链是 Deployment → ReplicaSet → Pod → Endpoint ← Service。排查顺序是期望状态、事件、端点、权限。

参考链接
----------------------------------------
- `Kubernetes 官方文档 <https://kubernetes.io/docs/home/>`_
- `Kubernetes 组件说明 <https://kubernetes.io/docs/concepts/overview/components/>`_
- `Kubernetes Pod 文档 <https://kubernetes.io/docs/concepts/workloads/pods/>`_
- `Kubernetes Service 与网络 <https://kubernetes.io/docs/concepts/services-networking/service/>`_
