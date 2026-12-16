Java 审计
========================================

Web 入口
----------------------------------------
- Servlet：``doGet`` / ``doPost`` / ``service`` 中的 ``request.getParameter`` 是典型输入源
- Spring MVC：``@RequestMapping`` / ``@GetMapping`` / ``@PostMapping`` 方法上的 ``@RequestParam``、``@PathVariable``、``@RequestBody``
- 文件上传：``MultipartFile.getOriginalFilename()`` 与 ``transferTo`` 的落盘路径
- 过滤器与拦截器：``Filter``、``HandlerInterceptor``、Spring Security 的 ``FilterChain`` 决定鉴权在哪里生效
- 管理端点：``/actuator`` 系列常暴露 ``env``、``beans``、``heapdump`` 等敏感信息

常见 Sink
----------------------------------------
命令执行
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- ``Runtime.getRuntime().exec`` 与 ``ProcessBuilder`` 的第一个参数可控
- 注意字符串拼接导致的参数注入，``sh -c`` 形式会把元字符交给 shell
- 相关组件：部分工具类封装了 exec，审计时要跟到最底层实现

JNDI 与反序列化
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- ``InitialContext.lookup``、``ctx.lookup`` 参数可控，配合 LDAP/RMI 远程加载即 JNDI 注入
- JDK 版本决定远程 codebase 是否可用，高版本需借助本地 Gadget
- 反序列化入口：``ObjectInputStream.readObject``、Fastjson/XStream/Jackson 的默认类型处理、部分 RPC 与缓存组件
- 关注类路径上的 Gadget 链（Commons-Collections、Spring、Groovy 等）

模板与表达式
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- Thymeleaf 的 ``view name`` 可控、Freemarker 的 ``Template`` 拼接、Velocity 的 ``evaluate``
- SpEL 的 ``SpelExpressionParser.parseExpression`` 参数可控即可执行表达式
- OGNL 在 Struts2 中的注入点历来是重点

SQL 与文件
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- ``Statement.executeQuery`` 拼接、以及 MyBatis 中 ``${}`` 与 ``#{}`` 的区别
- ``Path`` / ``File`` 拼接、``ZipEntry`` 名字可控导致的解压目录穿越
- XXE：``DocumentBuilderFactory`` 未关闭外部实体

依赖与组件漏洞
----------------------------------------
- 优先看构建文件：``pom.xml``、``build.gradle``、``gradle.lockfile``
- 常见高危组件：Fastjson、Shiro、Log4j2、Struts2、XStream、Jackson、Spring 系列
- 版本判断要看实际打包产物，影子依赖与传递依赖常与实际版本不一致
- 用 SCA 工具输出清单，再人工核对可利用性（是否可达、是否需要认证）

权限与过滤器链
----------------------------------------
- Spring Security 的 ``configure(HttpSecurity)`` 中 ``permitAll`` 的范围是否过大
- 自定义 ``Filter`` 的 ``urlPatterns`` 是否覆盖全部接口，是否存在绕过路径（``;/``、大小写、编码）
- 越权检查：接口是否只校验登录、未校验资源归属（IDOR）
- 关注 ``@PreAuthorize`` 是否被注解在内部调用中失效（同类调用不走代理）

审计清单与工具
----------------------------------------
- 入口清单：路由注解、Servlet 映射、WebService 与消息消费者
- 输入清单：参数、Header、Cookie、上传文件、反序列化流
- Sink 清单：exec、JNDI、反序列化、模板、SQL、文件、XML
- 鉴权清单：过滤器链、注解、资源归属判断
- 依赖清单：SCA 结果与已知 CVE 对照

CodeQL 思路
----------------------------------------

::

    codeql database create db --language=java --command="mvn clean package -DskipTests"
    codeql database analyze db java-security-extended.qls --format=sarifv2.1 --output=result.sarif
    codeql query run --database=db path/to/custom.ql

- 自定义规则时以 ``RemoteFlowSource`` 为源、以 exec / lookup / readObject 为汇聚点
- 先用官方安全套件跑全量，再针对业务框架补充 Source 定义（自定义参数注解）

参考链接
----------------------------------------
- `OWASP Top 10 <https://owasp.org/www-project-top-ten/>`_
- `OWASP Dependency-Check <https://owasp.org/www-project-dependency-check/>`_
- `MITRE ATT&CK <https://attack.mitre.org/>`_
