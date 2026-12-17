云发展史与安全演进
========================================

本节导学
----------------------------------------
学完本节能判断一台主机处在云演进的哪一层：物理机、虚拟机、容器、还是函数与托管服务，并据此选择对应的攻击面与加固手段。前置知识是镜像与容器的关系、虚拟化与容器的差别，见 ``docker/basic`` 与 ``docker/virtual``。在真实工作中，资产清单里写"虚拟机"还是"容器"，直接决定边界落在 hypervisor、宿主机内核，还是 API Server 与 RBAC。

概念与类比
----------------------------------------
云的本质是把硬件资源池化，再按粒度切块出租。类比：自建机房像自己盖楼；IaaS 是租毛坯房，水电到位、装修自负；PaaS 是租精装公寓，家具家电齐全但仍要自己住；SaaS 是住酒店，连床单都不用换。

三层之间的分界不是技术，而是"谁负责运维"。责任共担模型里，越往上走用户能碰到的攻击面越小，但可见的日志与证据也越少——这正是云上排查困难的根本原因。

一条因果链贯穿始终：硬件利用率低 → 引入虚拟化切分 → 每个 guest 带完整内核、开销大 → 改为操作系统层切分共享内核 → 密度上去了，内核漏洞也就成了隔离边界的漏洞。

关键对象与演进脉络
----------------------------------------
IaaS 成型期（2000—2010），管理单元是虚拟机：

- 2000：FreeBSD Jail 实现了第一个功能完整的操作系统级虚拟化。
- 2001：VMware 发布 ESX 与 GSX；基于动态二进制翻译的 QEMU 发布。
- 2002：亚马逊上线 Amazon Web Services。
- 2005：Intel 推出 VT-x 硬件辅助虚拟化。
- 2006：KVM 诞生；亚马逊发布 EC2 与 S3。
- 2008：Google 发布第一版 Google App Engine。
- 2010：微软发布 Microsoft Azure；OpenStack 开源并成立社区，本质是一组分配、管理虚拟机的自动化工具脚本。

PaaS 与容器成型期（2011—2015），管理单元变成应用与镜像：

- 2011：VMware 的 CloudFoundry 成为第一个开源 PaaS，支持打包、部署、以容器方式运行与负载均衡；11 月 Google Compute Engine 发布。
- 2012：OpenShift 开源。
- 2013：Docker 开源发布，用镜像解决开发、测试、生产环境不一致的问题；同年 Docker 发布 Swarm，Google 发布 Kubernetes，"云原生"概念被提出。
- 2014：Google 发布 Kubernetes。
- 2015：Google 宣布成立 CNCF 基金会。

每一层对应一类边界与一类典型漏洞，记住这张对应关系就能快速定位问题层级：

- 物理机到虚拟机：边界在 hypervisor，典型问题是虚拟化逃逸与设备模拟漏洞。
- 虚拟机到容器：边界是宿主内核加 namespace、cgroup、capability，典型是 CVE-2019-5736（runc 逃逸，覆盖宿主 runc 二进制）、CVE-2022-0492（cgroup v1 release_agent 提权）、CVE-2016-5195（Dirty COW，内核提权直接影响同宿主所有容器）。
- 容器到编排：边界在 API Server 与 RBAC，典型是未授权的 kubelet 10250 端口、ServiceAccount Token 滥用。
- 编排到 Serverless：边界在函数执行角色与触发器，典型是事件注入与过大的执行角色权限。

分类与判断
----------------------------------------
按"用户管到哪一层"分三类，判据是能改什么：

- IaaS：管到操作系统与补丁，内核参数、安全组、磁盘加密都要自己配。
- PaaS 与容器平台：管到应用与依赖，运行时与节点由平台负责，重点在构建产物、配置与 ServiceAccount 权限。
- Serverless：管到函数代码与执行角色，重点在事件输入校验与最小权限。

一句话记法：能 SSH 进节点改内核参数的是 IaaS；能改 Dockerfile 但改不了节点的是容器平台；只能传代码和配置的是 Serverless。层级判断错了，加固就会落在没人负责的地方。

观察命令
----------------------------------------
::

    # 当前机器属于哪一层
    systemd-detect-virt
    lscpu | grep -i -E 'hypervisor|virtualization'
    cat /proc/1/cgroup

    # 本机是否有可用引擎（判断是否直接坐在 Docker 宿主机上）
    docker version --format '{{.Server.Version}}'
    docker info --format '{{.Driver}} {{.CgroupVersion}} {{.SecurityOptions}}'

    # 是否处在编排层
    kubectl version --output=json
    kubectl get nodes -o wide

应看到：``systemd-detect-virt`` 与 ``lscpu`` 的结论一致；``docker version`` 有 Server 段说明连上了守护进程；``kubectl get nodes`` 能返回节点，说明当前身份持有可用凭据。

判读
----------------------------------------
- ``systemd-detect-virt`` 输出 ``none`` 是物理机；``kvm``、``vmware``、``microsoft`` 是虚拟机；``docker``、``lxc``、``podman`` 是容器。
- ``lscpu`` 出现 ``Hypervisor vendor: KVM`` 说明自己在虚拟机里；若同时能在容器里读到宿主内核版本，说明这是共享内核的普通容器。
- ``/proc/1/cgroup`` 出现 ``docker-``、``kubepods``、``libpod-`` 前缀说明在容器里；cgroup v2 下可能只有一行 ``0::/``，此时靠 ``/.dockerenv`` 与挂载点判断。
- ``docker version`` 有 Server 段说明本机连上了守护进程；只有 Client 段说明没权限或 socket 不通，这在容器内通常是 socket 被挂载进来。
- ``kubectl get nodes -o wide`` 能返回节点就说明当前身份持有可用凭据，注意这往往来自 Pod 内自动注入的 ServiceAccount Token。

常见坑
----------------------------------------
- 认为"上了云就安全"：云厂商只负责云本身的安全，系统补丁、配置、凭据仍是用户责任。
- 用 cgroup v1 的路径判断容器：cgroup v2 下 ``/proc/1/cgroup`` 只有 ``0::/``，很容易误判成物理机。
- 认为容器隔离强于虚拟机：容器共享内核，一个内核提权漏洞即等于跨全部容器。
- 忽略 PaaS 与 Serverless 的共享责任边界：平台打了补丁，不代表业务代码没有注入问题。
- 资产清单只覆盖 IaaS 层：函数 URL、托管数据库、对象存储常被漏在清单外。

小结
----------------------------------------
共享粒度决定隔离边界，隔离边界决定漏洞类型；先判定所在层级，再选加固手段与取证位置。

参考链接
----------------------------------------
- `NIST SP 800-145 云计算定义 <https://csrc.nist.gov/pubs/sp/800/145/final>`_
- `Docker 官方概述 <https://docs.docker.com/get-started/docker-overview/>`_
- `Kubernetes 官方概念文档 <https://kubernetes.io/docs/concepts/overview/>`_
- `CNCF 云原生全景 <https://www.cncf.io/>`_
