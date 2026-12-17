SSH 参考：RFC 与漏洞速查
========================================

什么时候查这一页
----------------------------------------
当你要确认"SSH 的哪一层负责什么"或"某个枚举手法依据哪条规范"时查这一页：认证流程翻 4252，传输层与密钥交换翻 4253，连接复用与通道翻 4254，扩展协商翻 8308。本节导学的目标是让你把"现象"对回"层"，因为 SSH 的多数问题都能用一句话定位到层：连不上是传输层，认证不过 是认证层，能登录但转发失败是连接层。每条附一句用途。

协议分层
----------------------------------------
- `RFC 4251 The Secure Shell (SSH) Protocol Architecture <https://www.rfc-editor.org/rfc/rfc4251>`_：体系结构总览，讲清传输层、认证层、连接层三者的分工与消息编号空间。
- `RFC 4252 The Secure Shell (SSH) Authentication Protocol <https://www.rfc-editor.org/rfc/rfc4252>`_：认证协议，``SSH_MSG_USERAUTH_REQUEST`` 与 ``SSH_MSG_USERAUTH_FAILURE`` 的定义在这里，用户枚举与公钥枚举都针对这一段。
- `RFC 4253 The Secure Shell (SSH) Transport Layer Protocol <https://www.rfc-editor.org/rfc/rfc4253>`_：传输层，版本串交换、密钥交换、算法协商与二进制包格式的规范来源。
- `RFC 4254 The Secure Shell (SSH) Connection Protocol <https://www.rfc-editor.org/rfc/rfc4254>`_：连接协议，通道、端口转发、``direct-tcpip`` 与 ``session`` 的定义，做隧道时对照它。
- `RFC 8308 Extension Negotiation in the Secure Shell (SSH) Protocol <https://www.rfc-editor.org/rfc/rfc8308>`_：扩展协商（``server-sig-algs`` 等），解释为什么新旧客户端与服务器会出现签名算法不匹配。

算法与安全
----------------------------------------
- `RFC 8332 Use of RSA Keys with SHA-256 and SHA-512 <https://www.rfc-editor.org/rfc/rfc8332>`_：RSA 加 SHA-2 签名，排查 ``no mutual signature algorithm`` 必看。
- `RFC 8709 Ed25519 and Ed448 Public Key Algorithms <https://www.rfc-editor.org/rfc/rfc8709>`_：EdDSA 在 SSH 里的用法，现代密钥对的默认选择。
- `RFC 9142 Key Exchange (KEX) Method Updates and Recommendations <https://www.rfc-editor.org/rfc/rfc9142>`_：KEX 方法推荐，判断"弱算法是否还启用"的依据。
- `RFC 5656 Elliptic Curve Algorithm Integration in SSH <https://www.rfc-editor.org/rfc/rfc5656>`_：ECDH 与 ECDSA 集成，读 ``KEX algorithms`` 列表时对照。
- `RFC 5647 AES Galois Counter Mode for SSH <https://www.rfc-editor.org/rfc/rfc5647>`_：AES-GCM 在 SSH 里的用法，判断"加密与完整性是否合并"的依据。
- `RFC 6668 SHA-2 Data Integrity Verification for SSH <https://www.rfc-editor.org/rfc/rfc6668>`_：SHA-2 系 MAC，解释为什么 ``hmac-sha1`` 该被移除。

漏洞相关
----------------------------------------
- `CVE-2018-15473 OpenSSH user enumeration <https://nvd.nist.gov/vuln/detail/CVE-2018-15473>`_：通过认证流程差异枚举用户名，影响 7.7 及以前版本，实测方法见 ssh/cve。
- `CVE-2016-20012 OpenSSH publickey information leak <https://nvd.nist.gov/vuln/detail/CVE-2016-20012>`_：只需公钥即可判断某"用户加公钥"组合是否可登录。
- `OpenSSH Portable pull request 270 <https://github.com/openssh/openssh-portable/pull/270>`_：上游关于 CVE-2016-20012 的讨论与不修复理由，读它理解"为什么不打补丁"。
- `CVE-2024-6387 regreSSHion <https://nvd.nist.gov/vuln/detail/CVE-2024-6387>`_：``sshd`` 信号处理竞态导致未认证远程代码执行，影响多个发行版版本，判据是 banner 与补丁状态。

论文
----------------------------------------
- Roy L, Lyakhov S, Jang Y, et al. Practical Privacy-Preserving Authentication for SSH[J]. Cryptology ePrint Archive, 2022.：讨论在不泄露"用户是否存在的条件下完成认证，是修复上面两个 CVE 的思路来源。

工具与实现
----------------------------------------
- `OpenSSH <https://www.openssh.com/>`_：最常用的实现，发布说明里逐版本列出安全修复，查"我这个版本修没修"最权威。
- `ssh-audit <https://github.com/jtesta/ssh-audit>`_：算法与配置扫描，输出直接指出弱 KEX、弱 MAC 与弃用选项。
- `IANA SSH Parameters <https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml>`_：消息编号、算法名注册表，写解析脚本时对照。

一句话记忆法
----------------------------------------
传输层决定"能不能连上"，认证层决定"你是谁能进"，连接层决定"进去之后能开什么通道"；三条问题的排查命令分别是 ``nc``、``ssh -o PreferredAuthentications=none``、``ssh -vv`` 加 ``ss``。

分层排障对照
----------------------------------------
::

    nc -w 3 TARGET PORT                                  # 传输层：banner 有没有
    ssh -vv -p PORT USER@TARGET 2>&1 | grep -Ei 'kex|host key|authentications that can continue'
    ssh -o PreferredAuthentications=none -p PORT USER@TARGET
    ssh -Q kex                                          # 本机支持的 KEX 列表
    ssh-keygen -l -f key.pub                            # 公钥指纹与类型
    ss -tanp | grep PORT                                # 连接是否真的建立

应看到：``nc`` 返回 ``SSH-2.0-...`` 说明传输层可达；``-vv`` 输出里 ``kex: algorithm`` 与 ``Server host key`` 两行说明协商结果；``PreferredAuthentications=none`` 回 ``Permission denied (publickey,password)`` 说明认证层存在且列出了方法。判读要点：连不上时先看 ``nc``，能拿到 banner 就说明问题在认证层或连接层，不要再查网络。

参考链接
----------------------------------------
- `RFC Editor <https://www.rfc-editor.org/>`_
- `OpenSSH Release Notes <https://www.openssh.com/releasenotes.html>`_
- `IANA SSH Parameters <https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml>`_