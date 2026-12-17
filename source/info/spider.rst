爬虫与自动化采集
========================================

本节导学
----------------------------------------
学完这一节，你能把手工点击变成可重复的采集流程：定义种子、控制速率、去重、抽取接口与新域名，并能在不压垮目标的前提下交付一份可用的 URL 与接口清单。
前置知识：HTTP 请求与响应（见 ``network/http``）、站点与目录发现（见 ``site``）、搜索引擎被动收集（见 ``searchEngine``）。
工作中的位置：手工能看五十个页面，采集能看五十万个。它的价值是覆盖面与一致性，风险是并发失控带来的副作用。

能获取什么情报
----------------------------------------
- URL 全集：带参数的入口、分页、导出、下载、回调，很多页面导航里根本不出现。
- 接口清单：前端调的 XHR/fetch，含方法、参数名、鉴权头。
- 新资产：页面里出现的其它域名、内网地址、第三方服务地址、云存储桶。
- 结构规律：目录命名、参数命名、版本前缀（``/api/v1``、``/v2``）与灰度标识。
- 内容面：文档、导出文件、错误页、调试信息。
- 变化面：新上线页面与新增接口，用于持续监测。

工具与命令
----------------------------------------
- 传统爬虫：``scrapy``、``katana``、``gospider``、``hakrawler``，适合结构化与批量。
- 无头浏览器：``playwright``、``puppeteer``，适合强依赖 JS 渲染的站点。
- 接口提取：开发者工具的 XHR 面板、``grep`` 抽取 JS 里的路径。
- URL 归一与去重：自写脚本，或 ``uro``、``anew`` 这类小工具。
- 存活与指纹：``httpx`` 批量探活并打标题；示例域名统一用 ``example.com``，命令里换成 TARGET。

分步实操
----------------------------------------
第一步：定种子与控制面
::

    # 种子来源：站点地图、导航、历史 URL 库、搜索引擎结果、前端路由表
    cat sitemap.xml > /dev/null 2>&1 || curl -s 'https://TARGET/sitemap.xml' -o sitemap.xml
    printf 'https://TARGET/\n' > seeds.txt
    # 采集必须限速：单域 1 并发、间隔 1 秒
    scrapy crawl site -s CONCURRENT_REQUESTS_PER_DOMAIN=1 -s DOWNLOAD_DELAY=1 \
      -s AUTOTHROTTLE_ENABLED=True -s ROBOTSTXT_OBEY=True

应看到：日志里请求间隔稳定在 1 秒以上，单域并发为 1。若目标返回 429 或响应时间陡增，是速率过高的直接证据，先降速再继续。

第二步：规范化与去重
::

    # 去掉锚点、排序查询参数、统一小写主机名后再去重
    python3 - <<'EOF'
    import sys, urllib.parse
    seen = set()
    for line in sys.stdin:
        u = urllib.parse.urlsplit(line.strip())
        q = sorted(urllib.parse.parse_qsl(u.query))
        key = (u.scheme, u.netloc.lower(), u.path, tuple(q))
        if key not in seen:
            seen.add(key)
            print(urllib.parse.urlunsplit((u.scheme, u.netloc.lower(), u.path,
                  urllib.parse.urlencode(q), '')))
    EOF

应看到：输出行数小于输入行数，且同一页面带不同 ``utm_`` 参数的多个副本被合并。判据是"同一资源只出现一次"，否则统计出的规模全是虚高。

第三步：抽取接口与路径
::

    # 从 JS 产物里抓接口前缀
    grep -oE '"(/(api|gw|v[0-9])/[a-zA-Z0-9_/?=&.-]+)"' app.js | sort -u > endpoints.txt
    # 从页面里抓所有同源链接
    katana -u 'https://TARGET/' -d 3 -jc -silent | tee urls.txt | wc -l
    httpx -l urls.txt -sc -title -tech-detect -silent > alive.txt

应看到：``endpoints.txt`` 里是一串可直连的接口路径；``alive.txt`` 里是"URL + 状态码 + 标题"。判据是接口路径能在浏览器开发者工具的 XHR 面板里被复现，否则可能只是字符串常量。

第四步：JS 渲染页面
::

    from playwright.sync_api import sync_playwright

    with sync_playwright() as p:
        b = p.chromium.launch(headless=True)
        page = b.new_page()
        page.route("**/*", lambda r: r.abort() if r.request.resource_type in
                   ("image", "font", "media") else r.continue_())
        page.goto("https://TARGET/list", wait_until="networkidle")
        for row in page.query_selector_all("table tbody tr"):
            print(row.inner_text())

应看到：表格内容被打印出来，而图片与字体请求被拦截，渲染开销明显下降。判据是 ``networkidle`` 之后数据已到位——若仍然为空，说明数据由后续轮询加载，需要等待具体选择器而不是固定睡眠。

第五步：补全接口的调用细节
::

    # 记录方法、参数名、鉴权头，形成接口台账
    # 浏览器里复制请求为 curl，再统一整理成表
    curl -s -X POST 'https://TARGET/api/v1/orders' \
      -H 'Content-Type: application/json' -H 'Authorization: Bearer TOKEN' \
      -d '{"page":1,"size":20}' | head -c 300

应看到：接口返回 JSON 且分页参数生效。把这类请求逐条记成"方法 + 路径 + 必填参数 + 鉴权方式"四列，这份台账就是后续测越权与逻辑缺陷的输入。

第六步：观察对目标的影响
::

    # 采集期间同时看自己的请求量与错误率
    sort alive.txt | uniq -c | sort -rn | head
    grep -c ' 429 ' alive.txt

应看到：某些 URL 被重复请求多次，或出现 429/503。判据是"错误率随并发上升"，此时必须降速而不是加代理——加代理只把压力换了个来源，不减少总量。

判读：每条情报推出什么
----------------------------------------
- URL 全集与参数：决定后续测试面，带参数的入口优先于纯静态页。
- 接口台账：直接给出越权与逻辑缺陷的候选，尤其是带 ``id``、``user``、``org`` 参数的接口。
- 新域名与第三方地址：扩线与云资源发现，注意区分自有与外包。
- 命名规律：模块与动作词表，用于推测未公开路径。
- 错误页与调试信息：框架、版本、绝对路径。
- 变化面：新上线页面往往鉴权最松，是持续监测的重点。

常见坑
----------------------------------------
- 现象：抓到的 URL 里九成是日历与分页。原因：没做归一与优先级，先按路径模式聚类再人工挑。
- 现象：接口列表里有路径但请求 404。原因：抽取到的是字符串常量或旧版本前缀，用实际请求验证。
- 现象：无头浏览器内存暴涨。原因：没有拦截图片字体、没有复用上下文，加 ``route`` 拦截并限制并发。
- 现象：目标开始返回 403。原因：自动化特征明显（缺 ``Accept-Language``、UA 固定），补齐请求头并降速。
- 现象：采集结果里混入大量外部域名。原因：没限制同源，应按 host 白名单过滤后再入库。

练习
----------------------------------------
1. 用三行命令采集一个站点的 URL，并完成规范化去重，报告去重前后行数。
2. 从一个 JS 产物里提取五条接口路径，并验证其中两条可直连。
3. 用无头浏览器渲染一个 JS 站点，抓出表格数据，说明你等待的选择器与原因。
4. 观察一次采集的 429 比例，写出你的限速参数与调整依据。
5. 组合题：目标有反爬、软 404 且为 SPA，设计一套采集方案（种子、速率、渲染、去重、验证），并写出验收标准。

小结
----------------------------------------
原理：采集把手工浏览变成可统计的流程，价值在覆盖与一致，风险在并发与副作用。
判据：限速生效、去重有效、结果可被第二条路径验证。
动作：先定种子与速率，再归一入库抽接口，最后按影响面调参。

参考链接
----------------------------------------
- `Scrapy 文档 <https://docs.scrapy.org/en/latest/>`_
- `Playwright 文档 <https://playwright.dev/>`_
- `RFC 9309: Robots 协议 <https://www.rfc-editor.org/rfc/rfc9309.html>`_
- `OWASP WSTG 信息收集（爬取与枚举） <https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/>`_