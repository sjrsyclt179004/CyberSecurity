SSL/TLS：握手、证书链与配置判读
========================================

本节导学
----------------------------------------
学完本节，你能用 ``openssl s_client`` 把一次握手的协议版本、套件、证书链、验证结果全部读出来，能判断"证书链不完整""主机名不匹配""仍在协商弱套件"这三类最常见问题，并说清 TLS 1.2 与 1.3 在明文可见量上的差别。前置是 basic 的 TCP 与 http 页的报文概念。真实工作中这一页对应三件事：确认目标是不是真的在用现代 TLS、排查客户端"证书不可信"到底是谁的问题、在流量侧判断哪些握手还带着明文元数据。

原理：在不可信信道上补上认证与机密
----------------------------------------
SSL 全称 Secure Sockets Layer（安全套接字层），由网景公司在 1994 年设计，用于 Web 的安全传输，目标是为通信提供机密性、认证性与数据完整性。SSL 1.0、2.0、3.0 由网景设计和维护，从 3.1 起由 IETF 接管并更名为 TLS（Transport Layer Security），此后有 TLS 1.0、1.1、1.2、1.3。

如名字所说，它只保障传输层这一段的安全性；也因为依赖证书机制做点对点认证，它保护不了多跳端到端通信——中间任何一跳解密后就是明文。

四个安全目标，各由一个机制支撑：

- 认证性：用数字证书认证服务端（客户端可选），防止身份伪造。这是 PKI 的职责。
- 机密性：用协商出的对称密钥加密，防止第三方窃听。
- 完整性：用消息认证码保障数据未被篡改。
- 重放保护：用隐式序列号，让重复的密文记录无法被接受。

用寄挂号信类比：信封上的火漆印证明"这封信确实来自印章主人"（证书），信纸内容用只有双方知道的密码写（对称密钥），每页编号防止抽页与重复投递（序列号）。印章可以伪造，所以真正起作用的是"你事先就认识并信任那个印章"——这就是根证书预置的意义。

因果链：TLS 被设计成两阶段协议。握手阶段认证对方身份、协商安全参数、密码套件与主密钥（MasterSecret），后续所有会话密钥都由它派生；握手完成后进入应用阶段，双方用协商好的密钥通信。所有攻击面都集中在这两个阶段：握手阶段的参数可被降级、可被重放，应用阶段的记录可被截断、可被填充攻击。

子协议
----------------------------------------
TLS 内部由几个子协议分工，理解它们才能看懂抓包里的一条记录属于谁：

- 握手协议（Handshake）：协商版本、随机数、密码套件，交换证书与密钥参数，最终得到会话密钥。
- 记录协议（Record）：规定收发的基本单位"记录"，负责分段、压缩（1.3 已移除）、MAC、加密。
- 变更密码规范协议（Change Cipher Spec）：一条通知，告诉对方"后面的数据都用新密钥加密"。1.3 保留它只为兼容中间设备。
- 警报协议（Alert）：报告异常，分 fatal 与 warning 两级，fatal 直接断连。

握手消息清单（TLS 1.2 完整握手序）
----------------------------------------
- ``Client Hello``：客户端版本、GMT Unix 时间、随机字节、支持的套件与扩展（SNI、ALPN 都在这）。
- ``Server Hello``：服务端选定版本与套件、自己的随机字节。
- ``Certificate``：发送自身证书链，接收方验证，不通过就中断握手。
- ``Server Key Exchange``：传递服务端公钥参数（ECDHE 时必需）。
- ``Server Hello Done``：表示服务端这一轮说完了。
- ``Client Key Exchange``：客户端发送自己的公钥参数，双方据此算出主密钥。
- ``Change Cipher Spec``：声明切换密钥。
- ``Encrypted Handshake Message``：用新密钥加密一段固定内容，互验密钥协商是否正确。
- ``New Session Ticket``：服务端发放会话票据，供后续快速恢复。
- ``Application Data``：真正的应用层数据。
- ``Encrypted Alert``：加密后的告警，常见于正常关闭连接。

TLS 1.2 与 1.3 的差别
----------------------------------------
按"对判读有什么影响"列四条：

- 明文可见量：1.2 的证书、套件、密钥参数全部明文；1.3 的 ``ServerHello`` 之后全部加密，抓包只能看到版本、套件与 SNI，看不到证书。
- 密钥交换：1.2 允许静态 RSA（客户端用服务端公钥加密预主密钥，没有前向安全性）；1.3 只保留 (EC)DHE 与 PSK，默认前向安全。
- 握手轮次：1.2 两个往返；1.3 一个往返，并支持 0-RTT 恢复，代价是 0-RTT 数据可被重放——涉及状态变更的请求不应走 0-RTT。
- 被移除的算法：RSA 密钥传输（无前向安全）、CBC 模式（BEAST、Lucky 13）、RC4（HTTPS 下不安全）、SHA-1（建议换 SHA-2）、任意 DH 组（CVE-2016-0701）、输出密码（FREAK、LogJam）；同时不再允许压缩与重协商，DSA 证书不再可用。1.3 引入 PSK 作为新的密钥协商机制。

证书链与校验
----------------------------------------
一条链通常三级：站点证书（leaf）→ 中间证书（intermediate）→ 根证书（root）。浏览器只预置根证书，中间的必须由服务端一并发下来，否则客户端只能凭已有缓存或 AIA 抓取补齐，往往失败。

校验按顺序做四件事：签名逐级验证到受信根、有效期检查、主机名匹配（比对 SAN，不再看 CN）、用途与吊销状态检查（EKU、OCSP/CRL）。

判读要点：``Verify return code`` 非 0 就是具体故障码，常见 20（无法取得本地签发者，通常是缺中间证书）、10（证书过期）、62（主机名不匹配）、19（自签证书不在信任库）。这四个码基本覆盖了实际工作中的九成问题。

分类与判断：配置错误的四种位置
----------------------------------------
按"错误发生在哪一层"分四类，判据是验证结果与协商结果：

- 链层面：缺中间证书、根证书错配、链顺序颠倒。判据是 code 20 或部分客户端能用、部分不能用（缓存差异）。
- 证书内容层面：域名不在 SAN 里、已过期、密钥太短、签名算法用 SHA-1。判据是 code 62、10，或浏览器明确报"不安全"。
- 协议与套件层面：仍开 TLS 1.0/1.1、仍协商 CBC 或 3DES、支持不安全重协商。判据是用指定版本与套件能握手成功。
- 部署策略层面：无 HSTS、无 OCSP Stapling、无证书透明、0-RTT 对写操作开放、客户端代码里关闭校验或信任用户提供的 CA。判据是响应头与客户端代码，不是端口扫描。

前置知识速查
----------------------------------------
动手前必须会的五件事：

- 连谁与断输入：``openssl s_client -connect TARGET:443`` 必须带 ``-servername TARGET`` 才有 SNI；末尾加 ``</dev/null``，否则会挂在交互等待。
- 验证结果与取证书：看 ``Verify return code`` 一行；``-showcerts`` 打印整条链，管道接 ``openssl x509 -noout -text`` 解析第一张。
- 指定版本与套件：``-tls1_2`` 固定版本，``-cipher`` 指定 1.2 及以下套件，``-ciphersuites`` 指定 1.3 套件。
- 名字的两层含义：``-servername`` 决定服务端给哪张证书，``-verify_hostname`` 决定客户端认不认，两者要分开测。

环境准备
----------------------------------------
一个本地 HTTPS 服务即可完成全部实验，同时留一个自签证书场景练"链不完整"：

::

    # 自签一张证书，故意只给服务端配 leaf，不配中间证书
    openssl req -x509 -newkey rsa:2048 -nodes -days 30 -keyout lab.key -out lab.crt -subj "/CN=lab.example.com"
    docker run -d --name lab-tls -p 8443:443 \
      -v "$PWD/lab.crt:/etc/nginx/cert.crt:ro" \
      -v "$PWD/lab.key:/etc/nginx/cert.key:ro" nginx:alpine

应看到：``openssl s_client -connect 127.0.0.1:8443 </dev/null`` 输出 ``Verify return code: 19 (self-signed certificate)``。这就是"链不完整"的最小复现。

分步实操
----------------------------------------
第一步：看整条链与验证结果
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：一次连接拿到协议版本、套件、链、验证码四件事。

::

    openssl s_client -connect TARGET:443 -servername TARGET -showcerts </dev/null

    # 只看关键几行
    openssl s_client -connect TARGET:443 -servername TARGET </dev/null 2>/dev/null | \
      grep -E 'Protocol|Cipher|Verify return code|subject=|issuer='

应看到：``Protocol : TLSv1.3``、``Cipher : TLS_AES_128_GCM_SHA256``、``Verify return code: 0 (ok)``，以及 ``subject=`` 与 ``issuer=`` 不相同的两行。判读要点：``subject`` 与 ``issuer`` 相同说明是自签；链里只有一张却报 code 20，说明服务端没发中间证书。

第二步：解析证书内容
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把证书当数据看——SAN、有效期、签名算法、密钥长度。

::

    openssl s_client -connect TARGET:443 -servername TARGET </dev/null 2>/dev/null | \
      openssl x509 -noout -text | grep -EA2 'Subject Alternative Name|Not After|Signature Algorithm|Public-Key'

应看到：``DNS:`` 后列出该证书覆盖的所有域名，``Not After`` 是到期时间，``Signature Algorithm`` 若是 ``sha1WithRSAEncryption`` 就该淘汰。判读要点：现代浏览器只认 SAN，CN 已不参与匹配；SAN 里出现通配符 ``*.example.com`` 时要确认它覆盖不到多级子域。

第三步：按版本逐个试
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：确认目标是否仍接受已淘汰的协议版本。

::

    openssl s_client -connect TARGET:443 -servername TARGET -tls1 </dev/null
    openssl s_client -connect TARGET:443 -servername TARGET -tls1_1 </dev/null
    openssl s_client -connect TARGET:443 -servername TARGET -tls1_2 </dev/null
    openssl s_client -connect TARGET:443 -servername TARGET -tls1_3 </dev/null

应看到：低版本被拒时输出 ``no protocols available`` 或 ``alert handshake failure``，且 ``Verify return code`` 不出现；能握手时打印完整会话信息。判读要点：现代 OpenSSL 默认可能已禁用旧版本，测"服务端支不支持 1.0"要用支持该版本的客户端，或改用 ``nmap --script ssl-enum-ciphers`` 交叉验证。

第四步：测弱套件
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：分别对 1.2 与 1.3 指定套件，验证服务端是否还留后门配置。

::

    # TLS 1.2 及以下：试 3DES 与 CBC
    openssl s_client -connect TARGET:443 -servername TARGET -tls1_2 -cipher '3DES' </dev/null
    openssl s_client -connect TARGET:443 -servername TARGET -tls1_2 -cipher 'AES128-SHA' </dev/null

    # TLS 1.3 只能指定 1.3 套件名
    openssl s_client -connect TARGET:443 -servername TARGET -tls1_3 \
      -ciphersuites 'TLS_AES_256_GCM_SHA384' </dev/null

    # 一次看全所有可协商套件，比自己枚举省事
    nmap --script ssl-enum-ciphers -p 443 TARGET

应看到：被禁的套件报 ``no ciphers available``；仍可协商时输出 ``Cipher is DES-CBC3-SHA`` 一类结果，并在 nmap 输出里标成 ``weak``。判读要点：``Cipher is (NONE)`` 说明握手失败而不是成功；nmap 的 ``least strength`` 一行给出整体评级。

第五步：验证主机名匹配
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用错误的主机名连接，看客户端是否拒绝，理解 SNI 与证书名的区别。

::

    openssl s_client -connect TARGET:443 -servername WRONG_HOST </dev/null
    openssl s_client -connect TARGET:443 -servername TARGET -verify_hostname TARGET </dev/null

应看到：``-servername WRONG_HOST`` 时服务端可能返回默认站点证书，``-verify_hostname`` 校验失败则报 ``verify error:num=62`` 或直接中断。判读要点：SNI 决定"服务端给哪张证书"，``-verify_hostname`` 决定"客户端认不认"，两者必须对齐；只改 ``-servername`` 不校验，是测试虚拟主机的常用手法。

验证与判读
----------------------------------------
成功判据：你能给出目标的三元结论——协议版本最低是多少、证书链是否完整、是否还有弱套件。失败时先查三件事：

1. 连不上或立刻断开：确认端口、确认是否需要 SNI、确认中间设备是否做了 TLS 拦截。
2. 验证码不是 0 但浏览器正常：浏览器可能走 AIA 自动补齐中间证书，说明服务端链不完整，属于真实缺陷。
3. 版本测试结果矛盾：客户端本身可能已禁用旧协议，换工具（nmap、testssl.sh）交叉验证。

常见坑
----------------------------------------
- 忘记 ``</dev/null``：命令挂在交互输入，看起来像"卡死"。
- 不带 ``-servername``：拿到的是默认虚拟主机证书，结论完全错位。
- 用 1.3 环境测 1.2 套件名：两类套件命名空间不同，参数给错会误判为"不支持"。
- 把自签证书当漏洞：内网自签是设计选择，问题在于是否有受控的信任分发。
- 只看证书不看配置：HSTS、0-RTT、重协商策略这些都在响应头与行为里，不在证书里。

练习
----------------------------------------
1. 对一个站点跑 ``openssl s_client``，抄下协议版本、套件、验证码三行，并解释每行含义。
2. 解析其证书的 SAN 与到期时间，判断是否存在多域名共用与即将过期风险。
3. 逐个测 TLS 1.0 到 1.3，给出"最低可接受版本"的结论与证据。
4. 用 ``nmap --script ssl-enum-ciphers`` 交叉验证弱套件结论，指出两份结果的差异原因。
5. 组合题：构造一个"链完整、主机名匹配、但套件仍是 3DES"的场景，说明为什么它依然不合格，并写出修复配置的两个要点。

小结
----------------------------------------
TLS 用证书补认证、用协商出的对称密钥补机密；判据是版本、套件、链与验证码，动作是 ``s_client`` 单点看全再用 nmap 批量交叉。

参考链接
----------------------------------------
- `RFC 8446 The Transport Layer Security (TLS) Protocol Version 1.3 <https://www.rfc-editor.org/rfc/rfc8446>`_
- `RFC 5246 The Transport Layer Security (TLS) Protocol Version 1.2 <https://www.rfc-editor.org/rfc/rfc5246>`_
- `RFC 7568 Deprecating Secure Sockets Layer Version 3.0 <https://www.rfc-editor.org/rfc/rfc7568>`_
- `OpenSSL s_client documentation <https://docs.openssl.org/master/man1/openssl-s_client/>`_
