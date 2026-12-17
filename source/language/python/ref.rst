参考链接
========================================

本节导学：这一页解决什么问题
----------------------------------------
本章每个结论都应该能追溯到一处出处。这一页按主题把可长期引用的站点收在一起：官方文档用来确认"语言本来怎么设计的"，公开研究用来确认"实际能怎么被滥用"，工具仓库用来复现。每条给一句定位，避免点进去不知道看哪里。
定位：索引页。链接失效时在对应站点内搜标题关键词，不要凭记忆手写 URL。

官方文档
----------------------------------------
- `pickle 模块文档 <https://docs.python.org/3/library/pickle.html>`_ 序列化格式、``__reduce__`` 契约、受限反序列化的官方示例
- `pickle 受限全局对象 <https://docs.python.org/3/library/pickle.html#restricting-globals>`_ ``find_class`` 白名单的写法
- `pickletools 文档 <https://docs.python.org/3/library/pickletools.html>`_ 把字节流反汇编成操作码
- `数据模型 <https://docs.python.org/3/reference/datamodel.html>`_ ``__reduce__``、``__globals__`` 一类特殊属性的定义
- `格式化字符串语法 <https://docs.python.org/3/library/string.html#format-string-syntax>`_ 字段名里属性与下标访问的规则
- `eval 与 exec <https://docs.python.org/3/library/functions.html#eval>`_ 求值语义与作用域参数
- `ctypes 文档 <https://docs.python.org/3/library/ctypes.html>`_ 直接调 libc 的能力来源

反序列化
----------------------------------------
- `Sour Pickles (BlackHat US 2011) <https://media.blackhat.com/bh-us-11/Slaviero/BH_US_11_Slaviero_Sour_Pickles_Slides.pdf>`_ pickle 反序列化利用的系统性分析
- `How pickle works in Python <https://rushter.com/blog/pickle-serialization-internals/>`_ 逐条讲操作码与栈行为
- `PyYAML 文档 <https://pyyaml.org/wiki/PyYAMLDocumentation>`_ ``load`` 与 ``safe_load`` 的能力差异

沙箱与表达式
----------------------------------------
- `SandboxedPython <https://wiki.python.org/moin/SandboxedPython>`_ 官方 wiki 对"Python 没有内建沙箱"的说明与替代思路
- `Be Careful with Python's New-Style String Format <https://lucumr.pocoo.org/2016/12/29/careful-with-str-format/>`_ ``str.format`` 属性访问带来的越权读取
- `Jinja2 沙箱说明 <https://jinja.palletsprojects.com/en/stable/sandbox/>`_ 模板沙箱的边界与已知限制

框架
----------------------------------------
- `Django 安全主题 <https://docs.djangoproject.com/en/stable/topics/security/>`_ ``DEBUG``、``SECRET_KEY``、CSRF 与点击劫持的官方建议
- `Django 部署检查清单 <https://docs.djangoproject.com/en/stable/howto/deployment/checklist/>`_ 上线前必须过的配置项
- `Flask 快速入门：Session <https://flask.palletsprojects.com/en/stable/quickstart/#sessions>`_ 客户端 Session 的签名机制
- `Werkzeug 文档 <https://werkzeug.palletsprojects.com/>`_ 调试器与控制台的启用条件

工具与清单
----------------------------------------
- `Bandit <https://bandit.readthedocs.io/en/latest/plugins/index.html>`_ 按规则列出 Python 常见危险调用，可直接当 sink 清单
- `dis 模块 <https://docs.python.org/3/library/dis.html>`_ 看字节码，判断混淆与还原效果
- `pycdc（Decompyle++） <https://github.com/zrax/pycdc>`_ 跨版本反编译，处理 pyc 首选
- `pyinstxtractor <https://github.com/extremecoders-re/pyinstxtractor>`_ 解 PyInstaller 产物
- `python-security 资料集 <https://github.com/vstinner/python-security>`_ 语言层面的历史问题汇总
- `uncompyle6 <https://github.com/rocky/python-uncompyle6>`_ 老版本字节码的反编译器
- `flask-unsign <https://github.com/Paradoxis/Flask-Unsign>`_ 解码、爆破与重签 Flask 会话

引用时的三条规矩
----------------------------------------
- 版本要写清：``pickle`` 默认协议、``str.format`` 的属性访问、Django 的中间件行为都随版本变化
- 结论要带条件：写"在 ``shell=True`` 且参数可拼接时可执行"，不要写"``subprocess`` 有漏洞"
- 链接给主站：具体页面失效时还能按标题在站内搜到，不要引用二手转述

怎么用这一页
----------------------------------------
1. 判断行为对不对：先看官方文档，再看 PEP 与实现细节
2. 判断能不能利用：看公开研究里的前置条件，而不是只看结论
3. 写报告引用：优先引官方文档与公告，公开研究作为补充
4. 找 sink：直接看 Bandit 的规则表，比自己回忆快

小结
----------------------------------------
原理：官方文档定语义，公开研究定可行性，工具仓库定复现路径。
判据：一条结论至少要有"版本 + 行为 + 触发条件"三处出处。
动作：按主题找入口，引用时给标题与站点，不给二手转述。

参考链接
----------------------------------------
- `Python 官方文档 <https://docs.python.org/3/>`_
- `OWASP 官网 <https://owasp.org/>`_
