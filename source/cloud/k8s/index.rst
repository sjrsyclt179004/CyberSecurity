Kubernetes 编排与安全
========================================

本章解决一个问题：当容器从单机变成集群，谁在替你做决定，以及这些决定里哪些可以被人利用。Kubernetes 把"期望状态"写进 etcd，让控制器不断收敛，这套设计带来了自愈与弹性，也带来了新的攻击面：API Server 的鉴权、kubelet 的未授权接口、ServiceAccount Token 的滥用、以及 Pod 安全配置的宽松。学完本章，你能读懂一个集群的对象关系，并判断某条权限是否等价于节点 root。

学习目标
----------------------------------------
- 能画出控制面与数据面的组件关系，并说明每个组件的职责与对应端口。
- 能解释 Pod、Service、Deployment、Endpoint 的对象链，并用 kubectl 验证链路断点。
- 能用 ``kubectl auth can-i --list`` 判断当前身份的真实权限，并指出危险动作。
- 能识别 Pod 配置中的高危项：特权模式、hostPath、host 网络、Token 自动挂载。
- 能按基线清单检查一个集群的配置，并给出整改顺序。

知识地图
----------------------------------------
概念类，先建立模型：

- ``conception``：架构组件与核心对象，全章基础。

攻击与防御类，理解失效点：

- ``attack``：集群内的常见攻击路径与逃逸思路，见该页。
- ``security``：鉴权、准入、网络策略与运行时防护，见该页。

速查：

- ``ref``：靶场、加固指引与官方文档入口。

实战任务
----------------------------------------
- 集群体检：对给定集群执行节点、组件与版本核查 → 验收标准是列出运行时类型、版本与不满足基线的条目。
- 权限测绘：以 Pod 内 Token 身份执行 ``auth can-i --list`` → 验收标准是给出"能否起 Pod、能否读 Secret、能否 exec"三项结论。
- 配置审计：导出一个 Namespace 下全部 Pod 的 ``securityContext`` → 验收标准是标出特权、hostPath、host 网络三类高危项。
- 链路排查：构造一个 Service 无后端的场景并修复 → 验收标准是用 ``endpoints`` 与标签选择器解释原因。
- 端口面核查：确认 API Server 与 kubelet 的暴露范围 → 验收标准是给出 6443 与 10250 的可达性结论与加固建议。
- 准入验证：为某 Namespace 加上禁止特权 Pod 的策略并尝试创建 → 验收标准是创建被拒且事件里能看到策略来源。
- 网络策略：为业务 Namespace 写默认拒绝入站 → 验收标准是跨 Namespace 访问失败而 Namespace 内访问正常。
- 凭据盘点：列出集群内全部 Secret 与挂载它们的 Pod → 验收标准是标出哪些 Pod 本不需要读取 Secret。
- 运行时核查：在节点上确认容器运行时与 CRI 配置 → 验收标准是给出运行时类型与是否启用强隔离的结论。

配套靶场
----------------------------------------
- Kubernetes Goat：内置多个集群攻击场景，适合从 Pod 内向外验证权限。
- kind 或 minikube：本地单节点集群，用于复现对象关系与准入策略。
- kube-bench：按 CIS Kubernetes Benchmark 做配置检查。
- 云厂商托管集群的免费额度：验证托管环境下的 RBAC 与网络策略差异。

建议学习顺序
----------------------------------------
1. 读 ``conception``，用 kubectl 把节点、Pod、Service、Endpoint 各看一遍。
2. 读 ``attack``，理解从 Pod 到节点、从节点到集群的路径。
3. 读 ``security``，对照攻击路径逐条补防御。
4. 用 ``ref`` 里的靶场与基线工具做一次完整演练。

常见误区
----------------------------------------
- 认为托管集群不需要加固：平台管控制面，工作负载的 RBAC、网络策略与 Pod 配置仍由用户负责。
- 把 ``kubectl`` 权限当成只读：只要能 ``create pods``，就能挂载宿主目录拿到节点权限。
- 忽略 ServiceAccount 的自动挂载：一个不需要访问 API 的 Pod 也带着 Token，等于多发了一把钥匙。
- 认为网络策略默认生效：多数 CNI 未配策略时是全通，必须显式写默认拒绝。
- 把审计日志当可选：没有 API Server 审计，集群内的越权操作事后无法复盘。
- 认为 Token 会自动过期就安全：默认挂载的 Token 在 Pod 生命周期内一直有效，配合弱 RBAC 等于长期后门。

学习检查点
----------------------------------------
做完本章按这三条自检，任何一条答不上就回到对应页面重读：

- 说清执行 ``kubectl apply`` 之后请求经过哪些组件、状态最终写到哪里。
- 说清 Pod 内 Token 能做什么，取决于哪三样东西：RBAC 绑定、Token 是否挂载、Token 有效期。
- 说清 ``FailedMount`` 与 ``CrashLoopBackOff`` 的排查顺序差别，各自先看哪个字段。

环境预热
----------------------------------------
动手前确认 kubectl 与集群可用，这一组命令在全部实操页都会用到：
::

    kubectl config current-context
    kubectl get nodes -o wide
    kubectl auth can-i --list -n NAMESPACE

应看到：上下文名与集群名一致；节点为 ``Ready``；``can-i`` 列出当前身份在各资源上的动作，出现 ``*.*`` 就是高危信号。

参考链接
----------------------------------------
- `Kubernetes 官方文档 <https://kubernetes.io/docs/home/>`_
- `CIS Kubernetes Benchmark <https://www.cisecurity.org/benchmark/kubernetes>`_
- `kube-bench <https://github.com/aquasecurity/kube-bench>`_

本章内容
----------------------------------------
.. toctree::
   :maxdepth: 2
   :caption: 内容索引:

   conception
   attack
   security
   ref
