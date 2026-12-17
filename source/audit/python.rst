Python 审计
========================================

本节导学
----------------------------------------
- 学完能在一个 Python Web 项目里清点路由与鉴权覆盖、定位危险调用，并复现一次服务端模板注入。
- 需要的前置知识：Flask/Django 的路由与请求对象、``pickle`` 与 ``yaml`` 的基本行为、``pip`` 依赖管理。
- 在真实工作中的位置：Python 后端的高危面集中在序列化、模板、命令执行、路径拼接四处。审计的第一产出是"输入点到 Sink 的可达路径"。
- 本节讲 Python 特有的 Sink 与验证；JS 版见 ``audit/js``，自动化接入见 ``audit/automation``。

原理
----------------------------------------
Python 的危险在于"便利函数默认不安全"：``pickle.loads`` 为了还原对象会执行代码，``yaml.load`` 为了还原类型会构造任意对象，``render_template_string`` 为了灵活性会把字符串当模板编译。这些都不是漏洞，是设计语义；漏洞在于把用户输入交给了它们。

生活化类比：单位里有一台万能复印机，你把任何原件放进去它都能复制，包括写着"请把保险柜钥匙交给他"的原件。复印机没有判断力，只负责忠实执行。Python 的序列化与模板就是这台复印机。

因果链：输入进入 ``request.args`` 或 ``request.json`` → 被传给危险函数 → 危险函数按语义执行（反序列化即执行、模板即编译）→ 得到代码执行或文件读写。判据始终是"这个参数能不能由外部控制"，而不是"这个函数危不危险"。

框架入口
----------------------------------------
- Django：``urls.py`` 的 ``path`` 与 ``re_path`` 映射到 ``views``，输入来自 ``request.GET`` 与 ``request.POST``；``MIDDLEWARE`` 顺序决定鉴权、CSRF、Session 的生效位置。
- Flask：``@app.route`` 装饰器与 ``request.args``、``request.form``、``request.json`` 三个输入源。
- FastAPI：``@app.get`` 等装饰器，参数由 Pydantic 模型校验，注意 ``Query``、``Path``、``Body`` 的默认值。
- 通用输入源：``sys.argv``、环境变量、队列消息、定时任务参数。

Sink 一：代码执行
----------------------------------------
- ``eval``、``exec``、``compile`` 的参数可控，包括 ``eval(input())`` 这类看似受限的写法。
- ``__import__`` 与 ``importlib`` 的动态导入，模块名可控即可加载任意模块。
- 反序列化：``pickle.loads``、``jsonpickle``、``dill``、``joblib.load`` 均可执行代码。
- ``yaml.load`` 未指定 ``Loader`` 时可构造 ``!!python/object/apply`` 载荷，应使用 ``safe_load``。

Sink 二：命令执行
----------------------------------------
- ``os.system``、``os.popen``、``subprocess`` 系列的 ``shell=True``。
- ``subprocess`` 用列表参数且 ``shell=False`` 时相对安全，但仍要注意参数注入到被调程序的选项。
- ``pty.spawn`` 与 ``asyncio.create_subprocess_shell`` 同样走 shell。
- ``os.execv`` 一类替换当前进程的调用，常用于落地后的持久化脚本。

Sink 三：文件与路径
----------------------------------------
- ``open`` 的路径来自用户，配合 ``../`` 即任意文件读写。
- ``os.path.join`` 在第二个参数为绝对路径时会丢弃前缀，是常见误区。
- ``send_file``、``FileResponse``、``StaticFiles`` 的路径拼接。
- ``zipfile.extractall`` 与 ``tarfile.extractall`` 的成员名可控导致目录穿越，后者在旧版本无过滤。

Sink 四：模板渲染
----------------------------------------
- ``render_template_string`` 与 ``Template(user_input).render()`` 即服务端模板注入。
- Jinja2 沙箱逃逸常借助 ``__class__``、``__globals__``、``__subclasses__``。
- Django 模板默认转义，但 ``|safe``、``mark_safe``、``autoescape off`` 会关闭转义。
- 静态渲染到前端再由 JS 拼接，属于客户端模板注入的另一类问题。

Sink 五：ORM 与原生 SQL
----------------------------------------
- ``cursor.execute`` 的字符串拼接是最直接的注入点。
- Django ``extra``、``raw``、``RawSQL``，以及 ``order_by`` 参数可控时的注入。
- SQLAlchemy 的 ``text()`` 拼接、``.format()`` 构造语句。
- 查询条件里的字段名与排序方向通常无法参数化，必须白名单校验。
- 注意 ``__in`` 查询传入列表时的类型与长度限制。

依赖与配置
----------------------------------------
- 清单：``requirements.txt``、``poetry.lock``、``Pipfile.lock``，用 ``pip-audit`` 或 ``safety`` 比对已知漏洞。
- 调试配置：``DEBUG=True`` 会暴露堆栈、源码与配置；``SECRET_KEY`` 硬编码会影响会话与签名。
- ``ALLOWED_HOSTS`` 为空时的 Host 头问题，``CORS`` 配置过于宽松。
- 密钥扫描：检查仓库中的 ``.env``、云厂商 AK/SK、数据库口令。

分类与判断
----------------------------------------
- 按"执行位置"分：请求链路（视图、中间件）、后台任务（Celery、定时任务）、启动与运维脚本。判据是"这条路径能不能被外部触发"。
- 按"危险级别"分：直接代码执行（pickle、eval、模板注入）、命令执行（``shell=True``）、任意文件读写、SQL 注入。前两类可直接接管服务器。

前置知识速查
----------------------------------------
- ``request.args``\ （查询串）与 ``request.form``\ （表单）是不同来源，鉴权常只校验其中一个。
- ``pickle.loads`` 一旦反序列化就执行，不存在"安全载荷"这回事。
- ``yaml.safe_load`` 与 ``yaml.load(..., Loader=SafeLoader)`` 等价，其余写法都可能构造对象。

环境准备
----------------------------------------
- 一个含危险调用的示例项目 ``REPO``，Python 3.10 以上。
- 一个最小 Flask 应用用于复现模板注入，监听 PORT。

::

    mkdir -p REPO && cd REPO
    python -m venv .venv && (source .venv/bin/activate 2>/dev/null || .venv/Scripts/activate)
    pip install -q flask pyyaml pip-audit bandit && python -c "import flask,yaml;print(flask.__version__, yaml.__version__)"

应看到：Flask 与 PyYAML 的版本号。
怎么判读：PyYAML 的版本直接决定后面能否复现 ``yaml.load`` 的对象构造——5.1 之前的默认 ``Loader`` 不安全。

分步实操
----------------------------------------
第一步：清点路由与鉴权覆盖
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：列出所有路由并标注是否要求登录，找出"忘了加装饰器"的接口。

::

    rg -n "@app\.(route|get|post)|@login_required|@requires_auth|@jwt_required" --glob "*.py" .
    rg -n "path\(|re_path\(" --glob "urls.py" .
    rg -n "MIDDLEWARE|LOGIN_REQUIRED" --glob "settings.py" .

应看到：路由清单与鉴权装饰器的分布，能一眼看出哪个路由没有对应装饰器。
怎么判读：Flask 的鉴权常以装饰器写在函数上方，漏写即未授权访问；Django 要看 ``MIDDLEWARE`` 里的认证中间件与 ``LOGIN_REQUIRED`` 默认值。把"无鉴权路由"列成清单，下一步优先读它们的参数。

第二步：按 Sink 清单扫描
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：一次扫出危险调用，并用 SAST 工具做交叉验证。

::

    rg -n "eval\(|exec\(|pickle\.loads|yaml\.load|shell=True|os\.system|render_template_string" --glob "*.py" .
    rg -n "cursor\.execute|\.raw\(|\.extra\(|\.format\(" --glob "*.py" .
    bandit -r . -f json 2>/dev/null | jq '.results | length'

应看到：命中清单、``bandit`` 的问题数量、``pip-audit`` 的漏洞组件列表。
怎么判读：``bandit`` 是入口不是结论，它按模式报警，会把测试代码也算进去。人工要回答的是"参数从哪来、能不能控"。命中 ``yaml.load`` 但没有传 ``Loader`` 的，直接可判高危；``pip-audit`` 结果要结合可达性排序。

第三步：复现服务端模板注入
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：写一个把查询参数直接拼进模板的最小应用，验证表达式能否执行。

::

    cat > app.py <<'EOF'
    from flask import Flask, request, render_template_string
    app = Flask(__name__)
    @app.route('/hello')
    def hello():
        return render_template_string("Hello " + request.args.get('name', 'guest'))
    app.run(host='127.0.0.1', port=PORT)
    EOF
    python app.py & sleep 2
    curl -s "http://TARGET:PORT/hello?name={{7*7}}"; echo

应看到：返回 ``Hello 49``。
怎么判读：``49`` 说明输入被当作模板代码执行，而不是被当成普通字符串。改成 ``{{config}}`` 通常能读配置，是进一步拿 ``SECRET_KEY`` 的入口。修复必须用 ``render_template`` 传变量——转义救不了模板注入，因为注入的是模板语法本身。

验证与判读
----------------------------------------
- 成功标志：至少一条"输入点 → Sink"路径可复现，且能说清触发条件、影响范围与修复归属。
- 失败先查三件事：请求是否真的进了目标视图（打日志或断点）；参数是否被上游校验拦掉；依赖版本是否已修复该行为。

常见坑
----------------------------------------
- 只测 ``request.args``：POST 表单与 JSON 体是另外两条入口。
- 用 ``bandit`` 结果当审计结论：它不看可达性，误报与漏报都不少。

练习
----------------------------------------
1. 给你手上任一 Flask 项目，用两条正则列出路由与鉴权装饰器，找出未加鉴权的接口。
2. 用 ``yaml.load`` 不加 ``Loader`` 复现一次对象构造，再改用 ``safe_load`` 验证被拦。
3. 综合题：为一条"'``render_template_string``' 模板注入"的发现写完整报告，含路径、复现请求、影响与修复建议。

小结
----------------------------------------
原理上，Python 的危险来自"忠实执行语义"的便利函数，漏洞来自把输入交给它们。
判据上，先看输入是否可控，再看是否进入序列化、模板、命令、路径四类 Sink。
动作上，先清路由与鉴权，再扫 Sink，最后核对依赖与调试配置。

参考链接
----------------------------------------
- `OWASP Top 10 <https://owasp.org/www-project-top-ten/>`_
- `Python 安全警告文档 <https://docs.python.org/3/library/security_warnings.html>`_
- `Bandit 文档 <https://bandit.readthedocs.io/en/latest/>`_
- `PortSwigger Web Security Academy <https://portswigger.net/web-security>`_