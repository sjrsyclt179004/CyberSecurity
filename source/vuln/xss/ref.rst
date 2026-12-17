参考链接
========================================

这一页解决什么问题
----------------------------------------
它是一份按主题归档的 XSS 资料索引。

什么时候查它：需要某类问题的原始论文、系统性 payload 清单、真实绕过案例，或者想在动手前找一份别人整理好的对照表时。

用法：先看主题名，再挑一到两条读。清单类（payload、cheat sheet）适合在卡住时对照；案例类适合在写报告前确认你的判断和业界一致。

下面每条都按"主题 + 一句话定位"组织，链接保留原始出处，较早的博客可能已下线，优先看有存档的版本。

基础与规范
----------------------------------------
- `w3c: Content Security Policy Level 3 <https://w3c.github.io/webappsec-csp/>`_：CSP 的规范文本，判断某条指令是否受 ``default-src`` 兜底时以它为准。
- `content-security-policy.com <https://content-security-policy.com/>`_：指令与关键字的速查，写策略时对照用。
- `Same origin policy (MDN) <https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy>`_：同源判定规则，源、文档域、跨源读写的边界。
- `dom xss wiki <https://github.com/wisec/domxsswiki/wiki>`_：按数据源与 sink 分类的 DOM XSS 索引，配合 ``xss/source`` 与 ``xss/sink`` 使用。
- `http security headers <https://www.netsparker.com/whitepaper-http-security-headers/>`_：安全响应头的整体说明，做加固评审时的清单来源。

Payload 与绕过清单
----------------------------------------
- `AwesomeXSS <https://github.com/UltimateHackers/AwesomeXSS>`_：按场景归类的 payload 集合，适合在过滤规则明确后挑形态。
- `xss cheat sheet <https://brutelogic.com.br/blog/cheat-sheet/>`_：短小的一页速查，覆盖常见上下文与事件属性。
- `html5 security cheatsheet <https://html5sec.org/>`_：HTML5 新特性带来的执行面，遇到 ``<svg>``、``<details>``、``srcdoc`` 一类标签时来查。
- `666 lines of xss payload <https://gist.github.com/JohannesHoppe/5612274>`_：长清单，用于长度限制场景下的挑拣与拼接素材。
- `bypass xss filters using javascript global variables <https://www.secjuice.com/bypass-xss-filters-using-javascript-global-variables/>`_：用全局变量名代替敏感关键字，应对黑名单。

浏览器解析与过滤器绕过
----------------------------------------
- `xss auditor bypass <https://github.com/masatokinugawa/filterbypass>`_：XSS Auditor 的绕过集合，理解"浏览器侧过滤器可以被选择性绕过"。
- `xss auditor bypass writeup <https://www.leavesongs.com/HTML/chrome-xss-auditor-bypass-collection.html>`_：中文整理版，附原理说明。
- `bypassing csp using polyglot jpegs <https://portswigger.net/blog/bypassing-csp-using-polyglot-jpegs>`_：用同时是合法图片与合法脚本的文件越过 CSP 的图片白名单。
- `markdown xss <https://shubs.io/exploiting-markdown-syntax-and-telescope-persistent-xss-through-markdown-cve-2014-5144/>`_：Markdown 渲染器的持久型 XSS 案例，富文本场景必读。
- `Unicode XSS via Combining Characters <https://gist.github.com/paj28/86c7b8f37371d89c9a36ed0280fcf450>`_：Unicode 组合字符导致的编码差异，用于绕过基于字符的过滤。

CSS 相关
----------------------------------------
- `rpo <http://www.thespanner.co.uk/2014/03/21/rpo/>`_：相对路径覆盖的原始文章，见 ``xss/trick/rpo``。
- `rpo攻击初探 <http://www.zjicmisa.org/index.php/archives/127/>`_：中文实践版，含路径构造细节。
- `Reading Data via CSS <https://curesec.com/blog/article/blog/Reading-Data-by-CSS-Injection-180.html>`_：用 CSS 选择器逐字符判断属性值，见 ``xss/trick/cssi``。
- `css based attack abusing unicode range <http://mksben.l0.cm/2015/10/css-based-attack-abusing-unicode-range.html>`_：``unicode-range`` 按字符集触发字体请求，用于读取文本。
- `css injection notes <https://speakerdeck.com/lmt_swallow/css-injection-plus-plus-ji-cun-shou-fa-falsegai-guan-todui-ce>`_：CSS 注入的系统化整理。
- `css timing attack <https://blog.sheddow.xyz/css-timing-attack/>`_：用加载时序推断内容，属于侧信道思路。

同源边界与跨域
----------------------------------------
- `cors security guide <https://www.bedefended.com/papers/cors-security-guide>`_：CORS 配置错误的系统整理，配合 ``vuln/clientside``。
- `logically bypassing browser security boundaries <https://speakerdeck.com/shhnjk/logically-bypassing-browser-security-boundaries>`_：不靠内存破坏、纯逻辑越界的思路汇编。

持久化
----------------------------------------
- `Using Appcache and ServiceWorker for Evil <https://sakurity.com/blog/2015/08/13/middlekit.html>`_：用 AppCache 与 Service Worker 维持控制，见 ``xss/rootkit``。
- `变种XSS 持久控制 <http://drops.wooyun.org/web/10798>`_：中文旧文，思路仍适用（站点可能已下线，可查存档）。

技巧汇编
----------------------------------------
- `Service Worker 安全探索 <https://github.com/etherdream/sw-sec>`_：Service Worker 的攻击面与检测方法。
- `前端黑魔法 <https://github.com/EtherDream/web-frontend-magic>`_：前端特性被滥用的合集，适合找非常规载体。

在线靶场
----------------------------------------
- `XSS Challenge By Google <https://xss-game.appspot.com>`_：六个递进的关卡，练上下文判断。
- `prompt to win <http://prompt.ml/0>`_：以"绕过过滤"为目标的关卡，练变形能力。
- `XSSChallengeWiki <https://github.com/cure53/XSSChallengeWiki/wiki>`_：长周期挑战题的题解索引，难度偏高。

使用建议
----------------------------------------
- 卡在过滤规则上时，先看 cheat sheet 与 global variables 两条，再考虑编码层。
- 判断 CSP 强度时以规范与 content-security-policy.com 为准，不看二手总结。
- 引用案例写报告时，注明来源与年份，标注"当时版本"，避免被当成通用结论。

批量核对本页链接是否还活着：

::

    grep -oE 'https?://[^ >]+' ref.rst | sed 's/>`_//' | sort -u | while read -r u; do
      printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' -m 8 "$u")" "$u"
    done
    应看到：每条链接前是一个状态码，200 表示可访问，000 或 404 表示已下线
