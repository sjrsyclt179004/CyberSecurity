邮件安全
========================================

本节导学
----------------------------------------
学完这一节，你能用一条 ``dig`` 命令把域名的 SPF、DKIM、DMARC 三份 DNS 记录全部读出来并解释每一项的含义，能手工发一封伪造发件人的信并读懂接收端的 ``Authentication-Results``，能区分"认证通过"与"对齐通过"这两个完全不同的结论。
前置知识：DNS 记录类型与查询（见 ``network/dns``）、SMTP 会话流程（见 ``network/smtp``）、数字签名与哈希（见 ``misc/hash``）。
工作中它出现在：钓鱼邮件溯源、发信域配置评审、以及判断"为什么这封假信网关没拦"。

原理
----------------------------------------
邮件协议在设计时没有考虑发件人认证：SMTP 只负责把信送到，信封上的发件人可以随便写。于是出现了三层补丁，都放在 DNS 里：
- SPF（Sender Policy Framework）：一条特殊的 DNS 记录，声明哪些 IP 有权用这个域发信
- DKIM（DomainKeys Identified Mail）：发信方用私钥给邮件头与正文签名，收件方用 DNS 里的公钥验签，从而确认内容未被改动；公钥放在 ``<selector>._domainkey.example.com`` 的 TXT 记录里
- DMARC（Domain-based Message Authentication, Reporting and Conformance）：规定 SPF 与 DKIM 的判定结果如何与信头 From 的域名对齐，以及对齐失败时怎么处置；记录在 ``_dmarc.example.com`` 的 TXT 里
类比：SPF 是门卫手里的白名单，只认名单上的车；DKIM 是信封上的防伪封条，破了就说明被人动过；DMARC 是公司的收件规章，规定"封条不对或车不在名单上时，这封信是退回、进垃圾桶还是照收"。
因果链：SMTP 不认证发件人 → 任何人都能写任意 From → 收件方只能靠 DNS 里的声明来判断 → 声明本身可以被伪造域绕过（攻击者用自己的域）→ 于是防线从"拦住伪造"退化为"识别可疑并追问"。

三份记录的写法
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    ; SPF：授权发信 IP，-all 表示其余一律拒绝，~all 表示软失败
    example.com.  TXT  "v=spf1 ip4:203.0.113.0/24 include:_spf.example.net -all"

    ; DKIM：选择器 selector1 对应的公钥
    selector1._domainkey.example.com.  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBg..."

    ; DMARC：p 是失败处置，rua 是聚合报告地址，adkim/aspf 控制对齐严格度
    _dmarc.example.com.  TXT  "v=DMARC1; p=quarantine; adkim=s; aspf=r; rua=mailto:dmarc@example.com"

分类与判断
----------------------------------------
按机制分三类：SPF 管 IP、DKIM 管内容、DMARC 管对齐与处置。判据是"这一项能不能被一条 DNS 查询证实"。
按判定结果分：pass、fail、softfail、neutral、none。判据看结果字符串，``none`` 表示对方域根本没配。
按对齐分：严格（strict）要求组织域完全一致，宽松（relaxed）只要求组织域相同。判据是子域发信时能否通过。
按策略分：``p=none`` 只监控、``p=quarantine`` 进垃圾箱、``p=reject`` 直接拒收。判据是攻击者伪造该域时会不会被拦。
一个常见误判：SPF 通过不等于 DMARC 通过。SPF 校验的是信封发件人，DMARC 校验的是信头 From，两者可以指向不同域。

前置知识速查
----------------------------------------
- TXT 查询：``dig +short TXT example.com``，长记录会被拆成多段引号，读的时候要拼回去
- 选择器：DKIM 的公钥位置由签名头里的 ``s=`` 决定，不知道选择器就查不到公钥
- 信封发件人与信头 From：前者在 ``MAIL FROM`` 里，后者在正文头部，两者可以不同
- 组织域：``mail.example.com`` 的组织域是 ``example.com``，对齐判断以它为准
- 认证结果头：接收方把判定写进 ``Authentication-Results``，这是唯一可信的判定来源
- 端口习惯：25 用于服务器间中继，587 用于客户端提交且要求认证，465 是隐式 TLS
- 记录长度：单条 TXT 超过 255 字节会被拆段，DNS 客户端返回时通常已拼好，手工解析要留意

环境准备
----------------------------------------
- 收信端：本地 docker 起一个 SMTP 收信服务，占位 TARGET:PORT，用来观察原始信头
- 发信端：``swaks``（Perl 写的 SMTP 测试工具）或 ``openssl s_client`` 手工会话
- DNS：任意可查询的解析器，占位 DNS_SERVER；示例域统一用 example.com
- 一个自建测试域：能改 DNS 记录，用来验证记录改动后的判定变化

第一步：读出三份记录
----------------------------------------
::

    # SPF 与 DMARC 都在固定位置，DKIM 要先知道选择器
    dig +short TXT example.com @DNS_SERVER
    dig +short TXT _dmarc.example.com @DNS_SERVER
    dig +short TXT selector1._domainkey.example.com @DNS_SERVER

应看到：第一条以 ``v=spf1`` 开头；第二条以 ``v=DMARC1`` 开头；第三条以 ``v=DKIM1`` 开头并带 ``p=`` 公钥。三条都为空说明该域完全没有配置，此时任何伪造都能"看起来正常"。

第二步：展开 SPF 的 include 链
----------------------------------------
::

    # 逐个把 include 展开成 IP 段，数一共查了几次 DNS
    dig +short TXT _spf.example.net @DNS_SERVER

应看到：一条或多条 ``ip4:`` 与 ``ip6:`` 段。SPF 规定整条链最多 10 次 DNS 查询，超了直接 permerror；链越长越容易在真实环境里因超限而失效，这是很多大域名的隐性故障点。

第三步：手工发一封伪造发件人的信
----------------------------------------
::

    # 信封发件人用 spoof，信头 From 冒充老板，看接收端怎么判
    swaks --to analyst@example.com --from spoof@example.com \
      --server TARGET:PORT \
      --header "From: CEO <ceo@example.com>" \
      --header "Subject: urgent" --body "please pay"

应看到：收信端能收到信，正文正常。此时去看原始信头，接收方会写入 ``Authentication-Results``，SPF 针对 spoof.example.com 判定，DMARC 针对 example.com 判定，两者不一致就是"对齐失败"。

第四步：手工 SMTP 会话看清每一步
----------------------------------------
::

    # 587 提交端口，先 STARTTLS 再认证
    openssl s_client -connect TARGET:PORT -starttls smtp -crlf -quiet
    EHLO test.example.com
    MAIL FROM:<spoof@example.com>
    RCPT TO:<analyst@example.com>
    DATA
    From: CEO <ceo@example.com>
    Subject: test

    .
    QUIT

应看到：每行命令后跟一行三位数字的应答。``250`` 是接受，``550`` 是拒绝，``421`` 是限流。被 550 拒掉往往说明对方已经部署了 ``p=reject`` 或收件人不存在探测。

第五步：把判定读成一句话
----------------------------------------
::

    # 从原始信头里抽出三项判定
    grep -Ei 'Authentication-Results|Return-Path|^From:' raw.eml

应看到：形如 ``spf=pass smtp.mailfrom=partner.example; dkim=fail header.d=partner.example; dmarc=fail action=none``。逐条对齐域名后可以得出：SPF 对另一个域通过、DKIM 对声明域失败、DMARC 因未对齐而失败，且当前策略是监控态，所以照收。

第六步：在自己的测试域上验证策略升级
----------------------------------------
::

    # 把 p=none 改成 p=reject，等 TTL 过期后重跑第三步
    dig +short TXT _dmarc.example.com @DNS_SERVER

应看到：记录变更生效后，同样的伪造信在接收端被 550 拒绝或直接进隔离区。这一步是判断"记录写了但没生效"与"策略真在拦"的唯一办法。

验证与判读
----------------------------------------
- 成功判据：三项判定与策略动作能互相解释，即 ``dmarc=fail`` 且 ``action=reject`` 时信确实没进收件箱
- 失败时先查三件事：查的是不是权威解析器（缓存会返回旧记录）、DKIM 选择器是否与签名头一致、是否被中间的邮件网关重写过信头
- ``dkim=fail`` 但 ``body hash did not verify``：内容被改过或编码被转换；``signature did not verify``：公钥不对或选择器错
- ``spf=softfail`` 与 ``spf=fail`` 的差别只在 ``~all`` 与 ``-all``，后者才会被 DMARC 直接采信
- 判定链要能复述成一句话：谁的身份、对哪个域、通过了哪一项、最终动作是什么
- 记录里配了 ``rua`` 却收不到报告，说明解析器不发或报告被过滤，不能据此认为记录无效

常见坑
----------------------------------------
- 现象：SPF 记录看起来正常却总 fail。原因：转发会改变信封发件人，SPF 在转发的场景天然失效，要靠 DKIM 兜底。
- 现象：DKIM 查不到公钥。原因：选择器写错，或公钥记录被拆成多段 TXT 未拼接。
- 现象：DMARC 记录查了 ``<selector>._domainkey`` 却没结果。原因：DMARC 的固定位置是 ``_dmarc``，与 DKIM 选择器是两套东西。
- 现象：子域发信全部失败。原因：``adkim=s`` 且子域未单独配置签名，改成 ``r`` 或给子域单独配记录。
- 现象：改了记录没反应。原因：TTL 未过期，接收方缓存仍在用旧值。

练习
----------------------------------------
1. 用 dig 读出任意三个域的 SPF、DKIM、DMARC，比较谁的策略最严
2. 手工展开一条含三个 include 的 SPF，数出 DNS 查询次数并判断是否可能超限
3. 在本地收信服务上伪造一封显示名为高管的信，写出接收端的完整判定
4. 解释为什么"SPF 通过但 DMARC 失败"是最常见的绕过面
5. 组合题：只给你一份原始 eml 与一个 DNS 解析器，判断这封信能否被现有策略拦下，并给出最小改动建议

小结
----------------------------------------
原理：三层机制都在 DNS 里，SPF 认 IP、DKIM 认内容、DMARC 认对齐与处置。
判据：看 ``Authentication-Results`` 三项是否都 pass 且对齐，再看策略动作是否真的拦住。
动作：先查记录，再手工发信，最后读判定并回到记录上验证改动。

参考链接
----------------------------------------
- `RFC 7208 SPF <https://www.rfc-editor.org/rfc/rfc7208>`_
- `RFC 6376 DKIM <https://www.rfc-editor.org/rfc/rfc6376>`_
- `RFC 7489 DMARC <https://www.rfc-editor.org/rfc/rfc7489>`_
- `DMARC.org <https://dmarc.org/>`_
