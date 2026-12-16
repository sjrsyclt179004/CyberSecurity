Python 脚本与自动化
========================================

简介
----------------------------------------

Python 是安全工作中性价比最高的语言：语法短、库全、改起来快。绝大多数一次性任务（批量探测、参数 fuzz、日志清洗、结果聚合）几十行就能写完。本篇只覆盖安全脚本真正会用到的部分，重点在请求、并发、编码与结果落盘，以及必须知道的风险点。

语法要点
----------------------------------------
- 动态类型加缩进语法；``list``、``dict``、``set`` 是主力结构，``set`` 用于去重与差集，``dict`` 用于聚合
- 推导式与生成器表达式比循环短，生成器适合处理大文件而不是一次性读入
- 切片与解包：``seq[a:b:c]``、``a, *rest = seq``、``**kwargs`` 合并参数
- 异常按需捕获，避免裸 ``except``；网络脚本必须区分超时、连接错误与协议错误；类型标注不影响运行但能让长脚本可读
- 上下文管理器保证资源释放：``with open(...) as f``、``with requests.Session() as s``

环境与依赖
----------------------------------------
- 虚拟环境隔离依赖：``python -m venv .venv``，激活后按 ``requirements.txt`` 安装
- 固定版本避免“昨天能跑今天报错”：用 ``pip freeze`` 导出，用锁文件或哈希校验保证一致性
- 常用库：``requests`` 做 HTTP、``httpx`` 支持异步与 HTTP/2、``beautifulsoup4`` 与 ``lxml`` 做解析、``pycryptodome`` 做加解密、``scapy`` 构造报文
- 标准库也能干活：``socket``、``http.client``、``urllib`` 适合环境受限或需要最小依赖的场景

网络请求骨架
----------------------------------------
- 请求要素：目标、方法、头、参数、超时、重试与限速；判定不要只看状态码，同时记录响应长度、关键字符串与响应时间

::

    import requests

    s = requests.Session()
    s.headers.update({"User-Agent": "Mozilla/5.0", "Cookie": "SESSION=TOKEN"})
    s.proxies = {"http": "http://127.0.0.1:8080", "https": "http://127.0.0.1:8080"}
    s.verify = False            # 仅授权测试关闭校验，默认必须开启

    r = s.get("https://TARGET/ENDPOINT", params={"id": "1"}, timeout=5)
    print(r.status_code, len(r.text), r.headers.get("Server"))

并发骨架
----------------------------------------
- I/O 密集用线程池或协程，CPU 密集（哈希、解码、爆破）受 GIL 限制应用多进程；线程池的关键是结果收集与异常不吞掉

::

    from concurrent.futures import ThreadPoolExecutor, as_completed

    def probe(target):
        try:
            return target, check(target)
        except Exception as exc:
            return target, repr(exc)

    with ThreadPoolExecutor(max_workers=THREADS) as pool:
        futures = [pool.submit(probe, t) for t in targets]
        for fut in as_completed(futures):
            print(fut.result())

- 协程用 ``asyncio`` 配合异步客户端与信号量限流，适合上万级请求；无论哪种并发都要有速率上限与熔断

文件与编码
----------------------------------------
- 读写显式指定编码：``open(path, "r", encoding="utf-8", errors="replace")``，二进制用 ``"rb"``；逐行迭代是流式的，不要整文件入内存
- 结果落盘用 JSON Lines，每行一个记录，便于增量追加与后续过滤
- 编码转换要显式：``s.encode("utf-8")``、``b.decode("gbk", errors="ignore")``，字符串与字节不要隐式互转

安全脚本场景
----------------------------------------
- 目录探测与参数 fuzz：字典替换参数值，按状态码、长度、相似度过滤响应，注意排除软 404 与通配响应
- 结果聚合：去重、按目标分组、生成可复查报告，原始响应单独存档
- 不建议手写的部分：TLS 细节、HTTP/2 帧构造、畸形报文，交给成熟库或现成工具

::

    # 参数 fuzz 的核心结构
    for payload in open("WORDLIST", encoding="utf-8"):
        body = {"q": payload.strip()}
        r = session.post("https://TARGET/ENDPOINT", data=body, timeout=5)
        log({"payload": payload.strip(), "code": r.status_code, "len": len(r.text)})

反序列化风险
----------------------------------------
- ``pickle``、``marshal``、``shelve`` 反序列化可执行代码，等价于任意代码执行；跨边界一律用 JSON，YAML 用安全加载，``eval`` 与 ``exec`` 不用于解析外部输入
- 第三方库的“加载模型、配置、缓存”同样可能触发反序列化，审计时按 sink 排查

参考链接
----------------------------------------
- `Python 官方文档 <https://docs.python.org/3/>`_
- `requests 文档 <https://requests.readthedocs.io/>`_
- `pickle 模块说明与安全提示 <https://docs.python.org/3/library/pickle.html>`_
