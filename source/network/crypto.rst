密码学基础与实现缺陷
========================================

简介
----------------------------------------
Web 安全里绝大多数“密码学问题”并不是算法被攻破，而是算法被用错：模式选错、随机数不够随机、密钥管理缺失、认证与加密的组合方式不对、错误信息泄露了内部状态。本章只讨论与应用安全直接相关的部分，重点关注“如何发现问题”而不是数学证明。

基本构件
----------------------------------------
- 对称加密：AES（128/192/256）、ChaCha20，速度快，适合加密数据本身
- 非对称加密：RSA、ECC（ECDSA / ECDH / Ed25519），适合密钥交换与签名
- 哈希：MD5、SHA-1、SHA-2、SHA-3、BLAKE2/BLAKE3，用于完整性而不是保密
- 消息认证码：HMAC、Poly1305、GMAC，用于完整性校验
- 密钥派生：PBKDF2、scrypt、bcrypt、Argon2，用于口令到密钥的转换
- 随机数：``os.urandom`` / ``/dev/urandom`` / ``getrandom`` 是密码学安全来源；语言内置的伪随机（``rand``、``mt_rand``、``Math.random``、``java.util.Random``）不是

分组模式与常见误用
----------------------------------------
- ECB：相同明文块产生相同密文块，会泄露结构，不应使用
- CBC：需要随机且不可预测的 IV；逐块加密，适合配合 MAC 使用
- CTR：本质是流密码，``nonce + counter`` 绝不能重复使用
- GCM / CCM：AEAD 模式，同时提供机密性与完整性，但 nonce 复用会导致认证密钥恢复
- OFB / CFB：流式模式，同样不能复用 IV

典型误用清单：

- 用 ECB 加密结构化数据（用户信息、订单、配置）
- 固定 IV 或把 IV 与密文一起明文传输且不校验
- 用 ``ECB`` 或 CTR 且没有 MAC，导致可预测的篡改
- 自己拼接加密与校验逻辑（MAC-then-encrypt），且校验失败时返回不同错误
- 把哈希当作加密使用，或把加密当作完整性保护使用

填充预言
----------------------------------------
CBC 模式下使用 PKCS#7 填充时，解密方在校验填充失败与解密成功之间往往存在可观测差异（错误码、错误页、响应时间、日志）。攻击者可以逐字节恢复明文。

攻击成立的条件：

- 密文可控且能被反复提交
- 服务端返回“填充正确 / 错误”的差异化响应
- IV 可控或可获取

恢复流程（口令块 16 字节）：

1. 取密文块 ``C[i-1]`` 与目标块 ``C[i]``，构造 ``C' = C[i-1]`` 篡改后提交
2. 从最后一字节开始，枚举 0x00-0xFF，找到使填充合法的字节值
3. 用已知中间值 ``I = P' XOR C'`` 反推明文 ``P = I XOR C[i-1]``
4. 固定已恢复字节，继续向前推进，直到整块恢复

::

    # 判定骨架（仅用于授权测试环境）
    def oracle(ct: bytes) -> bool:
        r = requests.post(URL, data=ct, timeout=5)   # 或走 cookie / 参数
        return b"padding" not in r.content            # 依据实际差异改写判定

    # 对每个位置尝试 256 个值，命中后记录中间值
    for guess in range(256):
        if oracle(crafted(guess)):
            ...

相关变体：CBC 比特翻转（修改前一块即可让明文变成期望值，用于篡改权限字段）、CBC padding oracle 结合 Base64 编码位置偏移、GCM 场景下的 nonce 复用。

长度扩展攻击
----------------------------------------
对 Merkle–Damgård 结构（MD5、SHA-1、SHA-256）的哈希，如果以 ``hash(secret || message)`` 的方式做完整性校验，攻击者无需知道 secret 即可在 message 后追加数据并计算合法哈希。

::

    # 使用 hash_extender / hashpump 一类工具构造
    hash_extender --data "user=guest" --secret 16 --append "&admin=1" \
                  --signature 5f4dcc3b5aa765d61d8327deb882cf99 --format md5

修复方式：使用 HMAC、使用 SHA-3 / BLAKE 一类抗长度扩展的哈希，或改用 AEAD。

弱随机与可预测令牌
----------------------------------------
- 用时间戳做种子：``srand(time())``、``new Random(System.currentTimeMillis())``
- 用 ``Math.random()`` 生成重置令牌、邀请码、优惠券码
- UUID v1 泄露时间与 MAC 信息
- Python ``random`` 是 Mersenne Twister，624 个 32 位输出即可恢复内部状态，从而预测后续输出
- 令牌空间过小：6 位数字验证码、短哈希

测试方法：连续采集大量令牌，做频率、差值、时间相关性、可预测性分析；对验证码类场景评估爆破与并发窗口。

口令存储
----------------------------------------
- 错误做法：MD5/SHA-1 直接存储、无盐、固定盐、可逆加密
- 正确做法：bcrypt（cost ≥ 10）、scrypt、Argon2id（按内存与时间参数调优）、PBKDF2（迭代次数足够）
- 口令哈希不应用于“派生加密密钥”以外的场景；需要等价比较时用恒定时间比较函数

::

    # 口令审计（离线，授权环境）
    hashcat -m 1000 hashes.txt wordlist.txt -r rules/best64.rule    # NTLM
    hashcat -m 1800 hashes.txt wordlist.txt                          # sha512crypt
    hashcat -m 3200 hashes.txt wordlist.txt                          # bcrypt
    hashcat -m 22000 capture.hc22000 wordlist.txt                    # WPA

非对称实现缺陷
----------------------------------------
- RSA 参数过小或使用共享素数（批量收集公钥后做 gcd）
- 小公钥指数 + 无填充：低指数广播攻击
- 共模攻击：同一 n、不同 e 加密同一明文
- 明文高位已知：Coppersmith 类攻击
- 教科书式 RSA：无 OAEP 填充，导致确定性加密与可延展性
- Bleichenbacher 类填充预言：对 PKCS#1 v1.5 的差异化响应
- ECDSA 的 nonce ``k`` 复用或可预测：直接恢复私钥

::

    # ECDSA 已知两次签名复用同一个 k
    # k = (z1 - z2) / (s1 - s2) mod n
    # d = (s1 * k - z1) / r mod n

这类问题的排查重点不是“能不能破译”，而是“实现是否使用了安全库的默认参数”，以及“是否存在可观测的差异化错误”。

密钥管理
----------------------------------------
- 硬编码密钥：源码、镜像、前端产物、移动端、配置文件
- 密钥与数据同库存放，数据库泄露即全量失守
- 密钥未轮转：长期不变的加密密钥与签名密钥
- 使用同一密钥加密与签名，导致用途混淆
- 缺乏信封加密：直接用主密钥加密业务数据，无法做细粒度权限

推荐做法：使用 KMS 或密钥管理服务做信封加密，密钥按用途分离，支持轮转与审计，敏感操作要求双人授权。

TLS 与协议演进
----------------------------------------
- TLS 1.2 仍可接受，但应禁用 RC4、3DES、CBC 套件与不安全重协商
- TLS 1.3 移除了静态 RSA 密钥交换与 CBC 套件，握手默认前向安全
- 0-RTT 数据存在重放风险，涉及状态变更的请求不应走 0-RTT
- HSTS、证书透明、OCSP Stapling 是部署侧的常见缺失
- 后量子迁移：主流实现已开始提供混合密钥交换（如 X25519 + ML-KEM），长期保密性要求高的系统需要评估迁移路径
- 证书校验相关缺陷：不校验主机名、关闭校验、信任用户提供的 CA、证书固定（pinning）实现错误

排查清单
----------------------------------------
- 密文是否可预测（ECB 结构泄露、重复块）
- IV / nonce 是否随机，是否复用
- 是否存在可观测的填充错误差异
- 完整性校验是否使用 HMAC/AEAD，是否与加密分离
- 随机数来源是否密码学安全
- 口令存储是否使用合适 KDF 与足够参数
- 是否存在硬编码密钥、密钥是否可轮转
- 签名算法与参数是否符合当前建议（禁用 SHA-1、禁用 RSA-1024）

参考链接
----------------------------------------
- `OWASP Cryptographic Storage Cheat Sheet <https://cheatsheetseries.owasp.org/>`_
- `NIST Post-Quantum Cryptography <https://csrc.nist.gov/projects/post-quantum-cryptography>`_
- `hashcat <https://hashcat.net/hashcat/>`_
- `RsaCtfTool <https://github.com/RsaCtfTool/RsaCtfTool>`_