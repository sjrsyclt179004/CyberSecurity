云身份与 IAM 安全
========================================

本节导学
----------------------------------------
学完这一节，你能回答三个问题：这台机器现在是什么身份、这个身份能做什么、拿到它之后还能往上走到哪里。你会在本地模拟环境和三家云的元数据服务上各做一次凭据获取实验，并把结果对到权限提升路径上。

前置知识来自 ``basic/web`` 的 SSRF 与 ``auth/model`` 的认证授权模型。真实工作中这一步是云上入侵的第一跳：绝大多数云事故都不是漏洞打穿的，而是某个凭据落到了不该在的地方。

原理
----------------------------------------
传统网络以边界划分信任：进了内网就默认可信。云上以身份划分信任：每个 API 请求都自带身份，资源本身没有任何"位置"可言。一个静态 AccessKey、一张实例的 IAM 角色、一个 ServiceAccount Token，往往等价于"某台机器在网络里的全部权限"。

类比是酒店：传统网络像一道大门，进了大堂就随便走；云上像每间房门都要单独刷卡，而卡就挂在门把手上——元数据服务、环境变量、配置文件、CI 变量，都是挂卡的地方。

因果链是这样形成的：云资源全部由 API 管理，而 API 只需要凭据即可调用；凭据又要下发给运行中的工作负载，于是下发通道变成了攻击面。攻击者不需要打穿网络，只需要让一个能读文件或能发请求的应用替他去读那张卡。

分类与判断
----------------------------------------
凭据按"它怎么来到这台机器上"分四类，每类的获取方式与判据不同：

- 静态长期密钥：``~/.aws/credentials``、``~/.config/gcloud``、``~/.azure``、``.env``、硬编码。判据是文件里出现 ``AKIA`` 前缀或 JSON 私钥块。
- 平台下发的临时凭据：实例元数据服务（IMDS）、容器元数据、STS。判据是容器内能否访问 ``169.254.169.254`` 或厂商内网地址，且响应含 ``Expiration``。
- 编排层身份：Kubernetes ServiceAccount Token、工作负载身份联邦（OIDC）。判据是 ``/var/run/secrets/.../token`` 是否存在，以及它能否换取云上令牌。
- 人工与第三方面：CI/CD 变量、SaaS 集成、OAuth 授权、泄露在代码仓库历史里的密钥。判据是审计日志里出现"从未在此 IP 出现过的主体"。

实际排查顺序建议反过来：先看第四类（最容易泄露、最难回收），再看第一类，最后才是元数据。因为元数据往往有网络层限制，而泄露的密钥没有。

前置知识速查
----------------------------------------
- STS 会话：``aws sts get-caller-identity`` 返回 Account、UserId、Arn 三个字段，判断"我是谁"。
- 角色信任策略：``aws iam get-role --role-name ROLE`` 里 ``AssumeRolePolicyDocument`` 说明谁能扮演它。
- 权限边界：``aws iam get-user --user-name USER`` 的 ``PermissionsBoundary``，它只做减法。
- OIDC 联邦：``aws iam list-open-id-connect-providers``，用于确认 CI 是否已经在用短时凭据。
- 元数据版本：IMDSv2 要求先 ``PUT`` 取 token，IMDSv1 直接 ``GET``，这是两代风险的判据。

环境准备
----------------------------------------
实验用 LocalStack 模拟 API，元数据部分在真实沙箱实例上做；没有云账号时用本地 HTTP 服务复现"可被读取的元数据端点"。

::

    # 本地模拟云 API
    docker run -d --name localstack -p PORT:4566 \
      -e SERVICES=iam,sts,s3 localstack/localstack
    aws --endpoint-url=http://127.0.0.1:PORT sts get-caller-identity

    # 元数据端点的本地替身（用于练 SSRF 与读取路径）
    python3 -m http.server 8080

应看到：``get-caller-identity`` 返回一个形如 ``000000000000`` 的测试账号。命令里的 ``PORT``、``TARGET`` 为占位符，元数据地址 ``169.254.169.254`` 是不可路由的链路本地地址，只能在实例内部访问。

分步实操
----------------------------------------
第一步：先确定当前身份
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
在动手取任何凭据之前，先回答"我已经是谁"。这一步决定后面要不要继续提权。

::

    aws sts get-caller-identity
    env | grep -i -E "aws_|azure_|google_"
    ls -la ~/.aws ~/.azure ~/.config/gcloud 2>/dev/null

应看到：``Arn`` 里带 ``:user/`` 说明是长期用户，带 ``:assumed-role/`` 说明是临时角色。环境变量与配置文件同时存在时，AWS SDK 的优先级是环境变量高于配置文件，这一点决定你读到的是哪张卡。

第二步：AWS 元数据（IMDSv2 两步）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
IMDSv2 要求先取会话令牌，再带令牌读数据。强制 IMDSv2 的实例上，直接 GET 会返回 ``401``。

::

    TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
      -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

    curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
      http://169.254.169.254/latest/meta-data/iam/security-credentials/

    curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
      http://169.254.169.254/latest/meta-data/iam/security-credentials/ROLE_NAME

    # 对照实验：不带令牌直接读（IMDSv1 是否还开着）
    curl -s -o /dev/null -w "%{http_code}\n" \
      http://169.254.169.254/latest/meta-data/iam/security-credentials/

应看到：第一条命令返回一个角色名（单行文本）；第二条返回 JSON，含 ``AccessKeyId``、``SecretAccessKey``、``Token``、``Expiration`` 四个字段；第三条是判据——返回 ``401`` 说明 IMDSv2 已强制，返回 ``200`` 说明 IMDSv1 仍然可用，这是一条独立的 SSRF 利用路径。

第三步：Azure 元数据（Metadata 头）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Azure 的元数据端点要求 ``Metadata: true`` 请求头，这个细节同时是"能绕过部分 SSRF 过滤"的关键点。

::

    curl -s -H "Metadata: true" \
      "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/"

    # 列出可用身份
    curl -s -H "Metadata: true" \
      "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/&client_id=CLIENT_ID"

应看到：返回 JSON 含 ``access_token``、``expires_on``、``resource``。``resource`` 决定这张令牌能打开哪个面（管理面、存储、Graph），判读时先看它，再看 ``expires_on`` 还剩多久。

第四步：GCP 元数据（Metadata 头）
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
GCP 用 ``Metadata-Flavor: Google`` 头做同样的"防简单 SSRF"设计，缺这个头会直接 ``403``。

::

    curl -s -H "Metadata-Flavor: Google" \
      "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token"

    curl -s -H "Metadata-Flavor: Google" \
      "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/scopes"

应看到：第一条返回 ``access_token`` 与 ``expires_in``；第二条列出该服务账号的 scopes，这一项比令牌本身更能说明"能做什么"——比如出现 ``cloud-platform`` 就意味着几乎全权限。

第五步：容器内 hop limit 的对照实验
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
云厂商为防容器读元数据，提供"限制跳数"开关。这一步验证它是否真的生效。

::

    # 在 Pod / 容器内执行
    curl -s -m 5 -o /dev/null -w "%{http_code}\n" \
      -X PUT "http://169.254.169.254/latest/api/token" \
      -H "X-aws-ec2-metadata-token-ttl-seconds: 60"

应看到：``hop limit = 1`` 时请求超时或返回 ``401``；``hop limit = 2`` 时才通。判读要点是"容器内不通不代表主机上不通"——如果容器用了 ``hostNetwork``，跳数限制就不再起作用。

第六步：把凭据对到提权路径
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
拿到一个低权限凭据后，按"它允许我做哪一类动作"分流，三类路径覆盖了大部分真实案例：

- 自我授权型：``iam:CreatePolicyVersion``、``iam:SetDefaultPolicyVersion``、``iam:AttachUserPolicy``、``resourcemanager.projects.setIamPolicy``。判据是"我能改自己的策略"。
- 角色传递型：``iam:PassRole`` 加 ``lambda:CreateFunction``、``ec2:RunInstances``、``glue:CreateDevEndpoint``；GCP 侧对应 ``iam.serviceAccounts.actAs``。判据是"我能把高权限角色交给新资源"。
- 横向取数型：``sts:AssumeRole``、``ssm:SendCommand``、``secretsmanager:GetSecretValue``、``ssm:GetParameter``，以及 ``ec2:DescribeInstanceAttribute`` 读启动脚本里的明文密钥。判据是"我能从 A 走到 B，或读到 B 的口令"。

::

    # 枚举型验证：把当前凭据的权限逐个试出来（只在自己的账号里做）
    aws iam list-attached-user-policies --user-name USER
    aws iam list-user-policies --user-name USER
    aws sts assume-role --role-arn ROLE_ARN --role-session-name probe

应看到：``list-*`` 返回策略名而非内容，需要再 ``get-policy-version`` 才能看到动作清单；``assume-role`` 成功时返回一组新的临时凭据，说明信任链是通的。判读标准是"新凭据的 ``Arn`` 比原凭据权限更高"，这才叫提权。

第七步：枚举工具的定位与用法
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
工具只解决"快"，判断仍要人来下。

::

    python3 enumerate-iam.py --access-key ACCESS_KEY --secret-key SECRET_KEY
    cloudfox aws --profile PROF all-checks
    prowler aws -M csv -o RESULT_DIR
    pacu    # 交互式，先 whoami 再按模块推进

应看到：``enumerate-iam`` 逐条打 API 并标注 ``success`` / ``denied``；``cloudfox`` 输出"谁能做什么"的资产视图；``prowler`` 给出配置层面的合规结果。判读要点是区分"API 通了"和"权限真的有用"：很多只读 API 返回成功但不构成危害。

验证与判读
----------------------------------------
三条判据，从弱到强：拿到令牌（``access_token`` / ``SecretAccessKey`` 存在）；令牌可用（能用它调一个需要鉴权的 API 并返回 200）；令牌权限足够（能读到其他服务的密钥或能创建资源）。

失败时先查三件事：网络层是否阻断（安全组、NetworkPolicy、出口白名单）；元数据是否被强制升级（IMDSv2 的 ``401``、GCP 的 ``403`` 缺头）；凭据是否已过期（对比 ``Expiration`` 与当前时间，临时凭据通常只有几分钟到几小时）。

常见坑
----------------------------------------
- 只试 IMDSv1：强制 IMDSv2 的实例上直接 GET 必然 401，于是误判"元数据不可达"。
- 忘了 Azure 与 GCP 的必需请求头：缺 ``Metadata: true`` 或 ``Metadata-Flavor`` 就是 403，误判为封禁。
- 把 ``GetCallerIdentity`` 当权限证明：它对任何有效凭据都返回成功，不说明能做任何事。
- 忽略 hop limit 与 ``hostNetwork`` 的关系：容器内不通就以为安全，主机侧其实完全可达。
- 拿到密钥不测有效期：拿一个已吊销的密钥做半天实验，浪费在无用的排查上。

练习
----------------------------------------
1. 用 LocalStack 造三个不同权限的 IAM 用户，写出各自"能读什么、能写什么"的结论。
2. 在实例上开一条 SSRF 漏洞（本地靶场），用 GET 参数把元数据响应带出来，说明需要的请求头。
3. 给一个具备 ``iam:PassRole`` 的身份，构造一条到更高权限的路径，只写到"能验证成功"为止。
4. 对比同一账号下 IMDSv1 与 IMDSv2 的响应差异，写出加固前后的判据变化。
5. 组合题：一个 EKS Pod 既有 ServiceAccount Token 又能访问元数据，说明两条路各自的权限上限，以及 OIDC 联邦如何把两条路合并成一条可审计的路。

小结
----------------------------------------
云上边界是身份，不是网段。凭据四类来源里，泄露的静态密钥最常见，元数据最容易被 SSRF 借道。判据三档：拿到、可用、够权。防御三件事：强制 IMDSv2 并限制跳数、用 SCP 与权限边界做减法、用 OIDC 联邦替掉长期密钥。

参考链接
----------------------------------------
- `AWS IAM 最佳实践 <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html>`_
- `Microsoft Cloud Security Benchmark <https://learn.microsoft.com/security/benchmark/azure/>`_
- `Stratus Red Team <https://stratus-red-team.cloud/>`_
- `CloudFox <https://github.com/BishopFox/cloudfox>`_
