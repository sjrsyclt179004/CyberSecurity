Docker 与 Kubernetes 速查
========================================

Docker 常用命令
----------------------------------------

::

    docker ps -a
    docker exec -it CONTAINER_ID /bin/sh
    docker inspect CONTAINER_ID
    docker logs --tail 200 -f CONTAINER_ID
    docker save -o image.tar IMAGE:TAG
    docker load -i image.tar
    docker cp CONTAINER_ID:/path/file ./file

- ``ps -a`` 看包括已退出容器的状态与退出码
- ``inspect`` 输出挂载、网络、环境变量与重启策略，排查问题的第一站
- ``save`` / ``load`` 用于离线搬运镜像，``export`` / ``import`` 只保留文件系统，会丢元数据
- ``cp`` 可在容器与宿主之间搬运文件，便于取证与日志提取

镜像与容器排查
----------------------------------------
- 容器起不来：先看 ``docker logs`` 与退出码，再看 ``docker inspect`` 的 ``State`` 与 ``Mounts``
- 端口不通：确认 ``-p`` 映射、容器内监听地址是否为 ``0.0.0.0``、宿主防火墙
- 时区与字符集问题：镜像内缺少 tzdata 或 locale 时，应用行为会异常
- 磁盘占满：``docker system df`` 查看镜像、容器、卷、构建缓存占用
- 清理：``docker system prune`` 会删除未使用对象，执行前确认没有需要保留的容器
- 进入容器调试时注意镜像可能没有 shell 与常用工具，必要时用临时调试镜像挂载命名空间

Kubernetes 常用 kubectl 命令
----------------------------------------

::

    kubectl get pods -A -o wide
    kubectl describe pod POD_NAME -n NAMESPACE
    kubectl logs POD_NAME -n NAMESPACE --previous
    kubectl exec -it POD_NAME -n NAMESPACE -- /bin/sh
    kubectl apply -f manifest.yaml
    kubectl auth can-i --list
    kubectl auth can-i get secrets -n NAMESPACE
    kubectl get events -n NAMESPACE --sort-by=.lastTimestamp

- ``describe`` 底部的 Events 通常直接给出失败原因
- ``logs --previous`` 用于查看崩溃重启前的日志
- ``auth can-i`` 是权限排查与越权评估的核心命令
- ``events`` 按时间排序，能还原调度与拉取镜像的过程

常见排查场景
----------------------------------------
- Pod 起不来：镜像名或标签错误、拉取凭据缺失、资源请求超过节点容量、探针配置过严
- 镜像拉取失败：``ErrImagePull`` 与 ``ImagePullBackOff`` 多为凭据或网络问题，看 Events 里的具体报错
- 权限不足：ServiceAccount 的 RBAC 绑定、``auth can-i`` 结果、Secret 是否在同命名空间
- 调度失败：节点亲和性、污点与容忍、资源碎片
- 服务不可达：Service 选择器与 Pod 标签是否匹配、Endpoints 是否为空、NetworkPolicy 是否阻断

安全相关要点
----------------------------------------
- 检查特权容器、挂载宿主目录、``hostNetwork`` 与 ``hostPID`` 的使用情况
- 默认 ServiceAccount 是否被授予过大权限
- Secret 不是加密存储，能读命名空间即可读内容，注意访问控制
- 镜像来源与标签策略：避免使用 ``latest``，优先固定摘要
- 运行时最小化：只读根文件系统、非 root 用户、去掉不必要的能力

参考链接
----------------------------------------
- `Docker Documentation <https://docs.docker.com/>`_
- `Kubernetes Documentation <https://kubernetes.io/docs/home/>`_
- `Kubernetes Security Best Practices <https://kubernetes.io/docs/concepts/security/>`_
- `CIS Benchmarks <https://www.cisecurity.org/cis-benchmarks>`_
