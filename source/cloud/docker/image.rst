镜像分层与 Windows 镜像
========================================

本节导学
----------------------------------------
学完本节能解释镜像为什么是"只读分层 + 内容寻址"，能拆开一个镜像看每层做了什么，并判断镜像里是否夹带了密钥、调试工具或不该出现的历史层。前置知识是镜像、容器、仓库三者的关系，见 ``docker/basic``。工作中镜像检查是供应链审计的第一现场：扫描器报的漏洞、运行时被拿到的 shell，答案常常就在某一层里。

概念与类比
----------------------------------------
镜像可以看成一个特殊的文件系统，为容器运行时提供所需的文件，外加一批运行期信息（环境变量、默认用户、入口命令、暴露端口）。

类比：镜像是做月饼的模具，容器是用模具压出来的那一块。模具压完还是模具，不会因为压了一次就变形；容器跑起来产生的数据改的是"那一块月饼"，模具本身只读。

更准确一层：镜像像千层饼，每层是一次构建动作的产物，层与层按顺序叠加成最终视图。构建完成后镜像不再改变，所以镜像里不含动态数据；配置与环境变量也是构建时写死的，不是运行时算出来的。

关键对象与组件
----------------------------------------
- layer：每层是一个 tar 加一份元数据，由内容摘要命名，相同内容在不同镜像间复用。
- manifest：清单，记录 config 与各层摘要，决定拉取顺序。
- config：镜像配置，包含环境变量、入口命令、工作目录、历史记录。
- tag 与 digest：tag 是可变指针，digest 是内容指纹；生产环境应固定 digest。
- base image：基础镜像，决定攻击面大小；``scratch`` 是空镜像，只能装静态编译的程序。
- 构建缓存：层摘要相同则命中缓存，这也是"改一行 Dockerfile 需要重装依赖"的原因。

分类与判断
----------------------------------------
按基础镜像分四类，判据是"里面有什么能用的东西"：

- scratch：空的，连 shell 都没有，体积最小，排障也最难。
- distroless：只有运行时库，没有包管理器与 shell，漏洞面小。
- alpine 等极简发行版：有 busybox 与 apk，体积小但注意 musl 与 glibc 的兼容差异。
- 完整发行版：工具齐全，体积大，历史层里容易残留编译器与密钥。

按来源分两类：官方镜像与自建镜像。判据是 ``docker image inspect`` 里的 ``RepoTags`` 与 ``Author``，但两者都能伪造，最终以 digest 与签名验证为准。

Windows 镜像单独说明：Windows 不直接开放 syscall，所有程序都通过 sysdll 与内核沟通，因此 Windows 镜像无法从 ``scratch`` 构建，只能基于微软提供的基础镜像：

- windows servercore 功能最完整，包含传统的 .NET Framework 环境。
- windows nanoserver 只包含 .NET Core 运行环境，体积最小。
- windows 提供完整的 Windows Server API，正被 windows server 替代。
- windows server 提供完整的 Windows Server API，是当前主力基础镜像。

观察命令
----------------------------------------
::

    # 逐层看构建历史（泄漏审计的第一现场）
    docker history --no-trunc IMAGE

    # 层摘要与体积
    docker image inspect IMAGE --format '{{.RootFS.Layers}}'
    docker image ls --digests IMAGE

    # 进镜像里看真实文件，不启动服务
    docker run --rm --entrypoint sh IMAGE -c 'id; ls -la /; cat /etc/os-release'
    docker run --rm --entrypoint sh IMAGE -c 'grep -ri "password\|token" /app 2>/dev/null | head'

应看到：``docker history`` 每行对应一层，命令列被截断时改用 ``--no-trunc`` 看全；``--digests`` 给出的 digest 可以与 ``RootFS.Layers`` 的末层交叉核对，两者对不上说明镜像被本地重打过。

判读
----------------------------------------
- ``docker history`` 里出现 ``ADD`` 带 URL、``RUN curl ... | sh``、``ENV PASSWORD=...``，说明构建过程把外部输入与密钥带进了层。
- 同一层里既 ``COPY`` 了密钥又 ``RUN rm`` 了它，密钥仍留在历史层中，``docker history`` 与层 tar 都能捞回来；判据是层的摘要存在，文件内容就存在。
- ``RootFS.Layers`` 条数多但每层很小，说明构建时频繁改动导致缓存失效，属于可优化项；条数少而某一层特别大，通常是把依赖与源码一起 COPY 进去。
- ``docker image ls --digests`` 里有 ``<none>`` 说明本地镜像没有对应 registry 清单，无法验证来源。
- 容器里 ``cat /etc/os-release`` 与镜像文档标称不符，说明基础镜像被换过或打了多阶段构建的产物层。

常见坑
----------------------------------------
- 用 ``latest`` 标签上线：标签可变，今天拉的镜像与昨天不是同一个 digest。
- 以为 ``RUN rm secret`` 能删掉密钥：只在新层里写了 whiteout 文件，旧层数据仍在。
- 多阶段构建忘了只拷产物：把构建阶段的整个目录 ``COPY --from`` 过来，编译器与源码一起进生产镜像。
- 给镜像装 curl、vim、nc 方便排障：这些工具在容器被拿下后同样方便攻击者。
- Windows 镜像照抄 Linux 的极简思路：没有基础镜像连进程都起不来，注意 servercore 与 nanoserver 的功能差异。

小结
----------------------------------------
镜像是只读分层的模具，层摘要即内容指纹；审计先看 ``docker history`` 与层数，再按 digest 固定版本，最后按基础镜像判断攻击面。

参考链接
----------------------------------------
- `Docker 构建最佳实践 <https://docs.docker.com/build/building/best-practices/>`_
- `OCI Image Format <https://github.com/opencontainers/image-spec>`_
- `Windows 容器基础镜像 <https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/container-base-images>`_
- `NIST SP 800-190 容器安全指南 <https://csrc.nist.gov/pubs/sp/800/190/final>`_
