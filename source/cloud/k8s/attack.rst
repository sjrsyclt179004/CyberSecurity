Kubernetes 攻击面
========================================

简介
----------------------------------------
Kubernetes 的安全模型建立在“组件之间互不信任”之上：API Server 负责认证与准入，kubelet 负责节点上的 Pod 生命周期，etcd 保存全部状态，ServiceAccount 为工作负载提供身份。

攻击者通常从两个方向进入：一是从外部打暴露的 API Server、kubelet、Dashboard、Ingress；二是从容器内部利用过大的 ServiceAccount 权限、可逃逸的配置或宿主机挂载横向到集群。

入口面
----------------------------------------
- API Server：6443 端口，未开启匿名认证时可被直接读写；``--anonymous-auth=true`` 与宽松 RBAC 是常见组合
- kubelet：10250（认证）与 10255（只读、通常已禁用），可执行命令与读取 Pod 信息
- etcd：2379/2380，未启用双向 TLS 时可直接读写全部集群状态
- Dashboard、Metrics Server、Prometheus、Argo CD、Kubeflow 等附加组件的历史未授权漏洞
- Ingress / NodePort / LoadBalancer 暴露的业务应用
- 云厂商托管集群的元数据与凭据接口

::

    # API Server 未授权探测
    curl -k https://TARGET:6443/api/v1/pods
    curl -k https://TARGET:6443/api/v1/secrets
    kubectl --server=https://TARGET:6443 --insecure-skip-tls-verify get pods -A

    # kubelet 只读与命令执行
    curl -k https://TARGET:10250/pods
    curl -k https://TARGET:10250/run/NAMESPACE/POD/CONTAINER -d "cmd=id"

    # etcd 直读
    etcdctl --endpoints=http://TARGET:2379 get / --prefix --keys-only | head -50

ServiceAccount 与令牌
----------------------------------------
每个 Pod 默认挂载 ``/var/run/secrets/kubernetes.io/serviceaccount/token``，这个 JWT 就是工作负载的身份。新版集群支持令牌投影（Projected Token），带 ``audience`` 与过期时间。

排查要点：

- 是否设置了 ``automountServiceAccountToken: false``
- 令牌是否被应用日志、错误页、调试接口输出
- 令牌对应的 RoleBinding 权限是否过大
- 是否能被 SSRF 读到（云上容器内访问元数据或本机文件）

::

    TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
    kubectl --token="$TOKEN" --server=https://kubernetes.default.svc \
            --certificate-authority=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt auth can-i --list

RBAC 提权路径
----------------------------------------
拿到一个低权限身份后，可以关注这些“能升级权限”的动词与资源组合：

- ``secrets get/list``：直接读取其他 ServiceAccount 的令牌与敏感配置
- ``pods create``：创建带 ``hostPath`` 或高权限 ServiceAccount 的 Pod
- ``pods/exec``：在已有高权限 Pod 中执行命令
- ``serviceaccounts token``：为其他服务账号签发令牌
- ``impersonate``：以其他用户/组身份发起请求
- ``bind`` / ``escalate``：直接绑定已有高权限角色
- ``nodes/proxy``：绕过 API Server 直接调用 kubelet
- ``certificatesigningrequests approve``：签发客户端证书
- ``mutatingwebhookconfigurations`` / ``validatingwebhookconfigurations``：注入准入逻辑
- ``daemonsets create``：在每个节点上落地容器

::

    kubectl auth can-i --list
    kubectl-who-can create pods --all-namespaces

容器逃逸
----------------------------------------
逃逸的本质是“容器与宿主机之间的隔离被配置或漏洞削弱”。常见条件：

- ``privileged: true``：几乎等同宿主机 root
- ``hostPath`` 挂载敏感路径：``/``、``/etc``、``/var/lib/kubelet``、``/var/run/docker.sock``
- ``hostPID`` / ``hostNetwork``：可直接查看宿主机进程与网络
- 挂载 ``/var/run/docker.sock`` 或 ``/run/containerd/containerd.sock``：通过运行时 API 起特权容器
- 具备 ``CAP_SYS_ADMIN``：可以挂载文件系统、操作 cgroup
- cgroup v1 ``release_agent``：写入命令后触发执行
- ``/proc/sys/kernel/core_pattern``：核心转储路径可控导致命令执行
- 内核漏洞：如容器相关的提权 CVE（评估内核版本与补丁状态）
- runc / containerd 运行时漏洞：容器创建阶段被利用

::

    # 判断是否在容器内
    cat /proc/1/cgroup; ls -la /.dockerenv; capsh --print

    # 通过 docker.sock 逃逸（挂载了 socket 的场景）
    docker -H unix:///var/run/docker.sock ps
    docker -H unix:///var/run/docker.sock run -v /:/host --privileged -it alpine chroot /host sh

    # cgroup v1 release_agent 思路（仅概念示意）
    mkdir /tmp/cgrp && mount -t cgroup -o rdma cgroup /tmp/cgrp
    echo 1 > /tmp/cgrp/x/notify_on_release
    echo "/payload.sh" > /tmp/cgrp/release_agent

集群横向
----------------------------------------
- 通过 etcd 直接读改集群状态（Secret、ConfigMap、RBAC）
- 通过 kubelet 在各节点执行命令
- 通过 CNI 与内置 DNS 发现服务，扫描集群内网段
- 通过 Pod 访问云元数据拿到节点角色凭据，进而接管云账号
- 通过 controller / operator 的凭据接管集群管理面
- 通过镜像仓库：推送同名镜像并触发重新拉取

持久化
----------------------------------------
- DaemonSet：在全部节点落地容器
- 准入 Webhook：对所有新 Pod 注入 sidecar 或修改安全上下文
- CRD + Controller：以“合法组件”的形式长期驻留
- 静态 Pod：写入 ``/etc/kubernetes/manifests``，由 kubelet 直接拉起
- 替换业务镜像 tag，或篡改镜像仓库中的同名镜像
- CronJob：定时回连
- ServiceAccount 令牌外带后长期使用（注意令牌过期策略）

工具
----------------------------------------
- ``kube-hunter``：攻击面扫描
- ``kube-bench``：CIS 基线检查
- ``kubescape``、``trivy``：配置与镜像扫描
- ``kubectl-who-can``、``rakkess``：RBAC 可视化
- ``Peirates``、``CDK``：容器内逃逸与横向辅助
- ``k9s``：日常排查（也会暴露集群信息，注意权限）

防御建议
----------------------------------------
- 关闭匿名认证，API Server 强制双向 TLS，kubelet 开启认证与授权（``Webhook`` 模式）
- RBAC 最小化：避免 ``cluster-admin`` 滥用，禁用默认 ServiceAccount 的自动挂载
- 启用 Pod Security Admission（``restricted`` 级别）或等效的 OPA / Kyverno 策略
- 禁止 ``privileged``、限制 ``hostPath``、只读根文件系统、丢弃全部 capabilities 后按需添加
- 网络策略（NetworkPolicy）默认拒绝，东西向按需放行
- 审计日志开启并集中存储，重点关注 ``exec``、``create pods``、``get secrets``、``impersonate``
- 镜像签名与准入校验，禁止 ``latest`` tag
- 节点与运行时及时打补丁，宿主机的容器运行时 socket 不对业务 Pod 暴露

参考链接
----------------------------------------
- `Kubernetes Security <https://kubernetes.io/docs/concepts/security/>`_
- `Kubernetes Pod Security Standards <https://kubernetes.io/docs/concepts/security/pod-security-standards/>`_
- `kube-hunter <https://github.com/aquasecurity/kube-hunter>`_
- `CDK <https://github.com/cdk-team/CDK>`_