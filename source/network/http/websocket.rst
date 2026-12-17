WebSocket：握手、帧与跨站风险
========================================

本节导学
----------------------------------------
学完本节，你能用一条 curl 完成协议升级并判断是否返回 101，能手算 ``Sec-WebSocket-Accept`` 来验证服务端实现是否规范，能从抓包里读出帧的 opcode 与长度，并能解释为什么"WebSocket 不校验 Origin"会导致跨站劫持。前置是 http/http 的报文结构与状态码语义。真实工作中这一页用于测实时接口的鉴权与来源校验。

能做什么
----------------------------------------
WebSocket 是一种网络传输协议，可在单个 TCP 连接上进行全双工通信，位于 OSI 模型的应用层。WebSocket 协议在 2011 年由 IETF 标准化为 RFC 6455，后由 RFC 7936 补充规范。

它的价值是"一次握手、长期双向"：握手阶段和 HTTP 协议较为类似，之后双方在同一个 TCP 连接上互发帧，不再有请求-响应的对应关系。因此判断要点是：鉴权只能发生在握手那一刻（Cookie、Token、Origin、Sec-WebSocket-Protocol 都在这里），握手之后再无 HTTP 头可用——所有"接口级鉴权"的直觉在这里失效。

RFC 文档中给出的握手示例如下：

::

    GET /chat HTTP/1.1
    Host: server.example.com
    Upgrade: websocket
    Connection: Upgrade
    Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
    Origin: http://example.com
    Sec-WebSocket-Protocol: chat, superchat
    Sec-WebSocket-Version: 13

::

    HTTP/1.1 101 Switching Protocols
    Upgrade: websocket
    Connection: Upgrade
    Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

其中 ``Upgrade`` 的值必须为 ``websocket``，``Connection`` 的值必须为 ``Upgrade``，合起来表示客户端希望连接升级到 WebSocket 协议。

``Sec-WebSocket-Key`` 是一个随机值，``Sec-WebSocket-Accept`` 是 ``Sec-WebSocket-Key`` 拼接特定字符串 ``258EAFA5-E914-47DA-95CA-C5AB0DC85B11`` 后计算 SHA1 摘要再取 Base64 编码的值。例子中 ``s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`` 就是 ``dGhlIHNhbXBsZSBub25jZQ==258EAFA5-E914-47DA-95CA-C5AB0DC85B11`` 对应的 SHA1 摘要。这个 GUID 的作用是防止"普通的 HTTP 缓存或代理误升级"——只有真正实现了 RFC 6455 的服务端才能算对。

环境准备
----------------------------------------
一个支持 WebSocket 的本地服务与一个交互客户端：

::

    docker run -d --name lab-ws -p PORT:80 jmalloc/echo-server
    sudo apt install -y nodejs npm && sudo npm i -g wscat
    wscat -c ws://TARGET:PORT/

应看到：``wscat`` 提示 ``Connected``，输入任意文本会原样回显。判读要点：``ws://`` 是明文、``wss://`` 是 TLS，测试时两者行为可能不同（Cookie 的 ``Secure`` 属性在 ``ws://`` 下不发送）。

分步实操
----------------------------------------
第一步：用 curl 完成一次升级
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把 WebSocket 当成一次 HTTP 请求来看，这是最轻的探测。

::

    curl -s -i -N http://TARGET:PORT/ \
      -H 'Upgrade: websocket' \
      -H 'Connection: Upgrade' \
      -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' \
      -H 'Sec-WebSocket-Version: 13'

应看到：``HTTP/1.1 101 Switching Protocols``、``Upgrade: websocket``、``Connection: Upgrade``、``Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=``。判读要点：回 400 常见原因是缺 ``Sec-WebSocket-Version: 13``；回 426 是版本不被接受；回 200 说明服务端把这当成普通请求，根本没有升级逻辑。

第二步：手算 Accept 验证实现
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：自己算一遍，才能判断服务端是"真实现"还是"抄来的常量"。

::

    printf 'dGhlIHNhbXBsZSBub25jZQ==258EAFA5-E914-47DA-95CA-C5AB0DC85B11' \
      | openssl dgst -sha1 -binary | openssl base64

应看到：输出 ``s3pPLMBiTxaQ9kYGzzhZRbK+xOo=``，与握手响应完全一致。判读要点：如果服务端返回的 Accept 是个固定值而不随 Key 变化，说明实现不规范，后续帧解析很可能也有问题。

第三步：抓包读帧结构
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：握手之后没有 HTTP 头，只有帧，必须学会读帧。

::

    sudo tcpdump -i INTERFACE -nn -w CAP_FILE 'tcp port PORT' -c 100
    wscat -c ws://TARGET:PORT/ -x 'hello'
    tshark -r CAP_FILE -Y 'websocket' -T fields -e websocket.opcode -e websocket.payload_length -e websocket.payload

应看到：``websocket.opcode`` 为 ``1``\ （（（文本帧）或 ``2``\ （（（二进制帧）；客户端发出的帧带掩码（``websocket.mask`` 为 1），服务端回的帧不带掩码；关闭时出现 opcode ``8``。判读要点：opcode 1 文本、2 二进制、8 关闭、9 ping、10 pong；一个 TCP 段里可能有多个帧，别指望"一个包一个消息"。

第四步：验证鉴权只发生在握手
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：这是 WebSocket 最常见的漏洞点。

::

    curl -s -i -N http://TARGET:PORT/ \
      -H 'Upgrade: websocket' -H 'Connection: Upgrade' \
      -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' -H 'Sec-WebSocket-Version: 13'
    curl -s -i -N http://TARGET:PORT/ \
      -H 'Upgrade: websocket' -H 'Connection: Upgrade' \
      -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' -H 'Sec-WebSocket-Version: 13' \
      -H 'Cookie: sid=invalid'

应看到：两种请求都可能回 101——不带凭证也能升级成功，说明鉴权没在握手期做（或做完没校验），后续每条消息必须自带令牌才行。判读要点：把"升级成功"与"能收到业务数据"分开看，前者只证明协议层通了。

第五步：验证 Origin 校验缺失
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：浏览器会自动带上 ``Origin``，服务端若不校验，其它站点就能借用用户会话。

::

    curl -s -i -N http://TARGET:PORT/ \
      -H 'Upgrade: websocket' -H 'Connection: Upgrade' \
      -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' -H 'Sec-WebSocket-Version: 13' \
      -H 'Origin: https://evil.example'

应看到：回 101 说明没有来源校验。判读要点：浏览器不允许脚本自定义 ``Origin``，但攻击者页面里的 ``new WebSocket('wss://TARGET/...')`` 会带上攻击者的 Origin，一旦服务端不校验，就是跨站 WebSocket 劫持——危害等同于 CSRF，但通道是长连接，可实时读取返回数据。

验证与判读
----------------------------------------
成功判据：你能给出四项结论：是否支持升级、Accept 是否按规范计算、鉴权在握手期是否强制、Origin 是否校验。失败时先查三件事：

1. 是否漏了 ``Sec-WebSocket-Key`` 或 ``Sec-WebSocket-Version``。
2. 是否被前置代理剥离了 ``Upgrade`` 头（Nginx 需要显式配置转发）。
3. 端口是否被 TLS 终结（``wss://`` 要连 443 并走 TLS）。

常见坑
----------------------------------------
- 用普通 HTTP 客户端发消息：握手之后是帧，不是请求行。
- 认为 101 就代表"能通信"：还要看业务层是否要求首帧携带令牌。
- 忽略掩码位：客户端帧必须掩码，写服务端时忘了会导致协议错误。
- 在 ``ws://`` 下测 ``Secure`` Cookie：浏览器根本不会发送。
- 只看前端代码有没有鉴权：真正的判断依据是握手请求里有没有凭证。

练习
----------------------------------------
1. 用 curl 完成一次升级并抄下完整响应头。
2. 手算 ``Sec-WebSocket-Accept``，与目标返回值比对。
3. 用抓包列出一次会话里出现的所有 opcode 及其含义。
4. 构造一个不带 Cookie 的握手，判断鉴权是否被强制。
5. 组合题：某实时接口要求 Cookie 鉴权且不校验 Origin，写出攻击页面需要的最小脚本与它会收到什么数据，并给出两条修复建议。

小结
----------------------------------------
WebSocket 把 HTTP 的一次性请求变成长期双向通道，安全性因此全部压在握手那一刻。判据是 101 与 Accept 是否正确、握手期是否强制鉴权、Origin 是否校验，动作是先 curl 升级再抓帧。

参考链接
----------------------------------------
- `RFC 6455 The WebSocket Protocol <https://www.rfc-editor.org/rfc/rfc6455>`_
- `RFC 7936 Clarifying Registry Procedures for the WebSocket Subprotocol Name Registry <https://www.rfc-editor.org/rfc/rfc7936>`_
- `MDN WebSockets API <https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API>`_
- `OWASP WebSocket Security Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html>`_