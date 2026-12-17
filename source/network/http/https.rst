HTTPS：证书验证与握手实测
========================================

本节导学
----------------------------------------
学完本节，你能用 ``openssl s_client`` 读出目标站点的协议版本、套件、证书链与到期时间，能判断"证书不合法"具体错在哪一环，能说清 TLS 1.2 与 1.3 在密钥交换上的差别，并知道为什么 1.3 之后被动抓包只剩元数据。前置是 http/http 的报文与 crypto 章的对称加密概念。真实工作中这一页是资产测绘与配置审计的常规动作。

能做什么
----------------------------------------
HTTPS（HyperText Transfer Protocol over Secure Socket Layer）可以理解为 HTTP 加 SSL/TLS，即在 HTTP 下加入 SSL 层，HTTPS 的安全基础是 SSL。它解决三件事：传输加密、服务端身份认证、内容完整性。

握手分两段，理解这两段就理解了全部：

- 证书验证阶段：浏览器发起 HTTPS 请求；服务端返回证书，证书包含颁发机构信息、公钥、公司信息、域名、有效期、指纹；客户端验证证书是否合法，不合法则提示告警。
- 数据传输阶段：证书验证合法后，客户端在本地生成随机数，用公钥加密后传给服务端；服务端用私钥解密得到该随机数；双方用它构造对称加密算法，对后续内容加密传输。

CA（Certificate Authority）是颁发数字证书的机构，负责发放和管理数字证书，作为电子商务中受信任的第三方，承担公钥体系中公钥合法性检验的责任。判断要点：这套"公钥加密随机数"的描述对应 RSA 密钥传输（TLS 1.2 及以前可选的套件）；TLS 1.3 已取消该模式，改用 ECDHE 交换，双方各自算出同一份共享密钥，因此即使拿到服务器私钥也无法解密历史流量——前向保密就是从这里来的。

判断一个站点是否"配好了"，看四件事：证书链是否完整、域名是否匹配（含 SAN）、有效期与吊销状态、协议版本与套件是否还有弱项。

环境准备
----------------------------------------
不需要靶场，对任意授权目标用同一组命令即可；本地起一个自签站点方便观察失败态：

::

    openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 1 -subj '/CN=example.com'
    openssl s_server -accept PORT -cert cert.pem -key key.pem -www

应看到：``s_server`` 打印 ``ACCEPT`` 并在 ``https://TARGET:PORT/`` 上提供服务；浏览器访问会报证书不受信任，这正是"验证失败"的样本。

分步实操
----------------------------------------
第一步：一次读全握手信息
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：``-servername`` 必须带，否则拿到的是默认站点证书。

::

    openssl s_client -connect TARGET:443 -servername DOMAIN < /dev/null

应看到：``Protocol  : TLSv1.3``、``Cipher    : TLS_AES_256_GCM_SHA384``、``Verify return code: 0 (ok)``，以及 ``Certificate chain`` 里从叶证书到根的逐级列表。判读要点：``Verify return code`` 非 0 是判断"证书不合法"的第一依据；``-servername`` 漏写会连到 SNI 默认站点，结论全错。

第二步：只看证书本身
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把主体、签发者、有效期、SAN 抄下来，这是资产审计的固定动作。

::

    echo | openssl s_client -connect TARGET:443 -servername DOMAIN 2>/dev/null \
      | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
    curl -sS -o /dev/null -w '%{ssl_verify_result} %{time_appconnect}\n' https://DOMAIN/

应看到：``subject=CN = DOMAIN``、``issuer=C = US, O = ... , CN = ...``、``notBefore`` 与 ``notAfter`` 两个日期、``DNS:DOMAIN, DNS:www.DOMAIN``；curl 输出的第一个数字是校验结果（0 表示通过）。判读要点：``notAfter`` 临近要提醒续期；SAN 里没有你访问的名字就会报名字不匹配；``time_appconnect`` 是握手耗时，异常大通常是链路或 OCSP 查询慢。

第三步：验证协议版本是否可降级
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用最低版本与弱套件试探，判断配置是否收敛。

::

    openssl s_client -connect TARGET:443 -servername DOMAIN -tls1_2 < /dev/null | head -5
    openssl s_client -connect TARGET:443 -servername DOMAIN -tls1 < /dev/null | head -5
    openssl s_client -connect TARGET:443 -servername DOMAIN -cipher '3DES' < /dev/null | head -5

应看到：TLS 1.2 通常成功；TLS 1.0 与 3DES 在现代站点应失败，报 ``no protocols available`` 或 ``handshake failure``。判读要点：能协商成功不代表一定被利用，但说明配置没有收敛；记录时写清"协商成功/被拒绝"以及失败发生的消息位置。

第四步：抓包对比 1.2 与 1.3 的可见量
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把"加密之后还能看到什么"落到抓包上。

::

    sudo tcpdump -i INTERFACE -nn -w CAP_FILE 'tcp port 443' -c 200
    tshark -r CAP_FILE -Y 'tls.handshake.type == 1' -T fields -e tls.handshake.extensions_server_name -e tls.handshake.version

应看到：ClientHello 里能看到 SNI（``extensions_server_name``）与版本；TLS 1.2 的 ServerHello 之后能看到证书（``tls.handshake.type == 11``），TLS 1.3 里证书已被加密，只余 ``Encrypted Extensions`` 之后的密文。判读要点：这就是为什么流量分析在 1.3 之后只能靠 SNI、包长与时序。

第五步：用 curl 端到端确认
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：模拟真实客户端，看 HSTS 与重定向是否到位。

::

    curl -sS -D - -o /dev/null http://DOMAIN/ | head -12
    curl -sS -D - -o /dev/null https://DOMAIN/ | grep -Ei 'strict-transport|location|server'

应看到：80 端口回 ``301`` 或 ``308`` 并带 ``Location: https://...``；443 响应带 ``Strict-Transport-Security: max-age=...``。判读要点：没有 HSTS 意味着首次访问仍可被降级；重定向链过长会让用户在第一跳就暴露。

验证与判读
----------------------------------------
成功判据：你能给出协议版本、套件、证书链完整性、有效期、SAN 匹配五项结论。失败时先查三件事：

1. 是否漏了 ``-servername``\ （（（SNI 决定返回哪张证书）。
2. 证书链是否缺中间证书（``-showcerts`` 看是否只有叶证书）。
3. 系统时间与证书有效期是否冲突（容器时区错会导致全站报错）。

常见坑
----------------------------------------
- 只看浏览器"锁"图标：锁只表示链验证通过，不表示套件与版本安全。
- 用 IP 访问 HTTPS：证书按名字签发，IP 访问必然名字不匹配。
- 认为 1.3 就没有信息泄露：SNI、IP、端口、包长、时序仍在。
- 忽略 OCSP 与 CRL：证书被吊销但仍能握手，取决于客户端是否真的校验。
- 把自签证书当"配置错误"：内部服务用私有 CA 是正常的，关键是客户端是否装了该根。

练习
----------------------------------------
1. 用 ``openssl s_client`` 读一个站点的证书，列出签发者、有效期与 SAN。
2. 用自签证书站点复现一次 ``Verify return code`` 非 0，并说明是哪一环失败。
3. 试出目标支持的最低 TLS 版本，记录协商成功或失败的位置。
4. 抓一次 1.2 与一次 1.3 的握手，列出两者可见字段的差集。
5. 组合题：某站点证书链缺中间证书、仅部分客户端报错，写出定位命令与修复后的验证方法。

小结
----------------------------------------
HTTPS 靠证书把"公钥属于谁"这件事说清，靠非对称握手换出对称密钥。判据是验证码、协议版本与套件，动作是 ``openssl s_client`` 一次读全再加抓包对比。

参考链接
----------------------------------------
- `RFC 8446 TLS 1.3 <https://www.rfc-editor.org/rfc/rfc8446>`_
- `RFC 5280 Internet X.509 Public Key Infrastructure Certificate <https://www.rfc-editor.org/rfc/rfc5280>`_
- `RFC 6797 HTTP Strict Transport Security (HSTS) <https://www.rfc-editor.org/rfc/rfc6797>`_
- `OpenSSL documentation <https://docs.openssl.org/master/man1/openssl-s_client/>`_