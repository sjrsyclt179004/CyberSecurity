HTTP 参考：RFC 与文档速查
========================================

什么时候查这一页
----------------------------------------
当你要给某个判断找规范依据时查这一页：请求走私翻 9112 与 7230 系列，WebDAV 翻 4918 系列，WebSocket 翻 6455，缓存翻 9111。本节导学的目标是"少记结论、会查原文"——同一句"按规范应以 TE 为准"，出自哪一节决定了它在不同实现间到底有没有约束力。每条附一句用途，按"它能定住哪个争议"来记。

HTTP 核心
----------------------------------------
- `RFC 9110 HTTP Semantics <https://www.rfc-editor.org/rfc/rfc9110>`_：语义总纲，方法与状态码的定义出处，判断"这个 4xx 意味着什么"看它。
- `RFC 9112 HTTP/1.1 <https://www.rfc-editor.org/rfc/rfc9112>`_：HTTP/1.1 的报文语法，``Content-Length`` 与 ``Transfer-Encoding`` 共存时的处理规则在这里，走私的规范依据。
- `RFC 9111 HTTP Caching <https://www.rfc-editor.org/rfc/rfc9111>`_：缓存语义，缓存键、``Vary``、``Age``、``no-store`` 都在这一份，投毒判断引用它。
- `RFC 9113 HTTP/2 <https://www.rfc-editor.org/rfc/rfc9113>`_：HTTP/2 的二进制分帧与头部压缩，解释 HPACK 侧信道与伪头解析差异。
- `RFC 9114 HTTP/3 <https://www.rfc-editor.org/rfc/rfc9114>`_：HTTP/3 跑在 QUIC 上，0-RTT 与连接迁移的规范依据。
- `RFC 7239 Forwarded HTTP Extension <https://www.rfc-editor.org/rfc/rfc7239>`_：标准化转发头，``for=``、``proto=``、``by=`` 参数的定义，判断"真实 IP 该取哪个字段"。

WebDAV
----------------------------------------
- `RFC 4918 HTTP Extensions for Web Distributed Authoring and Versioning (WebDAV) <https://tools.ietf.org/html/rfc4918>`_：WebDAV 的主规范，``PROPFIND``、``MKCOL``、``LOCK`` 与 207 多状态响应都在这一份。
- `RFC 3253 Versioning Extensions to WebDAV <https://tools.ietf.org/html/rfc3253>`_：版本控制扩展，出现 ``VERSION-CONTROL`` 一类方法时查它。
- `RFC 3648 WebDAV Ordered Collections Protocol <https://tools.ietf.org/html/rfc3648>`_：有序集合，解释 ``Position`` 头与排序属性。
- `RFC 3744 WebDAV Access Control Protocol <https://tools.ietf.org/html/rfc3744>`_：WebDAV 的 ACL 模型，判断"谁能写这个集合"的依据。
- `RFC 4437 WebDAV Redirect Reference Resources <https://tools.ietf.org/html/rfc4437>`_：重定向引用资源，遇到"移动后旧路径仍可访问"时看它。
- `RFC 5323 WebDAV SEARCH <https://tools.ietf.org/html/rfc5323>`_：``SEARCH`` 方法，属 DASL 扩展，部分实现默认关闭。
- `RFC 5842 Binding Extensions to WebDAV <https://tools.ietf.org/html/rfc5842>`_：绑定扩展，解释"同一资源多个 URL"的语义。

WebSocket
----------------------------------------
- `RFC 6455 The WebSocket Protocol <https://datatracker.ietf.org/doc/html/rfc6455>`_：WebSocket 主规范，握手、``Sec-WebSocket-Accept`` 的算法、帧结构全在这里。
- `RFC 7936 Clarifying Registry Procedures for the WebSocket Subprotocol Name Registry <https://datatracker.ietf.org/doc/html/rfc7936>`_：子协议名注册流程，查"某个子协议名是否合法"。

安全与语义补充
----------------------------------------
- `RFC 6265 HTTP State Management Mechanism <https://www.rfc-editor.org/rfc/rfc6265>`_：Cookie 的规范，``Domain``、``Path``、``Secure``、``HttpOnly`` 的判定规则。
- `RFC 6797 HTTP Strict Transport Security (HSTS) <https://www.rfc-editor.org/rfc/rfc6797>`_：HSTS，解释为什么首次访问仍可能被降级。
- `RFC 8446 TLS 1.3 <https://www.rfc-editor.org/rfc/rfc8446>`_：HTTPS 的传输层，1.3 之后证书加密的依据。
- `RFC 6266 Use of the Content-Disposition Header Field in HTTP <https://www.rfc-editor.org/rfc/rfc6266>`_：下载文件名语义，判断文件名注入与路径穿越的边界。

实践文档
----------------------------------------
- `MDN HTTP headers reference <https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers>`_：头部速查，写 payload 时比翻 RFC 快。
- `PortSwigger Web Security Academy <https://portswigger.net/web-security>`_：走私、投毒、CORS 的带环境实验，判断链条用它验证。
- `OWASP Web Security Testing Guide <https://owasp.org/www-project-web-security-testing-guide/>`_：测试项清单，写报告时对齐条目编号。
- `What should a hacker know about WebDav <http://2015.zeronights.org/assets/files/35-Egorov.pdf>`_：WebDAV 的攻击面综述，配合 webdav 页读。
- `HTTP 协议入门 <http://www.ruanyifeng.com/blog/2016/08/http.html>`_：版本演进的通俗梳理，建立时间线用。

其它常被引用的规范
----------------------------------------
- `RFC 8441 Bootstrapping WebSockets with HTTP/2 <https://www.rfc-editor.org/rfc/rfc8441>`_：用 ``CONNECT`` 在 h2 上建 WebSocket，解释为什么有些站点的 WS 抓不到 101。
- `RFC 8187 Indicating Character Encodings in HTTP Header Fields <https://www.rfc-editor.org/rfc/rfc8187>`_：``filename*=`` 的编码规则，判断下载文件名注入的依据。
- `RFC 8942 HTTP Client Hints <https://www.rfc-editor.org/rfc/rfc8942>`_：客户端提示头，解释 ``Sec-CH-UA`` 一类字段为何可被伪造。
- `RFC 9218 Extensible Prioritization Scheme for HTTP <https://www.rfc-editor.org/rfc/rfc9218>`_：``Priority`` 头，判断资源调度行为时用。

怎么用这一页定争议
----------------------------------------
::

    curl -sI https://DOMAIN/ | grep -Ei 'cache-control|vary|age|etag'
    curl -s -o /dev/null -w '%{http_code} %{http_version}\n' https://DOMAIN/
    printf 'GET / HTTP/1.1\r\nHost: DOMAIN\r\n\r\n' | openssl s_client -connect DOMAIN:443 -quiet 2>/dev/null | head -5

应看到：第一条给出缓存相关的四个头，判断能否缓存看 ``Cache-Control`` 与 ``Age``；第二条给出状态码与协商到的版本；第三条直接打印原始响应行与头，绕过所有客户端封装。判读要点：写报告时"规范说应以 TE 为准"要落到具体条款（9112 的报文解析章节），否则对方可以用"我们的实现按自家文档"来反驳。

参考链接
----------------------------------------
- `RFC Editor <https://www.rfc-editor.org/>`_
- `IANA HTTP Parameters <https://www.iana.org/assignments/http-parameters/>`_
- `MDN HTTP <https://developer.mozilla.org/en-US/docs/Web/HTTP>`_