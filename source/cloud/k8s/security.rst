安全
========================================

本节导学
----------------------------------------
这一节讲防守侧：同一个集群，怎样把"能做什么"收敛到业务真正需要的范围。学完你能按管理面、节点、工作负载、网络、数据、供应链六层各写出一条可落地的配置，并用 kube-bench 与 kubescape 跑出一份可以交给运维的基线报告。

前置知识是 ``attack`` 一篇里的提权路径与逃逸条件——不知道攻击从哪进来，就判断不出该在哪一层拦。本节在真实工作中对应集群上线前的安全评审与季度基线复核。

原理
----------------------------------------
集群的安全目标可以一句话概括：让每个组件只能做它该做的事，并让越界行为留下记录。之所以必须分层，是因为这六层的失效方式互不重叠——管理面被绕过时准入策略完全不起作用，网络被放开时工作负载加固也挡不住横向，数据没加密时读到一个 Secret 就等于读到明文。

类比是写字楼：管理面是大门的门禁系统，节点是每层的配电间，工作负载是每间办公室的门锁，网络是走廊的分区门，数据是保险柜，供应链是进货渠道。只换办公桌的锁（工作负载加固）而配电间不锁（节点不加固），一次进入就能绕过全部。

安全目标与常见问题
----------------------------------------
原始安全目标保留如下，括号里标出它落在哪一层：

- 保证容器与宿主机隔离（工作负载层与节点层）
- 限制容器给基础设施与其他容器带来的干扰（网络层与工作负载层）
- 最小权限原则（管理面的 RBAC 与工作负载的 ServiceAccount）
- 明确组件边界划分（管理面与节点层）
- 划分普通用户和管理员的角色，必要时才授予管理员权限（管理面）
- 允许持有 Secret 数据的应用在集群中运行（数据层）

常见问题按出现频率排序：API Server 未授权访问、``$HOME/.kube/config`` 泄露、Pod 内权限提升、集群级权限提升、容器逃逸、拒绝服务。前两项是"门没关"，中间三项是"门开了能走多远"，最后一项是"把楼挤塌"。

分类与判断
----------------------------------------
分层不看组件清单，看"这一层被突破后攻击者立刻得到什么"，据此判断该层是否已经及格：

- 管理面：拿到一个低权限身份后能否读 Secret 或建 Pod。判据是 ``kubectl auth can-i --list`` 里有没有写动作。
- 节点：能否在容器内看到宿主进程、设备或 kubelet 接口。判据是 ``ls /var/run/docker.sock`` 与 ``ps aux`` 的输出范围。
- 工作负载：Pod 是否以 root 运行、是否可提权、根文件系统是否可写。判据是 ``securityContext`` 五个字段。
- 网络：默认是否拒绝、Pod 能否直连元数据地址。判据是新起一个 Pod 后 ``curl`` 内网与 ``169.254.169.254`` 的结果。
- 数据：Secret 是否加密存储、令牌是否自动挂载。判据是 etcd 里能否直接读到明文，``automountServiceAccountToken`` 是否为 false。
- 供应链：镜像是否有签名、是否固定 digest、准入是否验签。判据是推一个未签名镜像能否被调度。

前置知识速查
----------------------------------------
- 查 RBAC：``kubectl auth can-i --list --as=system:serviceaccount:NS:SA``，可代任意身份看权限。
- 查 Pod 安全上下文：``kubectl get pod POD -o jsonpath='{.spec.securityContext}{.spec.containers[*].securityContext}'``。
- 查安全级别与准入：``kubectl get ns NS -o jsonpath='{.metadata.labels}'`` 看 ``pod-security.kubernetes.io/enforce``；``kubectl get validatingwebhookconfiguration`` 看策略。

环境准备
----------------------------------------
基线与配置实验都在本地集群做，kind 起一个单节点就够。

::

    kind create cluster --name sec
    kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml
    kubectl logs job/kube-bench | head -40      # CIS 基线，kind 用 job 方式跑在节点上
    kubescape scan framework nsa --submit=false # 框架化扫描，输出控制项与风险分

应看到：``kube-bench`` 输出 ``[PASS]`` / ``[FAIL]`` 分节，``kubescape`` 输出一张控制项表格与总分。两者都不是"装完就安全"，它们的价值在于把每条 FAIL 对到下面六层里的具体配置。

分步实操：分层控制
----------------------------------------
第一步：管理面
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
控制点全在 API Server 的启动参数与 RBAC 上，改完必须重启控制面组件。

::

    # kube-apiserver 关键参数
    --anonymous-auth=false
    --authorization-mode=Node,RBAC
    --audit-policy-file=/etc/kubernetes/audit.yaml
    --encryption-provider-config=/etc/kubernetes/enc.yaml
    --tls-cipher-suites=TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256

RBAC 侧只做两件事：按命名空间授权、禁掉高危动词。把 ``secrets get``、``pods create``、``pods/exec``、``impersonate``、``bind``、``escalate``、``nodes/proxy`` 列成白名单审批项，其余一律不给。etcd 启用双向 TLS、只监听内网。

第二步：节点
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
节点层的三件事：kubelet 认证、运行时 socket 权限、宿主补丁。

::

    # /var/lib/kubelet/config.yaml
    authentication:
      anonymous: {enabled: false}
      webhook: {enabled: true}
      x509: {clientCAFile: /etc/kubernetes/pki/ca.crt}
    authorization: {mode: Webhook}
    readOnlyPort: 0
    protectKernelDefaults: true
    rotateCertificates: true

运行时 socket 设成 ``660`` 且只给 root 与运行时组，业务 Pod 永不挂载；``readOnlyPort: 0`` 关掉 10255 只读口；内核与运行时按月度补丁。

第三步：工作负载
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
这一层用 Pod 安全上下文表达，是最容易落地也最容易漏的一层。

::

    securityContext:
      runAsNonRoot: true
      runAsUser: 10001
      seccompProfile: {type: RuntimeDefault}
    containers:
    - name: app
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: {drop: ["ALL"]}
      resources:
        limits: {cpu: "500m", memory: "512Mi"}

再在命名空间上打标签启用 Pod Security Admission：``pod-security.kubernetes.io/enforce: restricted``。需要特权的工作负载单独放一个命名空间并走审批，不要在主命名空间开例外。

第四步：网络
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
默认拒绝，再按业务放行；出口必须单独控制，因为元数据与外联都走出方向。

::

    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata: {name: default-deny, namespace: app}
    spec:
      podSelector: {}
      policyTypes: ["Ingress", "Egress"]

放行时按"命名空间加标签加端口"三元组收紧；出口额外拒绝 ``169.254.169.254/32`` 与云厂商内网段，阻断从 Pod 直接拿实例凭据。Ingress 统一收口做 TLS 终结、认证与限流。

第五步：数据
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Secret 默认只是 base64，两件事必须做：etcd 静态加密与读取收敛。

::

    apiVersion: apiserver.config.k8s.io/v1     # EncryptionConfiguration
    kind: EncryptionConfiguration
    resources:
    - resources: ["secrets"]
      providers:
      - aescbc: {keys: [{name: key1, secret: BASE64_KEY}]}
      - identity: {}

ServiceAccount 侧设 ``automountServiceAccountToken: false``，按需在单个工作负载上开启；敏感配置优先走外部密钥管理（Vault、云 KMS），容器内不下发长期 AccessKey。读 Secret 的动作必须进审计告警，这是提权链上最常见的一步。

第六步：供应链
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
目标只有一个：调度器只接受"来源可查、内容未被改"的镜像。

::

    cosign sign --key cosign.key REGISTRY/app@sha256:DIGEST      # 签名
    cosign verify --key cosign.pub REGISTRY/app@sha256:DIGEST    # 验签
    syft REGISTRY/app@sha256:DIGEST -o spdx-json > sbom.json     # 出 SBOM

准入侧用 Kyverno 或 OPA 要求"镜像必须带 digest、验签通过、禁止 latest"，并把签名公钥固定在策略里。

基线检查
----------------------------------------
自动化只做两件事：定期跑、把结果对到人。三条命令覆盖大部分场景：

::

    kube-bench run --targets=master,node            # CIS 基线，按节点跑最准
    kubescape scan framework nsa --submit=false     # NSA/CISA 框架，看控制项
    trivy k8s --report summary cluster              # 镜像与配置漏洞汇总

应看到：``kube-bench`` 每条检查给出编号（如 ``1.2.1``）与修复建议；``kubescape`` 输出控制项通过率；``trivy`` 输出集群范围内的高危项清单。判读要点是把编号对到六层——对不上层的 FAIL 往往是被裁掉的检查项，需要人工确认。

验证与判读
----------------------------------------
加固是否生效，用四个"应该失败"的动作验证，比读配置可靠：用低权限身份 ``kubectl get secrets`` 应返回 403 而不是空列表；建一个 ``privileged: true`` 的 Pod 应被准入拒绝且报错里能看到策略名；新起一个 Pod 内 ``curl 169.254.169.254`` 应超时；推一个未签名镜像并部署，应卡在准入而不是被调度。任一条仍然成功，先查三件事：策略是否绑定到了这个命名空间（看 ``kubectl get ns -o yaml`` 的标签）；是否有更宽的 ClusterRoleBinding 覆盖了你的收紧；改动是否生效（kubelet 与 API Server 都要重启或重载配置）。

常见坑
----------------------------------------
- 只改工作负载不改管理面：Pod 加固了，但一个 ``cluster-admin`` 的 ServiceAccount 还在到处跑。
- 用 PSA ``baseline`` 就以为安全：``baseline`` 允许很多危险配置，生产要用 ``restricted``。
- NetworkPolicy 只做入向：出向不控，元数据与反连照样通。
- 加密配置改了但没重写存量 Secret：旧对象仍是明文，需要 ``kubectl get secrets -A -o json | kubectl replace -f -`` 触发重写。
- 基线跑一次就归档：集群每周都在变，基线要进流水线定期跑。

练习
----------------------------------------
1. 用 ``kubectl auth can-i --list --as=`` 逐个检查三个命名空间的默认 ServiceAccount，列出越权项。
2. 在 ``restricted`` 命名空间部署一个需要写 ``/tmp`` 的应用，用 ``emptyDir`` 解决并说明为什么不能关 ``readOnlyRootFilesystem``。
3. 写一条 NetworkPolicy，允许 ``app`` 访问 ``db`` 的 ``5432``，其余全部拒绝，并验证生效。
4. 组合题：给出"允许特权 Pod 但只在一个隔离命名空间"的完整方案，说明准入策略、网络策略与审计三处如何配合。

小结
----------------------------------------
集群加固按六层推进，每层问一句"这层被突破后攻击者立刻得到什么"。判据是可执行的四个"应该失败"。动作是把配置写进代码，用 kube-bench 与 kubescape 定期回归。

具体攻击路径与逃逸手法见 ``attack`` 一篇；检测侧的事件与告警设计见 ``defense/detection``。

参考链接
----------------------------------------
- `Kubernetes Security <https://kubernetes.io/docs/concepts/security/>`_
- `Pod Security Standards <https://kubernetes.io/docs/concepts/security/pod-security-standards/>`_
- `CIS Kubernetes Benchmark <https://www.cisecurity.org/benchmark/kubernetes>`_
- `kubescape <https://github.com/kubescape/kubescape>`_
