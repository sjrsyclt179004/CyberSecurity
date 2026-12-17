Sink
========================================

这一页解决什么问题
----------------------------------------
它是一份"危险函数速查表"。做 DOM 型 XSS 时，你手上有一段可控字符串，问题是"它能流到哪个函数才会变成代码"。打开源码或压缩后的 JS，用这一页逐个搜，命中即候选。排查代码、写审计报告、给开发提修复建议时也来查。

判据只有一句：数据进入"执行语义"的函数或属性，才构成 sink；进入普通赋值（``textContent``、``value``）不算。

输出点分类与判据
----------------------------------------
按数据被当作什么解析分三类，判据是"浏览器拿到它之后按哪种语法解析"：

- 执行 JavaScript：字符串被当作 JS 源码求值。危害最直接，不需要闭合 HTML。
- 加载 URL：字符串被当作 URL，命中 ``javascript:`` 伪协议时执行 JS。
- 执行 HTML：字符串被当作 HTML 解析，标签与事件属性被激活。

执行 JavaScript
----------------------------------------
以下写法会把字符串当代码跑，参数可控即 sink：

- ``eval(payload)``：最直接，且执行上下文就是当前作用域。
- ``setTimeout(payload, 100)``：第一个参数是字符串时按代码执行，传函数才安全。
- ``setInterval(payload, 100)``：同上，且会重复执行。
- ``Function(payload)()``：等价于 ``eval``，但在全局作用域执行。
- ``<script>payload</script>``：直接产出脚本节点。
- ``<img src=x onerror=payload>``：事件属性里的代码，常用于绕过标签黑名单。

配套的还有一批库函数：``$.globalEval``、``jQuery.parseHTML``、``new Function``、``vm.runInContext`` 一类。搜索时把库名一起带上。

加载 URL
----------------------------------------
字符串被塞进跳转位置时，``javascript:`` 前缀就能执行：

- ``location=javascript:alert(/xss/)``
- ``location.href=javascript:alert(/xss/)``
- ``location.assign(javascript:alert(/xss/))``
- ``location.replace(javascript:alert(/xss/))``

判据：能控制整段 URL 时直接给 ``javascript:``；只能控制 URL 的一部分（例如作为参数拼进链接）时，要先闭合当前参数再注入。``iframe src``、``a href``、``form action``、``object data`` 也是同类。

执行 HTML
----------------------------------------
字符串被当作 HTML 片段解析：

- ``xx.innerHTML=payload``
- ``xx.outerHTML=payload``
- ``document.write(payload)``
- ``document.writeln(payload)``

同类别名：``insertAdjacentHTML``、``Range.createContextualFragment``、``element.setAttribute('onclick', ...)``、``jQuery 的 html() / append() / after()``、``document.domain`` 之后的宽松解析。``innerHTML`` 里的 ``<script>`` 不会执行，需要靠事件属性或 ``<svg>``、``<iframe srcdoc>`` 一类载体。

可复制的验证片段
----------------------------------------
在浏览器控制台或本地页面里，确认某个 sink 是否真的执行：

::

    <div id="o"></div>
    <script>
    var s = decodeURIComponent(location.hash.slice(1));   // 可控数据源
    document.getElementById('o').innerHTML = s;            // sink
    </script>

    访问 http://TARGET/page.html#<img src=x onerror=alert(document.domain)>
    应看到：弹窗显示 TARGET 的域名；把 href 换成 #%3Cimg%20src=x%20onerror=alert(1)%3E 效果相同

判读：弹窗出现说明 sink 未做净化；不弹但 DOM 里出现了 img 节点，说明标签被解析但事件属性被过滤，换 ``<svg onload>`` 或 ``<details open ontoggle>`` 再试。

查找方法
----------------------------------------
- 在开发者工具 Sources 里全局搜 ``innerHTML``、``eval``、``document.write``、``location``，逐个回溯参数来源。
- 压缩代码先格式化或看 sourcemap，再搜同名属性。
- 反向法：从数据源（见 ``xss/source``）往下追，看它最终落到哪个 sink。
- 框架特例：Vue 的 ``v-html``、React 的 ``dangerouslySetInnerHTML``、Angular 的 ``bypassSecurityTrustHtml`` 都是显式信任入口。

参考链接
----------------------------------------
- `DOM XSS Wiki <https://github.com/wisec/domxsswiki/wiki>`_
- `MDN: innerHTML <https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML>`_
- `PortSwigger: DOM XSS <https://portswigger.net/web-security/cross-site-scripting/dom-based>`_