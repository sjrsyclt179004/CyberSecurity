Web 开发基础
========================================

简介
----------------------------------------

Web 漏洞绝大多数出现在“数据从客户端到服务端、再到存储”这条路径上，而这条路径的形状由框架和中间件决定。理解一个请求经过哪些组件、状态存在哪里、参数如何被解析，比记住 payload 更有价值：同一个注入点在 Spring 与 PHP 下的利用方式完全不同，原因在于解析器与默认编码。本篇给出后端开发与部署的通用模型，作为后续漏洞章节的公共背景。

前后端交互模型
----------------------------------------
- 浏览器发起请求，经 CDN 或反向代理到达应用服务，应用再访问缓存、数据库、消息队列后返回响应
- 服务端渲染由后端拼出 HTML；单页应用先下发静态资源，再由浏览器用 XHR 或 fetch 调用接口渲染
- 前后端分离后，鉴权从前端会话迁移到接口的 Token，认证逻辑集中到网关或过滤器
- 移动端与小程序调用同一套接口，接口兼容与鉴权设计直接影响攻击面
- 关键结论：前端校验只是体验，服务端必须重新校验；隐藏字段、HTML 注释、JS 里的接口列表都是测试入口

HTTP 请求与响应
----------------------------------------
- 报文四段：请求行、头部、空行、正文；方法语义为 GET 取、POST 提交、PUT 全量替换、PATCH 局部修改、DELETE 删除
- 关键请求头：``Host``、``Content-Type``、``Content-Length``、``Transfer-Encoding``、``Cookie``、``Authorization``、``Referer``、``Origin``
- 关键响应头：``Set-Cookie``、``Location``、``Content-Security-Policy``、``Access-Control-Allow-Origin``、``Server``
- 无状态是 HTTP 的本质，会话靠 Cookie 或 Token 在应用层重建，因此禁用 Cookie 后仍可用自定义头传递会话
- 报文边界歧义：``Content-Length`` 与 ``Transfer-Encoding`` 冲突时，代理与后端理解不一致，这就是请求走私的根源

状态码要点
----------------------------------------
- 分类：1xx 信息、2xx 成功、3xx 重定向、4xx 客户端错误、5xx 服务端错误；语义比字面更重要
- 200 返回错误 JSON 是常见实现，业务码在正文里，测试时不能只看状态码
- 301 与 302 可能把 POST 改成 GET，303 强制 GET，307 与 308 保留方法与正文；跨域重定向可能造成凭据泄露
- 401 表示未认证，403 表示已认证但无权限，二者差异常被用来枚举资源与判断越权
- 错误页是否回显堆栈、404 与 403 的差异，都是信息泄露点

API 风格
----------------------------------------
- REST：以资源为中心，用方法表达动作，路径带资源 ID；越权测试的核心是替换 ID
- GraphQL：单一端点，查询由客户端构造；风险在字段级授权缺失、内省暴露 schema、深层嵌套导致复杂度攻击
- RPC 风格（gRPC、JSON-RPC、Dubbo、SOAP）：以方法为中心，参数带业务含义，参数篡改与越权更隐蔽
- 无论哪种风格，鉴权都应绑定到“对象”而不只是“路由”，否则横向越权必然存在

数据格式
----------------------------------------
- ``application/json``：主流接口格式，注意 ``Content-Type`` 与实际解析器错配，把 JSON 当表单解析是绕过 WAF 的常规手法
- ``application/x-www-form-urlencoded``：传统表单，参数用 ``&`` 分隔；同名参数取第一个还是最后一个由框架决定
- ``multipart/form-data``：文件上传，边界由 ``boundary`` 决定，文件名与各部分 ``Content-Type`` 均可伪造
- ``text/xml``：注意 XXE 与实体扩展；``application/soap+xml`` 常见于老系统对接
- 参数污染：同名参数在代理、容器、框架各层取值不一致，是鉴权绕过与缓存键错配的常见成因

会话形态
----------------------------------------
- Cookie 加 Session：服务端保存状态，客户端只持有 ``JSESSIONID`` 或 ``PHPSESSID`` 一类随机 ID；风险在会话固定、登录后不轮换、并发会话无限制
- Cookie 属性：``HttpOnly`` 阻断脚本读取，``Secure`` 限定 HTTPS，``SameSite`` 限制跨站携带，缺一个都会放大 XSS 与 CSRF 的影响
- JWT：自包含，签名保护完整性但不保密；必须校验算法、拒绝 ``none``、校验 ``iss`` 与 ``aud`` 与 ``exp``，并支持吊销
- 不透明服务端 Token：查库或查缓存，便于吊销，但要防枚举与超时缺失
- 单点登录把会话责任转给身份提供方，风险集中在回调地址校验与 ``state``、``RelayState`` 校验

反向代理与负载均衡
----------------------------------------
- Nginx、Apache、IIS 常做 TLS 终止与路由，应用看到的是代理之后的请求；``X-Forwarded-For`` 与 ``X-Real-IP`` 可被客户端伪造，除非代理显式覆盖
- 路径处理差异（``/a/../b``、重复斜杠、URL 编码、大小写）是访问控制绕过与缓存欺骗的温床
- 缓存键决定是否共享：``Cache-Control``、``Vary``、``Age`` 共同作用，键里不含 Cookie 或身份信息就会造成越权读取
- 会话粘滞与后端不一致（不同版本、不同配置）会让测试结果时好时坏，需固定后端或反复验证
- 常见配置错误：``proxy_pass`` 末尾斜杠导致的路径拼接差异、``merge_slashes`` 开关、未清理的 ``Host`` 头

常见服务器与中间件
----------------------------------------
- Nginx：配置在 ``nginx.conf`` 与 ``conf.d``，关注 ``location`` 匹配优先级、``alias`` 与 ``root`` 的差异、``autoindex``
- Apache：``httpd.conf`` 与 ``.htaccess``，关注 ``AllowOverride``、``mod_rewrite`` 规则、``Require`` 指令
- IIS：``applicationHost.config`` 与 ``web.config``，关注处理程序映射、ISAPI 扩展、短文件名与 ``WebDAV``
- Tomcat：``server.xml``、``context.xml``、``web.xml``，关注 manager 应用、AJP 端口、JSP 上传后能否解析
- 中间件默认页、示例应用、管理端口是自动化扫描最先命中的目标

服务端渲染与单页应用的测试差异
----------------------------------------
- 服务端渲染：漏洞面在模板与后端，反射型问题看服务端拼串，注意模板注入与服务端包含
- 单页应用：业务逻辑在 JS 里，接口与参数名从打包产物提取，``sourceMappingURL`` 与未压缩 chunk 是信息源
- 单页应用的前端路由不产生服务端请求，爬虫抓不到页面，必须从接口流量出发做测试
- 同构渲染时同一份数据既进 HTML 也进 JS，转义上下文判断错误会同时产生 XSS 与服务端渲染问题

参考链接
----------------------------------------
- `MDN: HTTP 指南 <https://developer.mozilla.org/zh-CN/docs/Web/HTTP>`_
- `RFC 9110: HTTP 语义 <https://www.rfc-editor.org/rfc/rfc9110>`_
- `OWASP Web Security Testing Guide <https://owasp.org/www-project-web-security-testing-guide/>`_
- `PortSwigger Web Security Academy <https://portswigger.net/web-security>`_
