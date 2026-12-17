Kubernetes 速查清单
========================================

本节导学：什么时候查
----------------------------------------
搭靶场、找基线依据、核对某个集群配置项是否属于已知风险、或者要给报告补一条可引用来源的时候。条目按用途分组，每条一句用途；概念与命令的细节见 ``conception``，攻防细节见 ``attack`` 与 ``security``。

靶场与演练
----------------------------------------
- `Kubernetes Goat <https://katacoda.com/madhuakula/scenarios/kubernetes-goat>`_ ：面向集群攻击场景的交互式靶场入口，从 Pod 内向外验证权限时最省事。
- `Kubernetes Goat 项目仓库 <https://github.com/madhuakula/kubernetes-goat>`_ ：场景源码与部署脚本，可本地起一套完整环境。
- `kind <https://kind.sigs.k8s.io/>`_ ：用容器起本地集群，适合复现对象关系与准入策略。
- `minikube <https://minikube.sigs.k8s.io/docs/>`_ ：单节点集群，验证 kubelet 与网络插件行为最快。

基线与加固
----------------------------------------
- `kube-bench <https://github.com/aquasecurity/kube-bench>`_ ：按 CIS Kubernetes Benchmark 自动检查控制面与节点配置。
- `CIS Kubernetes Benchmark <https://www.cisecurity.org/benchmark/kubernetes>`_ ：条款编号的事实标准，整改清单按它编号最省沟通成本。
- `NSA/CISA Kubernetes Hardening Guidance <https://www.nsa.gov/News-Features/Feature-Stories/Article-View/Article/2716980/nsa-cisa-release-kubernetes-hardening-guidance/>`_ ：官方加固指引原文，Pod 安全、网络隔离与鉴权三部分最常被引用。
- `Kubernetes Hardening Guidance 中文整理 <https://github.com/rootsongjc/kubernetes-hardening-guidance>`_ ：同一份指引的中文梳理，便于快速对照条款。
- `Kubernetes Pod 安全标准 <https://kubernetes.io/docs/concepts/security/pod-security-standards/>`_ ：baseline 与 restricted 两档的具体判据。
- `Pod 与容器安全上下文 <https://kubernetes.io/docs/tasks/configure-pod-container/security-context/>`_ ：securityContext 各字段的写法与生效范围。

官方文档
----------------------------------------
- `Kubernetes 官方文档 <https://kubernetes.io/docs/home/>`_ ：对象定义与字段语义的最终依据。
- `Kubernetes 安全概览 <https://kubernetes.io/docs/concepts/security/>`_ ：云原生安全的四个层面，写报告开篇可直接引用。
- `Kubernetes 鉴权概览 <https://kubernetes.io/docs/reference/access-authn-authz/authorization/>`_ ：RBAC 与鉴权链路的权威说明，判断"这个身份能做什么"时先查这里。
- `RBAC 授权实践 <https://kubernetes.io/docs/reference/access-authn-authz/rbac/>`_ ：Role、ClusterRole 与绑定的写法和常见越权组合。
- `网络策略 <https://kubernetes.io/docs/concepts/services-networking/network-policies/>`_ ：默认拒绝与命名空间隔离的写法。
- `Kubernetes 审计日志 <https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/>`_ ：审计策略配置方法，越权复盘的前提。
- `etcd 文档 <https://etcd.io/docs/>`_ ：集群状态存储的备份、加密与访问控制，etcd 一失守集群即全失守。

检测与响应
----------------------------------------
- `Falco <https://falco.org/>`_ ：运行时行为检测，容器内起 shell、读敏感文件都能告警。
- `Trivy <https://github.com/aquasecurity/trivy>`_ ：镜像与集群配置扫描，一条命令出漏洞与错配清单。
- `kubelet 配置与认证 <https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/>`_ ：10250 端口与匿名认证开关的准确含义，未授权访问排查必查。
- `Falco 规则库 <https://github.com/falcosecurity/rules>`_ ：现成的检测规则，改两条就能当容器内异常行为告警。
- `Kubernetes 审计策略 API <https://kubernetes.io/docs/reference/config-api/apiserver-audit.v1/>`_ ：审计策略字段的完整定义，写策略文件时对照。
- `Kubernetes 排障文档 <https://kubernetes.io/docs/tasks/debug/>`_ ：事件、日志与 exec 的标准排查入口。

权限与网络
----------------------------------------
- `Kubernetes API 访问控制 <https://kubernetes.io/docs/concepts/security/controlling-access/>`_ ：认证、鉴权、准入三段链路的官方说明。
- `ServiceAccount 配置 <https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/>`_ ：Token 挂载开关与镜像拉取凭据的写法。
- `kubectl 命令参考 <https://kubernetes.io/docs/reference/kubectl/>`_ ：子命令与输出格式速查，写验收脚本时查字段名。
- `kube-apiserver 参数 <https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/>`_ ：匿名认证与准入插件的开关含义。
- `Kubernetes 网络模型 <https://kubernetes.io/docs/concepts/services-networking/>`_ ：Service、Ingress 与集群 DNS 的模型说明。
- `kube-hunter <https://github.com/aquasecurity/kube-hunter>`_ ：从外部视角扫描集群暴露面，快速定位未授权端点。
