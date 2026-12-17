同源策略
========================================

本节导学
----------------------------------------
- 学完能做到：对任意两个 URL 一次性判断是否同源，并说清"哪种跨源操作被允许、哪种被拒绝"，据此判断一处跨域配置错误能不能被利用。
- 前置知识：HTTP 请求与响应头（见 ``basic/web``）、Cookie 属性（见 ``xss/mitigation``）。
- 在真实工作中的位置：同源策略是浏览器安全的根。所有客户端侧问题——CORS 误配、``postMessage`` 注入、XS-Leaks、跨域读——都要先在这一层判断边界。

原理
----------------------------------------
源由三元组决定：协议、域名、端口。三者全同才是同源，路径不参与判定。

浏览器允许你"往别的源发请求"，也允许"把别的源的资源嵌进来"，但不允许"读别的源的响应内容"。这条限制挡的是"任意站点悄悄读走你登录状态下的数据"。

类比：你可以给隔壁楼的人寄信（跨源写），也可以把隔壁楼的广告牌拍下来挂在自己墙上（跨源嵌入），但你不能翻人家的户口本（跨源读）。户口本只有本楼的人能看。

因果链：

1. 浏览器用 Cookie 自动携带登录状态，这是便利，也是风险。
2. 若允许任意站点读任意响应，任何页面都能在你不知情时读走邮箱、余额、私信。
3. 于是浏览器默认禁止跨源读，只留下"写"和"嵌入"两个口子。
4. 需要跨源读时，由服务端显式声明放行（CORS），放行规则写错，限制就等于没有。

一句话判据：跨源写与嵌入是默认允许的，跨源读是默认禁止的；所有的配置错误都发生在"如何放开跨源读"这一步。

分类与判断
----------------------------------------
按跨源交互的三种类型分，判据是"浏览器拦不拦读"：

- 跨源写：链接、重定向、表单提交。默认允许，不返回数据给你，所以危害靠"副作用"体现（CSRF 就属于这一类）。
- 跨源嵌入：``<script>``、``<link>``、``<img>``、``<video>``、``<iframe>``、``@font-face``。默认允许，但嵌进来的内容不能被你的脚本读取。
- 跨源读：``fetch``、``XMLHttpRequest``。默认禁止，除非服务端返回正确的 CORS 头。

按放行机制分两类：CORS（标准，靠响应头）、JSONP（历史手法，靠 ``<script>`` 的跨源能力）。

前置知识速查
----------------------------------------
同源判定的最小对照：

::

    http://TARGET/a  与  https://TARGET/a    不同源（协议不同）
    http://TARGET/a  与  http://TARGET:8080/a  不同源（端口不同）
    http://a.example.com/  与  http://b.example.com/  不同源（域名不同）

Cookie 的源定义与页面不同：Cookie 只看域名，不看协议与端口，且可被父域共享。

::

    # 以下两个站共享 Cookie（同域，路径不同）
    https://TARGET:8080/   与   http://TARGET:8081/
    # 设置 domain 时必须不是公共后缀
    Set-Cookie: SESSION=x; Domain=example.com; Path=/; HttpOnly

``document.domain`` 可以放宽到共同父域，代价是把端口写成 ``null``：

::

    child1.example.com 与 child2.example.com 各自执行
    document.domain = 'example.com';   // 之后可互相读 DOM

``file://`` 页面的同源规则随浏览器不同：部分浏览器把本地文件视为同源，部分浏览器按目录祖先关系判定，实际测试要以目标浏览器为准。

跨源窗口可访问的成员是固定的一份清单：

::

    方法：window.blur / close / focus / postMessage
    属性：closed / frames / length / location / opener / parent / self / top / window
    其中只有 location 可读可写，其余只读

环境准备
----------------------------------------
准备两个不同端口的本地站点，用来做跨源读写的对照实验：

::

    docker run -d --name sop-a -p 8001:80 vulnerables/web-dvwa
    docker run -d --name sop-b -p 8002:80 vulnerables/web-dvwa
    # 8001 与 8002 端口不同即不同源，无需两个域名

分步实操
----------------------------------------
Step 1：先判定是否同源
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：拿到两个 URL，逐个比对协议、域名、端口，不要凭"看起来像"下结论。

::

    A: http://TARGET:8001/page.html
    B: http://TARGET:8002/api/me
    应看到：端口不同 → 不同源，B 的响应不能被 A 的脚本读取

怎么判读：只要三元组有一项不同就是跨源。子域也算不同源，``a.example.com`` 与 ``example.com`` 是两回事。

Step 2：观察跨源读被拒
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：在 A 的页面里用 ``fetch`` 请求 B，看控制台。

::

    fetch('http://TARGET:8002/api/me').then(r=>r.text()).then(console.log)
    应看到：控制台报 CORS 错误：No 'Access-Control-Allow-Origin' header is present

怎么判读：报错说明默认拒绝生效。注意请求可能已经到达服务端（副作用已经产生），只是响应被浏览器挡住——这一点决定了 CSRF 类问题与跨域读问题是两回事。

Step 3：识别 CORS 放行是否过宽
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用带 ``Origin`` 的请求看服务端怎么回应。

::

    curl -s -I -H "Origin: http://ATTACKER_HOST" http://TARGET/api/me | grep -i "access-control"
    应看到（危险）：
      Access-Control-Allow-Origin: http://ATTACKER_HOST
      Access-Control-Allow-Credentials: true
    应看到（安全）：没有任何 Access-Control-* 头，或只放行固定的受信域

怎么判读：反射 ``Origin`` 且同时允许凭据，等于任意站点都能读走登录态下的数据，这是最典型的一类高危配置。只放 ``*`` 时不允许带凭据，危害要看接口是否公开。

Step 4：预检请求与实际请求
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：非简单请求会先发 ``OPTIONS``，看预检结果与实际请求是否一致。

::

    curl -s -i -X OPTIONS http://TARGET/api/me \
      -H "Origin: http://ATTACKER_HOST" \
      -H "Access-Control-Request-Method: PUT" \
      -H "Access-Control-Request-Headers: X-Custom"
    应看到：Access-Control-Allow-Methods 与 Allow-Headers 的取值

怎么判读：预检放行但实际请求又放宽（或反之）说明配置分散在多处，容易出现"某一方法没校验"。``Access-Control-Max-Age`` 越大，配置变更的影响持续越久。

Step 5：JSONP 的两种问题
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：看到 ``?callback=`` 一类参数时，验证它是否可执行任意函数名。

::

    http://TARGET/api/user?callback=alert
    应看到（危险）：返回 alert({"name":"x"}) —— 函数名未做白名单，等于可执行任意全局函数

怎么判读：回调名可控即可构造 XSS（返回体被当脚本执行）；返回数据未校验来源即可被任意站点拉取（SOME 攻击）。没有回调白名单的 JSONP 接口同时具备这两类风险。

Step 6：验证存储隔离
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：确认 ``localStorage`` 按源分割，而不是按域名。

::

    # 在 8001 写入
    localStorage.setItem('k','v')
    # 在 8002 读取
    localStorage.getItem('k')
    应看到：null（不同源不共享）

怎么判读：存储按源隔离，但同源下的任意 XSS 都能读全部存储，这一点决定了"把令牌放 localStorage"的风险等级。

验证与判读
----------------------------------------
成功判据：同源判定结论与浏览器实际行为一致（控制台没有意外的 CORS 报错）；跨源读被按预期拒绝或放行；放行时能给出具体的响应头作为证据。

失败时先查三件事：是否把"请求到达服务端"误判成"跨域成功"（看响应是否被浏览器挡住）；``Origin`` 是否为 ``null``\ （沙箱 iframe、``data:``、重定向后可能出现）；是否有 ``Vary: Origin``\ （缺失会导致缓存把 A 站的放行结果返给 B 站）。

常见坑
----------------------------------------
- 把子域当同源。``a.example.com`` 与 ``b.example.com`` 互读 DOM 需要显式设置 ``document.domain``。
- 以为端口不影响。协议、域名、端口任一不同即跨源。
- 把 Cookie 的同源规则套到页面上。Cookie 只看域名，页面看三元组。
- 只看 ``Access-Control-Allow-Origin`` 不看凭据。允许 ``*`` 但不允许凭据时，跨域读拿不到登录态数据。
- 认为跨源写没危害。表单提交不需要读响应，副作用类攻击正是靠这一点。

练习
----------------------------------------
1. 列出五个 URL，两两判断是否同源，并给出判定依据。
2. 在本地两个端口之间构造一次被拒绝的跨源读，把控制台报错原文记录下来。
3. 把一个服务的 CORS 配成反射 ``Origin`` 且允许凭据，写出利用它的最小页面。
4. 综合题：目标只放行 ``https://app.example.com``，但校验用 ``startsWith``。构造一个能通过校验的攻击者域名，并说明为什么它能过。

小结
----------------------------------------
源由协议、域名、端口三者决定；跨源写与嵌入默认允许、跨源读默认禁止；所有配置错误都在"如何放开跨源读"这一步。

参考链接
----------------------------------------
- `MDN: Same-origin policy <https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy>`_
- `MDN: CORS <https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS>`_
- `PortSwigger: CORS <https://portswigger.net/web-security/cors>`_