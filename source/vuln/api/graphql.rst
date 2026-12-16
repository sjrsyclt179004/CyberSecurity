GraphQL 安全
========================================

GraphQL 把“取什么数据”的决定权交给客户端。一个端点承载全部查询能力，鉴权无法再按 URL 做，只能下沉到字段与 resolver 层，这正是问题集中出现的地方。

内省与 schema 泄露
----------------------------------------
- 内省查询直接返回全部类型、字段、参数与描述，等于一份完整接口文档
- 关闭内省后仍可通过字段建议探测：报错 ``Did you mean "email"?`` 会泄露字段名
- schema 描述字段常残留内部字段、TODO、废弃接口的注释
- schema 来源不止内省：前端打包产物、Apollo 缓存、Playground 页面、移动端请求
- 拿到 schema 后应重点关注含 ``admin``、``internal``、``token``、``export`` 的类型与字段

::

    query IntrospectionQuery {
      __schema {
        types { name kind fields { name args { name type { name } } } }
      }
    }

    query {
      user(id: 1) { id email role internalNote }
    }

resolver 级鉴权
----------------------------------------
- 顶层有校验、关联没有：``order(id:)`` 校验归属，``order.user.email`` 不校验
- 片段复用：同一字段从不同父对象进入，绕过只在单一入口做的判断
- 聚合字段：``totalCount``、``stats`` 常由独立 resolver 计算，未套用同样的过滤条件
- 变更操作：``mutation`` 中的批量更新与删除，逐个对象校验容易漏
- 上下文缺失：``context`` 未携带身份时，resolver 容易退化为无鉴权
- 中间件顺序：鉴权放在日志、限流之后，异常时可能被跳过

放大与滥用
----------------------------------------
- 别名批量：单请求内多个别名指向同一字段，绕过基于请求数的限流
- 深层嵌套：``user { friends { friends { friends } } }`` 指数级放大查询量
- 指令滥用：``@include``、``@skip``、``@defer`` 改变执行路径，前置校验可能被绕过
- 变量类型缺失：变量未做类型与范围校验，直接进入下游查询构造，形成注入
- 订阅通道：WebSocket 建连时鉴权，后续订阅消息不再校验，可越权订阅他人事件
- 批处理：数组形式的多查询请求在一次 HTTP 调用中放大执行次数

::

    query {
      a: user(id: 1) { email }
      b: user(id: 2) { email }
      c: user(id: 3) { email }
    }

    subscription {
      orderUpdated(tenantId: "t-7") { id status amount }
    }

测试流程
----------------------------------------
- 先取 schema，再按类型逐个构造查询，优先关联字段、批量字段、统计字段
- 双账号对比：同一查询只改身份或只改 ID，比较返回内容
- 错误回显：堆栈、SQL 语句、内部主机名不应出现在 ``errors`` 中
- 观察耗时：单请求内逐步增加别名数量，确认是否存在复杂度限制
- 检查 ``__typename`` 与接口实现，枚举所有可能的子类型，避免只测到抽象类型
- 关注网关与后端差异：网关做了深度限制，但直连 GraphQL 端口可能完全放开

加固建议
----------------------------------------
- 生产环境关闭内省与 Playground，仅对受信运维网络开放
- 按查询深度、复杂度、别名数量、请求体大小设硬上限
- 每个 resolver 独立鉴权，字段级敏感数据单独做脱敏与权限判断
- 变量使用强类型与白名单校验，禁止拼接进下游查询
- 订阅通道在每条消息上重新校验身份与资源归属
- 持久化查询与查询白名单能显著缩小攻击面，但需要客户端配合改造
- 关闭批处理，或对批处理中的每个操作单独计数与限流

参考链接
----------------------------------------
- `GraphQL 官方文档 <https://graphql.org/learn/>`_
- `OWASP GraphQL Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html>`_
- `PortSwigger GraphQL API 测试 <https://portswigger.net/web-security/graphql>`_