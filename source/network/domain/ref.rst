DNS 参考：RFC 与标准速查
========================================

什么时候查这一页
----------------------------------------
当你已经知道问题在 DNS，但需要一条"能引用的依据"时查这一页：查协议细节翻 1034 与 1035，查加密方案翻 7858 与 8484，查域传送翻 5936，查注册数据翻 RDAP 系列。本节导学的目的只有一个：让你在三十秒内找到该翻哪一份文档，而不是从搜索引擎里捡二手结论。每条都附一句用途，按"你能用它判断什么"来记。

基础协议
----------------------------------------
- `RFC 920 Domain Requirements <https://www.rfc-editor.org/rfc/rfc920>`_：域名注册的最初要求，解释为什么名字有长度与字符限制。
- `RFC 1034 DOMAIN NAMES CONCEPTS AND FACILITIES <https://tools.ietf.org/html/rfc1034>`_：概念与设施，讲清委派、递归、缓存三件事，是理解解析链的第一份文档。
- `RFC 1035 DOMAIN NAMES IMPLEMENTATION AND SPECIFICATION <https://tools.ietf.org/html/rfc1035>`_：实现与规范，报文格式、记录类型、名字压缩都在这里，抓包对着读最有效。
- `RFC 1123 Requirements for Internet Hosts -- Application and Support <https://tools.ietf.org/html/rfc1123>`_：主机要求，``_`` 与 ``-`` 在主机名里的处理依据来自它。

传输与加密
----------------------------------------
- `RFC 5966 DNS Transport over TCP - Implementation Requirements <https://tools.ietf.org/html/rfc5966>`_：规定 TCP 传输的实现要求，解释为什么大响应要降级到 TCP。
- `RFC 7766 DNS Transport over TCP - Implementation Requirements <https://tools.ietf.org/html/rfc7766>`_：上一条的替代版本，持久连接与并发的新要求。
- `RFC 7858 Specification for DNS over Transport Layer Security (TLS) <https://tools.ietf.org/html/rfc7858>`_：DoT 的定义，853 端口与证书校验的出处。
- `RFC 8484 DNS Queries over HTTPS (DoH) <https://tools.ietf.org/html/rfc8484>`_：DoH 的定义，``/dns-query`` 路径与 wireformat 参数在这里。
- `RFC 6891 Extension Mechanisms for DNS (EDNS(0)) <https://tools.ietf.org/html/rfc6891>`_：EDNS(0)，解释 UDP 载荷能超过 512 字节的原因。
- `RFC 7871 Client Subnet in DNS Queries <https://tools.ietf.org/html/rfc7871>`_：ECS 选项，判断 CDN 与递归如何按来源返回不同结果。

安全与完整性
----------------------------------------
- `RFC 2535 Domain Name System Security Extensions <https://tools.ietf.org/html/rfc2535>`_：DNSSEC 的早期定义，理解 RRSIG 与 DS 的历史来源。
- `RFC 2930 Secret Key Establishment for DNS (TKEY RR) <https://tools.ietf.org/html/rfc2930>`_：TKEY 记录，动态更新时的密钥协商。
- `RFC 2931 DNS Request and Transaction Signatures ( SIG(0)s ) <https://tools.ietf.org/html/rfc2931>`_：SIG(0)，对整条报文签名而不是对区数据签名。
- `RFC 3596 Legacy Resolver Compatibility for Delegation Signer (DS) <https://tools.ietf.org/html/rfc3596>`_：DS 记录的兼容处理，排查委派签名失败时看它。
- `RFC 3755 DNS Extensions to Support IP Version 6 <https://tools.ietf.org/html/rfc3755>`_：IPv6 的 DNS 扩展，AAAA 与地址解析的规范来源。
- `RFC 5001 Automated Updates of DNS Security (DNSSEC) Trust Anchors <https://tools.ietf.org/html/rfc5001>`_：信任锚的自动更新，解释为什么根锚会轮换。

区传送、命名与其它
----------------------------------------
- `RFC 5936 DNS Zone Transfer Protocol <https://tools.ietf.org/html/rfc5936>`_：AXFR 的规范，判断"域传送泄漏"是否成立的依据。
- `RFC 6762 Multicast DNS <https://tools.ietf.org/html/rfc6762>`_：mDNS，5353 端口与 ``.local`` 的出处。
- `RFC 6895 DNS IANA Considerations <https://tools.ietf.org/html/rfc6895>`_：参数注册表，查记录类型与响应码的官方取值。
- `RFC 8082 NXDOMAIN <https://tools.ietf.org/html/rfc8082>`_：NXDOMAIN 的语义澄清，区分"名字不存在"与"类型不存在"必读。
- `RFC 8482 Providing Minimal-Sized Responses to DNS Queries That Have QTYPE=ANY <https://tools.ietf.org/html/rfc8482>`_：ANY 查询的最小化响应，解释为什么 ANY 放大今天不好用。
- `RFC 8490 DNS Stateful Operations <https://tools.ietf.org/html/rfc8490>`_：有状态操作，长连接场景下的补充机制。
- `RFC 8499 DNS Terminology <https://tools.ietf.org/html/rfc8499>`_：术语表，和 terminology 页配合使用，避免用错词。
- `RFC 6376 DomainKeys Identified Mail (DKIM) Signatures <https://tools.ietf.org/html/rfc6376>`_：DKIM，邮件认证的 TXT 记录规范，域名侧的用途也在这里。

注册数据：Whois 与 RDAP
----------------------------------------
- `RFC 812 NICNAME/WHOIS <https://tools.ietf.org/html/rfc812>`_：最早的 Whois 规范，理解 43 端口的由来。
- `RFC 954 NICNAME/WHOIS <https://tools.ietf.org/html/rfc954>`_：上一条的修订版。
- `RFC 2167 Referral Whois (RWhois) Protocol V1.5 <https://tools.ietf.org/html/rfc2167>`_：RWhois，分层查询的历史方案。
- `RFC 3912 WHOIS Protocol Specification <https://tools.ietf.org/html/rfc3912>`_：现行 Whois 规范，只有一条查询一行响应，没有结构化字段。
- `RFC 7485 Inventory and Analysis of WHOIS Registration Objects <https://tools.ietf.org/html/rfc7485>`_：注册对象清单，解释 Whois 字段为什么各国不一致。
- `RFC 7480 HTTP Usage in the Registration Data Access Protocol (RDAP) <https://tools.ietf.org/html/rfc7480>`_：RDAP 的 HTTP 用法，查询 URL 形状的依据。
- `RFC 7481 Security Services for the Registration Data Access Protocol (RDAP) <https://tools.ietf.org/html/rfc7481>`_：RDAP 的访问控制与认证。
- `RFC 7484 Finding the Authoritative Registration Data (RDAP) Service <https://tools.ietf.org/html/rfc7484>`_：bootstrap 机制，解释为什么 RDAP 能自动找到正确的服务端。
- `RFC 8056 Registration Data Access Protocol (RDAP) Object Tagging <https://tools.ietf.org/html/rfc8056>`_：对象标记，用于跨系统关联注册数据。
- `RFC 9082 Registration Data Access Protocol (RDAP) Query Format <https://tools.ietf.org/html/rfc9082>`_：查询格式，``/domain``、``/ip``、``/autnum`` 的定义。
- `RFC 9083 JSON Responses for the Registration Data Access Protocol (RDAP) <https://tools.ietf.org/html/rfc9083>`_：JSON 响应结构，写解析脚本时逐字段对照这一份。

实现与工具
----------------------------------------
- `Unbound <https://github.com/NLnetLabs/unbound>`_：验证型递归解析器，做 DNSSEC 与 DoT 实验时最省事。
- `bind9 <https://github.com/isc-projects/bind9>`_：权威与递归双形态，搭"主备加域传送"靶场用它。
- `Registration Data Access Protocol (RDAP) <https://about.rdap.org/>`_：RDAP 的服务发现入口与状态页。

研究文章与案例
----------------------------------------
- `DGA 域名的今生前世：缘起、检测、与发展 <https://mp.weixin.qq.com/s/xbf0Qbppk8R0nx89Pb4YTg>`_：DGA 的演进与检测思路，配合 tech 页读。
- `DNSSEC 原理和分析 <https://blog.thecjw.me/?p=1221>`_：DNSSEC 的签名链与常见配置错误。
- Plohmann D, Yakdan K, Klatt M, et al. A comprehensive measurement study of domain generating malware[C]//25th USENIX Security Symposium. 2016: 263-278.：DGA 家族的分类与测量方法，是"按形状检测"的依据。
- `CVE-2020-1350 SIGRed <https://nvd.nist.gov/vuln/detail/CVE-2020-1350>`_：Windows DNS 的 17 年老洞，攻击链从一次解析走到域管理员，读它理解"解析器也是攻击面"。

参考链接
----------------------------------------
- `RFC Editor <https://www.rfc-editor.org/>`_
- `IANA DNS Parameters <https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml>`_
- `ICANN RDAP <https://www.icann.org/rdap>`_