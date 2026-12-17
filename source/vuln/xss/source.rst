XSS 数据源
========================================

这一页解决什么问题
----------------------------------------
它是一份"可控输入速查表"。做 DOM 型 XSS 时，先要回答"我能不能把值放进去"。这一页列出前端会主动读取的位置，按"攻击者能否从站外写入"分类。审计前端代码、构造无参数的 DOM XSS（例如纯 hash 触发）时来查。

判据：数据源可控，且能流到 sink（见 ``xss/sink``），DOM 型 XSS 才成立。两个条件缺一个都不成。

数据源分类与可控性
----------------------------------------
按"谁能写、写到哪"分四类，判据是"发起方是受害者本人还是攻击者"：

- URL 类：攻击者可以完全控制，一条链接即可投递，最常用。
- Navigation 类：需要攻击者能控制跳转来源或开窗，可控但需要诱导。
- Communication 类：需要能向页面发消息或控制接口响应，取决于架构。
- Storage 类：需要先有一次写入机会（通常是一次 XSS 或共享子域），属于持久化路径。

URL
----------------------------------------
攻击者给出链接即可控制，判据是页面有没有把它读进 JS：

- ``location``
- ``location.href``
- ``location.pathname``
- ``location.search``
- ``location.hash``
- ``document.URL``
- ``document.documentURI``
- ``document.baseURI``

``hash`` 最值得优先试：它不会进服务端日志，也不会被发到服务器，很多过滤只看 ``search``。``pathname`` 在前后端路由不一致时（见 ``xss/trick/rpo``）同样可控。

Navigation
----------------------------------------
- ``window.name``：跨域跳转后仍然保留，历史上常用来跨域传值。
- ``document.referrer``：由跳转来源决定，攻击者用自己的页面跳过去即可控制。

判据：``window.name`` 需要目标页面把它读进 sink；``referrer`` 需要站点把它回显到页面。两者都常见于统计与"来源提示"功能。

Communication
----------------------------------------
- ``Ajax``
- ``Fetch``
- ``WebSocket``
- ``PostMessage``

判据：接口返回内容被当作 HTML 或代码使用时成立。``postMessage`` 还要看接收端有没有校验 ``event.origin``，不校验即可从任意页面注入（见 ``vuln/clientside``）。

Storage
----------------------------------------
- ``Cookie``
- ``LocalStorage``
- ``SessionStorage``

判据：站点把取出的值直接塞进 sink。典型现象是"用户昵称""主题色""上次搜索词"被持久化后回显，且没有过滤。这条路的价值在于持久化，见 ``xss/rootkit``。

最小验证片段
----------------------------------------
用一条不经过服务端的链接，验证 hash 数据源是否直通 sink：

::

    <script>
    document.write('<p>Hello ' + location.hash.slice(1) + '</p>');
    </script>

    访问 http://TARGET/hello.html#<img src=x onerror=alert(1)>
    应看到：页面出现 Hello 与一张坏图，随后弹窗；若只看到文本说明做了编码

再验证 ``window.name``：

::

    <script>document.body.innerHTML = window.name;</script>

    在另一页面执行 window.open('http://TARGET/x.html') 后向该窗口 name 赋值
    应看到：新窗口把 name 的内容当作 HTML 渲染

查找方法
----------------------------------------
- 全局搜 ``location``、``document.URL``、``document.referrer``、``window.name``、``localStorage``、``getItem``。
- 从 URL 参数往下追：``URLSearchParams``、``getParameter``、``$.url().param()``、自定义 ``parseQuery``。
- 注意二次编码：站点常对参数做 ``decodeURIComponent`` 后再用，追的时候按解码后的值判断。
- 找不到显式读取时，看框架的路由与状态注入点（Vue Router 的 ``query``、React Router 的 ``location.state``）。

参考链接
----------------------------------------
- `DOM XSS Wiki <https://github.com/wisec/domxsswiki/wiki>`_
- `MDN: Window.name <https://developer.mozilla.org/en-US/docs/Web/API/Window/name>`_
- `HTML5 Security Cheatsheet <https://html5sec.org/>`_