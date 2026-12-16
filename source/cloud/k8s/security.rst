安全
========================================
集群安全性考虑几个目标：

- 保证容器与宿主机隔离
- 限制容器给基础设施/其他容器带来的干扰
- 最小权限原则
- 明确组件边界划分
- 划分普通用户和管理员的角色
- 必要时将管理员权限赋予用户
- 允许拥有Secret数据的应用在集群中运行

常见安全问题
----------------------------------------
- K8s API Server未授权访问
- k8s 配置文件泄露 ``$HOME/.kube/config``
- 权限提升
    - Pod 内权限提升
    - K8s 权限提升
- 容器逃逸
- 拒绝服务

具体的攻击路径与逃逸手法见 :doc:`attack` 一章，这里重点说明防守侧的分层模型与控制项。

分层安全模型
----------------------------------------
集群安全可以按“从外到内”的层次拆解，每一层都要有独立的控制手段，避免单点失效：

- 集群管理面：API Server 的认证与授权、etcd 的访问控制、控制面组件的凭据
- 节点：操作系统补丁、kubelet 认证、容器运行时配置、主机防火墙
- 工作负载：ServiceAccount 权限、安全上下文、镜像来源
- 网络：命名空间隔离、NetworkPolicy、入口与出口流量
- 数据：Secret 与 ConfigMap 的管理、加密存储、访问审计
- 供应链：镜像签名、准入校验、依赖与制品完整性

认证与授权
----------------------------------------
- 关闭匿名认证（``--anonymous-auth=false``）
- 启用 Node 授权模式，避免 kubelet 以过高权限访问 API
- 用 RBAC 精确授权：按命名空间、按资源、按动词最小化，避免 ``cluster-admin`` 泛滥
- 定期用 ``kubectl auth can-i --list``、``rakkess``、``kubectl-who-can`` 复核权限
- 限制 ``impersonate``、``bind``、``escalate``、``secrets get``、``pods/exec`` 这类高危动词
- 服务账号令牌按需挂载（``automountServiceAccountToken: false``），优先使用带 audience 与过期时间的投影令牌

准入控制
----------------------------------------
- 启用 Pod Security Admission，生产命名空间使用 ``restricted`` 级别
- 或用 OPA Gatekeeper / Kyverno 实现策略：禁止 ``privileged``、禁止 ``hostPath``、限制 capability、要求资源限制、要求镜像来自可信仓库
- 拒绝 ``latest`` 标签，要求镜像 digest
- 对特权命名空间、特权工作负载单独审批

运行时加固
----------------------------------------
- 只读根文件系统（``readOnlyRootFilesystem: true``）
- 丢弃全部 capability（``drop: ["ALL"]``）后按需添加
- 禁止提权（``allowPrivilegeEscalation: false``）
- 使用 seccomp 与 AppArmor / SELinux 配置
- 不以 root 运行（``runAsNonRoot: true``）
- 业务 Pod 不挂载 ``/var/run/docker.sock``、``/run/containerd/containerd.sock`` 与宿主机敏感目录
- 通过 ``hostPID`` / ``hostNetwork`` 的 Pod 需要单独评审

网络
----------------------------------------
- 默认拒绝的 NetworkPolicy，按业务需要放行
- 控制平面与节点组件不对业务网段暴露
- 限制 Pod 出口，阻断对云元数据的直接访问（配合 IMDSv2 与 hop limit）
- Ingress 统一收口，做 TLS 终结、认证与限流
- 服务网格可用于 mTLS 与细粒度授权，但会增加运维复杂度

密钥与配置
----------------------------------------
- Secret 默认只是 base64，需要开启 etcd 静态加密（EncryptionConfiguration）并限制读取权限
- 敏感配置优先使用外部密钥管理（Vault、云 KMS），而不是直接放在 Secret 中
- 审计谁读取了 Secret：这是提权链上最常见的一步
- 定期轮换长期凭据，容器内不下发云厂商长期 AccessKey

审计与检测
----------------------------------------
- 开启审计日志（``--audit-policy-file``），记录 ``exec``、``create pods``、``get secrets``、``impersonate``、``delete`` 等操作
- 集中收集 kubelet、容器运行时、CNI 与 Ingress 日志
- 用 Falco / Tetragon 一类基于 eBPF 的运行时检测覆盖：容器内起 shell、写入敏感路径、加载内核模块、异常外联
- 基线检查：``kube-bench`` 跑 CIS 基线，``kubescape``、``trivy`` 覆盖配置与镜像漏洞
- 告警关注：特权 Pod 创建、RBAC 变更、Webhook 变更、镜像来自非可信仓库

加固清单
----------------------------------------
- API Server 关闭匿名访问，强制 TLS，限制来源网段
- kubelet 开启认证授权，关闭只读端口
- etcd 启用双向 TLS，网络隔离
- 所有命名空间应用 Pod Security 标准
- 默认 ServiceAccount 不自动挂载令牌
- 关键命名空间启用默认拒绝的网络策略
- 镜像签名与准入校验落地
- 审计日志开启并外送
- 定期做权限复核与配置基线扫描

参考链接
----------------------------------------
- `Kubernetes Security <https://kubernetes.io/docs/concepts/security/>`_
- `Pod Security Standards <https://kubernetes.io/docs/concepts/security/pod-security-standards/>`_
- `CIS Kubernetes Benchmark <https://www.cisecurity.org/benchmark/kubernetes>`_
- `Falco <https://falco.org/>`_