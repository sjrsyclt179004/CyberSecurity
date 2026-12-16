PHP 审计
========================================

入口与路由
----------------------------------------
PHP 应用常以单一入口分发请求，也可能是目录里散落的独立脚本。审计的第一步是确认请求如何到达业务代码。

- 单一入口：查看 ``.htaccess`` 或 nginx 的 rewrite 规则，确认参数如何映射到控制器与方法
- 多入口：全局搜索 ``$_GET`` / ``$_POST`` / ``$_REQUEST`` 的使用位置，再逐个回推调用方
- ``auto_prepend_file`` 会自动加载文件，注意其中是否存在全局过滤或隐藏逻辑
- 框架路由：ThinkPHP 看 ``route`` 目录与 ``Route::rule``，Laravel 看 ``routes/web.php`` 与 ``routes/api.php``

变量覆盖
----------------------------------------
- ``extract($_GET)`` 把用户参数变成变量，覆盖已有变量
- ``parse_str($str)`` 只传一个参数时，会把结果直接写进当前作用域
- ``foreach ($_GET as $k => $v) { $$k = $v; }`` 与 ``$$name`` 同理
- ``register_globals = On``\ （PHP 5.4 之前）与 ``import_request_variables`` 属历史风险
- 覆盖 ``$isLogin``、``$file``、``$table`` 这类关键变量，可导致鉴权绕过或注入

文件包含
----------------------------------------
- ``include`` / ``require`` 的参数可控即本地文件包含
- ``allow_url_include = On`` 时可包含远程文件，形成 RFI 与直接 RCE
- 伪协议：``php://filter`` 读源码、``php://input`` 执行请求体、``data://`` 执行代码、``phar://`` 触发反序列化
- PHP 5.3 之后路径截断基本失效，审计重点转向伪协议与日志包含
- 确认 ``open_basedir`` 是否生效，它决定了包含与读取的边界

反序列化
----------------------------------------
- 入口：``unserialize``、Session 反序列化、``phar://``、缓存与队列组件
- 魔术方法是寻找 POP 链的起点：``__wakeup`` / ``__destruct`` / ``__toString`` / ``__call``
- 常见跳板：文件写入、``call_user_func``、动态属性赋值
- 版本差异明显：``__wakeup`` 的绕过方式随版本变化，需结合 PHP 版本判断

命令与代码执行
----------------------------------------
- 命令类：``system`` / ``exec`` / ``shell_exec`` / ``passthru`` / ``popen`` / ``proc_open`` / 反引号
- 代码类：``eval`` / ``assert`` / ``create_function`` / ``preg_replace`` 的 ``/e`` 修饰符
- 回调类：``call_user_func``、``array_map``、``usort`` 的参数可控
- 检查 ``disable_functions`` 与 ``disable_classes``，它们决定落地后的可用手段

模板与框架
----------------------------------------
- ThinkPHP：注意 ``assign`` 的模板变量如何进入 ``{$var}`` 的编译过程，以及 ``fetch`` / ``display`` 的模板名可控
- ThinkPHP 历史漏洞多集中在路由解析、``_method`` 参数、多语言与日志包含
- Laravel：Blade 的 ``{!! !!}`` 不转义；``APP_DEBUG=true`` 时的调试页会泄露密钥与配置
- Laravel 的 Cookie 中间件会 ``unserialize`` 与解密，``APP_KEY`` 泄露即可构造载荷
- 通用：模板渲染最终走到 ``eval`` 的链路就是模板注入

配置项风险
----------------------------------------
- ``display_errors = On`` 泄露路径与 SQL 语句，为后续利用提供信息
- ``allow_url_include`` 与 ``allow_url_fopen`` 决定远程包含与远程读取
- ``magic_quotes_gpc`` 已废弃，不要依赖它做过滤
- ``expose_php``、``session.cookie_httponly``、``session.use_strict_mode`` 影响信息泄露与会话固定
- 生产环境关闭 ``xdebug``，否则会暴露堆栈与变量

审计清单
----------------------------------------
- 入口是否统一，是否存在未鉴权的遗留脚本（``install``、``test``、``phpinfo``）
- 所有输入点是否经过过滤，过滤函数能否被绕过
- 上传功能的类型校验、路径拼接、重命名策略
- SQL 拼接与预编译的使用情况，``ORDER BY`` 等无法预编译的位置
- 文件操作函数的路径是否来自用户，是否做了白名单
- 序列化入口与依赖库版本（参考 ``composer.lock``）中的已知漏洞
- 日志与缓存目录是否可写且可被 Web 访问

快速定位命令
----------------------------------------

::

    grep -rn "unserialize\|eval\|assert\|system\|shell_exec" --include=*.php .
    grep -rn "\$_GET\|\$_POST\|\$_REQUEST" --include=*.php . | head -n 50
    composer audit

参考链接
----------------------------------------
- `PHP Security Manual <https://www.php.net/manual/en/security.php>`_
- `OWASP Top 10 <https://owasp.org/www-project-top-ten/>`_
- `PortSwigger Web Security Academy <https://portswigger.net/web-security>`_
