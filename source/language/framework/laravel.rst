Laravel 安全
========================================

Laravel 的安全问题大多不是框架自身的编码缺陷，而是三处约定被误用：中间件分组、批量赋值、以及把 ``APP_KEY`` 当成普通配置项对待。一旦 ``APP_KEY`` 泄露，加密与签名体系整体失效。

路由与中间件
----------------------------------------
- 路由定义在 ``routes/web.php`` 与 ``routes/api.php``，两者默认套用不同的中间件组，``api`` 组默认没有会话与 CSRF。
- 中间件顺序决定鉴权是否真正生效，后置注册的 ``auth`` 可能被更早的控制器动作绕过。
- 路由参数与模型绑定（Route Model Binding）会按主键自动查库，若控制器没有授权判断，就是典型的水平越权。
- 排查要点：列出全部路由（``php artisan route:list``），逐条确认是否有鉴权中间件与授权策略。

Blade 模板
----------------------------------------
- ``{{ }}`` 自动做 HTML 转义，``{!! !!}`` 不转义。用户可控内容进入不转义输出即为存储型 XSS。
- ``@php`` 块与自定义指令容易把业务逻辑混进模板，间接放大注入面。
- 让用户控制模板源码（例如后台可编辑邮件模板且直接编译）等于把服务端模板注入拱手让人。

批量赋值
----------------------------------------
- ``Model::create($request->all())`` 配合 ``$guarded = []`` 时，请求里多带一个 ``is_admin=1`` 就会写进数据库。
- 正确做法是显式 ``$fillable`` 白名单，或使用 ``$request->validated()`` 的结果，而不是整包传入。
- 表单请求（FormRequest）的校验规则要与可写字段保持一致，避免“校验了但没过滤”。

反序列化与加密
----------------------------------------
- ``unserialize`` 直接处理外部输入时，可配合 ``__destruct`` 与 ``__wakeup`` 构造利用链，Laravel 自身组件历史上提供过多个可用 gadget。
- 队列 payload 与缓存驱动同样承载序列化数据，若存储介质可被写入，链条就打通了。
- ``APP_KEY`` 泄露意味着可以伪造加密 Cookie、签名 URL 与部分令牌；历史上存在通过构造加密 payload 触发反序列化并执行代码的利用方式。
- phar 反序列化在文件操作函数上即可触发，注意上传点与文件处理逻辑的组合。

调试与面板暴露
----------------------------------------
- ``APP_DEBUG=true`` 时异常页会展示堆栈、环境变量与 SQL，配合 Ignition 类组件还出现过可触发代码执行的解法入口。
- Telescope、Horizon 等调试面板若未加访问控制就上线，等于把请求、查询与任务队列全部公开。
- ``.env`` 被放到 Web 根目录可访问时，数据库口令与 ``APP_KEY`` 一并泄露。

加固建议
----------------------------------------
- 生产环境 ``APP_DEBUG=false``，并确保调试组件不在生产依赖中。
- ``.env`` 放在 Web 根目录之外，Web 服务器显式拒绝访问点号开头的文件。
- 全站 HTTPS，设置 ``SESSION_SECURE_COOKIE``、``SameSite``，Cookie 与 URL 签名都依赖正确的 ``APP_KEY`` 与轮换策略。
- 路由层统一挂载鉴权与授权，控制器内针对资源做策略检查，避免只按主键取数据。
- 关闭不需要的门面与调试路由，Telescope 仅在非生产环境且加 IP 白名单时启用。
- 依赖与框架保持更新，关注安全公告中的反序列化与模板相关条目。

参考链接
----------------------------------------
- `Laravel <https://laravel.com/>`_
- `OWASP Mass Assignment Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html>`_
- `OWASP Cross Site Scripting Prevention Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html>`_
