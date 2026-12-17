Django 安全
========================================

本节导学
----------------------------------------
Django 默认把很多安全策略做对了：模板自动转义、CSRF 中间件、ORM 参数化、密码哈希。因此它的问题通常出在开发者主动绕开默认值的地方，以及配置项在生产环境没有收紧。
学完这一节，你能把一条请求从入口到响应的链路画出来，并在链上指出鉴权、参数化与转义分别在哪一步生效。
前置知识：HTTP 与中间件概念见 ``network/http``；SQL 注入与 XSS 的基本形态见 ``vuln`` 章节。
本页按"请求链 → 常见配置错误 → 分步复现 → 修复"组织，每一步都给可运行的代码与"应看到什么"。

框架请求链
----------------------------------------
一次 Django 请求的路径是固定的，安全判断就落在其中几个节点上。
- 入口：WSGI 与 ASGI 处理器接收请求，``SECURE_SSL_REDIRECT`` 与 ``ALLOWED_HOSTS`` 在这里生效
- 中间件：``SecurityMiddleware``、``SessionMiddleware``、``CsrfViewMiddleware`` 自上而下执行，顺序决定鉴权与 CSRF 是否真的起作用
- 路由解析：``urls.py`` 把路径映射到视图，路径里的 ``<int:pk>`` 一类转换器只做类型转换，不做权限判断
- 视图：业务逻辑所在，也是拼接 SQL、调用模板、读写文件的地方
- ORM 与模板：ORM 生成参数化 SQL，模板做 HTML 转义，两处默认安全，绕开才会出问题
- 响应：中间件逆序返回，``X_FRAME_OPTIONS`` 与内容类型嗅探防护在这里加头

判据：一个漏洞要么发生在"视图绕开了 ORM 与模板的默认行为"，要么发生在"配置项把某个默认安全值关掉了"。沿着这条链看代码，比逐个函数怀疑高效。

常见配置错误
----------------------------------------
按出现频率与影响排，以下六类几乎覆盖了实战中能遇到的大部分问题。
- ``DEBUG = True`` 上线：错误页输出设置、SQL、局部变量与源码路径，等于把内网结构交出去
- ``SECRET_KEY`` 硬编码在仓库里：泄露等同于会话与签名体系失守，可以伪造 session 与密码重置令牌
- ``ALLOWED_HOSTS = ['*']``：Host 头注入类问题重新出现，密码重置链接可被指向外部域名
- ``@csrf_exempt`` 乱用：只该用在有签名校验的回调接口上，用在表单接口等于关掉 CSRF 防护
- ``extra(where=[...])`` 与 ``raw()`` 里做字符串拼接：ORM 的参数化保护在这两个入口失效
- ``MEDIA_ROOT`` 放在可执行目录且 Web 服务器会解析脚本：上传即可执行

另有三个容易忽略的点：``SESSION_COOKIE_SECURE`` 与 ``CSRF_COOKIE_SECURE`` 未开、``X_FRAME_OPTIONS`` 未设、管理后台没有来源限制。

前置准备
----------------------------------------
- 起环境：``python -m venv venv``，``pip install django``，``django-admin startproject demo``
- 建模型：``python manage.py makemigrations`` 与 ``migrate``，塞两条测试数据
- 起服务：``python manage.py runserver 0.0.0.0:PORT``
- 检查项：``python manage.py check --deploy``，它会逐条列出 ``SECRET_KEY``、``DEBUG``、安全 Cookie、HSTS 等问题

第一步：复现 ORM 拼接导致的注入
----------------------------------------
``ORM`` 的过滤条件默认参数化，但 ``raw()`` 与 ``extra()`` 不做转义。
::

    # views.py
    def search(request):
        q = request.GET.get('q', '')
        rows = Post.objects.raw("SELECT * FROM blog_post WHERE title LIKE '%%%s%%'" % q)
        return render(request, 'list.html', {'rows': rows})

请求：``http://TARGET/search/?q=%25%27%20OR%201=1%20--%20``

应看到：返回全部文章而不是匹配结果。判读要点：把 ``q`` 换成 ``' AND 1=2 -- `` 时应返回空，两次结果不同即证明条件被带进了 SQL。正确写法是 ``raw("... WHERE title LIKE %s", [f"%{q}%"])``，让值走参数。

第二步：复现模板转义被关闭后的 XSS
----------------------------------------
::

    {# templates/list.html #}
    <div>{{ post.body }}</div>      {# 默认转义，安全 #}
    <div>{{ post.body|safe }}</div> {# 关闭转义，可注入 #}

请求：先提交一条内容为 ``<img src=x onerror=alert(1)>`` 的评论，再打开列表页。

应看到：第一行显示成文本，第二行弹出 alert。判读要点：``|safe``、``mark_safe``、``{% autoescape off %}`` 三处是仅有的关转义入口，审查时直接搜这三个关键字。需要输出 HTML 时用 ``format_html`` 与 ``escape``。

第三步：确认 DEBUG 页面泄露了什么
----------------------------------------
::

    # settings.py
    DEBUG = True
    ALLOWED_HOSTS = ['*']

触发方式：访问一个会抛异常的视图，例如把 ``int('x')`` 写在视图里。

应看到：黄色错误页列出异常栈、局部变量、``settings`` 里的数据库口令与 ``SECRET_KEY``、以及完整的 URL 配置。判读要点：同一份信息在 ``DEBUG=False`` 时只会返回 500 与一句通用提示，这就是必须关掉它的原因。

第四步：复现 CSRF 防护被关掉的后果
----------------------------------------
::

    # views.py
    @csrf_exempt
    def change_email(request):
        if request.method == 'POST':
            request.user.email = request.POST['email']
            request.user.save()
        return HttpResponse('ok')

伪造页面放在 ``http://example.com/csrf.html``：
::

    <form action="http://TARGET/change-email/" method="POST">
      <input name="email" value="attacker@example.com">
    </form>
    <script>document.forms[0].submit()</script>

应看到：受害者登录状态下访问伪造页，邮箱被改掉。判读要点：没有 ``@csrf_exempt`` 时同一请求返回 403，因为中间件拿不到 ``csrfmiddlewaretoken``。

第五步：复现下载接口的路径穿越
----------------------------------------
::

    def download(request):
        name = request.GET.get('name')
        path = os.path.join(settings.MEDIA_ROOT, name)
        return FileResponse(open(path, 'rb'))

请求：``http://TARGET/download/?name=../../../../etc/passwd``

应看到：返回 ``/etc/passwd`` 的内容。判读要点：``os.path.join`` 遇到绝对路径会丢弃前缀，遇到 ``..`` 也不会拦截；必须用 ``safe_join`` 或 ``Path.resolve()`` 判断结果是否仍在基目录内。

修复
----------------------------------------
按"配置一次收紧、代码逐处改"两条线推进。
- 配置：``DEBUG=False``、``ALLOWED_HOSTS`` 显式列举、``SECRET_KEY`` 从环境变量读、``manage.py check --deploy`` 无告警
- Cookie 与传输：``SESSION_COOKIE_SECURE``、``CSRF_COOKIE_SECURE``、``SECURE_SSL_REDIRECT``、``SECURE_HSTS_SECONDS``、``SECURE_CONTENT_TYPE_NOSNIFF`` 全开
- 点击劫持：``X_FRAME_OPTIONS = 'DENY'``，后台再加来源 IP 限制与多因素认证
- SQL：值一律走参数，表名与列名限制在代码内的枚举集合里，排序参数做白名单映射
- 模板：禁用 ``|safe``，需要富文本时先用白名单清洗再交给模板
- 文件：``safe_join`` 加 ``Path.resolve`` 双重判断，``MEDIA_ROOT`` 与代码目录分离，Web 服务器对该目录禁止解析脚本
- 数据权限：数据库账号只给业务库的表级权限，不给建库与提权能力

参考链接
----------------------------------------
- `Django: 安全性主题 <https://docs.djangoproject.com/en/stable/topics/security/>`_
- `Django: 部署检查清单 <https://docs.djangoproject.com/en/stable/howto/deployment/checklist/>`_
- `Django: 查询集 API <https://docs.djangoproject.com/en/stable/ref/models/querysets/>`_
- `OWASP: SQL 注入防护速查 <https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html>`_