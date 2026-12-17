SCRAM：双向验证的口令证明
========================================

本节导学
----------------------------------------
学完这一节，你能写出 SCRAM 一次完整的四条报文，能手工算出 ``ClientProof`` 与 ``ServerSignature``，能判断一个服务端是"真的做了双向验证"还是只验证客户端，并能估算抓到的 SCRAM 交换被离线破解的成本。
前置知识：HMAC 与 PBKDF2（见基础章的摘要部分）、Base64 与 SASL 框架（见 RFC 4422），对比阅读 ``ntlm`` 看另一种挑战应答。
工作中的位置：PostgreSQL、MongoDB、Kafka、LDAP 的默认口令认证都已切到 SCRAM。评估数据库与消息队列时，"能不能抓到可离线破解的材料"往往就从这里开始。

原理：双方各算一份指纹
----------------------------------------
SCRAM 是 SASL 框架下的口令证明机制：客户端不发送口令，也不发送口令的散列，而是发送"用口令派生的密钥对本次交换签名"的结果。服务端同样用自己存的验证器算出签名，双方比对，因此它是双向的——客户端也能验证服务端确实持有对应的密钥。

派生链（RFC 5802）：

- ``SaltedPassword = Hi(Normalize(password), salt, i)``，``Hi`` 就是 PBKDF2-HMAC，``i`` 是迭代次数
- ``ClientKey = HMAC(SaltedPassword, "Client Key")``
- ``StoredKey = H(ClientKey)``，服务端只存 ``StoredKey``，不存 ``ClientKey``
- ``ServerKey = HMAC(SaltedPassword, "Server Key")``
- ``AuthMessage = client-first-bare + "," + server-first + "," + client-final-without-proof``
- ``ClientSignature = HMAC(StoredKey, AuthMessage)``
- ``ClientProof = ClientKey XOR ClientSignature``
- ``ServerSignature = HMAC(ServerKey, AuthMessage)``

类比：两个人各拿一本只有内部人才有的密码本，把同一句话按密码本变形后互相比对。谁都能看到变形结果，但没有密码本就复现不出下一次的变形。

因果链：口令必须可验证但不能被传输 → 于是用口令派生密钥对交换内容签名 → 交换内容（含随机数）每次不同 → 抓包得到的材料不能直接重放，但可以离线穷举口令，因为派生链全部公开。

分类与判断
----------------------------------------
按散列与通道绑定分三类，判据看机制名：

- ``SCRAM-SHA-1``：兼容老系统，摘要 SHA-1，仍能抵抗抓包重放，但离线破解更快。
- ``SCRAM-SHA-256``：当前推荐，迭代次数与盐由服务端给出。
- ``SCRAM-SHA-256-PLUS``：带通道绑定（``tls-server-end-point``），把认证与 TLS 会话绑死，中间人无法转发。

按信道分两类，判据看有没有 TLS：

- 有 TLS 且启用 ``-PLUS``：中间人无法剥离，抓包只看到密文，评估价值低。
- 无 TLS 或未启用通道绑定：SASL 交换明文可见，可抓取全部材料做离线破解。

按验证器存储分两类：服务端存 ``StoredKey`` 与 ``ServerKey``\ （正确做法），或存可逆口令（错误做法，一旦库泄露等于全量口令泄露）。

前置知识速查
----------------------------------------
- 迭代次数：报文里的 ``i=4096`` 是 PBKDF2 轮数，越高离线破解越慢，低于 4096 属配置缺陷。
- 盐：``s=`` 字段是 Base64 的盐，通常 16 字节，每个账号独立。
- nonce：``r=`` 是客户端随机串加服务端追加串，必须每次不同；重复即重放风险。
- ``c=biws``：Base64 的 ``n,,``，表示"不带通道绑定、无授权身份"，``-PLUS`` 时这里会带通道绑定数据。
- 验证器格式：PostgreSQL 的 ``pg_authid.rolpassword`` 形如 ``SCRAM-SHA-256$4096:salt$storedkey:serverkey``。

观察与实验
----------------------------------------
准备：本地起一个 PostgreSQL 或 MongoDB 容器，端口映射到 ``PORT``，把 ``password_encryption`` 设为 ``scram-sha-256``。

::

    docker run -d --name lab-pg -e POSTGRES_PASSWORD=PASS -p PORT:5432 postgres:16
    docker run -d --name lab-mongo -p PORT:27017 mongo:7

第一步：抓一次明文 SASL 交换
----------------------------------------
在没有 TLS 的实验环境里直接看报文，理解四个消息的顺序。

::

    # 一个终端抓包，另一个终端发起认证
    tcpdump -i lo -A -s0 'tcp port PORT' -c 40
    PGPASSWORD=PASS psql "host=127.0.0.1 port=PORT user=USER dbname=DB" -c 'select 1'

应看到：客户端先发 ``n,,n=,r=CLIENTNONCE``，服务端回 ``r=CLIENTNONCESERVERNONCE,s=SALT,i=4096``，客户端再发 ``c=biws,r=...,p=PROOF``，服务端回 ``v=SERVERSIG``。四个消息缺一个都说明不是标准 SCRAM（可能是服务端做了降级）。

第二步：手工复现整条派生链
----------------------------------------
用抓到的 salt 与 nonce，把 proof 算出来，与服务端接受的值对比：

::

    python3 - <<'EOF'
    import base64, hashlib, hmac
    pwd, salt_b64, it, nonce = 'PASS', 'SALT_B64', 4096, 'CLIENTNONCESERVERNONCE'
    cfb, sf = 'n=USER,r=CLIENTNONCE', 'r=%s,s=%s,i=%d' % (nonce, salt_b64, it)
    cfwop = 'c=biws,r=%s' % nonce
    auth = ','.join([cfb, sf, cfwop])
    sp = hashlib.pbkdf2_hmac('sha256', pwd.encode(), base64.b64decode(salt_b64), it)
    ck = hmac.new(sp, b'Client Key', hashlib.sha256).digest()
    sk = hashlib.sha256(ck).digest()
    cs = hmac.new(sk, auth.encode(), hashlib.sha256).digest()
    proof = bytes(a ^ b for a, b in zip(ck, cs))
    srv = hmac.new(hmac.new(sp, b'Server Key', hashlib.sha256).digest(), auth.encode(), hashlib.sha256).digest()
    print('p=' + base64.b64encode(proof).decode())
    print('v=' + base64.b64encode(srv).decode())
    EOF

应看到：``p=`` 与客户端实际发送的 proof 一致，``v=`` 与服务端返回的签名一致。这一步做通，说明你已具备离线校验任意口令的能力——把 ``pwd`` 换成字典里的词，能算出同样的 proof 就是口令正确。

第三步：离线穷举的口径
----------------------------------------
::

    # 用同一段抓包对字典逐条验证，命中即得到口令
    while read -r cand; do python3 verify.py "$cand" captured.json && { echo "hit: $cand"; break; }; done < WORDLIST

应看到：每条候选要跑一次 ``i`` 轮 PBKDF2，因此单条成本与 ``i`` 成正比。``i=4096`` 时现代机器每秒可验数千条，``i=100000`` 以上才明显拖慢——这就是"迭代次数是安全参数"的实际含义。

第四步：判断是否启用通道绑定
----------------------------------------
::

    # 主机名示例为 db.example.com；只提供 SCRAM-SHA-256 而不提供 -PLUS 时，能力列表里看不到它
    mongosh "mongodb://USER:PASS@TARGET:PORT/?authMechanism=SCRAM-SHA-256"
    openssl s_client -connect TARGET:PORT -starttls postgres </dev/null 2>&1 | head

应看到：只出现 ``SCRAM-SHA-256`` 说明通道绑定未启用。此时若能插入中间人（例如把 TLS 剥成明文），认证材料会被完整转发，客户端的双向验证只验证"对面知道口令"，不验证"对面是不是原本那台服务器"。

第五步：验证服务端是否真的校验 proof
----------------------------------------
故意把 proof 改一个字节再提交，观察服务端的错误码与延迟：

::

    # 篡改 proof 后重试，正确实现应立即返回认证失败
    PGPASSWORD=WRONGPASS psql "host=TARGET port=PORT user=USER dbname=DB" -c 'select 1'

应看到：返回 ``password authentication failed``，且不泄露"用户名是否存在"的差异信息。若错误信息能区分"用户不存在"与"口令错误"，就是账号枚举面。

常见攻击面与判读
----------------------------------------
- 无 TLS：材料明文可抓。判据是 tcpdump 能看到 ``r=``、``s=``、``p=`` 字段。
- 迭代过低且无通道绑定：``i`` 小于 4096，且能力列表里没有 ``-PLUS``。判据是离线穷举速率过高、弱口令分钟级出结果，同时中间人可转发认证。
- 客户端不校验 ``v=``：可被伪服务端收割。判据是把服务端签名改掉后客户端仍完成认证。
- nonce 复用：服务端返回的 ``r=`` 与上次相同。判据是对比多次抓包的 nonce。
- 验证器可逆存储：库里能直接读到口令或可解密材料。判据是 ``rolpassword`` 不是 ``SCRAM-SHA-256$...`` 格式。
- 降级到 PLAIN：服务端接受明文机制且不要求 TLS。判据是能力协商里同时出现 ``PLAIN`` 与 ``SCRAM`` 且无 TLS 强制。

加固
----------------------------------------
- 强制 TLS，并优先启用 ``SCRAM-SHA-256-PLUS`` 做通道绑定；禁用无 TLS 的 ``PLAIN`` 与 ``LOGIN``。
- 迭代次数按硬件能力上调（至少 4096，敏感系统取 10 万以上）并随硬件升级复核；服务端只存 ``StoredKey`` 与 ``ServerKey``，禁止可逆存储，迁移期用双写过渡。
- 限制失败次数与速率，统一错误信息，避免账号枚举与在线爆破。
- 客户端必须校验 ``ServerSignature`` 与 nonce 一致性，不接受服务端缩短的 ``r=``。

常见坑
----------------------------------------
- 现象：算出的 proof 对不上。原因：``AuthMessage`` 里用的是 client-first-bare，不含 ``n,,`` 前缀。
- 现象：PostgreSQL 抓包看不到明文或提示机制不支持。原因：连接走了 TLS 或 unix socket，或服务端未启用 SCRAM、库里存的是 md5 验证器。
- 现象：离线穷举比预期慢一个数量级。原因：每条候选都重新起 Python 进程，改为单进程内循环复用解析结果。
- 现象：``-PLUS`` 连接失败。原因：客户端与服务端对通道绑定的算法不一致，``tls-server-end-point`` 需要双方都支持。

练习
----------------------------------------
1. 抓一次 SCRAM 交换，标出四个消息并说出每个字段的作用。
2. 用 Python 复现派生链，验证你算出的 ``p=`` 与报文一致。
3. 把迭代次数改成 100000，测量离线穷举速率变化并给出结论。
4. 构造一个不校验 ``v=`` 的客户端，说明伪服务端如何收割凭据。
5. 组合题：目标只提供 ``SCRAM-SHA-1`` 且允许明文通道，设计一条从抓包到拿到口令的完整路径，并写出加固顺序。

小结
----------------------------------------
原理：用口令派生密钥对本次交换签名，双向比对，口令与散列都不上网。
判据：有无 TLS、有无 ``-PLUS``、迭代次数、nonce 是否唯一、客户端是否校验 ``v=``。
动作：先抓四个消息，再本地复现派生链，最后按加固清单复验。

参考链接
----------------------------------------
- `RFC 5802: SCRAM <https://www.rfc-editor.org/rfc/rfc5802>`_
- `RFC 7677: SCRAM-SHA-256 与 SCRAM-SHA-256-PLUS <https://www.rfc-editor.org/rfc/rfc7677>`_
- `RFC 4422: SASL <https://www.rfc-editor.org/rfc/rfc4422>`_
- `PostgreSQL 口令认证文档 <https://www.postgresql.org/docs/current/auth-password.html>`_
