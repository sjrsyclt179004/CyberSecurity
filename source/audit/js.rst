JS 审计
========================================

两类目标
----------------------------------------
- Node 后端：Express / Koa / Nest 等框架，代码在服务端执行，危害与其它后端语言一致
- 前端脚本：逻辑在浏览器中，重点在鉴权前置、DOM 型 XSS、敏感信息硬编码
- 同构应用（SSR）：同一份代码两端执行，服务端渲染路径也会成为注入点
- 判断依据：看 ``package.json`` 的依赖、构建配置（webpack/vite）与入口文件

Node 后端入口
----------------------------------------
- Express：``app.get`` / ``app.post`` 的路由，输入取 ``req.query`` / ``req.body`` / ``req.params``
- Koa：``ctx.request`` 与中间件洋葱模型，注意中间件顺序导致的鉴权遗漏
- Nest：``@Controller`` 与 ``@Get`` / ``@Post`` 装饰器，参数装饰器 ``@Query`` / ``@Body`` / ``@Param``
- 全局中间件：``app.use`` 的挂载顺序，错误处理中间件是否泄露堆栈

原型链污染
----------------------------------------
- 危险合并：``lodash.merge``、``Object.assign`` 深层递归实现、自定义的 ``extend``
- 关键键名：``__proto__``、``constructor``、``prototype``
- 常见来源：``JSON.parse`` 后的对象直接送入合并函数，或 qs 解析的结果
- 触发后果：修改全局对象属性，进而影响模板引擎、子进程参数、鉴权判断
- 审计方法：搜索 merge / assign / deepCopy，确认是否过滤了 ``__proto__`` 与 ``constructor``

命令与文件操作
----------------------------------------
- ``child_process.exec`` / ``execSync`` 走 shell，参数可控即命令注入
- ``spawn`` / ``fork`` 使用数组参数相对安全，但 ``shell: true`` 时风险再现
- 文件类：``fs.readFile`` / ``fs.writeFile`` / ``fs.createReadStream`` 的路径拼接
- ``path.join`` 不会阻止 ``../``，需要 ``path.resolve`` 之后再校验前缀
- 模板与序列化：``vm.runInNewContext``、``eval``、``new Function``、``serialize-javascript`` 的旧版本

SSRF 与请求转发
----------------------------------------
- ``axios`` / ``node-fetch`` / ``http.request`` 的目标 URL 来自用户
- 注意重定向跟随、协议白名单、内网地址段与云元数据地址的过滤
- 文件协议（``file://``）与 gopher 类协议在部分客户端中可用

模板注入与 XSS
----------------------------------------
- 服务端模板：EJS 的 ``<%= %>`` 与 ``<%- %>``、Pug 的 ``!{}``、Handlebars 的 ``{{{ }}}``
- 客户端：``innerHTML`` / ``outerHTML`` / ``document.write`` / ``insertAdjacentHTML``
- 前端框架的绕过：``v-html``、``dangerouslySetInnerHTML``、Angular 的 ``bypassSecurityTrust*``
- DOM 型：``location.hash`` 直接进入 ``eval`` 或 ``innerHTML``

客户端逻辑漏洞
----------------------------------------
- 鉴权只在前端：路由守卫、按钮隐藏、字段只读都不构成服务端校验
- 关键参数放在前端：价格、数量、角色、``isAdmin`` 由前端提交
- 敏感信息硬编码：API Key、内网地址、签名盐值出现在打包产物中
- 审计方法：读打包前的源码，或对产物做格式化和关键字搜索

依赖审计
----------------------------------------
- 清单：``package.json`` 与 ``package-lock.json``，注意直接依赖之外的传递依赖
- 命令：``npm audit``、``yarn audit``、``pnpm audit``，结合 SCA 平台看可达性
- 常见问题：原型链污染类库、旧版模板引擎、旧版 ``jsonwebtoken`` 的算法混淆
- 前端产物中的 sourcemap 会暴露完整源码，属信息泄露

审计清单
----------------------------------------
- 确认目标是后端、前端还是同构，列出路由与中间件顺序
- 搜索危险调用：eval/Function/exec/spawn/merge/innerHTML
- 检查每个输入点到 Sink 的过滤与类型校验
- 检查 JWT 校验（算法、密钥、过期）与 Session 实现
- 检查鉴权是否在服务端对每个接口生效
- 检查依赖漏洞与 sourcemap、密钥硬编码

快速定位命令
----------------------------------------

::

    grep -rn "eval(\|new Function\|child_process\|execSync" --include=*.js .
    grep -rn "__proto__\|Object.assign\|merge(" --include=*.js .
    npm audit --json

参考链接
----------------------------------------
- `OWASP Top 10 <https://owasp.org/www-project-top-ten/>`_
- `Node.js Security Best Practices <https://nodejs.org/en/learn/getting-started/security-best-practices>`_
- `PortSwigger Web Security Academy <https://portswigger.net/web-security>`_
