CI/CD 与软件供应链安全
========================================

简介
----------------------------------------
现代交付流程把“代码变成运行中的服务”这件事自动化了：提交触发流水线，流水线拉取依赖、编译、测试、构建镜像、推送制品、部署上线。这条链路上的每一个环节都持有高价值权限——源码、构建机、制品仓库、部署凭据、生产环境访问权。

因此 CI/CD 是当前最经济的攻击目标：攻破一条流水线，往往等价于攻破该组织的全部发布流程。

流水线组成的攻击面
----------------------------------------
- 代码托管：分支保护、PR 权限、Webhook、部署密钥
- 触发器：PR、issue 评论、标签、定时任务、手动触发
- 构建机：托管 runner 与自托管 runner、缓存目录、工作区残留
- 密钥：仓库 Secrets、环境级 Secrets、云厂商长期密钥、SSH 私钥
- 依赖获取：公共包源、私有源、镜像基础层
- 制品：镜像仓库、包仓库、构建产物缓存
- 部署：Kubernetes 凭据、云 API 权限、发布审批

GitHub Actions 常见问题
----------------------------------------
- ``pull_request_target`` 触发 + checkout PR 代码：流水线在目标仓库的上下文里运行，能拿到 Secrets，而 PR 内容由外部贡献者控制
- 表达式注入：把不可信的事件字段（issue 标题、PR 正文、分支名）直接插进 ``run`` 脚本
- 第三方 action 使用浮动 tag（``@v3``）而不是 commit SHA，action 被接管即失守
- ``GITHUB_TOKEN`` 默认权限过宽（``contents: write``、``packages: write``）
- 自托管 runner 被持久化：之后的流水线都在攻击者的机器上执行
- ``workflow_run`` 触发链导致从低权限工作流跳到高权限工作流
- 构建产物（artifact）被覆盖或伪造，绕过下游签名校验

危险写法示意（仅用于理解成因）：

::

    on: pull_request_target

    jobs:
      build:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
            with:
              ref: ${{ github.event.pull_request.head.sha }}   # 拉取外部代码
          - run: npm install && npm test                        # 执行外部代码，Secrets 可读
          - run: echo "${{ github.event.issue.title }}"         # 表达式注入点

加固方向：默认 ``permissions: contents: read``、对外部贡献的代码使用 ``pull_request``\ （无 Secrets）、用环境审批保护部署密钥、action 固定到 SHA、对输入使用环境变量而非字符串拼接。

GitLab CI
----------------------------------------
- ``CI_JOB_TOKEN`` 的权限范围与可访问项目
- 合并请求流水线在源分支上下文中执行，可能泄露受保护变量
- 共享 runner 上的工作区残留与缓存投毒
- 变量掩码（masked）不足导致日志明文输出
- ``include`` 远程配置被篡改，或引用未固定版本的模板

Jenkins
----------------------------------------
- 匿名可读、脚本控制台（Groovy）未授权
- 凭据以明文或弱加密存储，``credentials.xml`` 可读即失守
- 插件长期不更新，反序列化与路径穿越漏洞频发
- Agent 到 Controller 的通道缺乏隔离，一个被控 agent 可横向到主节点
- 构建参数直接拼接进 shell，形成命令注入

依赖与制品攻击
----------------------------------------
- 依赖混淆（dependency confusion）：内部包名未在公共源占位，攻击者在公共源注册同名高版本包
- 名称仿冒（typosquatting / combosquatting）：``reqeusts``、``lodash-utils`` 一类近似名
- 安装脚本执行：npm 的 ``postinstall``、Python 的 ``setup.py``、Ruby 的 ``extconf.rb``
- 账号接管：维护者账号被盗后发布恶意版本，随后迅速下架
- 制品仓库匿名上传或弱鉴权，攻击者覆盖同名制品
- 构建缓存投毒：缓存键设计不当，攻击者污染缓存内容进入构建结果

签名、SBOM 与完整性
----------------------------------------
- SBOM：用 ``syft`` 生成依赖清单，用 ``grype`` / ``trivy`` 做漏洞比对
- 镜像签名：``cosign`` 签名与验签，配合 admission controller 做准入校验
- SLSA：用构建来源证明（provenance）说明“这个制品由哪条流水线、哪个提交、在哪台机器构建”
- 制品固定：镜像用 digest 而不是 tag，依赖锁定文件入库

::

    syft packages dir:. -o spdx-json > sbom.json
    trivy sbom sbom.json

    cosign sign --key cosign.key registry.example.com/app:v1
    cosign verify --key cosign.pub registry.example.com/app:v1

    # 依赖与密钥扫描
    gitleaks detect --source . --verbose
    trufflehog git https://git.example.com/group/repo

排查清单
----------------------------------------
- 哪些工作流由外部可控输入触发，是否能接触 Secrets
- 哪些 action / 镜像 / 模板未固定版本
- 哪些流水线能部署到生产，是否有环境审批
- 自托管 runner 是否临时化、是否隔离网络
- 长期云密钥是否已替换为 OIDC 联邦与短时凭据
- 制品是否有签名，部署时是否强制验签
- 构建日志是否泄露令牌、内网地址、业务数据

防御建议
----------------------------------------
- 权限最小化：工作流级 ``permissions``、项目级 token 范围、环境级审批
- 密钥治理：短期凭据、OIDC 联邦、集中密钥管理、定期轮转与泄露扫描
- 供应链验证：固定版本与哈希、私有源优先、签名与 SBOM 校验、准入控制
- 构建隔离：一次性 runner、网络出口白名单、构建机不落脚长期凭据
- 审计与告警：流水线配置变更、Secrets 读取、制品推送、部署行为全量留痕
- 应急准备：明确“某个制品被投毒”时的召回与重建流程

参考链接
----------------------------------------
- `GitHub Actions Security Hardening <https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions>`_
- `SLSA <https://slsa.dev/>`_
- `sigstore / cosign <https://www.sigstore.dev/>`_
- `OWASP Top 10 CI/CD Security Risks <https://owasp.org/www-project-top-10-ci-cd-security-risks/>`_