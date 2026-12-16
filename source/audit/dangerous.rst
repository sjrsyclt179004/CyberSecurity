危险函数与输入流
========================================

危险函数是按语言沉淀的Sink清单，输入流梳理是找到从入口到Sink的路径。两者结合，才能把清单变成可复现的漏洞。

PHP 典型 Sink
----------------------------------------
- ``system`` / ``exec`` / ``shell_exec`` / ``passthru`` / 反引号：命令拼接
- ``eval`` / ``assert`` / ``create_function``：代码执行
- ``include`` / ``require``：包含路径可控
- ``unserialize``：对象注入与 POP 链
- ``fopen`` / ``file_get_contents`` / ``readfile``：任意文件读写
- ``move_uploaded_file``：上传落盘路径
- ``mysqli_query`` / ``PDO::query``：SQL 拼接
- ``header`` / ``setcookie``：响应头注入与会话固定

Java 典型 Sink
----------------------------------------
- ``Runtime.exec`` / ``ProcessBuilder``：命令执行
- ``InitialContext.lookup``：JNDI 注入
- ``ObjectInputStream.readObject``：反序列化
- ``Statement.execute`` / ``executeQuery``：SQL 拼接
- ``SpelExpressionParser.parseExpression`` / OGNL：表达式注入
- ``DocumentBuilder.parse``：XXE
- ``FileOutputStream`` / ``Files.write``：任意文件写入
- ``response.sendRedirect``：开放重定向

Python 典型 Sink
----------------------------------------
- ``eval`` / ``exec`` / ``compile``：代码执行
- ``pickle.loads`` / ``yaml.load`` 无安全 Loader：反序列化
- ``os.system`` / ``subprocess`` 且 ``shell=True``：命令执行
- ``cursor.execute`` 拼接：SQL 注入
- ``open`` / ``os.remove``：文件操作
- ``render_template_string``：模板注入
- ``requests.get`` / ``urlopen``：SSRF
- ``assert`` 在 ``-O`` 下失效，不能用于安全判断

JS 典型 Sink
----------------------------------------
- ``child_process.exec`` / ``execSync``：命令执行
- ``eval`` / ``new Function`` / ``vm.runInNewContext``：代码执行
- ``innerHTML`` / ``document.write``：DOM 型 XSS
- ``fs.readFile`` / ``fs.writeFile``：文件操作
- ``lodash.merge`` 等深拷贝：原型链污染
- ``axios`` / ``fetch`` 的 URL 可控：SSRF
- ``res.render`` 的模板名或数据可控：模板注入
- ``jwt.verify`` 未固定算法：算法混淆

输入流梳理方法
----------------------------------------
- 先画入口：路由表、参数绑定、上传、Header、Cookie、消息队列、定时任务
- 再标过滤：每个入口之后经过的校验、转义、类型转换、白名单
- 后找汇聚：与 Sink 清单逐一比对，确认参数是否可被外部影响
- 中间跳转要跟到底：封装函数、工具类、第三方库的包装往往是过滤失效的位置
- 记录路径：把「入口 → 中间处理 → Sink」写成一行链路，便于复现与写报告

鉴权逻辑审计
----------------------------------------
- 认证与授权分开看：能登录不代表能访问该资源
- 越权两类：水平越权看资源归属，垂直越权看角色判断
- 常见缺陷：只在前端做隐藏、接口未挂鉴权中间件、路径匹配规则写得太窄
- 路径绕过：``/api/admin`` 与 ``/api/admin/``、``;/``、大小写、URL 编码、双重编码
- 顺序问题：先处理业务再校验，或异常分支跳过校验
- 检查点：中间件顺序、注解与装饰器覆盖、过滤器白名单、内部调用是否绕过代理

污点分析思路
----------------------------------------
- Source：外部可控输入；Sink：危险函数；Sanitizer：有效过滤
- 传播规则：拼接、格式化、序列化、集合与对象字段赋值都会传播污点
- 过程间分析需要函数摘要：入参到返回值、入参到全局状态
- 工具落地：Semgrep 写模式匹配，CodeQL 写数据流查询，两者互补
- 人工价值在于补充框架特有的 Source 与 Sanitizer 定义

误报与可利用性
----------------------------------------
- 类型约束：参数是否被强制转为整数、是否只接受枚举值
- 长度与字符集限制：正则白名单几乎不可绕，黑名单通常可绕
- 运行环境：``disable_functions``、``open_basedir``、容器只读文件系统会改变危害
- 前置条件：是否需要登录、是否需要特定配置、是否只在特定分支触发
- 结论分级：可直接利用、需前置条件、理论存在但不可达，三档分开写

参考链接
----------------------------------------
- `OWASP Top 10 <https://owasp.org/www-project-top-ten/>`_
- `OWASP Code Review Guide <https://owasp.org/www-project-code-review-guide/>`_
- `MITRE ATT&CK <https://attack.mitre.org/>`_
