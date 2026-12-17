HTTP 标准：报文、语义与解析歧义
========================================

本节导学
----------------------------------------
学完本节，你能把一段原始 HTTP 报文逐行拆开，说出方法是否幂等、状态码属于哪一类、每个关键头在服务端被谁读；并能从 ``Content-Length`` 与 ``Transfer-Encoding`` 的共存关系推出请求走私的前置条件，从缓存键与响应头推出缓存投毒的前置条件。前置是 basic 的 TCP 字节流概念——正因为 HTTP 自己没有消息边界，长度语义才成为攻击点。真实工作中这一页是抓包还原、接口测试、走私与投毒判断的共同基础。

原理：纯文本、无状态、边界靠头字段
----------------------------------------
HTTP 是请求-响应式的应用层协议，报文用可读文本描述，首行加头部加空行加正文。它本身无状态：服务器不会自动记得上一次请求是谁发的，身份靠 ``Cookie`` 或 ``Authorization`` 每次重带。

用点单类比：你写一张单子交给柜台（请求行），单子上注明要求（请求头），背面写具体内容（正文）。柜台回一张小票（状态行加响应头加正文）。店里不记得你昨天来过，只认你今天出示的会员卡。所谓"长度语义"，就是单子背面到底有几行——如果写单的人说"共 6 个字"而柜台按"分段落读到空行为止"，两人对同一条单子会切出不同的内容。

因果链：HTTP 跑在 TCP 字节流上，TCP 不保留消息边界，所以必须由头字段声明"这段正文有多长"。一旦链路上有两台设备（前端代理与后端应用）对同一组头字段解释不同，多出来的那段字节就会被后者当成下一条请求的开头——这就是请求走私。同理，缓存设备按 URL 作键、按响应头决定存多久，只要某个影响响应的头不在键里，就能把毒存进公共缓存。

报文结构
----------------------------------------
::

    <method> <request-target> <version>
    <headers>

    <body>

    <version> <status-code> <reason-phrase>
    <headers>

    <body>

Request-target 常见形态是 ``/path?query``，绝对形式为 ``scheme://user:pass@host:port/path;params?query#frag``。版本写作 ``HTTP/<major>.<minor>``，1.1 默认持久连接，2 改为二进制分帧，3 跑在 QUIC 上。

方法与幂等性
----------------------------------------
按"是否安全（不改变状态）"和"是否幂等（重复执行结果一致）"分三组，判据直接影响能不能重放、能不能缓存：

- 安全且幂等：``GET`` 取资源、``HEAD`` 只要头、``OPTIONS`` 问能力、``TRACE`` 回显请求。可安全重试、可缓存。
- 不安全但幂等：``PUT`` 整体替换、``DELETE`` 删除。重复执行结果相同，可以自动重试。
- 不安全且不幂等：``POST`` 提交、``PATCH`` 局部修改。重放会产生重复订单、重复扣款，必须靠幂等键或令牌保护。
- 扩展方法：``LOCK``、``MKCOL``、``COPY``、``MOVE`` 属 WebDAV；服务器对不认识的方法应回 405 并在 ``Allow`` 里列出支持项。

状态码语义
----------------------------------------
按类别记语义，比背单个数字有用：

- 1xx 临时响应：``100 Continue`` 已收到第一部分、等待其余；``101 Switching Protocols`` 同意切换协议（WebSocket 升级就看它）。
- 2xx 成功：``200`` 成功；``201`` 已创建；``202`` 已接受但未处理；``203`` 非授权信息（来自另一来源）；``204`` 无内容；``205`` 重置内容；``206`` 部分内容（配合 Range）。
- 3xx 重定向：``300`` 多种选择；``301`` 永久移动；``302`` 临时移动；``303`` 用 GET 取另一位置；``304`` 未修改（不返回正文，靠 ETag 判定）；``305`` 使用代理；``307`` 临时重定向且保持方法。
- 4xx 客户端错误：``400`` 语法错误；``401`` 需认证；``403`` 拒绝；``404`` 未找到；``405`` 方法不允许；``406`` 不接受该内容特性；``407`` 需代理授权；``408`` 请求超时；``409`` 冲突；``410`` 已永久删除；``411`` 需要有效长度；``412`` 前提条件不满足；``413`` 实体过大；``414`` URI 过长；``415`` 不支持的媒体类型；``416`` 范围不满足；``417`` 期望值不满足。
- 5xx 服务端错误：``500`` 内部错误；``501`` 未实现；``502`` 网关收到无效上游响应；``503`` 暂不可用；``504`` 网关超时；``505`` HTTP 版本不支持。

判读要点：401 与 403 的区别是"没有凭证"与"有凭证但无权限"；404 与 403 的选择是信息泄露面；502 与 504 的区别是"上游答错"与"上游没答"，定位方向完全不同。

关键头与它们的攻击面
----------------------------------------
- ``Host``：指定目标虚拟主机。它决定请求被路由到哪个站点，也是虚拟主机混淆、缓存投毒、密码重置链接污染的入口。HTTP/1.1 下缺失或重复 ``Host`` 都可能被不同层解释成不同站点。
- ``Content-Length``：正文长度，十进制字节数。与 ``Transfer-Encoding`` 同时出现时按 RFC 7230 应以 ``Transfer-Encoding`` 为准并视为错误；实现若各取所需，就有了走私。
- ``Transfer-Encoding``：传输编码，``chunked`` 表示按"长度行 + CRLF + 数据 + CRLF"分段，以 0 长度块结束。允许夹带 chunk 扩展参数，是混淆的好材料。
- ``Cookie``：请求侧所有同域 cookie 一起发送，形如 ``a=1; b=2``；响应侧用 ``Set-Cookie`` 设置，可带 ``Max-Age``、``Secure``、``HttpOnly``、``SameSite``。越权测试第一步永远是换一个身份的 Cookie。
- ``Authorization``：携带凭证，``Basic`` 形式是 base64 的 user:pass（不加密，只编码）；``Bearer`` 形式携带令牌。它不参与缓存键，常被用来构造"缓存了带身份响应"的漏洞。

其余常用请求头，按用途记：

- 内容协商：``Accept``、``Accept-Charset``、``Accept-Encoding``\ （（（gzip/deflate）、``Accept-Language``、``Accept-Ranges``。
- 条件请求：``If-Match``、``If-None-Match``\ （（（配 ETag，未变回 304）、``If-Modified-Since``、``If-Unmodified-Since``、``If-Range``。
- 缓存与控制：``Cache-Control``\ （（（no-cache、max-age）、``Pragma``、``Connection``\ （（（keep-alive 或 close）、``Expect``\ （（（100-continue）、``Max-Forwards``、``TE``。
- 来源与代理：``Referer``、``Origin``、``User-Agent``、``Via``、``Proxy-Authorization``、``From``。
- 范围与升级：``Range``\ （（（bytes=500-999）、``Upgrade``。

其余常用响应头，同样按用途记：

- 缓存与校验：``Cache-Control``、``Expires``、``Age``、``ETag``、``Last-Modified``、``Vary``\ （（声明缓存键还要包含哪些头，配错就是投毒）。
- 内容描述：``Content-Type``、``Content-Encoding``、``Content-Language``、``Content-Length``、``Content-Location``、``Content-MD5``、``Content-Range``、``Accept-Ranges``。
- 跳转、代理与服务信息：``Location``、``Refresh``、``Retry-After``、``Via``、``Proxy-Authenticate``、``Allow``、``Server``、``Date``、``Warning``、``Trailer``、``Transfer-Encoding``。
- 安全相关：``Strict-Transport-Security``\ （（max-age 加 includeSubDomains）、``Set-Cookie``、``X-Content-Type-Options: nosniff``、``X-Frame-Options``\ （（防点击劫持）、``X-XSS-Protection``、``Access-Control-Allow-Origin``\ （（CORS 允许来源）。

分类与判断：从协议推出前置条件
----------------------------------------
- 请求走私的前置条件（三条同时成立）：一，链路存在两台以上按 HTTP 解析的设备（代理加应用、负载均衡加应用）；二，它们对 ``Content-Length`` 与 ``Transfer-Encoding`` 的优先级或对畸形值（双 CL、CL 含 ``+``、``chunked`` 拼写变体、TE 里带空格）解释不同；三，连接被复用（keep-alive），前一条请求的残余字节才会被算进下一条请求。
- 缓存投毒的前置条件（三条同时成立）：一，响应可被缓存（``Cache-Control`` 允许或默认缓存静态路径）；二，某个会改变响应内容的头（``X-Forwarded-Host``、``X-Forwarded-Scheme``、``Host``）不在缓存键里；三，响应把该头的值反射进了正文或重定向地址。
- 越权与身份混淆的前置条件（两条之一）：身份只由单个可预测字段决定（Cookie 里的用户名、URL 里的 uid）；或网关与后端对"哪个头代表身份"理解不一致（``X-Forwarded-For``、``X-Original-URL``）。
- 信息泄露的前置条件：错误页返回堆栈、``Server`` 头带版本、``OPTIONS`` 列出全部方法、``TRACE`` 回显请求头（含 Cookie）。

前置知识速查
----------------------------------------
动手前必须会的五件事：

- 看原始报文：``curl -v`` 打印 ``>``\ （（请求）与 ``<``\ （（响应）两个方向的头。
- 只要头：``curl -s -D - -o /dev/null URL`` 把响应头打到标准输出。
- 改方法：``curl -X OPTIONS -i URL``，``-i`` 让响应头一起显示。
- 加头：``curl -H 'Header: value' URL``，可以重复多次。
- 发原始正文：``--data-binary`` 保留换行与二进制，``-d`` 会当表单处理。

环境准备
----------------------------------------
一个 nginx 加一个能看到原始请求的应用最有用；没有环境时对任意授权目标跑同样的 curl：

::

    docker run -d --name lab-http -p PORT:80 nginx:alpine
    docker run -d --name lab-juice -p 3000:3000 bkimminich/juice-shop

配套练习推荐 PortSwigger Web Security Academy 的请求走私与缓存投毒实验，两者都自带前后端不一致的真实链路，本地单容器复现不出来。

分步实操
----------------------------------------
第一步：读一整个来回
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：第一次必须看全，包括请求行、每个头、以及空行之后的正文。

::

    curl -v http://TARGET/ 2>&1 | sed -n '1,40p'

应看到：``> GET / HTTP/1.1``、``> Host: TARGET``、``> User-Agent: curl/...``、``> Accept: */*``，空行后是响应 ``< HTTP/1.1 200 OK`` 与 ``Server: nginx``。判读要点：``Host`` 是 curl 自动补的，改了它就能测虚拟主机路由；``Server`` 头直接给出组件与线索。

第二步：只取头，验证缓存与安全头
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：检查 ``Cache-Control``、``Vary``、``Set-Cookie`` 属性、HSTS 是否齐全。

::

    curl -s -D - -o /dev/null http://TARGET/login
    curl -s -D - -o /dev/null https://TARGET/ | grep -Ei 'strict-transport|set-cookie|cache-control|vary'

应看到：登录页理想情况下是 ``Cache-Control: no-store``，``Set-Cookie`` 带 ``Secure; HttpOnly; SameSite=Lax``，HTTPS 站点带 ``Strict-Transport-Security``。判读要点：``Vary`` 缺失而响应又随某个头变化，就是缓存投毒的候选；``Set-Cookie`` 缺 ``HttpOnly`` 说明 XSS 可以直接读走会话。

第三步：方法探测
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：确认服务器对每个方法的真实反应，而不是假设。

::

    curl -s -i -X OPTIONS http://TARGET/
    curl -s -i -X TRACE http://TARGET/
    curl -s -i -X PUT --data 'x' http://TARGET/test.txt
    curl -s -i -X DELETE http://TARGET/test.txt

应看到：``OPTIONS`` 常回 ``Allow: GET, HEAD, POST, OPTIONS``\ （（（也可能 405）；``TRACE`` 现代服务器多回 405；``PUT`` 若返回 201 说明可写文件。判读要点：``Allow`` 里出现 ``PUT``、``DELETE``、``PROPFIND`` 时，下一步就测 WebDAV 与文件写入。

第四步：构造长度歧义
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：让同一条请求同时声明两种长度语义，观察前后端各按哪种切分。这一步只在授权目标或本地代理链上做。

::

    # 1) 双 Content-Length，值不同
    curl -s -i http://TARGET/ -H 'Content-Length: 6' -H 'Content-Length: 0'

    # 2) CL 与 TE 共存，chunked 里夹带一条"下一条请求"
    printf '0\r\n\r\nGET /admin HTTP/1.1\r\nHost: TARGET\r\n\r\n' | \
      curl -s -i http://TARGET/ -H 'Transfer-Encoding: chunked' \
           -H 'Content-Length: 4' --data-binary @-

应看到：如果前端按 ``Content-Length`` 收、后端按 ``Transfer-Encoding`` 解析，第二条请求会被后端当成新请求处理，响应里出现本该 403 的 ``/admin`` 内容；如果两个头被统一拒绝，通常回 400。判读要点：先用 ``0`` 长度块做无害探测，看到 400 与看到 200 分别对应"实现一致"与"存在分歧"。

第五步：测缓存键是否包含关键头
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：发送一个会影响响应但可能不在缓存键里的头，看响应是否反射、是否被缓存。

::

    curl -s -D - "http://TARGET/?cb=RANDOM" -H 'X-Forwarded-Host: OAST_DOMAIN' | head -20
    curl -s -D - "http://TARGET/?cb=RANDOM" | head -20

应看到：若第一条的正文或 ``Location`` 里出现 ``OAST_DOMAIN``，说明该头被反射；再连发两次同一 URL 不带该头，若仍拿到带 ``OAST_DOMAIN`` 的响应，说明毒已进缓存。判读要点：``X-Cache: hit`` 一类头是最直接的证据；带随机 ``cb`` 参数是为了拿到干净的缓存槽位。

验证与判读
----------------------------------------
成功判据：你能对一条响应说出它是否可缓存、缓存键是什么、哪些头会影响正文。失败时先查三件事：

1. 响应与预期不符：先确认有没有中间代理改写（看 ``Via``、``X-Cache``、``Age``）。
2. 走私实验无效：确认链路是"代理加应用"两跳（单跳无分歧可言），并确认连接是 keep-alive。
3. 投毒实验无效：确认路径真的被缓存（``Age`` 增长、``X-Cache: hit``），且响应不是 ``no-store``。

常见坑
----------------------------------------
- 用 ``-d`` 发二进制正文：它按表单编码处理，会改掉字节，测走私要用 ``--data-binary``。
- 认为 ``-X`` 之外没有办法改方法：``-I`` 是 HEAD，``-G`` 把数据放查询串，混用会得到意外请求。
- 把 401 与 403 混谈：前者补凭证可过，后者是策略拒绝，处置方向不同。
- 忽略 ``Host`` 与实际连接的分离：``curl -H 'Host: other'`` 连的还是同一个 IP，测的是虚拟主机不是域名。
- 只看正文不看响应头：``Vary``、``Age``、``Cache-Control`` 才是缓存与投毒判断的依据。

练习
----------------------------------------
1. 用 ``curl -v`` 抓一次 POST，把请求行、四个头、正文分别抄下来并标注每部分作用。
2. 列出某站点 ``OPTIONS`` 返回的 ``Allow``，判断是否存在危险方法。
3. 构造一个同时带 ``Content-Length`` 与 ``Transfer-Encoding: chunked`` 的请求，记录服务器状态码，并解释它属于"一致"还是"分歧"。
4. 找到一条可缓存路径，测试加入 ``X-Forwarded-Host`` 后响应是否变化，判断缓存键是否包含它。
5. 组合题：假设前端用 ``Content-Length``、后端用 ``Transfer-Encoding``，写出一个能绕过前端鉴权访问 ``/admin`` 的完整请求字节序列，并说明为什么需要两次请求共享同一条连接。

小结
----------------------------------------
HTTP 的边界靠头字段声明，语义靠方法与状态码表达；判据是长度语义、缓存键与身份字段，动作是先 ``curl -v`` 读全，再改一个头看它影响谁。

参考链接
----------------------------------------
- `RFC 9110 HTTP Semantics <https://www.rfc-editor.org/rfc/rfc9110>`_
- `RFC 9112 HTTP/1.1 <https://www.rfc-editor.org/rfc/rfc9112>`_
- `MDN HTTP headers reference <https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers>`_
- `PortSwigger HTTP request smuggling <https://portswigger.net/web-security/request-smuggling>`_
