密码学基础：原语、误用与可复现的缺陷
========================================

本节导学
----------------------------------------
学完本节，你能分清哈希、对称、非对称三类原语各保证什么性质，能在代码里认出 ECB、固定 IV、弱随机、自拼 MAC 这四类误用，并在本地跑通填充预言与长度扩展两个最小复现。前置是 basic 与 http 页的封装概念；本节不要求数学推导，只要求能判断"这个实现能不能被预测、能不能被定向篡改"。真实工作中这一页用于代码审计与协议评审。

原理：算法很少被攻破，实现经常被用错
----------------------------------------
Web 安全里绝大多数"密码学问题"不是算法被破，而是算法被用错：模式选错、随机数不够随机、密钥管理缺失、认证与加密的组合方式不对、错误信息泄露内部状态。重点始终是"如何发现"，不是"如何证明安全"。

用三种生活物件类比：保险箱（对称加密，一把钥匙开关，快，但钥匙难分发）、指纹（哈希，只能比对不能还原，用来判断"是不是同一个"）、公证处（非对称，人人可验的公章加只有本人持有的私印，用来证明"是谁发的"）。把指纹当保险箱用，等于把口令明文贴在墙上。因果链：机密性靠密钥、完整性靠 MAC、身份靠签名，三件事必须由不同机制承担；一旦同一个密钥既加密又校验，或让"解密失败"与"填充错误"返回不同响应，机制之间就漏出可观测的差异，攻击者靠这个差异逐字节问出明文。

基本构件
----------------------------------------
- 对称：AES（128/192/256）、ChaCha20，速度快，用于加密数据本身；非对称：RSA、ECC（ECDSA 签名、ECDH 交换、Ed25519），用于密钥交换与签名。
- 哈希：MD5、SHA-1、SHA-2、SHA-3、BLAKE2/BLAKE3，只保证完整性；HMAC、Poly1305、GMAC 做消息认证；PBKDF2、scrypt、bcrypt、Argon2 把口令转成密钥。
- 随机数：``os.urandom``、``/dev/urandom``、``getrandom`` 可用；``rand``、``mt_rand``、``Math.random``、``java.util.Random`` 是伪随机，不能用于安全场景。

对称：分组模式与误用
----------------------------------------
- ECB：相同明文块产生相同密文块，泄露结构，不应使用。
- CBC：需要随机且不可预测的 IV，逐块加密，适合配合 MAC 使用。
- CTR / OFB / CFB 是流式，``nonce + counter`` 与 IV 绝不能复用；GCM / CCM 是 AEAD，但 nonce 复用会导致认证密钥恢复。

典型误用清单，判据是"能否从密文看出明文结构"：用 ECB 加密结构化数据（用户、订单、配置）；固定 IV 或把 IV 与密文一起明文传输却不校验；用 ECB/CTR 却不加 MAC，使篡改可预测；自拼加密与校验且失败时返回不同错误；把哈希当加密用，或把加密当完整性保护用。

哈希：长度扩展与可预测令牌
----------------------------------------
对 Merkle–Damgård 结构的哈希（MD5、SHA-1、SHA-256），若完整性写成 ``hash(secret || message)``，攻击者无需知道 secret 就能在 message 后追加数据并算出合法哈希。条件有三条：哈希是 MD 结构、密钥拼在数据前面、服务端用同一方式重算比对。

::

    hash_extender --data "user=guest" --secret 16 --append "&admin=1" --format md5 \
                  --signature 5f4dcc3b5aa765d61d8327deb882cf99

    应看到：输出新的 data（含一段二进制填充）与新 signature，一起提交即通过校验；修复方式是改用 HMAC、换 SHA-3/BLAKE 这类抗长度扩展的哈希，或整体改成 AEAD。

弱随机与可预测令牌
----------------------------------------
按"种子从哪来"分三类：时间戳做种子（``srand(time())``、``new Random(System.currentTimeMillis())``）；用非密码学随机造令牌（``Math.random()`` 生成重置令牌、邀请码、优惠券码）；空间太小（6 位数字验证码、短哈希）。另外 UUID v1 泄露时间与 MAC，Python ``random`` 是 Mersenne Twister，624 个 32 位输出即可恢复内部状态。测试方法是连续采集大量令牌，做频率、差值、时间相关性与可预测性分析，再评估爆破与并发窗口。

非对称：实现缺陷清单
----------------------------------------
- RSA 参数过小，或多把公钥共享素数（批量收集后做 gcd）。
- 小公钥指数加无填充：低指数广播攻击；同一 n、不同 e 加密同一明文：共模攻击。
- 教科书式 RSA 无 OAEP 填充：确定性加密与可延展性；明文高位已知可用 Coppersmith 类攻击。
- Bleichenbacher 类填充预言（PKCS#1 v1.5 的差异化响应）；ECDSA 的 nonce ``k`` 复用或可预测可直接恢复私钥。

::

    # 同一 k 签了两次：k = (z1 - z2) / (s1 - s2) mod n
    # 私钥      ：d = (s1 * k - z1) / r mod n
    应看到：两条签名里 r 相同就是 k 复用的直接证据，用上式即可算出私钥。

排查重点不是"能不能破译"，而是"有没有用安全库的默认参数"和"有没有可观测的差异化错误"。

密钥管理与口令存储
----------------------------------------
密钥侧常见缺陷：硬编码在源码、镜像、前端产物、移动端与配置文件；密钥与数据同库存放，数据库一泄全失；长期不轮转；同一密钥兼作加密与签名；没有信封加密，无法做细粒度权限。推荐用 KMS 做信封加密，密钥按用途分离、可轮转、可审计，敏感操作双人授权。口令侧看"离线爆破成本"：错误做法是 MD5/SHA-1 直接存、无盐、固定盐、可逆加密；正确做法是 bcrypt（cost 不低于 10）、scrypt、Argon2id（按内存与时间调优）、PBKDF2（迭代次数足够）。口令哈希只用于口令转密钥，等值比较要用恒定时间函数。

::

    hashcat -m 1000 hashes.txt WORDLIST -r rules/best64.rule   # NTLM，最快
    hashcat -m 3200 hashes.txt WORDLIST                        # bcrypt，明显变慢
    应看到：同一字典下 NTLM 每秒数十亿，bcrypt 只剩每秒数千，差距就是 cost 买来的时间。

分类与判断：四个提问定位缺陷
----------------------------------------
- 能不能预测？看随机源与令牌空间，判据是连续采样能否找出规律；位置在重置令牌、验证码、会话 ID。
- 能不能定向篡改？看是否 AEAD 或有独立 MAC、错误信息是否统一，判据是改一个字节后响应是否只有一种"失败"；位置在 CBC 与自拼 MAC。
- 密钥从哪来？看是否硬编码、能否轮转、是否与数据同库，判据是能否在前端产物或镜像层搜到密钥；位置在配置与 CI。
- 身份凭什么？看签名算法与参数是否符合当前建议（禁 SHA-1、禁 RSA-1024），判据是证书与 JWT 头里的算法字段。

前置知识速查
----------------------------------------
- 分组与填充：AES 一块 16 字节，PKCS#7 把最后一字节填成"填充长度"。
- XOR 可逆：``P = I ^ C``，已知两个可求第三个，这是比特翻转与填充预言的基础。
- 恒定时间比较：``hmac.compare_digest``，避免按字节短路泄露。
- 库优先：用 ``cryptography`` 或 ``pycryptodome`` 的成熟模式，不手写加密逻辑；脚本里的 URL、TOKEN、CIPHER_BLOB 一律替换为实际值。

环境准备
----------------------------------------
全部实验离线完成，只操作自己生成的数据：

::

    pip install pycryptodome && python -c "from Crypto.Cipher import AES; print('ok')"

应看到：输出 ``ok``。下列脚本不需要靶场，也不接触外部系统。

分步实操
----------------------------------------
第一步：看 ECB 泄露了什么
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：对结构化的多块数据做 ECB 加密，观察重复块。

::

    from Crypto.Cipher import AES
    data = (b'user=alice;role=user;' * 3).ljust(48, b' ')
    ct = AES.new(b'0' * 16, AES.MODE_ECB).encrypt(data)
    print([ct[i:i+8].hex() for i in range(0, len(ct), 8)])

应看到：输出里出现重复的 8 字节十六进制串，位置与明文里的重复片段一一对应。判读要点：换成 ``AES.MODE_CBC`` 加随机 IV 后重复消失——这就是"模式选错"与"用对了"的差别。

第二步：本地跑通填充预言
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：自造一个"只回答填充是否合法"的预言机，再逐字节恢复明文；真实场景里预言机是服务端的 200/500 差异。

::

    from Crypto.Cipher import AES
    from Crypto.Util.Padding import pad, unpad
    import os
    KEY, IV = os.urandom(16), os.urandom(16)
    enc = lambda pt: IV + AES.new(KEY, AES.MODE_CBC, IV).encrypt(pad(pt, 16))
    def oracle(ct):
        try: unpad(AES.new(KEY, AES.MODE_CBC, ct[:16]).decrypt(ct[16:32]), 16); return True
        except ValueError: return False
    def attack(ct):
        prev, block, inter, out = ct[:16], ct[16:32], [0] * 16, bytearray(16)
        for pos in range(15, -1, -1):
            p = 16 - pos
            for g in range(256):
                c = bytearray(prev); c[pos] = g
                for i in range(pos + 1, 16): c[i] = inter[i] ^ p
                if oracle(bytes(c) + block):
                    inter[pos] = g ^ p; out[pos] = inter[pos] ^ prev[pos]; break
        return bytes(out)
    print(attack(enc(b'PASSWORD=hunter2!!')))

应看到：输出 ``b'PASSWORD=hunter2!'``，与明文前 16 字节一致，逐块重复即可拿全。判读要点：最后一字节（p=1）有天然歧义，偶发误判要复核；真实攻击的瓶颈是请求次数，最坏 16×256 次恢复一块。

第三步：长度扩展的成立条件
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：验证"能不能打"只取决于签名写法，与哈希强度无关。

::

    # 服务端逻辑形如 token = md5(SECRET + "user=guest")，且 SECRET 长度已知
    hash_extender --data "user=guest" --secret 6 --append "&admin=1" --signature SIGNATURE_FROM_SERVER

应看到：输出一段带二进制填充的新 data 与新 signature，两者一起提交，服务端重算仍匹配。判读要点：若改成 ``HMAC(K, msg)`` 或 SHA-3 系列，同样手法立刻失效——缺陷在写法，不在 MD5 本身。

第四步：预测伪随机令牌
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用 624 个输出复现 MT19937 状态，验证"看起来随机"其实是确定的。

::

    import random
    r = random.Random(1234)
    outs = [r.getrandbits(32) for _ in range(624)]; print(len(outs), r.getrandbits(32))

应看到：``624`` 与一个 32 位整数；对 outs 逐个 untemper 并按 MT 的 state 数组填回后，能算出与下一输出完全相同的值。判读要点：线上不必一次拿到 624 个完整输出，把令牌每一位当线性方程收集同样能解出状态。

第五步：口令哈希的成本对照
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：同一口令用 bcrypt 与 Argon2id 分别存，看参数落在哪。

::

    python3 -c "import bcrypt;print(bcrypt.hashpw(b'hunter2', bcrypt.gensalt(12)))"
    python3 -c "from argon2 import PasswordHasher;print(PasswordHasher(memory_cost=65536).hash('hunter2'))"

应看到：``$2b$12$`` 与 ``$argon2id$v=19$m=65536,t=3,p=4$`` 两种前缀，参数直接写在哈希里。判读要点：参数可随硬件升级提高，不必等用户改口令；看到 ``$2b$04$`` 这类低 cost 就是配置缺陷。

验证与判读
----------------------------------------
成功判据：你能对一段代码说出"它靠哪个机制保证哪一性质"并指出缺口。失败时先查三件事：一，复现跑不通时确认库版本、分组长度与填充方式，别混用不同库的结果；二，预言机不响应时，真实差异可能是状态码、重定向、响应长度或时间，先找稳定可观测的那一个；三，长度扩展失败时，确认密钥确实拼在数据前、长度已知、且服务端用同一算法重算。

常见坑
----------------------------------------
- 把 Base64 当加密：它只是编码，等于明文。
- 用哈希存可逆数据：业务上必然另建明文表，等于没保护。
- 认为 GCM 绝对安全：nonce 复用会直接毁掉认证密钥。
- 在 CBC 上手写 MAC：MAC-then-encrypt 加差异化错误就是填充预言。
- 用固定盐：彩虹表失效但撞库依然有效，盐必须每用户随机。

练习
----------------------------------------
1. 找一个开源项目里的加密调用，判断模式、IV 来源与是否 AEAD。
2. 把第一步脚本改成 CBC 加随机 IV，比较重复块是否消失。
3. 跑通第二步脚本，统计恢复一块实际用了几次 oracle 调用，与理论值比较。
4. 用 ``hash_extender`` 复现长度扩展，再改成 HMAC 写法，确认攻击失效。
5. 组合题：一段代码用 ``Math.random()`` 生成 6 位重置码并存 MD5，说明为什么换成 bcrypt 后依然可被批量重置，并给出两处修复。

小结
----------------------------------------
机密靠密钥、完整靠 MAC、身份靠签名。判据是可否预测与可否定向篡改，动作是先看模式与随机源，再跑最小复现。

参考链接
----------------------------------------
- `OWASP Cryptographic Storage Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html>`_
- `NIST Post-Quantum Cryptography <https://csrc.nist.gov/projects/post-quantum-cryptography>`_
- `hashcat <https://hashcat.net/hashcat/>`_
- `hash_extender <https://github.com/iagox86/hash_extender>`_
