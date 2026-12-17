云安全速查清单
========================================

本节导学：什么时候查
----------------------------------------
做云上评估前先过一遍：需要标准原文、要核对元数据服务的利用条件、要找存储与身份的加固依据、或者要给报告补来源时。条目按主题分组，每条一句用途；VPC 排查细节见 ``cloudnetwork``，容器与编排见 ``docker`` 与 ``k8s`` 两章。

文档与标准
----------------------------------------
- `Kubernetes Documentation <https://kubernetes.io/docs/home/>`_ ：编排侧的最终依据，对象与字段以此为准。
- `OpenStack wiki <https://wiki.openstack.org/wiki/Main_Page/>`_ ：私有云 IaaS 的组件与部署资料。
- `NSA, CISA release Kubernetes Hardening Guidance <https://www.nsa.gov/News-Features/Feature-Stories/Article-View/Article/2716980/nsa-cisa-release-kubernetes-hardening-guidance/>`_ ：官方加固指引原文，Pod 安全与网络隔离部分最常用。
- `Kubernetes Hardening Guidance 中文整理 <https://github.com/rootsongjc/kubernetes-hardening-guidance>`_ ：同一份指引的中文梳理，便于快速对照条款。
- `NIST SP 800-145 云计算定义 <https://csrc.nist.gov/pubs/sp/800/145/final>`_ ：IaaS、PaaS、SaaS 的权威定义，讲责任边界时引用。
- `NIST SP 800-190 容器安全指南 <https://csrc.nist.gov/pubs/sp/800/190/final>`_ ：容器各层风险与对策的对照表。
- `NIST SP 800-207 零信任架构 <https://csrc.nist.gov/pubs/sp/800/207/final>`_ ：云上默认不信任的设计依据，讲边界模糊化时引用。

元数据与凭据
----------------------------------------
- `Exploiting SSRF in AWS Elastic Beanstalk <https://notsosecure.com/exploiting-ssrf-in-aws-elastic-beanstalk/>`_ ：从 SSRF 到实例元数据再到临时凭据的完整链，判断"这个 SSRF 值多少"时看它。
- `AWS 实例元数据服务文档 <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html>`_ ：IMDSv2 的启用方式与 v1 的风险，加固元数据侧的第一手资料。
- `AWS IAM 安全最佳实践 <https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html>`_ ：最小权限、角色代替长期密钥、根账号保护的标准清单。
- `Azure 安全最佳实践 <https://learn.microsoft.com/azure/security/fundamentals/best-practices-and-patterns>`_ ：托管标识与网络隔离的做法，跨云对照时用。

网络
----------------------------------------
- `Amazon VPC 文档 <https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html>`_ ：子网、路由表、安全组与 NACL 的官方定义。
- `Google Cloud VPC 文档 <https://cloud.google.com/vpc/docs>`_ ：VPC 网络与防火墙规则的模型差异，多云评估时避免套用单一厂商假设。
- `Azure 虚拟网络文档 <https://learn.microsoft.com/azure/virtual-network/>`_ ：VNet、NSG 与对等连接的配置入口。

云存储
----------------------------------------
- `ceph <https://github.com/ceph/ceph>`_ ：主流开源分布式存储实现，私有云对象存储与块存储的基础。
- `ceph tracker <https://tracker.ceph.com/>`_ ：漏洞与缺陷跟踪，核对某版本问题的依据。
- `S3 存储桶安全最佳实践 <https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html>`_ ：桶策略、加密与访问日志的官方清单，判"是否公开可读"时对照。

加固基线
----------------------------------------
- `CIS Benchmarks <https://www.cisecurity.org/cis-benchmarks>`_ ：云平台与操作系统的条款总入口，整改清单按编号落地最省事。
- `AWS Well-Architected 安全支柱 <https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html>`_ ：云上安全设计的检查维度，做整体评估时当提纲用。
- `OWASP Serverless Top 10 <https://owasp.org/www-project-serverless-top-10/>`_ ：函数计算的风险清单，评估 Serverless 侧时用它分类。
- `AWS Lambda 安全文档 <https://docs.aws.amazon.com/lambda/latest/dg/lambda-security.html>`_ ：执行角色与事件源权限边界的说明。
- `NIST SP 800-53 控制目录 <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>`_ ：控制项编号的权威来源，等保与合规映射时对照。

审计与身份
----------------------------------------
- `AWS CloudTrail 文档 <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html>`_ ：API 调用审计入口，事后复盘与越权溯源靠它。
- `Azure 活动日志 <https://learn.microsoft.com/azure/azure-monitor/essentials/activity-log>`_ ：订阅级操作记录，多云审计口径对齐时用。
- `Google Cloud 审计日志 <https://cloud.google.com/logging/docs/audit>`_ ：管理员活动日志与数据访问日志的差别，决定开哪个。
- `AWS Organizations 服务控制策略 <https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html>`_ ：组织级权限上限，防止单账号越权到全局。
- `Azure 托管标识 <https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/overview>`_ ：用平台身份替代长期密钥，消除凭据泄漏面。
