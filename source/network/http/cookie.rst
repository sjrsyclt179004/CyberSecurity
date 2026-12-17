Cookie：属性决定安全边界
========================================

本节导学
----------------------------------------
学完本节，你能从一条 ``Set-Cookie`` 读出这个会话在哪些场景会被自动带上、能不能被脚本读到、跨站请求会不会被利用，并能用两条 curl 命令验证 ``SameSite`` 与 ``Domain`` 的实际效果。前置是 http/http 的报文与头字段。真实工作中这一页直接对应 CSRF 与 XSS 的利用条件：同样的漏洞，属性不同，结论可能完全相反。

能做什么
----------------------------------------
Cookie（复数形态 Cookies）类型为"小型文本文件"，指某些网站为了辨别用户身份而储存在用户本地终端上的数据。服务端用 ``Set-Cookie`` 下发，客户端在后续请求里用 ``Cookie`` 头回带，浏览器按四个维度决定"带不带"：域、路径、协议、上下文。

七个属性各管一件事，判据是"它约束什么"：

- ``name`` 与 ``value``：cookie 的名称与值。名称大小写敏感，值一般不加密，只做编码。
- ``expires``：绝对过期时间。当 ``Expires`` 属性缺省时，表示会话性 Cookie，在用户关闭浏览器时失效。
- ``max-age``：相对存活秒数。可以为正数、负数、0：正数时浏览器会持久化，负数表示只是一个会话性 Cookie，为 0 则立即删除这个 Cookie。``Expires`` 和 ``max-age`` 都存在时，``max-age`` 优先级更高。
- ``domain``：指定 Cookie 的域名，默认是当前域名。设置时可以设为自身及其父域，子域可以访问父域的 Cookie，反之不能。
- ``path``：指定一个 URL 路径，这个路径必须出现在要请求的资源的路径中才可以发送对应的 Cookie。
- ``secure``：只能通过 HTTPS 传输。
- ``httponly``：限制 Cookie 仅在 HTTP 传输过程中被读取，一定程度上防御 XSS 攻击。
- ``SameSite``：支持 ``Strict``、``Lax``、``None`` 三种值。``Strict`` 最严格，完全禁止第三方 Cookie，跨站点时任何情况下都不会发送；``Lax`` 允许部分第三方请求携带 Cookie，主要是链接、预加载、GET 表单三种情况；值为 ``None`` 且设置了 ``Secure`` 时，无论是否跨站都会发送。

判断要点：``HttpOnly`` 挡的是"脚本读取"，不挡"浏览器自动携带"，所以它防不住 CSRF；``SameSite`` 挡的是"跨站自动携带"，所以它才是 CSRF 的主要缓解手段。两者不可互相替代。

环境准备
----------------------------------------
一个能自定义 ``Set-Cookie`` 的本地服务最好用；没有时用 nginx 加一行 ``add_header`` 也能验证：

::

    docker run -d --name lab-cookie -p PORT:80 kennethreitz/httpbin
    curl -s -D - -o /dev/null 'http://TARGET:PORT/cookies/set?sid=abc123'

应看到：响应头里有 ``Set-Cookie: sid=abc123; Path=/``。判读要点：httpbin 的默认实现不带安全属性，正好用来对比"缺什么"。

分步实操
----------------------------------------
第一步：把一条 Set-Cookie 拆开读
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：先建立"看到属性就能推断风险"的习惯。

::

    curl -s -D - -o /dev/null https://TARGET/login | grep -i '^set-cookie'
    curl -s -D - -o /dev/null https://TARGET/login | grep -ci 'httponly'

应看到：理想形态是 ``Set-Cookie: sid=...; Path=/; Secure; HttpOnly; SameSite=Lax``；第二条命令返回 1 说明确实带了 ``HttpOnly``。判读要点：缺 ``Secure`` 意味着明文 HTTP 也会带出去；缺 ``HttpOnly`` 意味着一次 XSS 就能读走会话；缺 ``SameSite`` 时浏览器按默认策略处理（现代浏览器默认 ``Lax``），不能假设它等同于 ``Strict``。

第二步：验证 Domain 的作用域
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：理解为什么"父域被拿下，子域全沦陷"。

::

    curl -s -D - -o /dev/null 'http://TARGET:PORT/cookies/set?sid=abc' -H 'Host: a.example.com'
    curl -s -D - -o /dev/null 'http://TARGET:PORT/cookies/set?sid=abc' -H 'Host: a.example.com' \
      --cookie-jar - | grep -i example

应看到：``Host`` 为 ``a.example.com`` 时，不带 ``Domain`` 的 cookie 只属于该主机；显式写 ``Domain=example.com`` 时，``b.example.com`` 也会收到。判读要点：子域可以设置父域的 Cookie，所以任一子域被接管（或存在子域接管）就能向父域写 cookie，这是会话固定与 cookie 投毒的常见前提。

第三步：验证 Path 不是安全边界
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：打破"路径限制能保护接口"的误解。

::

    curl -s -D - -o /dev/null 'http://TARGET:PORT/cookies/set?sid=abc' -H 'X-Path: /admin'
    curl -s -b 'sid=abc' -D - -o /dev/null 'http://TARGET:PORT/anything'

应看到：只要请求路径以 ``Path`` 值为前缀就会带上 Cookie。判读要点：``Path`` 只影响"带不带"，不影响"读不读"；同源脚本读 ``document.cookie`` 也不受 ``Path`` 限制，别把它当访问控制。

第四步：验证 SameSite 的真实行为
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用带 ``Origin`` 的跨站请求观察是否被拦。

::

    curl -s -o /dev/null -w '%{http_code}\n' 'http://TARGET:PORT/cookies' \
      -H 'Cookie: sid=abc' -H 'Origin: https://evil.example'
    curl -s -o /dev/null -w '%{http_code}\n' 'http://TARGET:PORT/cookies' -H 'Cookie: sid=abc'

应看到：服务端一般不会因为 ``Origin`` 而拒绝 cookie（``SameSite`` 由浏览器执行，不是服务器）。判读要点：命令行工具不受 ``SameSite`` 约束，验证必须用真实浏览器或明确按浏览器行为推断；``SameSite=Lax`` 下 ``GET`` 表单与顶层导航仍会带 cookie，所以"只靠 Lax 防 CSRF"并不彻底，状态变更接口应使用 ``POST`` 加令牌。

第五步：抓一次完整的下发与回带
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把属性与实际请求对上，形成可复述的证据。

::

    sudo tcpdump -i INTERFACE -nn -A 'tcp port 80 and host TARGET_IP' -c 40
    curl -s -D - -o /dev/null 'http://TARGET:PORT/cookies/set?sid=abc' -c cookies.txt
    curl -s -b cookies.txt -D - -o /dev/null 'http://TARGET:PORT/cookies'

应看到：``Set-Cookie`` 出现在响应头，``Cookie: sid=abc`` 出现在后续请求头；``cookies.txt`` 里记录了 domain、path、secure、过期时间四列。判读要点：``-c`` 与 ``-b`` 是读写的两个方向，取证时直接看 ``cookies.txt`` 比看抓包快。

验证与判读
----------------------------------------
成功判据：你能对一条 Cookie 说出"哪些请求会带、谁能读、跨站会不会带"。失败时先查三件事：

1. 请求是否真的同源（``Host``、端口、协议三者任一不同都算跨源）。
2. 浏览器是否已按默认策略改写 ``SameSite``\ （（（缺省不等于无限制）。
3. 是否有前置代理重写了 ``Set-Cookie``\ （（（网关常加 ``Secure`` 或改 ``Domain``）。

常见坑
----------------------------------------
- 认为 ``HttpOnly`` 能防 CSRF：它只防脚本读取。
- 认为 ``Path`` 能保护接口：它只影响发送范围。
- 把 ``SameSite=None`` 当默认：现代浏览器要求同时带 ``Secure``，否则整条被拒。
- 忽略 ``max-age`` 与 ``expires`` 的优先级：改了一个另一个还在生效。
- 用 ``curl -H 'Cookie:'`` 就断言服务端会拒绝：``SameSite`` 是浏览器侧的机制。

练习
----------------------------------------
1. 抓一条真实站点的 ``Set-Cookie``，逐属性判断安全等级。
2. 在同一父域的两个子域上各设一次 Cookie，验证域作用域方向。
3. 用 ``cookies.txt`` 观察 ``-c`` 写入的四个字段，说明每个字段的作用。
4. 构造一个只靠 ``SameSite=Lax`` 防护的表单提交场景，说明它为什么仍可被利用。
5. 组合题：某站会话 Cookie 缺 ``Secure`` 与 ``HttpOnly`` 且 ``SameSite=None``，列出三条可行的攻击路径与对应修复。

小结
----------------------------------------
Cookie 的四个维度（域、路径、协议、上下文）决定它何时被带上，属性决定它被谁读到。判据是 ``Set-Cookie`` 的五个关键字，动作是先读属性再用抓包确认回带。

参考链接
----------------------------------------
- `RFC 6265 HTTP State Management Mechanism <https://www.rfc-editor.org/rfc/rfc6265>`_
- `RFC 6265bis Cookies: HTTP State Management Mechanism <https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/>`_
- `MDN Set-Cookie <https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie>`_
- `OWASP Session Management Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html>`_