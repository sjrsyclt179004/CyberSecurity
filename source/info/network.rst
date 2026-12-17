网络入口情报：出口、边界与远程访问
========================================

本节导学
----------------------------------------
学完这一节，你能列出一家单位的网络入口清单：外网出口、IP 段、VPN、邮件网关、SSO、OA、小程序与 APP 后台、无线网络，并能为每个入口写出"用什么证据确认它是谁的"。
前置知识：DNS 与域名查询（见 ``domain``）、端口与协议识别（见 ``port``）、HTTP 请求基础（见 ``network/http``）。
工作中的位置：域名给出"网站"，网络入口给出"怎么进内网"。红队视角这是初始访问的候选面，甲方视角这是暴露面台账的第一栏。

能获取什么情报
----------------------------------------
- 出口与网段：单位对外访问使用的出口 IP、注册的 IP 段、云上资源的公网地址。
- 边界设备：防火墙、VPN 网关、堡垒机、邮件网关的厂商与型号特征。
- 远程访问方式：SSL VPN 的登录页路径、是否需要客户端、是否支持双因素。
- 身份入口：SSO 与 OA 的登录端点、是否对接了外部 IdP、是否有自注册。
- 无线网络：SSID 命名规律、认证方式（企业级 802.1X 还是共享口令）。
- 邮件体系：``MX`` 指向的服务商、SPF/DMARC 策略、网关的 banner 特征。
- 移动与小程序：小程序后端 API 域名、APP 的接口域名与加固情况。
- 上游与托管：运营商、IDC、CDN 与云厂商，决定"这段 IP 归谁"。

工具与命令
----------------------------------------
- 出口 IP 反查：邮件头 ``Received``、SPF 记录里的 ``ip4:``、第三方"从我这里看到的 IP"服务。
- 网段与归属：``whois``、``rdap``、``nmap --script targets-asn``。
- 路径与延迟：``mtr``、``traceroute`` 用于判断边界位置与上游。
- 服务识别：``nmap -sV``、``httpx -sc -title -tech-detect``、``whatweb``。
- 空间测绘：``shodan``、``censys``、``fofa`` 按证书、favicon 哈希、标题、banner 反查同类资产。
- 指纹特征：VPN 与 SSO 产品都有固定路径（见下方实操），这是最省力的确认方式。

分步实操
----------------------------------------
第一步：确认出口 IP 与网段
::

    # 从一封目标域名的邮件头里取出口（近年的 Received 头从下往上读）
    grep -i '^received:' mail.eml | head -n 5
    # SPF 里登记的发送 IP 段
    dig +short TXT example.com | tr ' ' '\n' | grep -E '^ip4:'
    # 反查网段归属
    whois 203.0.113.10 | egrep -i 'netname|org|country|inetnum'

应看到：邮件头里出现目标自己的公网 IP 或邮件网关地址，SPF 里有明确的 ``ip4:`` 段，``whois`` 给出 ``netname`` 与注册组织。三者能互相印证时，这段 IP 才算确认归属；只有一条证据时先标"待确认"。

第二步：画一张边界路径
::

    mtr -rw -c 5 TARGET_IP
    nmap -Pn -p 443,8443,10443,4433,22,25 TARGET_IP

应看到：``mtr`` 中间跳数里出现 CDN 或云厂商的骨干地址，最后一跳是目标；``nmap`` 的 443/8443/10443 上若返回带产品特征的标题，基本可定位 VPN 或防火墙管理口。只开放 25 的是邮件网关，开放 22 与 443 且标题是登录页的多半是堡垒机。

第三步：识别 VPN 与远程访问网关
::

    curl -skI 'https://TARGET/' | head -n 5
    curl -sk 'https://TARGET/+CSCOE+/logon.html' -o /dev/null -w '%{http_code}\n'
    curl -sk 'https://TARGET/remote/login' -o /dev/null -w '%{http_code}\n'
    curl -sk 'https://TARGET/global-protect/login.esp' -o /dev/null -w '%{http_code}\n'

应看到：对应产品的路径返回 200 而其它路径 404，就是厂商指纹。判据是"同一个 IP 上只有该产品路径有响应"，比看页面文案可靠得多。识别出厂商后，下一步才是查该版本的公开问题，而不是直接开始猜口令。

第四步：识别 SSO 与 OA
::

    curl -s 'https://sso.example.com/.well-known/openid-configuration' | head -c 400
    curl -sI 'https://sso.example.com/adfs/ls/' | head -n 3
    curl -sI 'https://oa.example.com/' | egrep -i 'server|x-powered-by|set-cookie'

应看到：``openid-configuration`` 返回 JSON 说明是标准 OIDC，字段里能看到端点与支持的算法；``/adfs/ls/`` 有响应说明是 ADFS；OA 侧的 ``Set-Cookie`` 名字常带产品标识。这三条能直接推出"内网身份体系用的是哪套"，从而决定后面评估哪类认证缺陷。

第五步：邮件网关与 SPF/DMARC 判断
::

    dig +short MX example.com
    dig +short TXT _dmarc.example.com
    # 直接对话 25 端口看 banner
    printf 'EHLO probe.example.com\nQUIT\n' | nc -w 5 MAIL_HOST 25

应看到：``MX`` 指向邮件网关厂商域名；``_dmarc`` 为 ``p=none`` 表示只监控不拦截，邮件伪造可行性高；banner 里会打印网关产品名与版本。判据是"DMARC 策略等级 + SPF 是否严格"，两者都松时伪造发件人的成本极低。

第六步：小程序与 APP 的后端入口
::

    # 小程序的业务域名必须备案且走 HTTPS，从前端包里能直接读到 API 域名
    strings app.wxapkg | grep -Eo 'https://[a-z0-9.-]+\.example\.com' | sort -u
    # APP 侧看证书与接口域名
    openssl s_client -connect api.example.com:443 </dev/null 2>/dev/null | openssl x509 -noout -subject -ext subjectAltName

应看到：一串 ``api``、``gw``、``upload`` 之类的子域，以及证书 ``SAN`` 里的域名集合。这些域名常不在主站导航里，是资产台账最容易漏的一栏。

第七步：无线与物理入口
::

    # 只做被动观察：看 SSID 命名与认证方式
    nmcli -f SSID,SECURITY dev wifi list
    # 企业级 802.1X 与共享口令的差别看安全字段
    iwlist IFACE scan 2>/dev/null | egrep 'ESSID|Encryption|IE: IEEE 802.11i'

应看到：``WPA2 802.1X`` 表示走企业认证（通常绑 AD 账号），``WPA2 PSK`` 表示共享口令。判据是认证方式而不是信号强度：共享口令的办公网一旦拿到口令，等于拿到内网接入点。

判读：每条情报推出什么
----------------------------------------
- 出口 IP：后续所有外部扫描的落点，也是日志里"我们的流量"的标识。
- IP 段与 ASN：把单点扩成面；但云厂商共享段不能整段算目标，必须用注册组织与证书交叉确认。
- VPN 产品与版本：决定评估路径（认证缺陷、已知漏洞、双因素是否强制），也决定风险等级。
- SSO 端点：判断身份体系集中程度；集中度越高，一个认证缺陷的杠杆越大。
- 邮件网关与 DMARC：决定邮件伪造与钓鱼投递的可行性，是社工路径的前置条件。
- 小程序与 APP 域名：补齐不在导航里的接口面，往往是鉴权最松的一层。
- 无线认证方式：判断"拿到一个口令能否进内网"，是企业级还是共享口令差别巨大。
- 上游与托管：解释为什么某些 IP 响应异常、为什么 CDN 后面的源站找不到。

常见坑
----------------------------------------
- 现象：邮件头里的 IP 是第三方邮件服务商。原因：出口被外包，需要区分"发信 IP"与"办公出口 IP"，两者常不同。
- 现象：多个产品路径都返回 200。原因：前置反代把所有路径都转给同一后端，判据要改成响应体特征而不是状态码。
- 现象：``whois`` 显示云厂商。原因：这是共享段，必须用证书、备案与页面特征确认归属，不能整段扫。
- 现象：小程序包里读不到域名。原因：包被加密或做了域名动态下发，改为抓运行时的 DNS 与 TLS SNI。
- 现象：把 CDN 边缘节点当边界设备。原因：只看了 443 的响应头，没有做多地解析对比。

练习
----------------------------------------
1. 用三种方法确认一个域名的出口 IP，写出各自的证据强度。
2. 对一台疑似 VPN 网关的主机做指纹识别，列出你用的路径与响应差异。
3. 判断某域名的 DMARC 策略等级，并说明它对邮件伪造的影响。
4. 从小程序包或 APP 证书里提取接口域名，与主站子域列表做差集。
5. 组合题：目标只用共享口令的办公 Wi-Fi 且 VPN 强制双因素，设计一条仍能拿到内网立足点的路径，并写出检测点。

小结
----------------------------------------
原理：网络入口的情报来自三条线——路由与注册、服务指纹、组织与证书。
判据：每条入口必须有"归属证据"，无关断词与产品文案都不算。
动作：先定出口与网段，再逐个指纹识别，最后按入口类型排优先级。

参考链接
----------------------------------------
- `RFC 7208: SPF <https://www.rfc-editor.org/rfc/rfc7208>`_
- `RFC 7489: DMARC <https://www.rfc-editor.org/rfc/rfc7489>`_
- `NIST SP 800-115 安全测试技术指南 <https://csrc.nist.gov/pubs/sp/800/115/final>`_
- `OWASP WSTG 信息收集 <https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/>`_