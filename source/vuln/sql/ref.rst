SQL 注入参考索引
========================================

这一页解决什么问题
----------------------------------------
这是一页"该去哪查"的索引，不是知识本身。注入的细节太多，不可能全背下来；真正需要掌握的是"遇到哪个卡点，去查哪一类资料"。什么时候查：写 payload 卡住了、绕过被挡了、要确认某个数据库的行为、要给结论找一条可引用的出处。

本页怎么用
----------------------------------------
- 先判断卡在哪一层：语法层、数据库特性层、过滤层、还是工具层。
- 语法层与数据库特性层查官方手册，官方手册是唯一能确认"某版本到底支不支持"的地方。
- 过滤层查 bypass 类文章，看的是思路而不是抄 payload。
- 工具层查 cheatsheet 仓库，它们按数据库分好类，适合快速对照。
- 每一条链接都给了适用场景，别按顺序读，按需要查。
- 链接有时效性：文章里的 payload 可能对应某个已修复的版本，官方手册永远优先于二手文章。

靶场与练习
----------------------------------------
- `sqli-labs <https://github.com/Audi-1/sqli-labs>`_ 本地靶场，覆盖联合查询、盲注、二次注入等典型关卡。
- `PortSwigger Web Security Academy <https://portswigger.net/web-security>`_ 在线靶场，按注入类型分节，用来补单点手感。
- `vulhub <https://github.com/vulhub/vulhub>`_ 组件与框架漏洞环境，验证中间件层注入时用。

官方手册（判据的最终来源）
----------------------------------------
- `MySQL 8.0 Reference Manual <https://dev.mysql.com/doc/refman/8.0/en/>`_ 查函数、类型转换、``secure_file_priv`` 的确切语义；版本差异以它为准。
- `PostgreSQL Documentation <https://www.postgresql.org/docs/current/>`_ 查 ``COPY``、预定义角色、``pg_read_file`` 的权限要求。
- `Microsoft SQL Server Docs <https://learn.microsoft.com/en-us/sql/sql-server/>`_ 查 ``xp_cmdshell``、``OPENROWSET``、服务器角色的版本支持。
- `Oracle Database Documentation <https://docs.oracle.com/en/database/oracle/oracle-database/>`_ 查 ``UTL_FILE``、``UTL_HTTP``、``DBMS_XMLGEN`` 的权限与 ACL 限制。

Tricks
----------------------------------------
- `sqlmap time based inject 分析 <http://blog.wils0n.cn/archives/178/>`_ 看时间盲注的判定逻辑与统计方法，解决"延时到底算不算数"的疑问。
- `SQLInjectionWiki <https://github.com/NetSPI/SQLInjectionWiki>`_ 按数据库分类的注入技巧合集，遇到少见数据库时先查这里。
- `常见数据库写入 Webshell 汇总 <https://mp.weixin.qq.com/s/BucCNyCmyATdRENZp0AF2A>`_ 各库写文件的完整语句与前提对照，写文件失败时用来核对条件。
- `MSSQL数据库攻击实战指北 <https://mp.weixin.qq.com/s/uENvpPan7aVd7MbSoAT9Dg>`_ MSSQL 从注入到命令执行的完整链条，适合照着走一遍。

Bypass
----------------------------------------
- `SQL注入ByPass的一些小技巧 <https://mp.weixin.qq.com/s/fSBZPkO0-HNYfLgmYWJKCg>`_ 常见过滤规则与逐条替换思路。
- `Waf Bypass之道 <https://xz.aliyun.com/t/368>`_ 从解析差异讲绕过，先讲清"WAF 与应用解析不一致"这个根因。
- `MySQL Bypass Wiki <https://github.com/aleenzz/MYSQL_SQL_BYPASS_WIKI>`_ MySQL 定向的绕过大全，按过滤点组织。

NoSQL
----------------------------------------
- `NoSQL注入的分析和缓解 <http://www.yunweipai.com/archives/14084.html>`_ 讲清对象注入的成因，看一遍就知道为什么改类型能绕过。
- `NoSQL注入 <https://mp.weixin.qq.com/s/tG874LNTIdiN7MPtO-hovA>`_ 实战案例与利用链。

Cheatsheet
----------------------------------------
- `MSSQL Pentest Cheatsheet <https://github.com/Ignitetechnologies/MSSQL-Pentest-Cheatsheet>`_ MSSQL 渗透命令速查，含提权与外带。
- `PayloadsAllTheThings: SQL Injection <https://github.com/swisskyrepo/PayloadsAllTheThings>`_ 覆盖面最广的 payload 库，按场景分节。
- `PortSwigger Web Security Academy: SQLi <https://portswigger.net/web-security/sql-injection>`_ 带在线靶场的分节练习，用来补齐某一种注入的手感。

查完怎么落地
----------------------------------------
查到一条 payload 后不要直接丢进请求：先确认四条前提——数据库类型与版本、当前账号权限、目标路径是否可写、回显通道是否存在。四条里缺一条，语句就会失败，而失败原因往往被误判成"payload 不对"。先回 ``sql/classify`` 确认类型，再回 ``sql/cheatsheet`` 对应分页挑语句。

参考链接
----------------------------------------
- `OWASP: SQL Injection Prevention Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html>`_
- `OWASP WSTG: SQL Injection <https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection>`_