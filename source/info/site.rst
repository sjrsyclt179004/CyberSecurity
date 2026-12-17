站点情报：指纹、敏感文件与目录
========================================

本节导学
----------------------------------------
学完这一节，你能在十分钟内给一个站点做完基础画像：跑什么语言、什么中间件、有没有 WAF、有没有泄露的备份与配置文件、目录命名规律是什么，并把结果写成可用于下一步的清单。
前置知识：HTTP 请求与响应头（见 ``network/http``）、目录爆破与字典（见 ``port`` 与后续工具章）。
工作中的位置：拿到域名之后的第一层"看页面"。这一层的产出决定后面是走漏洞验证、走接口越权，还是走凭据与配置泄露。

能获取什么情报
----------------------------------------
- 技术栈：语言（PHP/Java/Python/Node）、框架（Spring、Django、Laravel）、前端框架（Vue、React）。
- 中间件与容器：Nginx、Apache、IIS、Tomcat、WebLogic 及其版本。
- 防护：是否有 WAF、哪一类（云 WAF、硬件、开源），拦截页长什么样。
- 敏感文件：``robots.txt``、``sitemap.xml``、``crossdomain.xml``、``.git``、``.svn``、``.env``、备份包、编辑器临时文件。
- 目录结构：后台路径、上传目录、接口前缀、静态资源目录。
- 命名规律：目录名、文件名、参数名的风格，用于推测未公开路径。
- 操作系统特征：路径大小写是否敏感、报错里的路径分隔符。

工具与命令
----------------------------------------
- 单请求画像：``curl -I``、``curl -s | head``、``httpx -sc -title -tech-detect``。
- 指纹：``whatweb``、``wappalyzer`` 类浏览器插件、favicon 哈希反查。
- 敏感文件：手工 ``curl`` 一批固定路径，用状态码与响应体大小判断。
- 目录与接口：``ffuf``、``feroxbuster``，配 ``WORDLIST`` 与 ``THREADS``。
- WAF 识别：``wafw00f``，以及发送无害 payload 观察拦截特征。
- 前端产物：``grep`` 提取 JS 里的接口路径；本文示例域名统一用 ``example.com``，命令里换成 TARGET。

分步实操
----------------------------------------
第一步：看响应头与首页特征
::

    curl -sI 'https://TARGET/' | egrep -i 'server|x-powered-by|set-cookie|via|x-'
    whatweb -a 3 'https://TARGET/' 
    httpx -u 'https://TARGET/' -sc -title -tech-detect -web-server -silent

应看到：``Server: nginx``、``X-Powered-By: PHP/7.4``、``Set-Cookie: PHPSESSID=...`` 这类组合，三者交叉就能确定"nginx + PHP"。若 ``Server`` 被改写为空或 ``Via`` 指向云厂商，说明前面有代理或 CDN，指纹要看后端泄露而不是头。

第二步：扫固定敏感路径
::

    for p in robots.txt sitemap.xml crossdomain.xml .git/config .svn/entries .env \
             .DS_Store backup.zip www.zip www.tar.gz index.php.bak; do
      printf '%-20s %s\n' "$p" "$(curl -s -o /dev/null -w '%{http_code} %{size_download}' "https://TARGET/$p")"
    done

应看到：``200`` 且大小非零的条目要立刻手工看内容。``.git/config`` 可读就意味着源码可还原；``.env`` 可读常直接给出数据库口令与密钥；``backup.zip`` 往往是整站源码。``403`` 说明文件存在但被拒，也是线索；``404`` 且大小与首页一致说明做了软 404，需要换成响应体特征判断。

第三步：判断语言与中间件
::

    curl -s 'https://TARGET/' | grep -Eo '(href|src)="[^"]+\.(php|jsp|do|action|aspx)' | head
    curl -s 'https://TARGET/nonexist-12345' | head -n 20
    curl -s -o /dev/null -w '%{http_code}\n' 'https://TARGET/INDEX.PHP'

应看到：后缀给出语言；报错页里带 ``java.lang.*`` 与 ``Tomcat`` 版本说明是 Java 栈；``INDEX.PHP`` 与 ``index.php`` 都返回 200 说明大小写不敏感，通常是 Windows + IIS，反之是 Linux。

第四步：从静态资源与路径推框架
::

    curl -s 'https://TARGET/' | grep -Eo '/static/[^"]+' | sort -u | head
    curl -s 'https://TARGET/static/js/app.js' | grep -Eo '"(/api|/v[0-9])/[a-zA-Z0-9_/-]+"' | sort -u | head

应看到：``/static/admin/``、``/static/rest_framework/`` 这类路径直接暴露 Django；``_next/static`` 暴露 Next.js；JS 里能提取出接口前缀（``/api/v1``、``/gw``），这是后面测接口越权的入口清单。

第五步：确认 WAF
::

    wafw00f 'https://TARGET/'
    curl -s -o /dev/null -w '%{http_code}\n' 'https://TARGET/?id=1%27%20and%201=1--'
    curl -s -o /dev/null -w '%{http_code}\n' 'https://TARGET/?id=1'

应看到：正常请求 200，带 payload 的请求返回 403 或跳转到拦截页，说明有 WAF 且规则命中了。这一步只用最无害的判别串，目的是确认"有没有"，不是开始绕。

第六步：目录与后台发现
::

    ffuf -u 'https://TARGET/FUZZ' -w WORDLIST -t THREADS -rate RATE \
      -mc 200,204,301,302,403 -fc 404 -o RESULT_LOG
    # 顺带看常见的后台与接口前缀
    ffuf -u 'https://TARGET/FUZZ' -w WORDLIST -t THREADS -mc all -fs 0 | grep -iE 'admin|manage|api|upload'

应看到：一批 200/302 的路径，其中 ``admin``、``manage``、``api``、``upload`` 类最值得先看。用 ``-fs`` 过滤掉固定大小可以快速剔除软 404 的噪声。

第七步：总结命名规律并推测
----------------------------------------
把已发现的路径按"模块—动作"拆开，例如 ``/order/list``、``/order/detail``、``/user/profile``：模块名与动作名各成词表，再组合成新路径做低频验证。
::

    # 用已发现的词根组合，控制速率避免触发封禁
    printf '%s\n' {order,user,pay,sys}/{list,detail,export,edit} > combos.txt
    ffuf -u 'https://TARGET/FUZZ' -w combos.txt -t 5 -rate 5 -mc 200,302

应看到：一批未出现在导航里的页面。判据是"页面能打开且需要登录"——这类页面往往鉴权比主流程松，是越权的首选目标。

判读：每条情报推出什么
----------------------------------------
- 语言与框架：决定漏洞类型偏好（Java 看反序列化与组件 CVE，PHP 看文件包含与上传，Node 看原型链）。
- 中间件版本：决定是否有已知管理口与默认页面。
- WAF 存在：决定后续所有 payload 的编码与速率策略，先降特征再谈绕过。
- ``.git``/``.env``/备份包：直接给源码与凭据，是最高价值的单点发现。
- 目录与命名规律：把"看到一个页面"变成"能推测一片页面"。
- 软 404 与大小写敏感：决定扫描结果的可信度，判错会得到一堆假阳性。

常见坑
----------------------------------------
- 现象：所有路径都返回 200。原因：软 404，必须用响应体大小或关键字过滤，不能只看状态码。
- 现象：``.git/config`` 返回 200 但内容是首页。原因：SPA 把所有路径回退到 ``index.html``，要看 ``Content-Type``。
- 现象：``whatweb`` 报了一堆技术栈。原因：正则误判，用响应头与 Cookie 名字交叉验证，只保留有两条以上证据的。
- 现象：一开扫就被封。原因：速率过高触发 WAF 或 IP 封禁，降到 ``-rate`` 个位数并换 UA。
- 现象：大小写判断错。原因：只测了一个文件，换成实际存在的动态页面再测一次。

练习
----------------------------------------
1. 对一个站点完成"语言 + 中间件 + 前端框架"三项判定，每项给出两条证据。
2. 批量测十个敏感路径，把 403 与 404 分开记录，并解释 403 的价值。
3. 判断目标是否存在 WAF，写出你的判别请求与响应差异。
4. 从 JS 产物里提取接口前缀，列出至少五条接口路径。
5. 组合题：目标有 WAF、软 404 且为 SPA，设计一套仍能稳定发现目录的扫描参数，并说明如何验证结果可信。

小结
----------------------------------------
原理：站点画像是把响应头、静态资源、固定路径三类弱信号叠加成强结论。
判据：每一项技术栈至少两条独立证据；每个 200 都要看内容而不是只看状态码。
动作：先看头与首页，再扫固定路径，最后用命名规律外推并低频验证。

参考链接
----------------------------------------
- `OWASP WSTG 配置与部署测试 <https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/>`_
- `RFC 9309: Robots 协议 <https://www.rfc-editor.org/rfc/rfc9309.html>`_
- `ffuf 文档 <https://github.com/ffuf/ffuf>`_
- `NIST SP 800-115 安全测试技术指南 <https://csrc.nist.gov/pubs/sp/800/115/final>`_