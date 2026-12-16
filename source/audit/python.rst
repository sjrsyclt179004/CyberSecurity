Python 审计
========================================

框架入口
----------------------------------------
- Django：``urls.py`` 的 ``path`` / ``re_path`` 映射到 ``views``，输入来自 ``request.GET`` 与 ``request.POST``
- Django 的 ``MIDDLEWARE`` 顺序决定鉴权、CSRF、Session 的生效位置
- Flask：``@app.route`` 装饰器与 ``request.args`` / ``request.form`` / ``request.json``
- FastAPI：``@app.get`` 等装饰器，参数由 Pydantic 模型校验，注意 ``Query``、``Path``、``Body`` 的默认值
- 通用：``sys.argv``、环境变量、队列消息、定时任务参数同样是输入

危险模式
----------------------------------------
代码执行
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- ``eval`` / ``exec`` / ``compile`` 的参数可控，包括 ``eval(input())`` 这类看似受限的写法
- ``__import__`` 与 ``importlib`` 的动态导入，模块名可控即可加载任意模块
- 反序列化：``pickle.loads``、``jsonpickle``、``dill``、``joblib.load`` 均可执行代码
- ``yaml.load`` 未指定 ``Loader`` 时可构造 ``!!python/object/apply`` 载荷，应使用 ``safe_load``

命令执行
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- ``os.system``、``os.popen``、``subprocess`` 系列的 ``shell=True``
- ``subprocess`` 使用列表参数且 ``shell=False`` 时相对安全，但仍需注意参数注入到被调程序的选项
- ``commands``\ （Python 2）与 ``pty.spawn``、``asyncio.create_subprocess_shell``
- ``os.execv`` 一类替换当前进程的调用，常用于落地后的持久化脚本

文件与路径
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- ``open`` 的路径来自用户，配合 ``../`` 即任意文件读写
- ``os.path.join`` 在第二个参数为绝对路径时会丢弃前缀，是常见误区
- ``send_file`` / ``FileResponse`` / ``StaticFiles`` 的路径拼接
- ``zipfile.extractall`` 与 ``tarfile.extractall`` 的成员名可控导致目录穿越，后者在旧版本无过滤

模板渲染
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- ``render_template_string`` 与 ``Template(user_input).render()`` 即服务端模板注入
- Jinja2 沙箱逃逸常借助 ``__class__`` / ``__globals__`` / ``__subclasses__``
- Django 模板默认转义，但 ``|safe``、``mark_safe``、``autoescape off`` 会关闭转义
- 静态渲染到前端再由 JS 拼接，属于客户端模板注入的另一类问题

ORM 与原生 SQL
----------------------------------------
- ``cursor.execute`` 的字符串拼接是最直接的注入点
- Django ``extra`` / ``raw`` / ``RawSQL``，以及 ``order_by`` 参数可控时的注入
- SQLAlchemy 的 ``text()`` 拼接、``.format()`` 构造语句
- 查询条件里的字段名与排序方向通常无法参数化，必须白名单校验
- 注意 ``__in`` 查询传入列表时的类型与长度限制

依赖与配置
----------------------------------------
- 依赖清单：``requirements.txt``、``poetry.lock``、``Pipfile.lock``，用 ``pip-audit`` 或 ``safety`` 比对已知漏洞
- 调试配置：``DEBUG=True`` 会暴露堆栈、源码与配置；``SECRET_KEY`` 硬编码会影响会话与签名
- ``ALLOWED_HOSTS`` 为空时的 Host 头问题，``CORS`` 配置过于宽松
- 密钥扫描：检查仓库中的 ``.env``、云厂商 AK/SK、数据库口令

审计清单
----------------------------------------
- 列出所有路由与视图函数，标注是否需要认证
- 搜索危险调用：eval/exec/pickle/yaml.load/subprocess/os.system
- 检查每个输入点到 Sink 之间是否有校验，校验是否可绕过
- 检查模板渲染与字符串格式化（``.format``、``%``、f-string）的拼接内容
- 检查文件上传的保存路径、文件名处理、可访问性
- 检查依赖版本与调试开关
- 对 Web 框架核对中间件与装饰器的鉴权覆盖范围

快速定位命令
----------------------------------------

::

    grep -rn "eval(\|exec(\|pickle.loads\|yaml.load\|shell=True" --include=*.py .
    grep -rn "cursor.execute\|\.raw(\|\.extra(" --include=*.py .
    pip-audit -r requirements.txt

参考链接
----------------------------------------
- `OWASP Top 10 <https://owasp.org/www-project-top-ten/>`_
- `Python Security Best Practices <https://python.readthedocs.io/en/stable/library/security_warnings.html>`_
- `Bandit <https://bandit.readthedocs.io/en/latest/>`_
