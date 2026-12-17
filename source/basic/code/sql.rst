SQL 入门
========================================

这一篇是教学篇
----------------------------------------
按“建表 → 查询 → 聚合 → 多表 → 修改数据 → 权限”的顺序讲，每步给可以直接运行的例子。学完应当能独立写出中等复杂度的查询，也能读懂别人写的 SQL 与 ORM 生成的语句。

准备一张表
----------------------------------------
::

    CREATE TABLE users (
      id        INTEGER PRIMARY KEY,
      name      VARCHAR(64) NOT NULL,
      role      VARCHAR(16) DEFAULT 'user',
      balance   DECIMAL(10,2) DEFAULT 0,
      created   DATE
    );

    INSERT INTO users (id, name, role, balance, created)
    VALUES (1, 'alice', 'admin', 100.00, '2026-01-01'),
           (2, 'bob',   'user',  20.50,  '2026-01-02');

常见类型：``INTEGER``、``VARCHAR(n)``、``TEXT``、``DECIMAL``、``DATE`` / ``TIMESTAMP``、``BOOLEAN``。金额用 ``DECIMAL`` 而不是浮点，避免精度问题。

查询基础
----------------------------------------
::

    SELECT id, name FROM users;                    -- 指定列
    SELECT * FROM users;                           -- 全部列（生产环境少用）
    SELECT name AS 用户名 FROM users;               -- 别名

    SELECT * FROM users WHERE role = 'admin';      -- 条件
    SELECT * FROM users WHERE balance > 50 AND role = 'user';
    SELECT * FROM users WHERE name LIKE 'a%';      -- 模糊匹配
    SELECT * FROM users WHERE id IN (1, 2);
    SELECT * FROM users WHERE created BETWEEN '2026-01-01' AND '2026-01-31';
    SELECT * FROM users WHERE role IS NULL;        -- 判空用 IS NULL

    SELECT * FROM users ORDER BY balance DESC;     -- 排序
    SELECT * FROM users LIMIT 10 OFFSET 20;        -- 分页

注意点：

- 字符串与日期要用引号，数字不用
- ``NULL`` 不参与等值比较，``= NULL`` 永远不成立，必须用 ``IS NULL``
- ``LIKE`` 的通配符是 ``%`` 与 ``_``，模式以 ``%`` 开头时通常无法用索引

聚合与分组
----------------------------------------
::

    SELECT COUNT(*) FROM users;
    SELECT role, COUNT(*) AS cnt FROM users GROUP BY role;
    SELECT role, AVG(balance) FROM users GROUP BY role HAVING AVG(balance) > 10;

- ``WHERE`` 在分组前过滤，``HAVING`` 在分组后过滤
- 除聚合函数外，``SELECT`` 里的列必须出现在 ``GROUP BY`` 中（严格模式的数据库会直接报错）

多表查询
----------------------------------------
::

    -- 内连接：只保留两边都匹配的行
    SELECT u.name, o.amount
    FROM users u JOIN orders o ON o.user_id = u.id;

    -- 左连接：保留左表全部行，右表缺失为 NULL
    SELECT u.name, o.amount
    FROM users u LEFT JOIN orders o ON o.user_id = u.id;

    -- 子查询
    SELECT name FROM users
    WHERE id IN (SELECT user_id FROM orders WHERE amount > 100);

    -- 合并结果集
    SELECT name FROM users
    UNION
    SELECT name FROM staff;

``JOIN`` 与 ``UNION`` 是注入里最常被利用的结构，读代码时看到它们要确认参数是怎么进来的。

修改数据
----------------------------------------
::

    INSERT INTO users (id, name, role) VALUES (3, 'carol', 'user');

    UPDATE users SET balance = balance - 10 WHERE id = 1;

    DELETE FROM users WHERE id = 3;

    BEGIN;
    UPDATE users SET balance = balance - 10 WHERE id = 1;
    UPDATE users SET balance = balance + 10 WHERE id = 2;
    COMMIT;                          -- 出错可 ROLLBACK

- ``UPDATE`` / ``DELETE`` 一定先写 ``WHERE`` 并先用 ``SELECT`` 验证命中范围
- 事务保证多条语句要么全成功要么全回滚
- 并发下要注意锁与隔离级别，避免丢失更新

索引与执行计划
----------------------------------------
::

    CREATE INDEX idx_users_role ON users(role);

    EXPLAIN SELECT * FROM users WHERE role = 'admin';

索引能加速等值与范围查询，代价是写入变慢、占空间。``EXPLAIN`` 看是否命中索引：出现全表扫描（``Seq Scan`` / ``type: ALL``）说明索引没生效，常见原因是函数包裹了列、类型不一致、``LIKE '%x'``。

权限
----------------------------------------
::

    CREATE USER app IDENTIFIED BY 'PASSWORD';
    GRANT SELECT, INSERT, UPDATE ON app.users TO app;
    REVOKE DELETE ON app.users FROM app;
    SHOW GRANTS FOR app;

原则：应用账号只给业务必需的最小权限，不要用 root 或 dbo 连数据库。

方言差异
----------------------------------------
- 分页：MySQL ``LIMIT/OFFSET``、PostgreSQL 同、SQL Server ``OFFSET FETCH`` 或 ``TOP``、Oracle ``FETCH FIRST`` 或 ``ROWNUM``
- 字符串拼接：MySQL ``CONCAT`` 或空格、SQL Server ``+``、Oracle 与 PostgreSQL ``||``
- 自增：MySQL ``AUTO_INCREMENT``、PostgreSQL ``SERIAL``/``IDENTITY``、SQL Server ``IDENTITY``
- 引号：MySQL 反引号、PostgreSQL 与 Oracle 双引号
- 注释：``--``、``#``、``/* */``

练习
----------------------------------------
1. 建 ``orders`` 表（id、user_id、amount、created），插入若干数据
2. 查询每个用户的订单总额，按金额降序
3. 找出没有任何订单的用户（提示：``LEFT JOIN`` + ``IS NULL``，或 ``NOT IN``）
4. 把余额低于 10 的普通用户余额统一加 5，并先 ``SELECT`` 验证影响行数
5. 给 ``orders(user_id)`` 建索引，用 ``EXPLAIN`` 对比前后执行计划

安全视角
----------------------------------------
- 参数化查询是唯一可靠的注入防护；拼接字符串、拼接排序字段与表名都是风险点
- 应用账号权限过大，会让一次注入直接变成全库读取
- 报错信息回显到前端，等于把表结构送给攻击者
- ``ORDER BY``、``LIMIT``、动态表名无法参数化，只能用白名单校验

参考链接
----------------------------------------
- `MySQL 官方文档 <https://dev.mysql.com/doc/>`_
- `PostgreSQL 官方文档 <https://www.postgresql.org/docs/>`_
- `SQLBolt 交互式教程 <https://sqlbolt.com/>`_
- `OWASP SQL Injection Prevention <https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html>`_