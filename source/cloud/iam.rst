云身份与 IAM 安全
========================================

简介
----------------------------------------
传统网络以边界划分信任，云上以身份划分信任。一个静态 AccessKey、一张实例的 IAM 角色、一个 ServiceAccount Token，往往等价于“某台机器在网络里的全部权限”。因此云安全的攻防主线通常不是漏洞利用，而是凭据获取与权限提升。

本章围绕三件事展开：凭据从哪里来、拿到凭据能做什么、如何把权限收敛到必要范围。

身份模型
----------------------------------------
不同云的术语不同，但结构相似：

- 账号 / 租户：资源的顶层隔离单元，跨账号通常是高价值目标
- 主体：用户、角色、服务账号、实例身份、联邦身份
- 策略：允许/拒绝的动作与资源，显式拒绝优先
- 信任关系：谁能扮演某个角色（角色信任策略、工作负载身份联邦）
- 临时凭据：STS / Managed Identity Token / 服务账号 Token，有过期时间
- 边界控制：SCP、权限边界、组织策略、条件（源 IP、MFA、时间）

IAM 出问题的典型形态是“权限比业务所需大得多”，而不是策略写错一个字符。

凭据来源
----------------------------------------
- 实例元数据服务（IMDS）与容器元数据
- 环境变量：``AWS_ACCESS_KEY_ID``、``AZURE_CLIENT_SECRET``、``GOOGLE_APPLICATION_CREDENTIALS``
- 配置文件：``~/.aws/credentials``、``~/.config/gcloud``、``~/.azure``
- 容器内挂载：Kubernetes ServiceAccount Token、Docker 配置中的仓库凭据
- CI/CD：流水线变量、构建日志、制品中的配置
- 代码仓库：硬编码密钥、``.env``、误提交的历史版本
- 应用自身：SSRF 打通元数据、文件读取读到凭据、日志打印出令牌
- 第三方：SaaS 集成、OAuth 授权、供应链厂商

元数据服务
----------------------------------------
元数据服务是云主机上最容易被 SSRF 利用的目标，因为它不需要任何凭据即可访问。

AWS：

::

    # IMDSv2（需要先取 token）
    TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
        -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
    curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
        http://169.254.169.254/latest/meta-data/iam/security-credentials/
    curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
        http://169.254.169.254/latest/meta-data/iam/security-credentials/ROLE_NAME

    # IMDSv1（未强制 token 时仍可直接 GET）
    curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/

Azure（需要 ``Metadata: true`` 头，这是绕过部分 SSRF 过滤的关键点）：

::

    curl -s -H "Metadata: true" \
        "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://management.azure.com/"

GCP（需要 ``Metadata-Flavor: Google`` 头）：

::

    curl -s -H "Metadata-Flavor: Google" \
        "http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token"

阿里云 / 腾讯云：

::

    curl -s http://100.100.100.200/latest/meta-data/
    curl -s http://metadata.tencentyun.com/latest/meta-data/

加固要点：强制 IMDSv2、把 hop limit 设为 1（阻止容器内访问）、为元数据访问加网络策略、在应用层禁止任意 URL 请求。

权限提升路径
----------------------------------------
AWS 常见路径（拿到低权限凭据后的横向方式）：

- ``iam:CreatePolicyVersion`` / ``iam:SetDefaultPolicyVersion``：给自己挂管理员策略
- ``iam:AttachUserPolicy`` / ``iam:PutUserPolicy``：直接附加高权限策略
- ``iam:PassRole`` + ``lambda:CreateFunction`` / ``ec2:RunInstances`` / ``glue:CreateDevEndpoint``：把高权限角色传给新资源
- ``sts:AssumeRole``：按信任链逐级跳到更高权限角色
- ``ssm:SendCommand``：在已托管的实例上执行命令
- ``secretsmanager:GetSecretValue`` / ``ssm:GetParameter``：读取数据库与其他系统的凭据
- ``ec2:DescribeInstanceAttribute`` + ``userData``：读取启动脚本里的明文密钥

Azure 常见路径：

- 托管的 Managed Identity 被赋予订阅级 Contributor/Owner
- 通过自动化账户（Runbook、Automation Account）执行脚本
- 应用注册的客户端密钥长期有效且权限过大
- 通过 ``Microsoft.ManagedIdentity`` 获取任意资源的令牌

GCP 常见路径：

- ``iam.serviceAccounts.actAs`` 冒充高权限服务账号
- ``resourcemanager.projects.setIamPolicy`` 直接授予自己角色
- 服务账号密钥文件（JSON）长期有效
- 默认计算服务账号被赋予 Editor

枚举与利用工具
----------------------------------------
::

    # AWS
    aws sts get-caller-identity
    aws iam list-attached-user-policies --user-name USER
    aws iam list-user-policies --user-name USER
    python3 enumerate-iam.py --access-key AK --secret-key SK

    # Azure
    az login --service-principal -u APP_ID -p SECRET --tenant TENANT
    az account list
    az role assignment list --assignee OBJECT_ID

    # GCP
    gcloud auth activate-service-account --key-file sa.json
    gcloud projects list
    gcloud iam service-accounts list

常用工具：Pacu（AWS 攻击框架）、CloudFox（枚举与路径发现）、ScoutSuite / Prowler（配置审计）、Stratus Red Team（攻击模拟，用于验证检测能力）。

存储与配置错误
----------------------------------------
- 对象存储公开读/写：S3 ACL、OSS Bucket Policy、GCS 统一权限
- 快照与镜像公开：EBS/RDS 快照共享、公共 AMI 中残留凭据
- 密钥明文存放：Terraform state、CloudFormation 输出、Kubernetes Secret（默认只做 base64）
- 日志与监控：CloudTrail 关闭、日志桶可被覆盖、告警未配置
- 网络暴露：安全组 0.0.0.0/0 开放数据库与管理端口

防御建议
----------------------------------------
- 默认拒绝 + 最小权限，用 IAM Access Analyzer / 权限使用分析持续收敛
- 组织级防护：SCP / 组织策略 / 权限边界限制高危动作（如禁用创建长期 AccessKey）
- 强制短时凭据：OIDC 联邦替代长期密钥，CI 使用工作负载身份
- 强制 IMDSv2 并限制 hop limit
- 分离账号：生产、测试、数据、日志落在不同账号，跨账号只走明确的角色信任
- 审计与检测：CloudTrail / Activity Log / Cloud Audit Logs 全量开启并集中存储，针对 ``CreatePolicyVersion``、``AttachUserPolicy``、``GetSecretValue``、``AssumeRole`` 异常调用做告警
- 密钥轮转与泄露响应：建立“发现即轮换”的流程，并保留旧凭据的吊销记录

参考链接
----------------------------------------
- `AWS IAM 最佳实践 <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html>`_
- `Microsoft Cloud Security Benchmark <https://learn.microsoft.com/security/benchmark/azure/>`_
- `Google Cloud Security Best Practices <https://cloud.google.com/security/best-practices>`_
- `Stratus Red Team <https://stratus-red-team.cloud/>`_
- `CloudFox <https://github.com/BishopFox/cloudfox>`_