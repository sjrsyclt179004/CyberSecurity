邮件协议族：投递链与身份认证
========================================

本节导学
----------------------------------------
学完本节，你能说清一封邮件从提交到被读取经过了哪些协议与端口，能用一条 ``dig`` 判断某个域的 SPF、DKIM、DMARC 是否配齐，能用 ``openssl s_client`` 与 ``swaks`` 手动走一次 SMTP 会话并观察服务器是否放行伪造发件人。前置是 domain/basic 的 TXT 记录与 ssl 的证书校验。真实工作中这一页用于钓鱼邮件的技术归因，以及判断"为什么这封伪造邮件会被拦"。

能做什么
----------------------------------------
邮件不是一个协议，而是一条链：提交、传输、投递、取回各有协议，端口与加密方式固定。三个核心协议的分工：

- SMTP（Simple Mail Transfer Protocol）是一种电子邮件传输的协议，是一组用于从源地址到目的地址传输邮件的规范。不启用 SSL 时端口号为 25，启用 SSL 时端口号多为 465 或 994。25 用于服务器之间投递，465（SMTPS）与 587（提交加 STARTTLS）用于客户端提交。
- POP3（Post Office Protocol 3）用于支持使用客户端远程管理在服务器上的电子邮件。不启用 SSL 时端口号为 110，启用 SSL 时端口号多为 995。它默认把邮件下载到本地后从服务器删除。
- IMAP（Internet Mail Access Protocol），即交互式邮件存取协议，是跟 POP3 类似的邮件访问标准协议之一。不同的是，开启 IMAP 后，客户端收取的邮件仍然保留在服务器上，同时在客户端上的操作都会反馈到服务器上，如删除邮件、标记已读等，服务器上的邮件也会做相应动作。不启用 SSL 时端口号为 143，启用 SSL 时端口号多为 993。

判断要点：POP3 是"取走并本地管理"，IMAP 是"远程同步状态"。做取证时优先看 IMAP，因为邮箱里保留着完整副本；做取证可靠性时注意 POP3 客户端可能在本地删原件。

防护策略决定"伪造能不能成功"，三个机制各管一段：

- SPF 是发件人策略框架（Sender Policy Framework），一套电子邮件认证机制，用于确认电子邮件是否由网域授权的邮件服务器寄出，防止有人伪冒身份进行网络钓鱼或寄出垃圾邮件。SPF 允许管理员设定一个 DNS TXT 记录或 SPF 记录，设定发送邮件服务器的 IP 范围；如有任何邮件并非从上述指明授权的 IP 地址寄出，则很可能该邮件并非确实由真正的寄件者寄出。
- DKIM 是域名密钥识别邮件（DomainKeys Identified Mail），一种检测电子邮件发件人地址伪造的方法。发送方会在邮件的头中插入 ``DKIM-Signature``，收件方通过查询 DNS 记录中的公钥来验证发件人的信息。
- DMARC 是基于网域的消息认证、报告和一致性（Domain-based Message Authentication, Reporting and Conformance），一种电子邮件身份验证协议，用于解决邮件栏中显示的域名和验证的域名不一致的问题。要通过 DMARC 检查，必须通过 SPF 或/和 DKIM 的身份验证，且标头地址中的域名必须与经过身份验证的域名一致。

环境准备
----------------------------------------
一个能收信的本地 SMTP 调试服务，配合 swaks 就够了，不要拿真实邮箱做实验：

::

    docker run -d --name lab-mail -p 1025:1025 -p 8025:8025 mailhog/mailhog
    sudo apt install -y swaks dnsutils openssl

应看到：``http://TARGET:8025`` 打开 Web 收件箱；``swaks --version`` 打印版本。

分步实操
----------------------------------------
第一步：查一个域的三件认证记录
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：先看 DNS 侧有没有配，这是判断"能不能伪造"的起点。

::

    dig +short TXT example.com
    dig +short TXT _dmarc.example.com
    dig +short TXT default._domainkey.example.com
    dig +short MX example.com

应看到：``TXT`` 里出现 ``v=spf1 ... -all`` 或 ``~all``；``_dmarc`` 里出现 ``v=DMARC1; p=...``；``default._domainkey`` 里出现 ``v=DKIM1; k=rsa; p=...``；``MX`` 给出邮件服务器主机名。判读要点：``-all`` 表示未授权来源一律拒绝，``~all`` 只标记；缺 DMARC 时收件方没有统一处置策略，伪造成功率显著上升。

第二步：手动走一次 SMTP 会话
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用明文会话看清每一步的响应码，这是排查投递问题最直接的方式。

::

    swaks --to user@example.com --from ceo@example.com \
      --server TARGET --port 1025 --header 'Subject: test'
    openssl s_client -connect TARGET:465 -servername DOMAIN -quiet < /dev/null

应看到：``swaks`` 打印 ``<- 220``、``-> EHLO``、``<- 250``、``-> MAIL FROM``、``-> RCPT TO``、``-> DATA``、``<- 250 OK`` 的完整往返；``openssl`` 输出证书链与 ``Verify return code``。判读要点：``250`` 是接受，``5xx`` 是永久拒绝，``4xx`` 是临时拒绝（重试可能成功）；服务器若对 ``MAIL FROM`` 与 ``EHLO`` 域名不一致直接回 550，说明做了发件域校验。

第三步：验证服务器是否校验发件人
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把 ``MAIL FROM`` 与 ``From`` 头写成不同域，观察是否被拦。

::

    swaks --to user@example.com --from attacker@example.net \
      --h-From: 'ceo@example.com' --server TARGET --port 1025

应看到：宽松的测试服务器会直接收下（``250 OK``），严格的生产服务器会回 ``550`` 或在投递后进入垃圾箱。判读要点：SMTP 本身不校验 ``From`` 头，"信封发件人"与"标头发件人"是两件事——SPF 校验前者，DKIM 签署后者，DMARC 要求两者对齐。

第四步：抓一次提交过程的明文
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：确认哪些环节还是明文，哪些已经加密。

::

    sudo tcpdump -i INTERFACE -nn -A 'tcp port 25 or tcp port 587 or tcp port 110'
    swaks --to user@example.com --from user@example.com --server TARGET --port 1025 --auth-user USER --auth-password TOKEN

应看到：25 与 110 上能看到 ``EHLO``、``AUTH LOGIN`` 与 base64 的账号口令；587 上在 ``STARTTLS`` 之后变成二进制。判读要点：``AUTH LOGIN`` 的 base64 解码即得口令，这也是为什么 25 与 110 必须封禁或强制加密。

第五步：读一封信的完整头
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：认证结果都写在头里，这是取证时最有用的一段。

::

    swaks --to user@example.com --from user@example.com --server TARGET --port 1025 \
      --add-header 'Authentication-Results: example.com; spf=pass smtp.mailfrom=example.com; dkim=pass; dmarc=pass'
    curl -s 'http://TARGET:8025/api/v2/messages' | head -40

应看到：返回 JSON 里有 ``Content.Headers``，包含 ``Received``、``Authentication-Results``、``DKIM-Signature``、``Return-Path``。判读要点：``Received`` 自下而上是最早一跳到最后一跳，伪造者控制不了最上面那几条；``Return-Path`` 是信封发件人，与 ``From`` 不一致就是可疑信号。

验证与判读
----------------------------------------
成功判据：你能对一个域说出 SPF、DKIM、DMARC 是否齐全，并解释某封信为什么被拒或被投进垃圾箱。失败时先查三件事：

1. DNS 记录是否被缓存（``dig +trace`` 绕过递归）。
2. 选择器名是否写错（DKIM 的选择器不是固定的 ``default``）。
3. 是否有中间设备做重写（网关常改 ``Subject`` 与 ``From``，导致 DKIM 失效）。

常见坑
----------------------------------------
- 把 SPF 当"防伪造全部"：它只看信封发件人与来源 IP，转发性邮件常因此失败。
- 改 ``From`` 头就以为能伪造：DKIM 签的是头字段，改了签名就废。
- 忘记 587 是提交端口：客户端配 25 常被运营商封。
- 用 POP3 取证：本地删除后服务端没有副本。
- 忽略 base64 的 ``AUTH LOGIN``：以为"看不到明文"就等于安全。

练习
----------------------------------------
1. 查三个不同域的 SPF 与 DMARC，比较 ``-all`` 与 ``~all`` 的差别。
2. 用 swaks 走一次完整会话，抄下每个响应码与含义。
3. 构造一封 ``From`` 与 ``MAIL FROM`` 不同域的邮件，观察测试服务器的处理。
4. 用 ``tcpdump -A`` 抓一次 ``AUTH LOGIN``，手工解出账号口令。
5. 组合题：某域 SPF 为 ``~all``、无 DMARC、DKIM 选择器为 ``s1``，写出你会尝试的伪造路径与每条路径会被哪个检查拦下。

小结
----------------------------------------
邮件是链式协议：SMTP 负责传输、POP3 与 IMAP 负责取回，认证靠 DNS 里的三条记录。判据是记录取值与 ``Authentication-Results`` 头，动作是 ``dig`` 查记录再用 swaks 走一遍会话。

参考链接
----------------------------------------
- `RFC 5321 Simple Mail Transfer Protocol <https://www.rfc-editor.org/rfc/rfc5321>`_
- `RFC 7208 Sender Policy Framework (SPF) <https://www.rfc-editor.org/rfc/rfc7208>`_
- `RFC 6376 DomainKeys Identified Mail (DKIM) Signatures <https://www.rfc-editor.org/rfc/rfc6376>`_
- `RFC 7489 Domain-based Message Authentication, Reporting, and Conformance (DMARC) <https://www.rfc-editor.org/rfc/rfc7489>`_