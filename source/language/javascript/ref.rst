参考链接
========================================

本节导学
----------------------------------------
这一页按"遇到哪类问题查哪份资料"组织，用来在写结论前快速把口径对齐：规范看语义，官方文档看行为，议题材料看攻击形态。
前置知识：无，读完本章其余页面再来效果更好。
工作中它出现在：写审计报告、复现结论、核对版本边界。

为什么安全从业者要看这一页
----------------------------------------
这一页不是书签堆，而是"遇到哪类问题该查哪份资料"的路由表。规范原文用来确认语义，社区文章用来找攻击形态，官方文档用来确认当前版本的函数行为。
按下面的分组取用：判断语法与语义查第一组，判断漏洞能不能打查第二、三、四组，动手实验查最后一组。

规范与语义
----------------------------------------
- `ECMAScript Language Specification <https://tc39.es/ecma262/>`_ 当前版本，语义判断的最终依据
- `ECMA-262 5.1 版（历史存档） <http://www.ecma-international.org/ecma-262/5.1/#sec-15.3.4.5>`_ 查 ``__proto__`` 与旧语义时用得上
- `MDN JavaScript 参考 <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript>`_ 每个内建方法的行为与浏览器兼容性

原型链与污染
----------------------------------------
- `MDN：Object.prototype.__proto__ <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/proto>`_ 访问器的规范行为
- `PortSwigger：Prototype pollution <https://portswigger.net/web-security/prototype-pollution>`_ 客户端与服务端两侧的成因与利用，配套在线实验
- `Prototype pollution attack（NorthSec 2018） <https://github.com/HoLyVieR/prototype-pollution-nsec18>`_ 议题材料，含构造细节
- `js prototype 讨论 <https://www.zhihu.com/question/34183746>`_ 中文语境的直观解释，用于建立初始模型

反序列化与命令执行
----------------------------------------
- `Exploiting Node.js deserialization bug for RCE <https://opsecx.com/index.php/2017/02/08/exploiting-node-js-deserialization-bug-for-remote-code-execution/>`_ 函数标记加立即调用的经典复现
- `node-serialize（npm） <https://www.npmjs.com/package/node-serialize>`_ 载荷格式与版本信息
- `Node.js child_process <https://nodejs.org/api/child_process.html>`_ ``exec`` 与 ``execFile`` 的差别就看这一页

沙箱、引擎与 WebAssembly
----------------------------------------
- `Node.js vm <https://nodejs.org/api/vm.html>`_ 上下文隔离的实际能力边界
- `vm2 项目 <https://github.com/patriksimek/vm2>`_ 逃逸公告与版本修复记录
- `isolated-vm <https://github.com/laverdet/isolated-vm>`_ 真隔离方案，用来对照
- `WebAssembly 安全模型 <https://webassembly.org/docs/security/>`_ 函数表、类型签名、控制流完整性
- `V8 文档 <https://v8.dev/docs>`_ 解释器与优化编译器的分工

前端对抗与检测
----------------------------------------
- `JavaScript 反调试技巧 <http://www.freebuf.com/articles/system/163579.html>`_ 常见反调试手法的汇总
- `XSS 前端防火墙 <http://fex.baidu.com/blog/2014/06/xss-frontend-firewall-3.html>`_ 从防御视角看前端检测能做到什么
- `javascript 防劫持 <https://github.com/scscms/guardJs/>`_ 前端完整性校验的一种工程实现

编码与转义
----------------------------------------
- `OWASP：XSS 防御速查表 <https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html>`_ 按上下文给出的转义规则，判断"该在哪一层编码"最快的一页
- `MDN：encodeURIComponent <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent>`_ 编码层级混淆时对照用
- `CWE 分类目录 <https://cwe.mitre.org/>`_ 写报告时统一术语与编号

依赖与版本
----------------------------------------
- `npm audit 文档 <https://docs.npmjs.com/cli/v10/commands/npm-audit>`_ 用官方手段先过一遍已知问题
- `语义化版本 <https://semver.org/lang/zh-CN/>`_ 判断"升到哪个版本才算修好"的依据
- `Socket.dev <https://socket.dev/>`_ 看依赖行为变化，而不只看版本号

术语与分类
----------------------------------------
- `OWASP Top 10 <https://owasp.org/www-project-top-ten/>`_ 报告与沟通时的通用分类
- `MITRE ATT&CK <https://attack.mitre.org/>`_ 描述行为链时的统一语言，按战术与技术编号引用

实验与靶场
----------------------------------------
- `PortSwigger Web Security Academy <https://portswigger.net/web-security>`_ 客户端原型链污染与 DOM XSS 的在线关卡
- `PayloadsAllTheThings <https://github.com/swisskyrepo/PayloadsAllTheThings>`_ 按漏洞类型组织的载荷清单
- `OWASP 攻击分类 <https://owasp.org/www-community/attacks/>`_ 术语与判据的统一口径

使用建议
----------------------------------------
- 先查规范再查文章：文章的结论经常绑定某个版本，规范不会
- 复现前确认运行时版本，Node 与浏览器的小版本差异足以让一条链失效
- 引用链接时记录访问日期，这类页面改版频繁
- 遇到只有结论没有原始请求的文章，按"未验证"处理，自己补一次最小实验
- 每条结论都要能落到一行命令或一条请求上，否则只当假设
- 资料之间冲突时，以当前运行时的实测为准，并把实测环境写进结论

把运行时版本与能力探测记在同一行，复现结论才有意义：
::

    node -p "process.version + ' ' + (typeof structuredClone)"

应看到：形如 ``v24.13.0 function``，前半是版本，后半是能力探测结果。
