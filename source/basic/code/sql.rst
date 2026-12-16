SQL 基础
========================================

简介
----------------------------------------

SQL 是声明式语言：描述要什么，由数据库决定怎么取。安全场景需要的语法范围其实很窄：单表查询、多表连接、子查询、聚合、集合运算，加上少量权限语句。这些足以读懂绝大多数注入点、构造联合查询、判断当前账号的权限边界。数据库产品与安全机制见 basic/db 篇，注入手法与绕过见 vuln/sql 章。

查询基础
----------------------------------------
- 基本形式：``SELECT 列 FROM 表 WHERE 条件 GROUP BY 列 HAVING 条件 ORDER BY 列 LIMIT n OFFSET m``
- ``WHERE`` 在聚合前过滤行，``HAVING`` 在聚合后过滤组；``ORDER BY 1`` 表示按第一列排序，常被用来探测列数
- 去重与空值：``DISTINCT`` 去重；判空用 ``IS NULL`` 与 ``IS NOT NULL``，与 ``NULL`` 做等值比较永远不成立
- 模糊匹配用 ``LIKE``，下划线匹配单字符，百分号匹配任意长度；不同数据库的转义字符不同
- 注释：行注释用 ``--`` 后接空格，MySQL 还支持井号；块注释用 ``/* */``，注释是注入中截断剩余语句的常用手段
- 字符串拼接：MySQL 用 ``CONCAT``，多数数据库支持双竖线，MySQL 默认把双竖线解释为逻辑或

多表与子查询
----------------------------------------
- 连接：``INNER JOIN`` 取交集，``LEFT JOIN`` 保留左表，``RIGHT JOIN`` 保留右表，``FULL JOIN`` 取并集（MySQL 不支持）
- ``CROSS JOIN`` 生成笛卡尔积，注入中常用来放大返回行数
- 子查询：标量子查询返回单值，可用于 ``SELECT`` 列表与 ``WHERE`` 比较；``IN`` 与 ``EXISTS`` 用于集合判断
- 派生表写在 ``FROM`` 后面必须给别名，部分数据库强制要求
- 相关子查询对外层每一行执行，性能差，但适合逐字符判断，是布尔盲注的常用结构

聚合与分组
----------------------------------------
- 聚合函数：``COUNT``、``SUM``、``AVG``、``MIN``、``MAX``；``COUNT(*)`` 统计行数，``COUNT(列)`` 忽略空值
- ``GROUP BY`` 按列分组，``HAVING`` 过滤组；严格模式下非聚合列必须出现在分组列表中
- 多行拼接函数：MySQL 用 ``GROUP_CONCAT``，PostgreSQL 与 SQL Server 用 ``STRING_AGG``，Oracle 用 ``LISTAGG``，是注入外带的常用手段
- 窗口函数配合 ``OVER`` 与 ``PARTITION BY`` 做排名与去重，新版数据库普遍支持

集合运算与联合查询
----------------------------------------
- ``UNION`` 去重，``UNION ALL`` 保留重复；列数必须相同，类型需兼容，部分数据库做隐式转换
- 注入中的用法：先用 ``ORDER BY n`` 或逐位增加列数探出列数，再把回显位替换成表达式
- 回显受限时改用报错注入、布尔盲注或时间盲注，不同数据库的函数与语法差异很大
- ``INTERSECT`` 与 ``EXCEPT`` 做集合交差，MySQL 8.0 之后才支持

常用函数
----------------------------------------
- 字符串：``SUBSTRING``、``LENGTH``、``CHAR_LENGTH``、``UPPER``、``LOWER``、``REPLACE``、``TRIM``
- 类型转换：``CAST`` 与 ``CONVERT``；隐式转换会让字符串与数字比较成立，这是绕过引号的思路来源
- 时间与延时：``NOW()``、``CURRENT_TIMESTAMP``；延时按数据库不同，MySQL 用 ``SLEEP``，PostgreSQL 用 ``PG_SLEEP``，SQL Server 用 ``WAITFOR DELAY``
- 系统信息：``VERSION()``、``USER()`` 或 ``CURRENT_USER``、``DATABASE()`` 或 ``DB_NAME()``，MySQL 还可用 ``@@version``
- 元数据：``information_schema.tables`` 与 ``information_schema.columns`` 基本通用；Oracle 用 ``ALL_TABLES`` 与 ``ALL_TAB_COLUMNS``

数据修改
----------------------------------------
- ``INSERT INTO t (a, b) VALUES (1, 2)``；批量插入写多组值，或用 ``INSERT ... SELECT`` 从查询结果导入
- ``UPDATE t SET a = 1 WHERE 条件``，缺 ``WHERE`` 会更新全表，是最常见的操作事故
- ``DELETE FROM t WHERE 条件``；``TRUNCATE TABLE`` 更快但不可回滚且重置自增
- 堆叠注入：语句用分号分隔，能否执行取决于驱动是否允许多语句，接口层往往默认禁止
- 文件与命令能力：MySQL 的 ``LOAD_FILE`` 与写文件语法、PostgreSQL 超级用户的过程调用、SQL Server 的 ``xp_cmdshell``

权限语句
----------------------------------------
- 授权：``GRANT SELECT, INSERT ON db.table TO 账号``；``GRANT ALL PRIVILEGES`` 应避免
- 回收：``REVOKE 权限 ON 对象 FROM 主体``；MySQL 修改权限后可能需要刷新权限表
- 查看：MySQL 用 ``SHOW GRANTS FOR 账号``，psql 用 ``\du``，通用做法是查系统表或系统视图
- 角色：``CREATE ROLE`` 后授予用户；角色继承过宽是权限审计中的高频问题

方言差异
----------------------------------------
- 标识符引用：MySQL 用反引号，PostgreSQL 与 Oracle 用双引号，SQL Server 用方括号
- 分页：MySQL 与 PostgreSQL 用 ``LIMIT`` 与 ``OFFSET``，Oracle 传统写法用 ``ROWNUM``，SQL Server 用 ``TOP`` 或 ``OFFSET FETCH``
- 字符串拼接与日期函数命名差异明显，跨库构造语句前先确认版本与权限
- 系统库与默认账号各不相同，识别数据库类型的技巧见 vuln/sql 的识别章节

参考链接
----------------------------------------
- `PostgreSQL: SQL 语法 <https://www.postgresql.org/docs/current/sql.html>`_
- `MySQL: SQL 语句 <https://dev.mysql.com/doc/refman/8.4/en/sql-statements.html>`_
- `SQLite 语法 <https://www.sqlite.org/lang.html>`_
