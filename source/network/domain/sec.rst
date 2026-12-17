DNS 加密：五种方案与可见性
========================================

本节导学
----------------------------------------
学完本节，你能说出 DoT、DoH、DNS-over-DTLS、DNS-over-QUIC、DNSCrypt 五种方案各自换了什么、代价是什么，能用 ``openssl s_client`` 与 ``curl`` 验证一个目标是否支持 DoT 与 DoH，并能解释"加密之后还能看到什么"。前置是 domain/basic 的解析链与 ssl 章的 TLS 握手。真实工作中这一页用于判断流量可见性、识别内网里的加密 DNS 外带，以及给终端选一套可管理的加密方案。

原理：加密保护的是"问了什么"
----------------------------------------
明文 DNS 的两个问题：链路上任何人能看到你查了哪个名字（泄露意图），也能改应答（劫持）。加密方案只解决这两点——它把"查询名与应答内容"塞进一个加密隧道，但服务器地址、连接时序、包长仍然暴露。

用寄信类比：明文 DNS 是明信片，邮差一路都能读；DoT 是给邮局打电话，通信双方认证身份后私聊；DoH 是把查询塞进一个普通的 HTTPS 请求里，外表与浏览网页完全一样，所以最难被区分，也最难被管理。

因果链：DNS 查询发生在"连接任何服务之前"，因此它天然是元数据最丰富的一层；一旦它被加密，网络侧的检测就从"看域名"退化为"看连接目标与时序"，这就是为什么企业侧更愿意选可集中审计的 DoT，而不是把查询混进 443 的 DoH。

五种方案的差别
----------------------------------------
作为主流的防御方案，DNS 加密有五种方案，分别是 DNS-over-TLS (DoT)、DNS-over-DTLS、DNS-over-HTTPS (DoH)、DNS-over-QUIC 以及 DNSCrypt。判据是"跑在什么传输上、端口是多少、身份怎么验证"：

- DoT：2016 年发表于 RFC 7858，使用 853 端口。客户端与服务器通过 TCP 建立 TLS 会话后再进行 DNS 传输，客户端通过 SSL 证书验证服务器身份。默认端口固定，容易被识别与封禁，也容易被集中管控。
- DNS-over-DTLS：与 DoT 类似，区别在于使用 UDP 而不是 TCP，少了建连开销，但部署面比 DoT 窄得多。
- DoH：发表于 RFC 8484，用 ``https://dns.example.com/dns-query{?dns}`` 查询，复用 HTTPS 的 443 端口，流量特征比较小。DoH 会对 DNS 服务器进行加密认证，不提供 fallback 选项。Cloudflare、Google 等服务商对 DoH 提供了支持。
- DNS-over-QUIC：安全特性与 DoT 类似，但性能更高（基于 QUIC 的流与 0-RTT），实现与部署仍在推进中。
- DNSCrypt：使用 X25519-XSalsa20Poly1305 而非标准的 TLS，客户端需要额外软件，服务器需要专门的证书，生态自成一体。

判断要点：DoT 与 DoH 都依赖标准 PKI，证书错就整条不通；DNSCrypt 用的是自定义密钥体系，出问题时要分别查客户端配置与服务端证书，不能按 TLS 的思路排。

加密之后还剩什么可见
----------------------------------------
- 目的地址与端口：DoT 是 853，DoH 是 443 且与网页流量混在一起，DNSCrypt 常用 443 或 8443。
- SNI：DoT 握手仍带 SNI（除非用了 ECH），能看出解析服务商是谁。
- 包长与时序：单次查询的请求与响应长度、查询频率与周期，是识别"哪台主机在做加密 DNS"的主要信号。
- 应用层内容：除了明文查询名与应答，全部不可见；想要可见只能在终端侧插桩，或把出口收敛到自己控制的解析器。

分类与判断
----------------------------------------
按"你要解决的问题"分三类：

- 要防窃听与篡改：选 DoT 或 DoH，二者都要求证书校验，别关掉验证。
- 要防封锁与干扰：DoH 与 DNS-over-QUIC 穿透性最好，因为外表是 443。
- 要在企业里可管可审计：DoT 到自建解析器最合适，端口固定、可以按目的地址做策略；DoH 会把审计点推到终端，慎重放行。

前置知识速查
----------------------------------------
动手前必须会的五件事：

- TLS 探活：``openssl s_client -connect TARGET:853 -servername DOMAIN``，看证书与协议版本。
- HTTPS 探活：``curl -sS -o /dev/null -w '%{http_code}\n' https://DOMAIN/dns-query``，看是否 200 或 400。
- 校验开关：``-CAfile`` 指定根证书，``-verify_return_error`` 让验证失败直接报错。
- ALPN：``-alpn dot`` 用于 DoT 协商，DoH 用 ``-alpn h2``。
- 抓包过滤：``tcp port 853``、``udp port 443``、``tcp port 443`` 三类分别对应不同方案。

观察与实验
----------------------------------------
第一步：验证 DoT 是否可用
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用标准 TLS 探针连 853，判断证书与协议。

::

    openssl s_client -connect TARGET:853 -servername DOMAIN -alpn dot

应看到：输出里出现 ``Protocol  : TLSv1.3``、``Verify return code: 0 (ok)`` 与证书链的 subject。判读要点：``Verify return code`` 非 0 说明链不完整或名字不匹配，DoT 客户端会直接失败；连接被立刻重置通常表示 853 被策略封禁。

第二步：验证 DoH 是否可用
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把 DNS 查询编码进 HTTPS 请求，看状态码。

::

    curl -sS -D - -o /dev/null 'https://DOMAIN/dns-query?name=example.com&type=A' \
      -H 'accept: application/dns-json'

应看到：``HTTP/2 200``，正文是 JSON，``Answer`` 数组里有 ``A`` 记录。判读要点：403 或 404 说明路径或方法不对；能拿到 200 说明这条路径可以用作隐蔽通道，安全评估时要记下来。

第三步：对比明文与加密的可见量
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：同一台主机上先发明文查询、再发 DoT 查询，比较抓包能看到什么。

::

    sudo tcpdump -i INTERFACE -nn -A 'port 53' -c 4
    sudo tcpdump -i INTERFACE -nn 'port 853 or port 443' -w CAP_FILE -c 20
    dig @TARGET example.com A

应看到：第一条用 ``-A`` 能直接读出查询名与应答地址（可打印字符）；第二条只落盘不打印，用 tshark 读回来只有 TLS 记录层的十六进制，看不到 ``example.com``。判读要点：这就是"加密前后"的全部差别——元数据仍在，语义消失。

第四步：确认内网是否有人自建加密解析
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：在网络出口按端口做粗筛，建立基线。

::

    sudo tcpdump -i INTERFACE -nn 'tcp port 853 or (udp port 443 and greater 200)' -c 40
    tshark -r CAP_FILE -Y 'tls.handshake.extensions_server_name' -T fields -e tls.handshake.extensions_server_name | sort | uniq -c | sort -rn

应看到：853 上出现少量长连接的内部主机，SNI 集中在某一家解析服务商。判读要点：数量突然增多的主机、且 SNI 是外部公共 DoH 服务，往往意味着终端绕过了公司解析策略。

验证与判读
----------------------------------------
成功判据：你能对一个域名说清它支持哪几种加密 DNS、用哪个端口、证书是否有效。失败时先查三件事：

1. 证书链是否完整（``-showcerts`` 看是否缺中间证书）。
2. 端口是否被策略拦截（换 ``-connect TARGET:443`` 试连通性）。
3. ALPN 是否匹配（DoT 用 ``dot``，DoH 用 ``h2`` 或 ``http/1.1``）。

常见坑
----------------------------------------
- 关掉证书校验做"连得上"的结论：那只是连上了，不代表是可信任的解析器。
- 用 53 端口测 DoT：DoT 固定 853，端口错就是握手失败。
- 认为 DoH 能隐藏一切：目的 IP 与 SNI 仍在，流量分析照样能定位。
- 忽略 fallback：DoH 按 RFC 8484 不提供明文回退，网络不通时表现为"整个解析挂掉"。
- 把 DNSCrypt 当 TLS 排障：它不用 TLS，证书问题要用它自己的工具查。

练习
----------------------------------------
1. 用 ``openssl s_client`` 验证一个公共 DoT 服务，抄下协议版本与证书主体。
2. 用 ``curl`` 发一次 DoH 查询，把 JSON 里的 ``Answer`` 数组解析成"名字到地址"的映射。
3. 同一台主机对同一域名分别做明文与 DoT 查询，指出抓包里哪些字段消失、哪些仍在。
4. 解释为什么 DoH 对企业审计不利，而 DoT 相对可控。
5. 组合题：某终端每小时固定向同一外部地址发起 3 次长度约 700 字节的 443 连接，给出判定"是正常 DoH 还是 DNS 隧道"的三条判据，并写出验证命令。

小结
----------------------------------------
五种方案都在解决"查询名不被看见"，差别在传输、端口与身份体系。判据是端口加证书加 ALPN，动作是 ``openssl s_client`` 探活、``tcpdump`` 对比可见量。

参考链接
----------------------------------------
- `RFC 7858 Specification for DNS over Transport Layer Security (TLS) <https://www.rfc-editor.org/rfc/rfc7858>`_
- `RFC 8484 DNS Queries over HTTPS (DoH) <https://www.rfc-editor.org/rfc/rfc8484>`_
- `RFC 9250 DNS over Dedicated QUIC Connections <https://www.rfc-editor.org/rfc/rfc9250>`_
- `DNSCrypt Protocol Specification <https://dnscrypt.info/protocol/>`_