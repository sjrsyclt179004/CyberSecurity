爬虫
========================================

本节导学
----------------------------------------
学完这一节，你能判断一个站点用的是哪一类反爬措施，能在浏览器里解开常见的前端反调试（禁 F12、循环 debugger、控制台检测），能定位接口签名参数并说明它的生成规律。
前置知识：HTTP 请求头（见 ``network/http``）、浏览器控制台与 Sources 面板（见 ``manual/browser``）、浏览器指纹（见本页 ``misc/finger``）。
工作中它出现在：数据采集、接口梳理、以及渗透前对目标前端逻辑的还原。

原理
----------------------------------------
反爬虫的本质是"区分人与脚本"。站点手里只有请求与运行环境两类信号，于是从三处下手：请求像不像浏览器、环境像不像真机、行为像不像人。
类比：反爬像超市的防盗门。它不查你身份证，只看你走路的姿势、拿东西的速度、离开的路线是否异常；姿势不对就报警，而不是抓人。
因果链：数据有价值 → 自动化采集成本低 → 站点加入检测 → 检测被绕过 → 站点加密数据与接口签名 → 破解签名需要读 JS → 前端加入反调试阻止读 JS → 攻防逐层抬升，最终落点永远是"某一层的信息足够还原业务逻辑"。

常见的六类措施
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- 检测 User-Agent：最基础的一层，只挡无头绪的脚本
- 数据加密：接口返回密文，前端解密后再渲染
- 接口签名：请求参数带 sign，由时间戳、随机数与密钥计算
- 聚类风控：把同 IP、同设备、同字体、同行为序列的请求聚成一簇打分
- 浏览器指纹检测：硬件特性、插件 ``window.navigator.plugins``、屏幕 ``window.screen`` 等
- canvas 指纹检测：渲染结果的像素差异

前端反调试
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- hook 按键事件，禁止 F12 与右键：``document.oncontextmenu``、``document.onkeydown``、``document.onkeyup``、``document.onkeypress``
- 循环 debugger：定时插入 ``debugger`` 语句，让 DevTools 停不下来
- 检测控制台打开后主动触发 OOM：写死循环占满内存，逼你关掉调试器

分类与判断
----------------------------------------
按发生在哪一层分：传输层（UA、Cookie、Referer）、应用层（签名、加密、频率限制）、客户端（指纹、反调试）。判据是"哪一层先报错"。
按是否硬拦截分：直接 403、返回假数据、静默降级（少给几页）。判据是"数据少了还是报错了"，后者更好对付，前者说明已被识别。
按破解成本分：改头即可、需还原 JS、需自动化真浏览器。判据是"能不能用 curl 打通一次完整取数"。
一句判据：同一请求在浏览器里正常、在 curl 里 403，问题在前端环境；两边都 403，问题在指纹或风控。

前置知识速查
----------------------------------------
- ``curl -A`` 换 UA、``-H`` 加头、``-b`` 带 Cookie，先排除头的问题
- 签名参数通常在 JS 里由 ``timestamp + nonce + 参数串`` 过一遍哈希或 AES 得到
- 无头浏览器要伪装：``navigator.webdriver`` 为 true 是最明显的破绽
- DevTools 里 Sources 面板可打断点，Network 面板可看请求的发起位置（Initiator）
- 事件监听会在 ``document.onkeydown`` 这类位置上留下钩子，可被覆盖或移除

环境准备
----------------------------------------
- 目标：自建靶场或明确授权的站点，占位 TARGET
- 工具：``curl``、浏览器 DevTools、``python3`` 加 ``requests`` 与 ``playwright``
- 调试：Chrome 的 Sources 面板与 Console，必要时用 ``--remote-debugging-port``
- 日志：把每次请求与响应码记进 RESULT_LOG，便于对比

第一步：用最小请求测出拦截层
----------------------------------------
::

    # 默认 UA 与浏览器 UA 各打一次，看状态码与内容长度
    curl -s -o /dev/null -w '%{http_code} %{size_download}\n' http://TARGET/list
    curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
      -A 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0 Safari/537.36' \
      http://TARGET/list

应看到：两次状态码不同或返回体长度差一个数量级。默认 UA 若拿到 403，说明只有 UA 检测；两者都是 200 但内容差异大，说明还缺 Cookie 或其他头。

第二步：补齐头与 Cookie
----------------------------------------
::

    # 从浏览器 Network 面板复制整条请求，逐项删减，找出必需项
    curl -s 'http://TARGET/api/items?page=1' \
      -H 'Accept: application/json' -H 'Referer: http://TARGET/list' \
      -H 'X-Requested-With: XMLHttpRequest' -b 'COOKIE'

应看到：补某一项后响应结构从 HTML 变成 JSON。逐项删回能定位到"哪一项是必需的"，这些必需项通常就是风控的输入。

第三步：定位签名参数
----------------------------------------
::

    # 在 Sources 里全局搜索关键词，先找参数名再找算法
    # Ctrl+Shift+F 搜 sign、token、nonce、encrypt

    # 找到后把函数体复制到 Node 或浏览器控制台里复算
    node -e "const s=require('./sign.js'); console.log(s('PARAM_STRING', 'NONCE', Date.now()))"

应看到：本地复算出的 sign 与抓包里的一致（时间戳要同窗口）。若一致，就能脱离浏览器批量构造请求；若只差几位，多半有隐藏的固定盐或字符顺序。

第四步：解开禁 F12 与右键
----------------------------------------
::

    // 控制台里先执行，覆盖掉站点占用的钩子
    document.oncontextmenu = null;
    document.onkeydown = null; document.onkeyup = null; document.onkeypress = null;
    window.addEventListener('keydown', e => e.stopPropagation(), true);

应看到：右键菜单与 F12 恢复。若 F12 仍无效，说明键盘事件被捕获阶段拦截，需要先禁用站点脚本或用独立的调试端口打开页面。

第五步：绕过循环 debugger 与控制台检测
----------------------------------------
::

    // 一：把 Function 构造器里的 debugger 抹掉，阻止动态插入
    const F = Function.prototype; const raw = F.constructor;
    Function.prototype.constructor = function (...a) { return raw.apply(this, a.map(x => String(x).replace(/debugger/g, ''))); };

    // 二：Deactivate breakpoints（Ctrl+F8）后再刷新，定时器就不会停住

    // 三：用独立 profile 加 --remote-debugging-port 调试，避免控制台检测读到 devtools 状态

应看到：页面刷新后不再自动停在 ``debugger`` 行，脚本可以继续单步。若页面直接白屏或疯狂涨内存，说明触发了 OOM 反制，先断网加载再调试。

第六步：用真浏览器补齐最后一层
----------------------------------------
::

    # playwright 起真内核，注入去掉 webdriver 标记的脚本
    python3 - <<'PY'
    from playwright.sync_api import sync_playwright
    with sync_playwright() as p:
        b = p.chromium.launch(headless=False)
        pg = b.new_page()
        pg.add_init_script("Object.defineProperty(navigator,'webdriver',{get:()=>undefined})")
        pg.goto("http://TARGET/list")
        print(pg.title())
        b.close()
    PY

应看到：页面正常渲染、数据能取到。此时再把渲染后的 HTML 或接口 JSON 落盘，速度换稳定性，是成本可接受的折中。

验证与判读
----------------------------------------
- 成功判据：同一份数据在脚本里与浏览器里完全一致，且连续请求 100 次不触发验证码
- 失败时先查三件事：头是否齐全且顺序合理、指纹是否与 UA 声明一致、请求频率是否超过阈值
- 只拿到部分数据：多半是聚类风控在打分降级，降低速率并更换出口再试
- 签名总对不上：先确认时间戳精度（秒还是毫秒）与参数排序规则

常见坑
----------------------------------------
- 现象：UA 改了仍被拦。原因：UA 与 JA3、头序、字体不一致，单改一项反而更像脚本。
- 现象：签名本地算得对，服务端仍拒绝。原因：请求体被压缩或字段顺序变了，签名覆盖的是原始字节。
- 现象：控制台一开就卡死。原因：站点检测到 devtools 打开后进入死循环，需先禁用 JS 再调试。
- 现象：playwright 也拿不到数据。原因：站点校验了 WebGL 渲染器或字体列表，无头环境仍是软件渲染。
- 现象：破解完签名又被封。原因：忽略了频率与行为序列，风控看的是整体模式而不是单个请求。

练习
----------------------------------------
1. 用 curl 与浏览器分别请求同一页面，列出一份"必需请求头"清单
2. 找到站点的一个签名参数，写出它的输入、算法与输出格式
3. 解开一个禁右键与禁 F12 的页面，说明你覆盖了哪些事件
4. 用 playwright 注入脚本去掉 ``navigator.webdriver``，验证检测是否失效
5. 组合题：目标同时有接口签名与 canvas 指纹检测，设计一套"能取数、频率可控、不易被聚类"的方案

小结
----------------------------------------
原理：反爬是在请求、环境、行为三个维度上找"不像人"的证据。
判据：浏览器通而脚本不通看环境，两边不通看指纹与风控，只拿到部分数据看频率。
动作：先补头，再还原签名，最后上真浏览器，逐层替换而不是一次全上。

参考链接
----------------------------------------
- `Playwright Python <https://playwright.dev/python/>`_
- `Chrome DevTools 文档 <https://developer.chrome.com/docs/devtools/>`_
- `MDN Navigator <https://developer.mozilla.org/en-US/docs/Web/API/Navigator>`_