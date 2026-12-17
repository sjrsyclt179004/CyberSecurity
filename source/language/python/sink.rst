Sink
========================================

本节导学：这一页解决什么问题
----------------------------------------
审计 Python 项目时，先找"外部数据最后进了哪个函数"，比从头读业务快得多。这一页按能力把 sink 分类列全，每类给一条判据和一行示例，可直接当检索词表用。
定位：速查页。清单里的名字都能直接 grep，命中后再回溯参数来源。

命令执行
----------------------------------------
判据：外部字符串进入解释器、系统命令或动态求值，且没有白名单。
- ``asyncio.new_event_loop().subprocess_exec``
- ``asyncio.subprocess``
- ``bdb.os``
- ``cgi.os.system``
- ``cgi.sys``
- ``code.InteractiveInterpreter``
- ``commands``
- ``ctypes.CDLL``
- ``eval``
- ``exec``
- ``execfile``
- ``input`` 仅 Python 2 会把输入当表达式求值
- ``os.exec``
- ``os.exec*`` 系列
- ``os.fork``
- ``os.popen``
- ``os.spawn``
- ``os.system``
- ``platform.os``
- ``platform.popen``
- ``platform.sys``
- ``popen2``
- ``pty.os``
- ``pty.spawn``
- ``subprocess``
- ``timeit.sys``
- ``timeit.timeit``
- ``typing.get_type_hints()`` 配合 ``__annotations__`` 可触发求值

一行示例：
::

    os.system("ping -c 1 " + host)          # 参数拼接，可直接加分号
    subprocess.run(cmd, shell=True)         # shell=True 等于把命令交给 shell
    eval(user_expr, {"__builtins__": {}})   # 移掉内置函数也不等于安全

    应看到：可控输入拼接后能执行第二条命令，或 ``eval`` 返回了你没预期的对象。

文件读取
----------------------------------------
判据：路径由外部拼接，且没有做目录边界校验。
- ``open``
- ``os.open``
- ``urllib.request.urlopen('file:///')``
- ``codecs.open``
- ``fileinput``
- ``types.FileType`` 仅 Python 2

一行示例：
::

    open(os.path.join(BASE, name)).read()   # name 里带 ../ 就越界
    urllib.request.urlopen("file:///etc/passwd")

    应看到：请求路径里带 ``../`` 时返回上层目录内容，说明没有规范化校验。

危险第三方库
----------------------------------------
判据：库本身提供"用字符串求值"的能力，而模板或表达式来自外部。
- ``jinja2.Template``
- ``mako.template.Template``
- ``subprocess32``
- ``yaml.load`` 未使用 ``SafeLoader`` 时

一行示例：
::

    Template(user_input).render()           # 模板可控即命令执行
    yaml.load(data, Loader=yaml.Loader)     # 允许 !!python/object/apply

    应看到：输入 ``{{7*7}}`` 返回 49，或 YAML 标签触发对象构造。

反序列化
----------------------------------------
判据：不可信字节流进入 ``loads`` 一类函数，且没有白名单。
- ``marshal``
- ``PyYAML``
- ``pickle``
- ``cPickle``
- ``shelve``
- ``PIL``

一行示例：
::

    pickle.loads(base64.b64decode(cookie))  # 反序列化即调用
    marshal.loads(data)                     # pyc 载荷走这条路

    应看到：反序列化后出现文件写入、外连或进程创建等副作用。

怎么用这一页
----------------------------------------
1. 先按能力分组 grep：命令执行组优先，其次反序列化组
2. 命中的每一处，往上追两级调用，确认参数是否来自请求、文件、消息或配置
3. 追到边界函数时记录"有没有校验"，这条就是修复建议的落点
4. 清单外的名字按"是否最终调用 ``os`` / ``subprocess`` / ``eval``"判断，不要只认名字

小结
----------------------------------------
原理：sink 是外部数据转成动作的那一行，能力由它调用的库决定。
判据：参数可控 + 无白名单 + 库的默认配置开放，三条齐了才算真问题。
动作：用清单定位，追两级调用，给出"关特性或换安全 API"的修复。

参考链接
----------------------------------------
- `OWASP Deserialization Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html>`_
- `Python 官方文档：subprocess <https://docs.python.org/3/library/subprocess.html>`_
- `Bandit 静态检查规则 <https://bandit.readthedocs.io/en/latest/plugins/index.html>`_
