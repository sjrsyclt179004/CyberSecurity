Django 安全
========================================

Django 默认把很多安全策略做对了：模板自动转义、CSRF 中间件、ORM 参数化、密码哈希。因此它的问题通常出在开发者主动绕开默认值的地方，以及配置项在生产环境没有收紧。

ORM 与原生 SQL 边界
----------------------------------------
- ORM 过滤条件默认参数化，``filter(name=x)`` 是安全的；``extra(where=[...])`` 与 ``raw()`` 里的字符串拼接则是注入口。
- ``RawSQL`` 与 ``cursor.execute`` 同样不做转义，只有占位符由驱动负责传参。
- 危险模式是 f-string 或百分号拼接进 SQL；正确做法是让值走参数，把表名与列名限制在代码内的枚举集合中。
- 排序参数、模糊搜索、动态字段名是最常被忽略的三处注入点，因为它们的值无法用占位符表达。

模板与转义
----------------------------------------
- ``{{ value }}`` 默认 HTML 转义；``|safe``、``mark_safe`` 与 ``{% autoescape off %}`` 会关闭转义，可控内容进入这几处即形成 XSS。
- 需要输出 HTML 片段时优先用 ``format_html`` 与 ``escape``，不要手写字符串拼接。
- Django 模板语法不允许任意属性穿越调用，SSTI 面很小；但当代码把用户输入当作模板源码交给 ``Template`` 编译时，仍可读出配置与对象属性。

CSRF
----------------------------------------
- 中间件默认启用，表单需带 ``{% csrf_token %}``，AJAX 需带 ``X-CSRFToken`` 头。
- ``@csrf_exempt`` 会直接关掉校验，只应在确有签名校验的回调接口上使用，并在代码里写明理由。
- ``CSRF_COOKIE_HTTPONLY`` 与 ``SameSite`` 要配合：前者为真时前端读不到 Cookie，需要改为从 DOM 或接口取 token。
- ``CSRF_TRUSTED_ORIGINS`` 只填必要域名，用通配会削弱防护。

调试与主机校验
----------------------------------------
- ``DEBUG=True`` 时错误页会输出设置、SQL、局部变量与源码路径，等价于把内网结构交给对方。
- ``ALLOWED_HOSTS`` 为空时 Django 只放行 localhost；配置过宽会让 Host 头注入类问题重新出现。
- 上线前跑 ``manage.py check --deploy``，它会逐条列出 ``SECRET_KEY``、``DEBUG``、安全 Cookie、HSTS 等问题。

上传与静态文件
----------------------------------------
- ``FileField`` 默认不校验内容，类型与大小要在表单层限制，扩展名白名单比黑名单可靠。
- ``MEDIA_ROOT`` 不要放在可执行目录，Web 服务器对该目录应只读并禁止解析脚本。
- 拼接下载路径先用 ``safe_join`` 或 ``Path.resolve`` 再判断是否位于基目录内，防止路径穿越。

配置加固清单
----------------------------------------
- ``SECRET_KEY`` 从环境变量读取；它泄露等同于会话与签名体系失守。
- ``DEBUG=False``，``ALLOWED_HOSTS`` 显式列举，异常时不要回退到宽松配置。
- 打开 ``SESSION_COOKIE_SECURE``、``CSRF_COOKIE_SECURE``、``SECURE_SSL_REDIRECT``、``SECURE_HSTS_SECONDS``、``SECURE_CONTENT_TYPE_NOSNIFF``。
- ``X_FRAME_OPTIONS`` 设为 ``DENY``，管理后台额外限制来源 IP 并启用多因素认证。
- 数据库账号按最小权限授予，只给业务库的表级权限，不给建库与提权能力。

参考链接
----------------------------------------
- `Django security topics <https://docs.djangoproject.com/en/stable/topics/security/>`_
- `OWASP CSRF Prevention Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html>`_
- `OWASP SQL Injection Prevention Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html>`_
