参考链接
========================================

本节导学：这一页解决什么问题
----------------------------------------
学 Java 安全最怕"看到一个说法找不到出处"。这一页按主题把可长期引用的站点收在一起：官方文档用来确认行为，规范用来确认"本来应该怎样"，公开研究用来确认"实际能怎样"。每条只写一句定位，点进去就知道该看哪一段。
定位：索引页。链接全部为公开站点，失效时优先在对应站点内搜索标题。

官方文档
----------------------------------------
- `Java SE 文档首页 <https://docs.oracle.com/en/java/javase/17/docs/>`_ 版本线、API、工具与规范的统一入口
- `Java SE Security Guide <https://docs.oracle.com/en/java/javase/17/security/index.html>`_ 安全属性、策略文件、序列化过滤器的权威说明
- `JVM 规范 <https://docs.oracle.com/javase/specs/index.html>`_ 类加载、验证、字节码格式的原始定义
- `java 命令手册 <https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html>`_ 所有标准启动选项
- `JNDI 教程 <https://docs.oracle.com/javase/tutorial/jndi/>`_ Context、lookup、Reference 的官方示例
- `RMI 教程 <https://docs.oracle.com/javase/tutorial/rmi/>`_ Stub、Registry、远程接口的标准写法

序列化
----------------------------------------
- `Java Object Serialization Specification <https://docs.oracle.com/en/java/javase/17/docs/specs/serialization/index.html>`_ 流格式、类描述符、``readObject`` 契约
- `Java Serialization Filtering <https://docs.oracle.com/en/java/javase/17/core/serialization-filtering1.html>`_ JEP 290 过滤器语法与配置方式
- `JEP 290 <https://openjdk.org/jeps/290>`_ 反序列化过滤器引入的动机与边界
- `Marshalling Pickles (AppSecCali 2015) <https://frohoff.github.io/appseccali-marshalling-pickles/>`_ gadget 链思路的奠基演讲
- `ysoserial <https://github.com/frohoff/ysoserial>`_ 公开 gadget 生成器，理解链结构的最快材料

RMI 与 JNDI
----------------------------------------
- `Java RMI Release Notes <https://docs.oracle.com/javase/7/docs/technotes/guides/rmi/relnotes.html>`_ JRMP 与 codebase 相关行为变更
- `Far Sides of Java Remote Protocols (BlackHat EU 2019) <https://i.blackhat.com/eu-19/Wednesday/eu-19-An-Far-Sides-Of-Java-Remote-Protocols.pdf>`_ JRMP、T3、IIOP 的协议级分析
- `A Journey From JNDI LDAP Manipulation To RCE (BlackHat 2016) <https://www.blackhat.com/docs/us-16/materials/us-16-Munoz-A-Journey-From-JNDI-LDAP-Manipulation-To-RCE.pdf>`_ 远程 Reference 加载的完整链路
- `marshalsec <https://github.com/mbechler/marshalsec>`_ 本地起 LDAP/RMI 引用服务的参考实现
- `Developing T3 Clients <https://docs.oracle.com/cd/E11035_01/wls100/client/t3.html>`_ WebLogic T3 协议的官方描述

沙箱与运行时
----------------------------------------
- `Escaping the Java Sandbox (Phrack) <http://phrack.org/issues/69/9.html>`_ SecurityManager 逃逸的系统性分析
- `SecurityManager API <https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/SecurityManager.html>`_ 权限检查的入口与已废弃说明
- `ClassLoader API <https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ClassLoader.html>`_ ``defineClass``、``findClass``、双亲委派的接口约定

框架与组件
----------------------------------------
- `Apache Struts 安全公告 <https://struts.apache.org/security/>`_ S2 系列编号与影响版本
- `Spring Security 公告 <https://spring.io/security>`_ Spring 生态 CVE 的官方汇总
- `Apache Shiro 安全公告 <https://shiro.apache.org/security-reports.html>`_ Shiro 认证绕过与反序列化条目
- `Apache Tomcat 安全页 <https://tomcat.apache.org/security.html>`_ Tomcat 各版本 CVE 列表
- `Apache Commons OGNL <https://commons.apache.org/proper/commons-ognl/>`_ 表达式语法与求值入口

审计与防御基线
----------------------------------------
- `OWASP Top 10 <https://owasp.org/www-project-top-ten/>`_ 风险分类的通用语言
- `OWASP Deserialization Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html>`_ 白名单与过滤的落地做法
- `OWASP XXE Prevention Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html>`_ 各解析器的关闭方式
- `MITRE CVE 检索 <https://www.cve.org/>`_ 按组件与版本核 CVE 的原始来源

怎么用这一页
----------------------------------------
1. 判断行为对不对：先看官方文档，再看 JVM 规范，两者冲突时以规范为准
2. 判断漏洞成不成立：看安全公告的影响版本，再用公开研究确认利用条件
3. 写报告引用：优先引官方公告与规范，公开研究作为补充
4. 链接打不开时：到对应站点内搜标题关键词，不要凭记忆手写 URL

小结
----------------------------------------
原理：官方文档定行为，规范定契约，公开研究定可行性。
判据：一条结论至少要有"版本 + 行为 + 触发条件"三处出处。
动作：按主题找入口，引用时给标题与站点，不给二手转述。

参考链接
----------------------------------------
- `Java SE 文档 <https://docs.oracle.com/en/java/javase/17/docs/>`_
- `OWASP 官网 <https://owasp.org/>`_
