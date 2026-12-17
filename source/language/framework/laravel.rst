Laravel 安全
========================================

本节导学
----------------------------------------
Laravel 的安全问题大多不是框架自身的编码缺陷，而是三处约定被误用：中间件分组、批量赋值、以及把 ``APP_KEY`` 当成普通配置项对待。一旦 ``APP_KEY`` 泄露，加密与签名体系整体失效。
学完这一节，你能从 ``route:list`` 出发把鉴权覆盖核一遍，能复现批量赋值与不转义输出，并能说明 ``APP_KEY`` 泄露后的影响面。
前置知识：PHP 反序列化与 phar 见 ``language/php/unserialize`` 与 ``language/php/phar``；中间件概念见 ``language/php/index`` 的请求处理小节。

框架请求链
----------------------------------------
- 入口：所有请求都进 ``public/index.php``，再加载 ``bootstrap/app.php`` 得到 HTTP Kernel
- 全局中间件：``TrustProxies``、``HandleCors``、``PreventRequestsDuringMaintenance``、``ValidatePostSize`` 依次执行
- 路由分组：``routes/web.php`` 套 ``web`` 组（含会话与 CSRF），``routes/api.php`` 套 ``api`` 组（默认无会话、无 CSRF）
- 路由与模型绑定：``Route::resource`` 与 ``Route Model Binding`` 按主键自动查库，控制器里没做授权判断就是水平越权
- 控制器与验证：``$request->validated()`` 只返回通过规则校验的字段，``$request->all()`` 返回全部输入
- 模型写入：``$fillable`` 白名单决定哪些字段可以被批量赋值
- 视图：Blade 的 ``{{ }}`` 自动转义，``{!! !!}`` 不转义
- 响应：Cookie 与 URL 签名都依赖 ``APP_KEY``

判据：看一份 Laravel 代码，先看 ``route:list`` 里每条路由挂了什么中间件，再看控制器有没有用 ``all()`` 直接建模型，最后看模板里有没有 ``{!! !!}``。三处能覆盖大部分问题。

常见配置错误
----------------------------------------
- ``APP_DEBUG=true`` 上线：异常页展示堆栈、环境变量与 SQL，Ignition 类组件在历史上还出现过可触发代码执行的解法入口
- ``APP_KEY`` 泄露或仍为空：可伪造加密 Cookie、签名 URL 与部分令牌，历史上也存在构造加密 payload 触发反序列化的利用方式
- ``.env`` 放在 Web 根目录且可访问：数据库口令与 ``APP_KEY`` 一并泄露
- ``Model::create($request->all())`` 配合 ``$guarded = []``：请求里多带一个 ``is_admin=1`` 就写进数据库
- ``api`` 分组默认没有鉴权：新增接口忘了加 ``auth:sanctum`` 就是匿名可访问
- Telescope、Horizon 等调试面板无访问控制就上线：请求、查询与任务队列全部公开
- ``unserialize`` 直接处理外部输入，或上传点可控且业务里对上传文件用 ``file_exists`` 一类函数：phar 反序列化入口

前置准备
----------------------------------------
- 起环境：``composer create-project laravel/laravel demo``，``cp .env.example .env``，``php artisan key:generate``
- 跑起来：``php artisan serve --host=0.0.0.0 --port=PORT``
- 建模型：``php artisan make:model Post -m``，加迁移字段后 ``php artisan migrate``
- 看路由：``php artisan route:list -v``，它直接列出每条路由与中间件

第一步：复现批量赋值
----------------------------------------
::

    // app/Models/User.php
    protected $guarded = [];          // 全部字段可写

    // 控制器
    public function update(Request $request, User $user)
    {
        $user->update($request->all());
        return response()->json(['ok' => true]);
    }

请求：``curl -X POST -d "name=test&is_admin=1" http://TARGET/api/users/2``

应看到：``is_admin`` 被写进数据库。判读要点：``$guarded = []`` 是唯一触发条件，改成 ``$fillable`` 白名单或 ``$request->validated()`` 即失效。

第二步：复现 Blade 不转义导致的 XSS
----------------------------------------
::

    {{-- resources/views/post.blade.php --}}
    <div>{{ $post->title }}</div>   {{-- 转义，安全 --}}
    <div>{!! $post->body !!}</div>  {{-- 不转义，可注入 --}}

请求：提交正文为 ``<img src=x onerror=alert(1)>`` 的文章，再打开列表页。

应看到：第一处显示为文本，第二处执行脚本。判读要点：``{!! !!}`` 与 ``@php`` 块是两个重点审查对象；后台可编辑邮件模板并直接编译时，还会升级成服务端模板注入。

第三步：确认调试页泄露了什么
----------------------------------------
::

    # .env
    APP_DEBUG=true
    APP_KEY=base64:...

触发方式：访问一个会抛异常的接口，或故意访问不存在的方法。

应看到：错误页含完整堆栈、``.env`` 里的变量、执行的 SQL、以及会话与 Cookie 内容。判读要点：``APP_DEBUG=false`` 时只返回 500 与通用提示；同时确认调试组件不在生产依赖里。

第四步：确认 .env 是否可被直接下载
----------------------------------------
::

    curl -s http://TARGET/.env
    curl -s http://TARGET/.git/config

应看到：返回文件内容说明 Web 服务器没拦截点号开头路径。判读要点：拿到 ``APP_KEY`` 后可以离线构造加密 Cookie；拿到数据库口令则直接连库，不必再打应用层。

第五步：确认反序列化与 phar 入口
----------------------------------------
::

    # 找显式反序列化
    grep -rn "unserialize(" app/ routes/ config/

    # 找 phar 触发点：上传路径进入文件函数
    grep -rnE "file_exists|filesize|getimagesize|md5_file" app/

应看到：命中处即为候选链起点。判读要点：``APP_KEY`` 已知时，构造加密的 Cookie 反序列化 payload 是历史常见路数；phar 则要求上传点可控且文件函数接收该路径。

修复
----------------------------------------
- 生产配置：``APP_DEBUG=false``，``APP_ENV=production``，``php artisan config:cache`` 后不再暴露环境变量
- 密钥：``APP_KEY`` 由部署流程生成并保密，泄露后立即轮换，同时让旧 Cookie 与签名 URL 全部失效
- 文件位置：``.env`` 放在 Web 根目录之外，Web 服务器显式拒绝点号开头的文件
- 批量赋值：只用 ``$fillable`` 白名单或 ``$request->validated()``，FormRequest 的规则要与可写字段一致
- 鉴权与授权：路由层统一挂 ``auth``，控制器内用 Policy 校验资源归属，不按主键直接取
- 模板：禁用 ``{!! !!}``，富文本先清洗再输出；不给用户编辑模板源码的能力
- 调试组件：Telescope 与 Horizon 仅非生产环境启用，并加 IP 白名单
- 传输：全站 HTTPS，``SESSION_SECURE_COOKIE=true``，``SameSite`` 设为 ``Lax`` 或 ``Strict``
- 依赖：框架与第三方包保持更新，重点跟反序列化与模板相关公告

参考链接
----------------------------------------
- `Laravel: 部署与优化 <https://laravel.com/docs/deployment>`_
- `Laravel: 授权与策略 <https://laravel.com/docs/authorization>`_
- `Laravel: 请求验证 <https://laravel.com/docs/validation>`_
- `OWASP: 批量赋值速查 <https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html>`_