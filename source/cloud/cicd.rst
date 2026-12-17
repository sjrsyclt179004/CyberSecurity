CI/CD 与软件供应链安全
========================================

本节导学
----------------------------------------
学完这一节，你能画出一条流水线的"触发—执行—产出"三段图，标出每一段手里握着哪把钥匙；并能在自建仓库里复现两类最常见的问题：``pull_request_target`` 把密钥交给了外部代码，表达式注入把不可信字段拼进了 ``run``。

前置知识来自 ``basic/code/git`` 的分支与提交模型，以及 ``vuln/supplychain`` 的依赖攻击概念。真实工作中这一步对应两件事：评审一条工作流文件，以及判断"某个制品被投毒"时该从哪查起。

原理
----------------------------------------
现代交付把"代码变成运行中的服务"自动化了：提交触发流水线，流水线拉依赖、编译、测试、构建镜像、推制品、部署上线。这条链上的每个环节都持有一把高价值钥匙——源码写权限、构建机、制品仓库、部署凭据、生产环境访问权。

类比是把整串钥匙交给一个不问来路的快递员：他按你写的地址送货（执行你定义的步骤），但地址牌（事件字段、分支名、PR 正文）可能是别人写的。一旦他把地址牌当成命令读，钥匙就跟着走了。

因果链的根源是"权限与输入同处一个执行环境"：触发器能由外部产生输入，执行环境里又有密钥，两者之间只隔着一段 YAML。安全设计的目标就是把这两者物理隔开，而不是在 YAML 里加判断。

分类与判断
----------------------------------------
按"攻击者能控制什么"分四类，每类的判据：

- 触发面：PR、issue 评论、标签、定时任务、手动触发。判据是这个事件能否由外部人员产生。
- 权限面：仓库 Secrets、环境级 Secrets、``GITHUB_TOKEN`` 默认权限、云厂商长期密钥。判据是这条工作流的 ``permissions`` 是否写了默认全开。
- 依赖面：公共包源、私有源、基础镜像层、安装脚本。判据是同一包名在公共源是否可注册。
- 制品与部署面：镜像仓库、包仓库、构建缓存、部署审批。判据是推一个同名制品是否需要额外授权。

判断一条流水线值不值得打，看三个条件是否同时成立：外部可控输入、能触达密钥、能产出被下游信任的东西。三者齐备就是高价值目标。

前置知识速查
----------------------------------------
- 事件模型：``on:`` 里的触发器决定上下文，``pull_request`` 来自 fork 时 Secrets 为空，``pull_request_target`` 在目标仓库上下文运行。
- 令牌权限：``permissions:`` 块写在 job 或 workflow 级，默认值随仓库设置而变，显式写 ``contents: read`` 最稳。
- 表达式：``${{ }}`` 在 YAML 解析前展开，所以它能改写脚本内容，而不仅是提供字符串。
- 依赖解析：npm 与 pip 都以"版本约束下取最高版本"为准，这决定了同名高版本包会被优先选中。
- 制品固定：镜像用 ``@sha256:`` 引用，依赖用 lock 文件，action 用 commit SHA。

环境准备
----------------------------------------
全部实验在自建仓库与本地完成，不需要真实生产凭据。

::

    # 自建一个实验仓库（本地 Git 服务或任意托管平台的私有仓库）
    git init demo-pipeline && cd demo-pipeline

    # 本地跑工作流（不用推到远端也能验证语义）
    act -l
    act pull_request_target

    # 依赖混淆实验用的私有源
    npx verdaccio --listen PORT

应看到：``act -l`` 列出工作流里的事件与 job；``verdaccio`` 启动后监听 ``PORT``，本地可当作私有 npm 源使用。占位符 ``PORT``、``REGISTRY``、``TOKEN`` 按实际环境替换。

分步实操
----------------------------------------
第一步：搭一条"看起来正常"的工作流
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
先写一条会打印密钥存在性的工作流，它是后面所有实验的基线。

::

    name: pr-check
    on: pull_request_target
    jobs:
      check:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
            with:
              ref: ${{ github.event.pull_request.head.sha }}
          - run: |
              echo "secret-present: ${{ secrets.DEMO_SECRET != '' }}"
              echo "token-perm: $(env | grep -c GITHUB_TOKEN)"

应看到：``secret-present: true``，说明这条由外部 PR 触发的工作流拿到了仓库密钥。判据就是这一行——只要它为 true，外部提交者就已经处在"能读到密钥的执行环境"里，剩下只是把值带出去的问题。

第二步：把基线改成安全写法并对比
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
把触发器换成 ``pull_request``，其余不动。

::

    on: pull_request          # 来自 fork 时 Secrets 为空
    permissions:
      contents: read          # 显式最小权限

应看到：同样的步骤输出 ``secret-present: false``，这就是"权限与输入隔离"的最小实现。判读要点是理解代价：``pull_request`` 下不能做需要密钥的部署，所以正确做法是把"构建"与"部署"拆成两条工作流，部署那条走 ``workflow_run`` 或环境审批。

第三步：表达式注入的最小复现
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
问题不在 ``${{ }}`` 本身，而在于它把不可信字段直接变成了脚本的一部分。

::

    # 危险写法：PR 标题被拼进脚本
    - run: echo "PR title: ${{ github.event.pull_request.title }}"

    # 安全写法：先落到环境变量，再在脚本里引用
    - env:
        PR_TITLE: ${{ github.event.pull_request.title }}
      run: echo "PR title: $PR_TITLE"

应看到：危险写法下，一个标题为 ``a"; id; echo "`` 的 PR 会让 ``id`` 被执行，日志里出现 ``uid=`` 输出；安全写法下同样的标题只会被原样打印。判据是"日志里有没有出现你没写的命令输出"，这是表达式注入唯一可靠的判定方式。

第四步：依赖混淆的本地实验
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
不需要公共源，用本地私有源模拟两套解析器的行为差异。

::

    # 私有源上注册内部包
    npm --registry http://127.0.0.1:PORT adduser --auth-type legacy
    npm --registry http://127.0.0.1:PORT publish --access public

    # 把内部包名与版本打印出来，观察解析结果
    npm view @corp/internal-utils version --registry http://127.0.0.1:PORT
    npm install @corp/internal-utils --registry http://127.0.0.1:PORT

应看到：私有源上是 ``1.0.0``。当项目同时配置了公共源、且公共源上存在同名 ``9.9.9`` 时，默认行为会选中高版本——这就是依赖混淆的成因。判据是"安装来源"：``npm ls`` 或 lock 文件里的 ``resolved`` 字段会写明实际拉取的地址。

第五步：把 SBOM 与签名接进流水线
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
这一节的产物是给下游消费的，所以必须可验证。

::

    syft dir:. -o spdx-json > sbom.json
    grype sbom:sbom.json -o table

    cosign sign --key cosign.key REGISTRY/app@sha256:DIGEST
    cosign verify --key cosign.pub REGISTRY/app@sha256:DIGEST
    cosign verify-attestation --key cosign.pub --type spdx REGISTRY/app@sha256:DIGEST

应看到：``grype`` 输出依赖漏洞清单；``verify`` 成功时打印签名者与时间戳；``verify-attestation`` 把 SBOM 与镜像绑定起来，能验证"这份清单确实属于这个镜像"。判读要点：签名只证明"谁签的"，attestation 才证明"这份 SBOM 没被换过"。

第六步：加固后回归
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
把前面的实验全部重跑一遍，确认加固真的生效。

::

    act pull_request_target        # 应因 permissions 与触发器改动而拿不到密钥
    grep -rn "pull_request_target" .github/workflows/
    grep -rn '\${{ github.event' .github/workflows/ | grep -i run

应看到：第一行输出 ``secret-present: false``；后两条若还有命中，说明遗漏点仍在。判读标准是三条同时成立：外部触发器不再触达密钥、所有 ``${{ }}`` 都不直接进入 ``run``、所有 action 与镜像都固定到 SHA 或 digest。

验证与判读
----------------------------------------
三条判据按危害递增：外部输入能进入执行环境（可执行任意命令）；密钥可读（可直接外带）；产物被下游信任（可投毒到生产）。第二条一旦成立，实际已经等于第三条，因为构建产物由同一条工作流产出。

失败先查三件事：``permissions`` 是否在 job 级被覆盖；是否有另一个工作流以 ``workflow_run`` 承接并把密钥传了下去；自托管 runner 上是否残留上一次的工作区（``ls $RUNNER_WORKSPACE``）。

常见坑
----------------------------------------
- 以为 ``pull_request_target`` 只是"能在目标上下文跑"：它能拿到密钥，这才是关键差异。
- 用字符串拼接做"防注入"：加引号挡不住 ``${{ }}`` 在 YAML 层展开，只能靠环境变量。
- 只固定 action 的大版本：``@v3`` 会跟随维护者更新，必须固定到 commit SHA。
- 私有源与公共源混用且不设 scope：内部包名一旦泄露，混淆就成立。
- 签了名但不验签：准入侧不校验，签名只是仪式。

练习
----------------------------------------
1. 把一条真实工作流的 ``permissions`` 改成最小集，列出改完后哪一步会失败。
2. 用 ``act`` 在本机复现表达式注入，写出判定"被注入"的日志特征。
3. 配置 npm scope 让 ``@corp/*`` 只走私有源，验证混淆不再成立。
4. 给一个镜像签名并附加 SBOM attestation，然后故意换掉 SBOM，确认验证失败。
5. 组合题：设计"构建与部署分离"的两条工作流，说明密钥如何只在部署那条出现，以及如何防止构建产物被替换。

小结
----------------------------------------
流水线的问题是权限与外部输入共处一室。判据看三件事：外部输入能否进入执行环境、密钥是否可读、产物是否被下游无条件信任。动作是把触发器分级、权限显式最小、依赖与制品固定到哈希并强制验签。

参考链接
----------------------------------------
- `GitHub Actions 安全加固 <https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions>`_
- `SLSA <https://slsa.dev/>`_
- `sigstore / cosign <https://www.sigstore.dev/>`_
- `OWASP Top 10 CI/CD Security Risks <https://owasp.org/www-project-top-10-ci-cd-security-risks/>`_