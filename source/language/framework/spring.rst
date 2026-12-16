Spring 安全
========================================

Spring 生态覆盖 MVC、Security、Boot、Cloud 与 Data 等模块，攻击面集中在三处：暴露出去的管理端点、表达式求值、以及依赖链上的反序列化。三者叠加时，一个未授权端点就能直接换来命令执行。

生态与攻击面
----------------------------------------
- Spring Boot Actuator：默认提供健康、指标、环境、映射等端点，暴露在公网等于半个管理后台。
- Spring Security：鉴权链与路径匹配规则，是各类绕过问题的核心。
- Spring Cloud Gateway：路由过滤器参数会被表达式求值，是近年 RCE 的高发点。
- 依赖链：Hessian、XStream、Jackson 默认类型、JDK 原生序列化，都是历史利用链的常见起点。

Actuator 暴露
----------------------------------------
- ``/actuator/env`` 与 ``/actuator/configprops`` 泄露配置与环境变量，包含数据库口令与云厂商密钥。
- ``/actuator/heapdump`` 直接下载堆内存，可从中恢复明文凭证、会话与密钥。
- ``/actuator/mappings`` 给出全部路由，配合未授权访问能快速定位入口。
- ``/actuator/loggers`` 可动态调整日志级别，``/actuator/jolokia`` 能触发 JMX 操作，常被用作落地前的踩点。
- 探测方式很直接：依次尝试 ``/actuator``、``/actuator/health``、``/actuator/env``、``/manage/actuator/env``，注意不少部署会改前缀或挪端口。

SpEL 注入
----------------------------------------
Spring Expression Language 的 ``#{...}`` 会在 ``@Value``、缓存注解、权限表达式与部分查询构造中被求值。当用户输入进入表达式字符串，就可以用 ``T(java.lang.Runtime).getRuntime().exec(...)`` 这类写法执行命令；过滤不严时还能用反射链与字符串拼接绕过关键字。判定特征是参数里出现 ``#{``、``T(``、``getClass()``。

Spring Cloud Gateway 表达式注入
----------------------------------------
网关的路由定义含过滤器参数，参数在刷新时被当作 SpEL 求值。若 Actuator 可访问，攻击者可以先提交一条带恶意 ``addResponseHeader`` 表达式的新路由，再触发 ``/actuator/gateway/refresh``，形成无需认证的远程代码执行。防御要点是关闭 gateway 端点、限制 actuator 前缀与访问来源、并升级到修复版本。

Spring4Shell 类问题
----------------------------------------
数据绑定把请求参数映射到对象属性时，若允许访问 ``class`` 属性，就能沿 ``class.module.classLoader`` 一路走到容器的日志 Valve 并写入 WebShell。成立条件通常包括 JDK 9+、以 WAR 部署在 Tomcat、使用 POJO 参数绑定。同类思路也出现在其他语言的绑定实现里，本质是对象属性图不可信。

反序列化与 Hessian
----------------------------------------
- Hessian 反序列化允许请求指定类名，配合存在危险 setter 或 ``readObject`` 的类即可构造利用链，Dubbo 与 Sofa 生态里出现过多次。
- Jackson 开启默认类型（``enableDefaultTyping`` 或等价注解）后，请求体可指定类型，等价于开放反序列化入口。
- JDK 原生序列化入口常见于 RMI、会话持久化与缓存组件，排查时关注 ``ObjectInputStream`` 的读数来源。

鉴权中间件与路径匹配绕过
----------------------------------------
Spring Security 的过滤器与 MVC 的路径解析器可能对同一个 URL 给出不同解释：

- 分号与矩阵参数：``/admin;x=1`` 或 ``/admin/..;/`` 在部分容器中会被归一到受保护路径之外。
- 编码差异：``%2e``、``%252e``、大小写与结尾斜杠在不同匹配器下结论不同。
- 后缀匹配：旧版本开启 ``useSuffixPatternMatch`` 时，``/admin.json`` 会被映射到 ``/admin``。
- 修复思路是让鉴权与路由使用同一套规范化结果，并显式拒绝含分号与多重编码的路径。

配置加固
----------------------------------------
- Actuator 只暴露 ``health``，其余显式关闭；或用 ``management.server.port`` 放到独立端口并限制来源。
- 关闭堆栈回显：``server.error.include-stacktrace=never``。
- 生产环境关闭 devtools 与不必要的 JMX，减少可被远程操作的接口。
- 统一路径匹配策略，拒绝含分号、多重编码与异常字符的请求。
- 依赖用统一 BOM 管理并定期升级，重点关注 gateway、security、hessian、jackson 的安全公告。

参考链接
----------------------------------------
- `Spring Boot <https://spring.io/projects/spring-boot>`_
- `Spring Security <https://spring.io/projects/spring-security>`_
- `OWASP Deserialization Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html>`_
