常见术语
========================================

本节导学
----------------------------------------
学完这一页，你能把报告与日志里出现的缩写归到"协议、攻击、防御、运维"四类之一，并在需要时用一条命令反查它的出处。

什么时候查这一页
----------------------------------------
- 读报告、看日志时遇到一串英文缩写，想知道它指的是协议、组件还是防御手段
- 写测试方案要用术语对齐，避免"审计"与"监测"混用
- 判断某个词是本工程的哪一类：协议、攻击、防御还是运维
- 与甲方沟通时需要一个中英对照的说法

怎么用
----------------------------------------
::

    # 在本页与全工程里反查一个缩写
    grep -rn 'KDC' --include='*.rst' . | head

应看到：命中若干页面，本页给出定义与归类，其它页面给出用法。缩写重复率很高（如 AS 既可以是 Authentication Server 也可以是 Autonomous System），查的时候带上上下文。

Windows 组件
----------------------------------------
用途：做 Windows 侧的攻防与取证时，这些是本机与域内交互的基本构件。
- WMI (Windows Management Instrumentation)、ETW (Event Tracing for Windows)、WFP (Windows Filtering Platform)
- MS-RPC (Microsoft Remote Procedure Call)、MS-SAMR (Security Account Manager Remote Protocol)、MS-SCMR (Service Control Manager Remote Protocol)
- MS-DRSR (Directory Replication Service Remote Protocol)、MS-TSCH (Task Scheduler Service Remoting Protocol)、DCOM (Distributed Component Object Model)

网络协议
----------------------------------------
用途：判断一次流量是什么协议、走哪个端口、能不能被中间设备解析。
- LDAP（轻型目录访问协议 Lightweight Directory Access Protocol）、DN（标识名 Distinguished Name）、RDN（相对标识名 Relative Distinguished Name）
- SMB（服务器消息块 Server Message Block）、CIFS（网络文件共享系统 Common Internet File System）、NFS（网络文件系统 Network File System）
- SMTP (Simple Mail Transfer Protocol)、POP3 (Post Office Protocol 3)、IMAP (Internet Mail Access Protocol)、HTTP (HyperText Transfer Protocol)、HTTPS (HTTP over SSL)
- SNMP（简单网络管理协议 Simple Network Management Protocol）、DHCP（动态主机配置协议 Dynamic Host Configuration Protocol）、RPC（远程过程调用 Remote Procedure Call）
- JDWP (Java Debug Wire Protocol)、SPN (Service Principal Names)、SASL（简单身份验证 Simple Authentication and Security Layer）
- LLMNR（链路本地多播名称解析 Link-Local Multicast Name Resolution）、DCE/RPC (Distributed Computing Environment / Remote Procedure Calls)

路由系统
----------------------------------------
用途：读网络拓扑与路由策略，判断可达性与绕行路径。
- AS（自治系统 Autonomous System）、IGP（内部网关协议）、EGP（外部网关协议）、域内路由选择 (interdomain routing)、域间路由选择 (intradomain routing)
- RIP（路由信息协议 Routing Information Protocol）、OSPF（开放最短路径优先 Open Shortest Path First）、DRP (Dynamic Routing Protocols)
- FHRP（首跳冗余性协议 First Hop Redundancy Protocols）、HSRP（热备份路由器协议 Hot Standby Router Protocol）、VRRP（虚拟路由冗余协议 Virtual Router Redundancy Protocol）、GLBP（网关负载均衡协议 Gateway Load Balancing Protocol）
- NAT（网络地址转换 Network Address Translation）、PPP（点对点协议 Point-to-Point Protocol）、STP（生成树协议 Spanning Tree Protocol）、QUIC (Quick UDP Internet Connections)

网络应用与认证
----------------------------------------
用途：判断证书、邮件与身份体系的可信依据。
- CT（证书透明度 Certificate Transparency）、CAA（DNS 证书颁发机构授权 DNS Certification Authority Authorization）、ALG（应用级网关 Application Level Gateway）
- KDC（密钥分发中心 Key Distribution Center）、AS（认证服务器 Authentication Server）、TGS（票据授权服务器 Ticket Granting Server）
- TGT（票据授权票据，票据的票据 Ticket Granting Ticket）、SS（特定服务提供端 Service Server）
- SSO（单点登录 Single Sign-On）、2FA（双因素认证 Two-Factor Authentication）、MFA（多因素认证 Multi-Factor Authentication）、OTP（一次性密码 One-Time Password）

安全策略与邮件认证
----------------------------------------
用途：判断一封邮件或一个跨域请求为什么被放行或被拒。
- CORS（跨域资源共享策略 Cross-Origin Resource Sharing）
- SPF（发件人策略框架 Sender Policy Framework）、DKIM（域名密钥识别邮件 DomainKeys Identified Mail）
- DMARC（基于域名的消息认证报告与一致性协议 Domain-based Message Authentication, Reporting and Conformance）
- DNSSEC (The Domain Name System Security Extensions)、DANE（基于 DNS 的命名实体身份验证 DNS-based Authentication of Named Entities）

缺陷、瑕疵与漏洞
----------------------------------------
用途：写报告时区分"实现错误"与"设计缺陷"，两者修复成本差一个量级。
- 缺点 (defect / mistake)：软件在实现上和设计上的弱点，是缺陷和瑕疵的统称
- 缺陷 (bug)：实现层面的软件缺点，容易被发现和修复，例如缓冲区溢出
- 瑕疵 (flaw)：设计上的缺点，难以察觉，往往需要人工分析才能发现；典型是错误处理或恢复模块导致程序不安全或失效
- 漏洞 (vulnerability)：可以用于违反安全策略的缺陷或瑕疵

测试、框架与运营
----------------------------------------
用途：选测试方法与对照标准，避免把"扫描"当成"审计"。
- IAST（交互式应用程序安全测试）、DAST（动态应用程序安全测试）、SAST（静态应用程序安全测试）
- ATT&CK™ (Adversarial Tactics, Techniques, and Common Knowledge)、横向移动 (Lateral Movement)、BAS（入侵和攻击模拟 Breach and Attack Simulation）
- SIEM（安全信息和事件管理 Security Information Event Management）、SOAR（自动化响应模型 Security Orchestration, Automation and Response）、SDL (Security Development Lifecycle)
- BSIMM（构建安全成熟度模型 Building Security In Maturity Model）、AIOps（智能运维）、RVA（风险和脆弱性评估）、CERT（计算机安全应急响应组）

攻击相关
----------------------------------------
用途：给漏洞与手法归类，方便检索与写检测规则。
- 类型：XSS（跨站脚本 Cross Site Scripting）、CSRF（跨站请求伪造 Cross-Site Request Forgery）、MITM（中间人 Man-in-the-middle）、SSRF（服务端请求伪造 Server Side Request Forgery）
- 类型：APT（高级持续威胁 Advanced Persistent Threat）、RCE（远程命令执行 / 远程代码执行 Remote Command / Code Execute）、OOB（带外数据 Out-Of-Band）
- 方式：鱼叉攻击 (Spear Phishing)、水坑攻击 (Water Holing)、DDoS（分布式拒绝服务 Distributed Denial of Service）

防御与检测
----------------------------------------
用途：分清"发现"与"阻断"，以及各类 XDR 覆盖的范围。
- IoC（Indicators of Compromise）、IoA（Indicators of Activity）
- NDR（网络检测响应）、EDR（终端检测响应）、MDR（托管检测响应）、XDR（扩展检测响应）
- ASA（自适应安全架构 Adaptive Security Architecture）、ZTNA（零信任网络访问 Zero Trust Network Access）、CSPM（云安全配置管理 Cloud Security Posture Management）
- IDS（入侵检测系统）、HIDS（主机型入侵检测系统）、HIPS（主机入侵防御系统）、RASP (Runtime Application Self-protection)、UEM（统一端点管理 Unified Endpoint Management）
- TPM（可信平台模块 Trusted Platform Module）

云与容器
----------------------------------------
用途：读云上资产与容器架构时对齐叫法，避免把 IaaS 与 PaaS 的责任边界搞混。
- 容器：CRI（容器运行时 Container Runtime Interface）、OCI（开放容器标准 Open Container Initiative）、OCF（开放容器格式标准 Open Container Format）
- 计算：EC2（弹性云计算 Elastic Compute Cloud）、ECS（阿里云弹性云计算 Elastic Compute Service）、CVM（云服务器 Cloud Virtual Machine）
- 存储：S3（简单存储服务 Simple Storage Service）、COS（对象存储 Cloud Object Storage）
- XaaS：FaaS（函数即服务）、CaaS（容器即服务）、SaaS（软件即服务）、PaaS（平台即服务）、IaaS（基础设施即服务 Insfrastructure as a Service）
- 特定平台：OCI (Oracle Cloud Infrastructure)；其他服务：IMDS（元数据服务 Instance Metadata Service）、CI（持续集成）、CD（持续交付）、ECM（边缘计算机器 Edge Computing Machine）

参考链接
----------------------------------------
- `MITRE ATT&CK <https://attack.mitre.org/>`_
- `NIST 词汇表 <https://csrc.nist.gov/glossary>`_
- `RFC Editor <https://www.rfc-editor.org/>`_
