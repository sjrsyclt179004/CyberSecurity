Docker 安全速查清单
========================================

本节导学：什么时候查
----------------------------------------
做容器相关评估时先看这里，避免重复造轮子：要判断某个逃逸条件是否成立、找加固依据、给报告补一条可引用来源、或者排查"这个行为到底算不算漏洞"的时候。条目按主题分组，每条一句用途，需要细节时再去看对应页面。

基础与原理
----------------------------------------
- `A House of Cards: 构建容器时的安全问题 <https://blog.heroku.com/exploration-of-security-when-building-docker-containers>`_ ：讲清构建阶段引入的风险如何进入运行期。
- `Docker 官方安全文档 <https://docs.docker.com/engine/security/>`_ ：引擎侧安全机制与守护进程加固的权威说明。
- `容器安全性分析 <https://www.freebuf.com/articles/system/221319.html>`_ ：从镜像、运行时到宿主的整体攻击面梳理。
- `OWASP Docker Top 10 <https://owasp.org/www-project-docker-top-10/>`_ ：按风险维度列十条，适合当评估提纲。
- `Pfleeger C P, Pfleeger S L, Theofanos M F. A methodology for penetration testing[J]. Computers & Security, 1989, 8(7):613-620.` ：渗透测试方法论原始论文，写报告方法章节时可引用。

镜像与构建
----------------------------------------
- `Docker 构建最佳实践 <https://docs.docker.com/build/building/best-practices/>`_ ：多阶段构建、最小化层数与不写密钥进层的官方做法。
- `OCI Image Format <https://github.com/opencontainers/image-spec>`_ ：manifest、config、layer 的结构定义，拆镜像时的依据。
- `镜像内容信任 <https://docs.docker.com/engine/security/trust/>`_ ：镜像签名与校验的启用方式，供应链审计用得上。
- `Docker 内容寻址与 digest 说明 <https://docs.docker.com/reference/cli/docker/image/pull/>`_ ：按 digest 拉取固定版本的命令与行为。

隔离与逃逸
----------------------------------------
- `Privileged Docker Containers <http://obrown.io/2016/02/15/privileged-containers.html>`_ ：特权容器为什么等价于宿主 root，附复现思路。
- `32c3 docker writeup <https://kitctf.de/writeups/32c3ctf/docker>`_ ：CTF 场景下的容器逃逸完整解题链。
- `Abusing insecure Docker deployments <https://strm.sh/post/abusing-insecure-docker-deployments/>`_ ：暴露的 2375 端口与 socket 的利用方式，CVE-2017-7494 相关案例常被一同引用。
- `7 Ways to Escape a Container <https://www.panoptica.app/research/7-ways-to-escape-a-container>`_ ：七类逃逸路径的清单式总结，适合做检查表。
- `打造安全的容器云平台 <https://blog.qiniu.com/archives/7743>`_ ：多租户场景下隔离设计的工程实践。
- `Linux capabilities 手册 <https://man7.org/linux/man-pages/man7/capabilities.7.html>`_ ：每一项 capability 的准确语义，判断"给了这个能做什么"时查。

加固与基线
----------------------------------------
- `Docker Bench for Security <https://github.com/docker/docker-bench-security>`_ ：一条命令跑完 CIS 条目，整改前先跑它拿清单。
- `AppArmor security profiles for Docker <https://docs.docker.com/engine/security/apparmor/>`_ ：如何给容器套上强制访问控制 profile。
- `seccomp 与 Docker <https://docs.docker.com/engine/security/seccomp/>`_ ：默认 profile 放行与拒绝的系统调用范围。
- `Rootless Docker <https://docs.docker.com/engine/security/rootless/>`_ ：不用 root 跑守护进程的部署方式，socket 权限问题的根治手段。
- `用户命名空间重映射 <https://docs.docker.com/engine/security/userns-remap/>`_ ：把容器内 root 映射到宿主非特权用户，逃逸成本显著上升。
- `资源限制 <https://docs.docker.com/config/containers/resource_constraints/>`_ ：CPU、内存、pids 与 IO 的限额写法，抗资源耗尽型拒绝服务。
- `容器安全 <http://blog.nsfocus.net/docker-mirror-security/>`_ ：镜像源与供应链侧的加固要点。
- `Docker 安全性与攻击面分析 <https://mp.weixin.qq.com/s/d9D3z13uCOJoJzplpu3WJQ>`_ ：攻击面分类与对应加固项的对照阅读。
- `CIS Docker Benchmark <https://www.cisecurity.org/benchmark/docker>`_ ：条款编号的事实标准，整改清单按它编号最省沟通成本。

运行与取证
----------------------------------------
- `docker inspect 参考 <https://docs.docker.com/reference/cli/docker/inspect/>`_ ：``--format`` 取值方式，写验收脚本时必备。
- `Docker 网络概览 <https://docs.docker.com/engine/network/>`_ ：bridge、host、none 与自定义网络的行为差异。
- `docker 日志驱动 <https://docs.docker.com/engine/logging/configure/>`_ ：日志落盘位置与驱动选择，容器被删后取证全靠它。

Windows 容器
----------------------------------------
- `Container Base Images <https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/container-base-images>`_ ：servercore、nanoserver 等基础镜像的功能与体积差异，Windows 镜像选型的第一参考。
- `Windows 容器网络 <https://learn.microsoft.com/en-us/virtualization/windowscontainers/container-networking/architecture>`_ ：nat、transparent、overlay 三种模式的适用场景。
