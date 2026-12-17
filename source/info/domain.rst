域名情报：从 whois 到子域全集
========================================

本节导学
----------------------------------------
学完这一节，你能把一个域名扩成一份带来源标注的清单：注册信息、DNS 记录、证书里的域名、ASN 网段、子域全集，并能说出每条情报能推出什么结论。
前置知识：``dig`` 与 ``curl`` 的基本用法（见本章 ``network``）、端口与服务见 ``port``、资产模型见 ``asset``。
工作中的位置：任何一次外部评估的第一步。域名层的结论决定后面扫谁、不扫谁，扫错对象等于全篇作废。

能获取什么情报
----------------------------------------
- 注册面：注册人、注册商、注册与到期时间、注册邮箱、隐私保护是否开启。
- 解析面：``NS``、``A``、``AAAA``、``MX``、``TXT``\ （含 ``SPF``、``DMARC``、各类验证串）、``CNAME``。
- 证书面：证书透明度日志里的全部签发记录、``SAN`` 里的域名集合、证书与哪家 CA 签发。
- 网络面：``ASN`` 与所属网段、反向解析、是否在 CDN 后、历史解析 IP。
- 组织面：备案号、同一注册邮箱关联的其它域名、不同顶级域的同名域名。
- 边界面：是否能做域传送、是否存在泛解析、内网 DNS 缓存能否探测使用过的域名。

工具与命令
----------------------------------------
- 注册信息：``whois``、``rdap`` 接口，两者数据源不同，结论可能不一致。
- DNS 查询：``dig`` 的 ``+short``、``axfr``、``txt``、``-x``；``host`` 与 ``nslookup`` 作为对照。
- 证书透明：``crt.sh`` 的 JSON 接口，按域名与组织两个维度查。
- 子域枚举：``amass``\ （被动加主动）、``subfinder``\ （被动多源）、``dnsx``\ （存活与解析校验）。
- 网段扩展：``whois -h whois.radb.net`` 查 ASN 的 origin 前缀，``nmap --script targets-asn`` 直接出网段。
- 历史解析：被动 DNS 服务（VirusTotal、SecurityTrails 类）查域名曾绑定过哪些 IP。

分步实操
----------------------------------------
第一步：拿注册信息
::

    whois example.com | egrep -i 'registrar|creat|expir|name server|email|org'
    curl -s 'https://rdap.org/domain/example.com' | head -c 800

应看到：注册商、创建与到期时间、至少两个 ``NS``，以及注册邮箱（多数已被隐私保护替换成代理邮箱）。``rdap`` 返回 JSON，字段名与 ``whois`` 不同但内容可对齐。

第二步：一次查全关键记录
::

    dig +short NS example.com
    dig +short MX example.com
    dig +short TXT example.com
    dig +short TXT _dmarc.example.com
    dig +short CNAME www.example.com

应看到：``NS`` 指向托管商的域名（如 ``ns1.provider.example``），``MX`` 暴露邮件服务商，``TXT`` 里有 ``v=spf1`` 与各种第三方验证串（``google-site-verification``、``MS=``、``atlassian-domain-verification`` 之类）。这些验证串本身就是一份"这家公司在用哪些 SaaS"的清单。

第三步：用证书透明拿子域全集
::

    curl -s 'https://crt.sh/?q=%25.example.com&output=json' \
      | python3 -c 'import json,sys; print("\n".join(sorted({n for r in json.load(sys.stdin) for n in r["name_value"].split()})))' \
      | tee subs_ct.txt | head

应看到：一份去重后的域名列表，含 ``*.example.com`` 泛域名与内部命名（``vpn``、``git``、``jira``、``test`` 之类）。这一步通常能拿到手工枚举拿不到的名字，因为证书是先于网站上线的。

第四步：被动枚举与存活校验
::

    subfinder -d example.com -all -silent | sort -u > subs.txt
    cat subs.txt subs_ct.txt | sort -u > all.txt
    dnsx -l all.txt -a -resp -silent | tee resolved.txt | wc -l
    httpx -l all.txt -sc -title -tech-detect -silent | tee alive.txt

应看到：``dnsx`` 输出"域名 → IP"的对应，``httpx`` 输出"URL + 状态码 + 标题 + 技术栈"。泛解析会把大量随机子域都解析成同一个 IP，处理办法是先把解析结果按 IP 分组，同一 IP 上成百上千个名字的那组基本是泛解析，需要剔除。

第五步：判断是否 CDN 与真实源站
::

    dig +short A www.example.com
    # 同一域名从多个解析器看，若返回的 IP 段属于同一云厂商且频繁变化，基本是 CDN
    for r in 1.1.1.1 8.8.8.8 9.9.9.9; do dig +short @$r A www.example.com; done
    # 历史解析与子域直连是找源站的两条正路
    dig +short A direct.example.com
    dig +short A mail.example.com

应看到：多个解析器返回不同 IP 且都属于同一 CDN 网段，说明前面有 CDN；此时找源站要转向"未走 CDN 的子域"（``direct``、``mail``、``vpn`` 这类常直连）与历史解析记录，而不是继续解析主域。

第六步：ASN 扩展到网段
::

    whois -h whois.radb.net -- '-i origin AS64500' | grep -Eo '([0-9.]+){4}/[0-9]+' | sort -u
    nmap --script targets-asn --script-args targets-asn.asn=64500 -p 443 --open

应看到：一份该 AS 下的前缀列表，以及这些网段里开放 443 的主机。判据是前缀的注册主体与目标一致——不一致说明这个 AS 是云厂商共享的，不能整段算作目标资产。

第七步：域传送与泛解析检查
::

    for ns in $(dig +short NS example.com); do echo "== $ns"; dig axfr example.com @$ns | head; done
    dig +short A random-not-exist-12345.example.com

应看到：``axfr`` 正常返回 ``Transfer failed``；若返回完整记录列表，就是域传送漏洞，等于一次拿到全部记录。最后一条若返回了 IP，说明存在泛解析，后续枚举必须先做剔除。

第八步：DNS 缓存探测
----------------------------------------
在内网环境里，向本地 DNS 服务器发一个非递归查询，看它是否已有该域名的缓存，可推断内网有没有人用过某个服务（包括安全软件的控制台）。
::

    dig +norecurse @TARGET_IP console.vendor.example A
    dig +norecurse @TARGET_IP update.vendor.example A

应看到：返回 ``NOERROR`` 且带 ``ANSWER`` 段说明缓存里存在，这个域名近期被内网访问过；返回 ``REFUSED`` 或空答案说明没有缓存或服务器拒绝非递归查询。这条情报用于判断内网在用哪些产品，而不是用于找漏洞。

判读：每条情报推出什么
----------------------------------------
- 注册邮箱与注册人：可用于反查同一主体注册的其它域名，是扩线的起点；隐私保护开启时改走备案与证书组织字段。
- ``NS`` 与 ``SOA``：判断 DNS 托管商，决定域传送与子域爆破是否值得做。
- ``MX`` 与 ``SPF``：邮件基础设施与出口 IP，配合 ``DMARC`` 策略判断邮件伪造可行性。
- ``TXT`` 验证串：一份第三方 SaaS 清单，直接指向可尝试的单点登录入口与协作平台。
- 证书 ``SAN`` 与 CT 日志：子域全集的高质量来源，且带时间维度，能看出哪些是新上线的。
- ``CNAME`` 指向第三方：判断托管归属；指向已释放的 SaaS 域名时，就是子域接管的候选。
- 泛解析：决定枚举结果的清洗方式，否则结论会被噪声淹没。
- ASN 与网段：把单点扩成面，但必须先确认前缀归属，云厂商共享段不能算目标。
- 被动 DNS 历史：找真实源站与"曾经上线过什么"的主要依据。

常见坑
----------------------------------------
- 现象：``whois`` 与 ``rdap`` 结论不同。原因：数据源与更新时间不同，以注册局的 RDAP 为准，另一份只作参考。
- 现象：子域列表里九成是随机串。原因：泛解析，先按 IP 分组剔除，再用证书里的名字做交叉验证。
- 现象：``axfr`` 全部超时。原因：多数托管商默认禁止，属正常现象，不要当成"目标安全"的结论。
- 现象：CT 查询返回几千条。原因：查询用了 ``%.example.com`` 但结果含大量历史泛域名，按 ``entry_timestamp`` 排序取最近的更实用。
- 现象：把 CDN 边缘 IP 当源站。原因：只解析主域；应转向未走 CDN 的子域与历史解析记录。

练习
----------------------------------------
1. 对 ``example.com`` 完成一次全记录查询，写出"记录类型—值—能推出什么"三列表。
2. 用证书透明拿到子域集合并去重，与被动枚举的结果做交集和差集，说明差异原因。
3. 判断一个域名是否在 CDN 后，给出至少两条独立证据。
4. 对一个泛解析域名写一段清洗逻辑，把噪声剔除后输出真实子域。
5. 组合题：目标在 CDN 后且注册信息全部隐私保护，设计一条仍能定位到组织与源站的路径，并说明每步的证据强度。

小结
----------------------------------------
原理：域名层的情报来自四个独立数据源——注册库、DNS、证书日志、路由注册。
判据：每条结论必须有来源与时间，泛解析与 CDN 是两个必须先排除的干扰项。
动作：先查记录，再扩子域，最后用证书与被动 DNS 交叉验证。

参考链接
----------------------------------------
- `RFC 1035: 域名与 DNS 实现 <https://www.rfc-editor.org/rfc/rfc1035>`_
- `RFC 7483: RDAP 注册数据访问协议 <https://www.rfc-editor.org/rfc/rfc7483>`_
- `RFC 7208: SPF <https://www.rfc-editor.org/rfc/rfc7208>`_
- `OWASP 信息收集指南（WSTG-INFO） <https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/>`_