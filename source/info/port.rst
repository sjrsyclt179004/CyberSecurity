端口与服务：从开放端口到风险判断
========================================

本节导学
----------------------------------------
学完本节，你能把 nmap 吐出的一串开放端口翻译成"跑着什么服务、什么版本、能怎么打"三项结论，能区分全连接、SYN、FIN、UDP 四种扫描的适用场景，并知道每种结果在什么条件下会撒谎。前置是 tcp 页的握手与标志位。真实工作中这一页是最常见的入口动作：确认归属之后先做端口与版本，再决定是否投入后面的漏洞验证。

原理：端口是服务的落脚点
----------------------------------------
端口号加传输层协议唯一标识一个服务入口，服务端监听固定端口，客户端用临时端口连出去。端口本身没有脆弱性，脆弱性来自"某个服务在这个端口上暴露给了谁、跑哪个版本、配置成什么样"。

用门牌号类比：端口是门牌号，服务是门里的人。门牌号固定（80 是 HTTP、22 是 SSH），但同一门牌后可以站不同的人——80 端口可能跑 nginx、Tomcat，也可能是自研网关。敲门方式也不同（TCP 敲三下、UDP 直接喊），所以只看门牌号判断屋里是谁，一定会错。

因果链：暴露面等于端口可达性乘以服务版本乘以配置宽松度。三者任一为零，风险就归零；但只有第一项能靠扫描确认，后两项必须靠版本探测、脚本与手工验证。

分类与判断：风险来自哪里
----------------------------------------
按"风险来源"分四类，判据各不相同：

- 默认配置类：出厂就带着弱凭证或干脆没有认证。判据是能用一个众所周知的值登录成功，或匿名就能读到数据。
- 版本漏洞类：组件版本落在某个已公开 CVE 范围内。判据是版本号与公告匹配，且补丁未打。
- 配置错误类：服务本身安全，但被配成了"可写可执行"。判据是能否借它落一个文件、跑一条命令、提一次权。
- 明文通道类：协议本身不加密，或不做来源校验。判据是抓包能读到凭据，或能伪造上游响应。

端口速查：常见端口与其脆弱点
----------------------------------------
远程登录与管理类：

- ``21``/tcp FTP（``anonymous:anonymous`` 匿名登录、密码爆破、VSFTP 某些版本后门）；``22``/tcp SSH（部分版本可枚举用户名、密码爆破）；``23``/tcp Telnet（密码爆破、明文嗅探）；``3389``/tcp RDP（弱口令）；``5900``/tcp VNC（弱口令）；``5985``/tcp WinRM（WS-Management 实现，Vista 需手动启动，Server 2008 默认开启）；``512-514``/tcp rexec 与 rlogin（弱口令）；``8000``/tcp JDWP（远程命令执行）。

文件共享与远程调用类：

- ``69``/udp TFTP（无认证读写）；``135``/tcp RPC（wmic 服务利用）；``137-138``/udp NetBIOS（未授权访问、弱口令）；``139``/tcp NetBIOS 与 Samba（未授权访问、弱口令）；``445``/tcp SMB（``net use \\HOST /user:USER PASSWORD``）；``873``/tcp Rsync（未授权访问）；``2049``/tcp NFS（权限设置不当，``showmount -e HOST``）；``1025``/tcp RPC（NFS 匿名访问）。

邮件、目录与认证类：

- ``25``/tcp SMTP（无认证时可伪造发件人）；``110``/``995`` POP3（爆破）；``143``/``993`` IMAP；``389``/tcp LDAP（域上权限验证服务，匿名访问、注入）；``88``/tcp Kerberos（监听 KDC 票据请求，可做黄金票据与白银票据伪造）；``161``/udp SNMP（``public`` 弱口令）。

数据库与数据服务类：

- ``1433``/tcp MSSQL（弱密码、差异备份 GetShell、SA 提权）；``1521``/tcp Oracle（弱密码）；``3306``/tcp MySQL（弱密码、日志写 WebShell、UDF 提权、MOF 提权）；``5432``/tcp Postgres（弱密码、执行系统命令）；``6379``/tcp Redis（无密码、绝对路径写 WebShell、计划任务反弹 Shell、写 SSH 公钥、主从复制 RCE、Windows 写启动项）；``27017``/tcp MongoDB（无密码或弱密码）；``5984``/tcp CouchDB（未授权访问）；``9200``/tcp Elasticsearch（代码执行，``/_nodes`` 可直接读）；``11211``/tcp 与 udp Memcached（未授权访问）；``50070``/``50075`` Hadoop（未授权访问）；``15672``/``25672`` RabbitMQ。

中间件、容器与云原生类：

- ``1090`` 与 ``1099``/tcp Java RMI（反序列化远程命令执行）；``8061``/tcp ActiveMQ；``8080``/tcp Jenkins（未授权访问）；``2181``/tcp ZooKeeper（无身份认证）；``6443`` 与 ``10250``/tcp Kubernetes API Server 与 kubelet（``https://K8S:10250/pods``）；``2375``/tcp Docker Remote API（未限制 IP 或未启 TLS 认证，``http://HOST:2375/version``）。

网络基础设施与 Web 类：

- ``53``/tcp 与 udp DNS（域传送、劫持、缓存投毒、欺骗、SPF/DMARC 检查、DDoS 与 DNS 反弹、DNS 隧道）；``67``/``68`` DHCP（劫持与欺骗）；``80``/tcp HTTP、``443``/tcp HTTPS；Web 侧的典型问题有 Jenkins 未授权、Gitlab 对应版本 CVE、Zabbix 权限设置不当。

除以上列出的问题，暴露在公网上的服务只要不是最新版，都可能存在已公开漏洞——所以版本判断的优先级高于端口本身。

扫描类型
----------------------------------------
- 全连接扫描（``-sT``）：完整走三次握手。实现简单、无需特权，但每条连接都进日志，噪声最大。
- SYN 半扫描（``-sS``）：只发 SYN，回 SYN/ACK 判开放、回 RST 判关闭，不完成握手。需要特权，是现代防火墙重点检测的对象。
- FIN 扫描（``-sF``）：发一个 FIN，开放端口按 RFC 793 应回 RST，关闭端口通常沉默。它不在握手状态机里，老式日志看不到，但会被有状态防火墙全部过滤。
- UDP 扫描（``-sU``）：发空 UDP 包，回 ICMP port unreachable 判关闭，无回应判开放或被丢。慢且误报高，只对 DNS、SNMP、NTP 这类值得。

前置知识速查
----------------------------------------
- 端口范围：``-p 80,443`` 指定、``-p-`` 全端口、``--top-ports 1000`` 常见端口。
- 速率控制：``--min-rate RATE`` 与 ``--max-retries`` 一起调，否则全端口扫描会跑几小时。
- 版本探测强度：``-sV --version-intensity 5``，强度越高越准也越慢。
- 输出落地：``-oA RESULT_LOG`` 同时生成三种格式，后续对比必备。
- 无 ping 环境：``-Pn`` 跳过主机发现，直接把目标当在线。
- 批量测绘：Censys、Shodan、ZoomEye 可按端口与服务指纹反查同类资产，适合"先看全再逐个确认"。

环境准备
----------------------------------------
本地起三四个不同服务，练习"从端口推到服务"：

::

    docker run -d --name lab-nginx -p 8080:80 nginx:alpine
    docker run -d --name lab-redis -p 6379:6379 redis:alpine
    docker run -d --name lab-mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root mysql:8
    nmap -sT -p 8080,6379,3306 127.0.0.1

应看到：三个端口都是 ``open``，``-sV`` 能把它们认成 ``http``、``redis``、``mysql``。这类环境可以反复重启，适合练误报与版本判断。

分步实操
----------------------------------------
第一步：主机发现
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：先确认哪些地址活着，避免对着不存在的目标做全端口扫描。

::

    nmap -sn 192.0.2.0/24
    nmap -sn -PE -PS80,443 TARGET_IP

应看到：``-sn`` 输出里每个在线主机带 ``Host is up`` 与 MAC 地址（同网段时）。判读要点：跨网段拿不到 MAC，只能靠 ICMP 或 TCP 探测；如果全段都"down"而你确信有主机，改用 ``-Pn`` 直接扫端口。

第二步：端口枚举
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：先快扫常见端口拿到画像，再对确认在线的目标做全端口。

::

    nmap -sS --top-ports 1000 --min-rate RATE TARGET_IP
    nmap -sS -p- --min-rate RATE --max-retries 1 -oA RESULT_LOG TARGET_IP

应看到：第一轮几十秒内给出十来个开放端口；第二轮补出高位端口（8000-9999 区间的管理后台最常见）。判读要点：``filtered`` 表示被丢包（防火墙 DROP），``closed`` 表示明确拒绝，两者含义完全不同。

第三步：版本探测
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把端口变成"组件加版本"，这一步决定后面能不能查 CVE。

::

    nmap -sV --version-intensity 5 -p PORT1,PORT2 TARGET_IP
    nmap -sV --script=banner -p PORT TARGET_IP

应看到：``22/tcp open ssh OpenSSH 8.9p1 Ubuntu``、``8080/tcp open http nginx 1.24.0`` 这类带版本的行。判读要点：版本串可能被改过（自研网关伪装成 nginx），要结合响应头、错误页、TLS 证书交叉验证；``-sV`` 认不出的服务会显示 ``unknown``，此时用 ``banner`` 脚本或手工连上去看。

第四步：脚本与安全基线
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用现成脚本做轻量核查，不要一上来就跑侵入性脚本。

::

    nmap -sV -sC -p PORT TARGET_IP
    nmap --script ssl-enum-ciphers -p 443 TARGET_IP
    nmap --script http-title,http-headers -p 80,8080 TARGET_IP

应看到：``-sC`` 会附带默认脚本结果，如 ``http-title``、``ssh-hostkey``、``ssl-cert``；``ssl-enum-ciphers`` 给出套件列表与 ``least strength``。判读要点：脚本结果只是线索，落结论前要手工复现一次；对生产目标避免使用带 ``brute``、``dos`` 字样的脚本。

第五步：UDP 与结果落地
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：补 UDP 常见服务，并把结论写进台账。

::

    nmap -sU --top-ports 20 TARGET_IP
    nmap -sV -p PORT TARGET_IP -oX RESULT_LOG.xml && grep -c '<port ' RESULT_LOG.xml

应看到：UDP 多为 ``open|filtered``，只有 DNS、SNMP 这类会明确回应；XML 里每个端口一个 ``<port>`` 节点，可直接喂给台账脚本。判读要点：``open|filtered`` 不能当作开放，只能记为"待确认"。

验证与判读
----------------------------------------
成功判据：每个开放端口都有一行"端口 / 协议 / 服务 / 版本 / 判断依据"。失败时先查三件事：

1. 端口全 filtered：目标侧有防火墙或云安全组，先确认探测源 IP 是否在白名单里。
2. 版本与服务不符：可能存在反向代理或端口复用，用 ``curl -I``、``openssl s_client`` 直接连端口验证。
3. 扫描中断或结果不全：限速过高触发了防护，降低 ``--min-rate`` 并加 ``--max-retries 3`` 重跑。

常见坑
----------------------------------------
- 用 ``-sS`` 却没权限：无特权时 nmap 会悄悄退回 ``-sT``，结果一样但噪声大得多。
- 把 ``filtered`` 当 ``closed``：前者是"不知道"，后者是"确定没有"，据此写报告会误判。
- 全端口不加限速：默认参数下扫一个 C 段可能跑上一整天。
- 只扫 TCP：DNS、SNMP、NTP、DHCP 都在 UDP 上，漏掉就少一半画像。
- 相信 banner 里的版本号：伪装与反代很常见，版本必须与行为对照。

练习
----------------------------------------
1. 用 ``-sn`` 找出本网段在线主机，再用 ``-Pn`` 对其中一台验证"跳过发现"的差别。
2. 对本地 docker 环境做 ``--top-ports 1000`` 与 ``-p-`` 两轮扫描，比较耗时与差异端口。
3. 用 ``-sV`` 与 ``--script=banner`` 分别识别一个被反代的服务，解释两者结论为何不同。
4. 对 443 端口跑 ``ssl-enum-ciphers``，写出"是否仍有弱套件"的结论与证据行。
5. 组合题：一台主机只开放 8080 且返回 403，请写出从"确认服务"到"判断是否 Jenkins 未授权"的完整命令序列。

小结
----------------------------------------
端口只是入口，风险来自版本与配置。判据是端口状态、版本串与脚本行为三者的交叉，动作是先发现、再枚举、再识别、最后落台账。

参考链接
----------------------------------------
- `Nmap Reference Guide <https://nmap.org/book/man.html>`_
- `Nmap Scripting Engine <https://nmap.org/book/nse.html>`_
- `RFC 793 Transmission Control Protocol <https://www.rfc-editor.org/rfc/rfc793>`_
- `IANA Service Name and Transport Protocol Port Number Registry <https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml>`_
