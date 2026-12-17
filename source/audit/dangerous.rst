危险函数与输入流
========================================

本节导学
----------------------------------------
- 学完能做到：对照按语言整理的 Sink 清单，把一个外部参数用四步（找 source、跟赋值、过净化、到 sink）追到具体函数上，并对结论做误报剔除与可利用性分级。
- 前置知识：至少熟悉一门后端语言的语法与常见库（见 basic/code 各页）、了解注入类漏洞的利用方式（见 vuln 各页）。
- 真实工作中的位置：清单负责"不漏"，追踪负责"不错"。只背清单的人会把每个 ``system`` 都报成高危，只跟数据流的人容易漏掉框架自带的隐式入口。两者合起来才是可交付的审计结论。

原理
----------------------------------------
危险函数本身不是漏洞。``system("ls")`` 写死在代码里永远安全，``system($_GET['c'])`` 才危险。区别不在函数，而在"参数能不能被外部影响"——这就是污点分析要解决的问题。

类比：厨房里的菜刀。刀本身不是凶器，"谁都能拿去用、用在哪都没人管"才是问题。审计就是在追一把刀从谁手里递到了谁手里，中间有没有人登记。

因果链：
1. 危险函数提供解释执行能力：把字符串当命令、当代码、当 SQL、当路径。
2. 语言为了灵活，允许这些函数接受任意字符串。
3. 业务代码为了让功能可配置，把用户输入直接传了进去。
4. 于是"数据"获得了"指令"的身份，权限边界被跨过。

术语：source 是外部可控输入；sink 是危险汇聚点；sanitizer 是能改变数据性质的净化；propagation 是污点在赋值、拼接、序列化、集合存取中的传递；gadget 是可被串联的现成代码片段。

分类与判断
----------------------------------------
按危险能力分（决定危害上限）：
- 代码执行：``eval``、``assert``、表达式引擎。判据是参数会被当成程序解析。
- 命令执行：``system`` 一族、``exec``、``child_process``。判据是参数交给 shell。
- 数据访问：SQL、LDAP、XPath、NoSQL 的语句构造。判据是语句由字符串拼接而成。
- 文件与网络：读写删、包含、请求外部 URL。判据是路径或 URL 可控。
- 反序列化：``unserialize``、``pickle``、``readObject``。判据是字节流可控且类路径有可用链。

按可控程度分：全量可控（整个参数进 sink，危害最高）、部分可控（前后缀固定，需闭合或截断）、间接可控（先进数据库或日志，再被另一处读出）。
按过滤形态分：白名单（几乎不可绕，可直接判为安全）、黑名单（通常可绕，需要实测）、类型转换（看转换发生在拼接之前还是之后）。

危险函数清单
----------------------------------------
PHP，每条后面是触发条件：
- ``system`` / ``exec`` / ``shell_exec`` / ``passthru`` / 反引号：参数由变量拼接，且经过 shell 解释。
- ``eval`` / ``assert`` / ``create_function``：传入的字符串来自请求、数据库或文件；``assert`` 在 7.2 后不再执行代码。
- ``include`` / ``require``：路径含变量且无白名单；配 ``php://filter`` 读源码，配 ``allow_url_include`` 执行远程代码。
- ``unserialize``：数据来自 Cookie、Session、缓存、文件或 ``phar://`` 元数据。
- ``file_put_contents`` / ``move_uploaded_file``：目标路径或写入内容可控。
- ``mysqli_query`` / ``PDO::query``：语句由拼接得到；PDO 未开预处理时同样注入。

Java，每条后面是触发条件：
- ``Runtime.getRuntime().exec`` / ``ProcessBuilder``：第一个参数由字符串拼接；传数组更安全。
- ``InitialContext.lookup``：URL 可控即 JNDI 注入，能否 RCE 取决于 JDK 与类路径。
- ``ObjectInputStream.readObject``：字节流来自网络、Session 或缓存，且类路径有 Gadget。
- ``JSON.parse`` / ``JSON.parseObject`` 在 fastjson 中：请求体可控且未关闭 AutoType。
- ``SpelExpressionParser.parseExpression`` / ``Ognl.getValue``：表达式串来自外部。
- ``Statement.executeQuery`` / MyBatis 的 ``${}`` / ``DocumentBuilder.parse``：语句拼接即注入，未禁外部实体即 XXE。

Python，每条后面是触发条件：
- ``eval`` / ``exec`` / ``compile``：字符串来自请求参数或模板变量。
- ``pickle.loads`` / ``yaml.load`` 未用 SafeLoader：字节流来自 Cookie、队列或文件。
- ``os.system`` / ``subprocess`` 且 ``shell=True``：命令串含用户输入；传 list 且 ``shell=False`` 相对安全。
- ``cursor.execute`` 用 ``%`` 或 f-string 拼接：SQL 由拼接得到；参数化元组则安全。
- ``render_template_string`` / ``Template(...).render``：模板串本身可控即 SSTI。
- ``requests.get`` / ``urlopen`` / ``open``：URL 或路径可控即 SSRF 与任意文件读写。

JavaScript / Node，每条后面是触发条件：
- ``child_process.exec`` / ``execSync``：命令串拼接；``execFile`` 传数组安全。
- ``eval`` / ``new Function`` / ``vm.runInNewContext``：字符串可控即代码执行，``vm`` 不是安全沙箱。
- ``innerHTML`` / ``document.write`` / jQuery 的 ``html()``：写入位置可控即 DOM 型 XSS。
- ``fs.readFile`` / ``fs.writeFile`` / ``path.join``：路径可控即任意文件操作，``path.join`` 不防穿越。
- ``lodash.merge`` 等深合并：请求体可直接控制合并结构即原型链污染。
- ``res.render`` / ``jwt.verify`` 未固定算法：模板名可控或算法可混用，后者可绕签名校验。

前置知识速查
----------------------------------------
1. 字符串拼接是污点传播主通道：``"ping " + host``、``f"ping {host}"``、``"ping " . $host`` 都一样。
2. 格式化与模板也传播：``sprintf``、``String.format``、``.format``、模板插值。
3. 集合与对象字段不打断传播：``$data['cmd'] = $_GET['c']`` 之后取出来仍是污点。
4. 净化必须改变性质：``intval`` 改了类型，``addslashes`` 只改引号，``htmlspecialchars`` 对 SQL 无效。
5. 隐式入口：日志、数据库、配置、消息队列——写入时的污点会在读取时重新出现。

环境准备
----------------------------------------
准备一个可改的最小靶子（Flask），把三种 sink 放进一个文件：

::

    pip install flask
    cat > app.py <<'EOF'
    from flask import Flask, request, render_template_string
    import subprocess
    app = Flask(__name__)
    @app.route("/ping")
    def ping():                                        # source: host
        return subprocess.check_output("ping -c 1 " + request.args["host"], shell=True)
    @app.route("/tpl")
    def tpl():
        return render_template_string(request.args.get("tpl"))
    EOF
    python app.py    # 监听 0.0.0.0:PORT

应看到：两个路径各对应一个 sink，``curl "http://TARGET:PORT/ping?host=127.0.0.1"`` 返回 ping 输出。
判读：用这份靶子练四步追踪比读真实项目快得多；迁移到真实项目时只需替换"函数名与库"。

分步实操
----------------------------------------
Step 1：找 source
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把所有"外部能写进来"的位置列成表，不要只找 GET 参数。

::

    grep -rnE "request\.(args|form|json|values|headers|cookies|files)" --include=*.py .
    grep -rnE "\$_GET|\$_POST|\$_COOKIE|\$_SERVER" --include=*.php .
    grep -rnE "@RequestParam|@PathVariable|@RequestBody|getParameter" --include=*.java .

应看到：一张"文件:行号 → 变量名 → 来源类型"的清单。
判读：Header 与 Cookie 常被漏掉，``X-Forwarded-For``、``User-Agent`` 被写进日志再被包含是经典链路。消息队列与定时任务也要算 source，它们通常没有鉴权。

Step 2：跟赋值与传播
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：从一个 source 变量出发，看它被赋给了谁、拼进了什么、存到了哪。

::

    host = request.args.get("host")   # 污点
    cmd  = "ping -c 1 " + host        # 拼接：污点仍在 cmd
    cmd  = cmd.strip()                # strip 不改变性质，污点仍在
    run(cmd)                          # sink

应看到：污点经过拼接、格式化、切片、编码后依然存在；只有类型转换、白名单校验、参数化查询能截断它。
判读：真实代码常见"先存到 DTO 再取出来"，这种字段赋值不打断传播。用编辑器的"查找引用"沿变量名走一遍，比读全文快。

Step 3：过净化并到 sink
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：判断中间那几行到底算不算净化，然后把结论写成一条链路。

::

    $id   = intval($_GET['id']);                              # 有效：改变类型
    $page = in_array($_GET['p'], ['a','b'], true) ? ... : 'a'; # 有效：值域可穷举
    $name = addslashes($_GET['name']);                        # 无效：对数字型注入无效
    if (preg_match('/system|exec/i', $cmd)) { die('no'); }    # 半有效：黑名单要实测

    入口：GET /ping?host=xxx
    传播：host → "ping -c 1 " + host → check_output(shell=True)
    净化：无
    Sink：subprocess.check_output (app.py:8)
    验证：/ping?host=127.0.0.1;id

应看到：有效净化让参数在到达 sink 前变成整数或枚举，无效净化只是换了个字符串。
判读：判定标准是"净化后的值域是否可穷举"，可穷举就安全。黑名单要实际跑一遍 ``system``、``SYSsystemtem``、``$()``、``${IFS}`` 等变体。链路里任何一环写不出来，说明还没跟到底——常见断点是封装函数改名与框架做了类型绑定。

鉴权逻辑审计
----------------------------------------
- 认证与授权分开看：能登录只解决"你是谁"，不代表能访问该资源。
- 水平越权看归属：接口拿到 ``id`` 后有没有校验 ``owner_id == current_user``；垂直越权看角色判断。
- 路径绕过五种写法：``/api/admin/``、``/api/admin;/``、``/API/ADMIN``、``/api/%61dmin``、``/api/./admin``。
- 顺序与分支问题：先执行业务再校验，或异常分支直接 ``return true``，都会跳过检查。
- 注解与装饰器陷阱：同类内部调用不走代理，Java 的 ``@PreAuthorize`` 与 Python 装饰器都可能因此失效。

验证与判读
----------------------------------------
每一条候选都要过误报剔除这一关，按五项逐条问：类型约束（是否被强制转成整数、转换在拼接之前吗）、长度与字符集（白名单几乎不可绕，黑名单通常可绕）、运行环境（``disable_functions``、``open_basedir``、只读文件系统会改变危害）、前置条件（是否需要登录、是否只在某个分支触发）、结论分级（可直接利用 / 需前置条件 / 理论不可达，三档分开写）。

::

    curl -s "http://TARGET:PORT/ping?host=127.0.0.1;id" | grep uid                    # 回显验证
    curl -s -o /dev/null -w "%{time_total}\n" "http://TARGET:PORT/ping?host=127.0.0.1;sleep%205"  # 时间验证

应看到：第一条输出含 ``uid=``，第二条耗时约五秒。
判读：回显与时间任一成立即可确认执行；两者都不成立时，先怀疑参数没到 sink 或命令被替换成了数组传参。

常见坑
----------------------------------------
- 把含 ``eval`` 的字符串匹配直接报高危：很多是日志格式化或配置解析，参数并不可控。
- 认为参数化查询能救一切：表名、排序字段、``LIMIT`` 位置仍然要拼。
- 忽略二次注入：入库时转义了，取出后又被拼进语句，中间多了数据库这一跳。
- 只看 sink 不看配置：``disable_functions`` 关掉 ``system`` 之后，同一处漏洞的危害要降级。
- 把"理论可达"写成"已验证"：报告里没有请求与响应，结论就站不住。

练习
----------------------------------------
1. 用环境准备里的 Flask 靶子，为两个 sink 各写一条"入口 → 传播 → 净化 → sink"的链路，并附验证命令。
2. 给 ``/ping`` 加一条黑名单（禁止 ``;``、``|``、``&``、空格），写出三条仍可执行的 payload。
3. 找一个真实项目，列出它的全部隐式入口（日志、队列、缓存、定时任务），说明哪一个最可能带反序列化。
4. 挑三条被工具报出的高危，按"可直接利用 / 需前置条件 / 不可达"分级，并写出分级依据。

小结
----------------------------------------
原理是"危险函数把数据当指令执行"，判据是"外部可控 + 传播未断 + 净化无效 + sink 有解释能力"，动作是"先清单后追踪，最后按五项剔除误报"。

参考链接
----------------------------------------
- `OWASP Code Review Guide <https://owasp.org/www-project-code-review-guide/>`_
- `OWASP Top 10 <https://owasp.org/www-project-top-ten/>`_
- `Semgrep Registry <https://semgrep.dev/explore>`_
- `PortSwigger Web Security Academy <https://portswigger.net/web-security>`_