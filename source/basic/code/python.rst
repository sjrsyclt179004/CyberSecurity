读懂 Python 代码
========================================

怎么用这一篇
----------------------------------------
以“看懂”为主：先给最小必要的语法（够你读懂别人的代码），再讲阅读顺序、框架惯用法、危险点与调试方法。不追求语言完整性，写代码时查官方文档更快。

语法速览
----------------------------------------
::

    # 变量与容器
    name = "alice"                 # str
    items = [1, 2, 3]              # list，可改
    point = (1, 2)                 # tuple，不可改
    role = {"admin": 1}            # dict
    tags = {"a", "b"}              # set

    # 函数：默认参数、关键字参数、可变参数
    def check(uid, role="user", *args, **kwargs):
        return uid, role

    # 类与继承
    class Base:
        def run(self):
            pass

    class Child(Base):
        def run(self):
            return super().run()

    # 异常
    try:
        risky()
    except ValueError as e:
        print(e)
    finally:
        cleanup()

    # 模块
    import os
    from pathlib import Path

读代码时先认这几样就够往下走了：缩进决定作用域、``self`` 是实例、``with`` 是上下文管理（常用于文件与锁）、``yield`` 让函数变成生成器、``@decorator`` 是包装调用。

阅读难点在动态性
----------------------------------------
- 装饰器：``@app.route``、``@login_required`` 本身就是注册与包装，逻辑藏在装饰器里
- 动态导入与反射：``importlib.import_module``、``getattr``、``__getattr__``、元类，字符串可以变成调用
- 猴子补丁：运行时替换模块函数，读到的定义可能不是实际执行的实现
- 隐式协议：``__eq__``、``__getitem__``、``__iter__`` 被重载后，行为与直觉不同
- 危险内置：``eval``、``exec``、``compile``、``__import__``，出现即需要确认输入来源

阅读顺序
----------------------------------------
1. 看依赖与配置：``requirements.txt`` / ``pyproject.toml``、``settings.py``、``.env``、``DEBUG`` 开关
2. 找启动点：``if __name__ == "__main__":``、``manage.py``、``uvicorn app:app``、CLI 的 ``argparse`` / ``click``
3. 找路由与中间件：注册顺序决定鉴权是否生效
4. 顺着请求参数追到数据层，记录每个校验点
5. 最后读工具函数：它们通常是被复用的 sink

框架入口的模式识别
----------------------------------------
::

    # Flask：装饰器即注册
    @app.route("/user/<uid>")
    def user(uid): ...

    # Django：urls.py 映射到 views，MIDDLEWARE 顺序很关键
    path("user/<int:uid>/", views.user)

    # FastAPI：依赖注入式鉴权，漏写 Depends 就等于没有鉴权
    @app.get("/user/{uid}")
    def user(uid: int, user=Depends(current_user)): ...

读的时候要问：这个路由有没有经过鉴权中间件？装饰器顺序是先鉴权还是先解析参数？

重点关注的危险点
----------------------------------------
- 命令执行：``os.system``、``os.popen``、``subprocess`` 且 ``shell=True``、``eval`` / ``exec``
- 反序列化：``pickle.loads``、``marshal``、``yaml.load``（非 ``safe_load``）、``jsonpickle``
- 模板：``render_template_string``、``Template(user_input)``
- 文件：路径拼接、``send_file`` / ``open`` 的入参是否可控、压缩包解压（Zip Slip）
- 网络：``requests.get(user_url)``（SSRF）、``verify=False``、缺少超时
- SQL：``cursor.execute(f"...{x}")``、``.raw()``、``.extra()``、``filter(**{k: v})``

读第三方库
----------------------------------------
- 定位源码：``python -c "import pkg; print(pkg.__file__)"``
- 直接看实现：``inspect.getsource(obj)``
- 追调用：在可疑函数上下断点，看 ``traceback`` 的实际路径
- 版本差异：同一库不同大版本的安全默认值可能完全不同，先确认版本

调试与实验
----------------------------------------
::

    python -m pdb script.py          # 断点式调试
    python -X importtime app.py      # 看导入了什么
    python -m trace --trace app.py   # 粗粒度调用跟踪

- 在可疑分支插 ``breakpoint()``，打印局部变量
- 用 ``logging`` 替代 ``print``，保留可复现的日志
- 动态语言以运行结果为准，不要只凭静态阅读下结论

安全视角停下来看的信号
----------------------------------------
- ``eval`` / ``pickle`` / ``shell=True`` 且入参来自请求
- 鉴权装饰器只加在部分路由上
- 配置里 ``DEBUG=True``、``SECRET_KEY`` 硬编码
- 异常处理吞掉错误，导致越权请求“静默成功”
- 权限判断写在模板或前端，而不是服务端

参考链接
----------------------------------------
- `Python 官方文档 <https://docs.python.org/3/>`_
- `Flask 文档 <https://flask.palletsprojects.com/>`_
- `Django 安全主题 <https://docs.djangoproject.com/en/stable/topics/security/>`_
- `FastAPI 安全 <https://fastapi.tiangolo.com/tutorial/security/>`_