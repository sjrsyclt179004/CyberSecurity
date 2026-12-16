ADCS
========================================

介绍
----------------------------------------
Active Directory 证书服务 (Active Directory Certificate Services，AD CS) 是微软用于实现 PKI 的服务。

证书
----------------------------------------
ADCS 中的证书是 X.509 格式的数字签名文档，用于加密、签名或身份验证等。

证书常用的属性由下述字段组成

- Subject：主题
- Public Key：公钥
- Extended Key Usages (EKUs)：扩展密钥，描述证书的对象标识符 (Object identifier, OID)
- ...

常用的 EKU OID 包括：

- 代码签名
    - OID 1.3.6.1.5.5.7.3.3
    - 证书用于签署可执行代码
- 加密文件系统
    - OID 1.3.6.1.4.1.311.10.3.4
    - 证书用于加密文件系统
- 安全电子邮件
    - OID 1.3.6.1.5.5.7.3.4
    - 证书用于加密电子邮件
- 客户端身份验证
    - OID 1.3.6.1.5.5.7.3.2
- 智能卡登录
    - OID 1.3.6.1.4.1.311.20.2.2
- 服务器认证
    - OID 1.3.6.1.5.5.7.3.1
    - 证书用于识别服务器 (例如HTTPS 证书)

证书模板
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
微软提供了证书模板的功能，方便在域内签发证书。证书模板是注册策略和预定义证书设置的集合，包含证书有效期、用途、申请者等信息。

证书注册
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
证书可以通过以下几种方式注册：

- 通过 Windows 客户端证书注册协议 (MS-WCCE)
- 通过 ICertPassage 远程协议 (MS-ICPR)
- 在 ADCS 开启了对应 Web 服务的情况下，使用 Web 服务注册
- 在服务器安装了对应服务时，通过证书注册服务 (CES) 注册
- 在服务器安装了对应服务时，使用网络设备注册服务

证书模板与攻击面
----------------------------------------
ADCS 之所以成为域内提权的核心目标，是因为证书模板的配置错误可以直接签发“可用于身份认证的证书”。拿到这类证书后，可以通过 Kerberos 的 PKINIT 以任意用户身份登录，且证书有效期通常远长于口令轮换周期。

判断模板是否危险，需要看四个属性：

- ``msPKI-Certificate-Name-Flag`` 是否包含 ``ENROLLEE_SUPPLIES_SUBJECT``\ （允许申请者自定义主题）
- 模板的注册权限（谁能注册、是否对 ``Domain Users`` 或 ``Authenticated Users`` 开放）
- 扩展密钥用法（EKU）是否包含客户端身份验证、智能卡登录、任意用途
- 是否需要管理员审批（``msPKI-Enrollment-Flag`` 中的 ``PEND_ALL_REQUESTS``）

常见 ESC 场景
----------------------------------------
ESC1：模板允许申请者提供主题，且 EKU 含客户端身份验证，普通用户即可申请“管理员”证书。

ESC2：模板 EKU 为“任意用途”，或未限制 EKU，可用于任意目的的认证。

ESC3：注册代理模板（Certificate Request Agent）配置不当，攻击者可作为代理为他人申请证书。

ESC4：模板的 ACL 过宽，普通用户对模板对象有写权限，可修改模板属性后按 ESC1 利用。

ESC5：PKI 相关对象的 ACL 过宽（CA 对象、容器、注册服务端点），可被篡改。

ESC6：CA 上设置了 ``EDITF_ATTRIBUTESUBJECTALTNAME2``，导致任意请求都可以携带自定义 SAN，即使模板本身不允许。

ESC7：CA 的管理权限配置不当（``ManageCA`` / ``ManageCertificates``），可以给自己签发或批准请求。

ESC8：NTLM Relay 到 HTTP 注册端点（``/certsrv``、CES、NDES），把机器账号的认证中继为证书申请。

此外还存在 ESC9/ESC10/ESC11 等基于强证书绑定与 RPC 中继的变体，核心都是“证书与身份绑定不严”或“注册通道未启用签名与加密”。

枚举与利用工具
----------------------------------------
::

    # 枚举 CA 与模板（Certipy）
    certipy find -u USER@DOMAIN -p PASS -dc-ip DC_IP -vulnerable -stdout
    # 申请证书
    certipy req -u USER@DOMAIN -p PASS -ca CA_NAME -template TEMPLATE -upn administrator@domain
    # 使用证书请求 Kerberos 票据
    certipy auth -pfx administrator.pfx -dc-ip DC_IP

其他常用工具：``Certify``、``Rubeus``（``asktgt /certificate``）、``PKINITtools``、``ntlmrelayx.py``（``--template`` 与 ADCS 端点配合）。

防护
----------------------------------------
- 清理模板：移除不必要的 ``ENROLLEE_SUPPLIES_SUBJECT``，收紧注册权限，要求管理员审批
- 关闭 CA 的 ``EDITF_ATTRIBUTESUBJECTALTNAME2`` 标志
- 对模板与 PKI 对象做 ACL 审计，避免普通用户拥有写权限
- 注册端点启用 HTTPS 并强制 EPA（Extended Protection for Authentication），阻断 NTLM Relay
- 禁用不必要的老协议端点（HTTP 注册、NDES），或限制来源网段
- 监控证书签发事件（CA 审计日志、事件 ID 4886/4887），关注短时间内高频申请与异常 UPN/SAN
- 高权限账号启用“强证书绑定”（StrongCertificateBindingEnforcement）并评估 KB5014754 相关策略
