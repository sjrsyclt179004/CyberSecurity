XSS 防护
========================================

这一页解决什么问题
----------------------------------------
它是一份防御手段对照表。
看到一个站点说自己做了 XSS 防护时，用这一页逐条核对它到底做了哪几层、哪一层是空的。

适用的场合：做加固方案评审、在注入点上判断"还能不能继续"、给开发提修复建议、写报告的风险描述。

判断顺序固定：先看输出编码（治本），再看 HTML 过滤（治富文本），最后看浏览器侧的头（CSP、X-Frame-Options、HttpOnly）。
顺序反了会把"头没配"误判成"完全没有防护"，也会把"配了头"误判成"已经安全"。

HTML 过滤
----------------------------------------
用白名单或黑名单清洗用户提交的 HTML，只保留安全标签与属性。
DOMPurify 一类库走的是白名单路线，也是目前唯一推荐的路线。

判据：过滤必须发生在服务端，并且在入库前或输出前统一做。
只在前端用 JS 拦一遍的，抓包改包即失效；只在某一个入口过滤、其他入口不过滤的，等于没做。

黑名单的典型缺口有三类：
只删 ``<script>`` 不管 ``onerror`` 一类事件属性；只做一次字符串替换，``<scr<script>ipt>`` 拼接后还原；先解码再过滤，导致二次编码绕过。

输出编码
----------------------------------------
按落点上下文分别处理，这是唯一治本的一层。
HTML 文本、属性值、JS 字符串、URL、CSS 各有各的编码规则，不能共用一套。

判据：同一份输入在不同上下文里必须用不同编码函数。
全站统一做 HTML 实体编码，遇到属性值没有引号的落点时仍然可以注入空格与事件属性。

X-Frame-Options
----------------------------------------
控制页面能否被框架嵌套，防点击劫持，不防注入。
三个可选值：

- ``DENY``：页面不能被任何 iframe 或 frame 嵌入。
- ``SAMEORIGIN``：页面只能被本站页面嵌入。
- ``ALLOW-FROM``：只允许指定来源嵌入，已被现代浏览器废弃，改用 CSP 的 ``frame-ancestors``。

判据：响应头缺失时页面可被任意站点嵌套。
只写 ``ALLOW-FROM`` 而没有 ``frame-ancestors``，在 Chrome 与 Firefox 上等于没配。

XSS 保护头
----------------------------------------
基于 WebKit 内核的浏览器在特定版本范围内有 XSS Auditor：
检测到恶意输入被呈现到文档里时，删除或转义该段代码，使其不被渲染。
是否拦截由 ``X-XSS-Protection`` 决定，三个可选值：

- ``0``：关闭浏览器的 XSS 防护机制。
- ``1``：删除检测到的恶意代码；响应里没有这个头时，浏览器默认按 1 处理。
- ``1; mode=block``：检测到恶意代码时整页不渲染。

判据：这一层只在旧版 Chrome、Edge、Safari 上存在，现代浏览器已移除。
它能被绕过（选择性拦截、把 payload 拆到多个响应里、反射型才拦），因此不能作为防护依据。
Firefox 从来没有该机制，需要时靠 NoScript 一类插件补齐。

注意它还有个副作用：某些版本下 ``X-XSS-Protection: 1`` 会让攻击者用"触发拦截"来判断参数是否被反射，等于多了一个探测通道。

CSP
----------------------------------------
内容安全策略是浏览器侧最强的一层，指令、强度判断与绕过方法见 ``xss/csp``。
这里只留判据：``script-src`` 里有 nonce 或 hash 才算强，出现 ``'unsafe-inline'`` 或通配符即形同虚设。

Cookie 属性
----------------------------------------
``HttpOnly`` 让 ``document.cookie`` 读不到会话，``Secure`` 限制只在 HTTPS 发送，``SameSite`` 限制跨站携带。
判据：三个属性缺一个，XSS 的收益就上一级；全缺时可以直接拿走会话去重放。

``SameSite=Lax`` 只挡跨站的 POST 与子请求，顶层 GET 导航仍会带上 Cookie，不能当 CSRF 的完整防护。

验证与判读
----------------------------------------
一条命令核对浏览器侧的头是否到位：

::

    curl -sI http://TARGET/ | grep -Ei "content-security-policy|x-frame-options|x-xss-protection|set-cookie"
    应看到：Content-Security-Policy: script-src 'self' 'nonce-...'
              X-Frame-Options: DENY
              Set-Cookie: SESSION=...; HttpOnly; Secure; SameSite=Lax

缺 ``Content-Security-Policy`` 说明没有脚本白名单；缺 ``X-Frame-Options`` 且 CSP 里没有 ``frame-ancestors`` 说明可被嵌套；``Set-Cookie`` 里没有 ``HttpOnly`` 说明凭证可被脚本读取。

验证过滤层是否真的有效，用一条会被过滤器处理的最小输入，对比提交值与响应值：

::

    ?q=<img src=x onerror=alert(1)>
    应看到：响应里变成 &lt;img src=x onerror=alert(1)&gt;   （编码正确）
              或整个 onerror 属性被删除                    （黑名单过滤）
              或原样输出                                    （无防护）

常见坑
----------------------------------------
- 只配了 ``X-XSS-Protection`` 就认为防住了。它依赖旧浏览器，且可被选择性绕过。
- 前端做了编码、服务端又原样输出。真正生效的是最后一次编码之后的输出点。
- 富文本用黑名单过滤。标签与属性的变体列不完，只能白名单。
- CSP 只写 ``default-src``，忘了 ``base-uri`` 与 ``object-src`` 不受兜底。
- 把 ``SameSite=Lax`` 当成 CSRF 的完整防护。顶层 GET 导航仍然会带上 Cookie。
- 在模板层转义一次就以为够了，忽略了前端 ``innerHTML`` 的二次解析。

参考链接
----------------------------------------
- `OWASP: XSS Prevention Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html>`_
- `MDN: X-Frame-Options <https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options>`_
- `DOMPurify <https://github.com/cure53/DOMPurify>`_