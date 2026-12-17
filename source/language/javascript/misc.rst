其他
========================================

本节导学
----------------------------------------
学完这一页，你能判断一次参数注入会不会升级成命令执行，能识别两种最小反调试写法，并说清浅拷贝为什么会让敏感字段重新暴露。
前置知识：Node 基础、对象与数组的复制语义。
工作中它出现在：链条接续判断、代码审计时的 sink 定位、动态分析的对抗判读。

为什么安全从业者要看这一页
----------------------------------------
这一页收的是零散但高频的判断点：Node 里哪个函数等于 shell、反调试的两种最小写法、拷贝为什么会让密码字段被顺带带出、以及一份可复用的 sink 清单。
它们不构成完整链条，却经常决定"这条链到底能不能接上"：一次 ``exec`` 就把参数注入升级成命令执行，一次浅拷贝就把敏感字段泄露到响应里。

命令执行
----------------------------------------
Node.js 的 ``child_process.exec`` 最终调用系统 shell，所以在参数可控时天然带命令拼接能力。
::

    const { exec, execSync } = require("child_process");
    exec("ping -c 1 " + host, (e, so) => console.log(so));   // host 可控即注入
    execSync("ls " + dir);                                   // 同上

应看到：``host`` 传入 ``127.0.0.1; id`` 时，输出里出现 ``id`` 的结果。原因是 ``exec`` 走 shell，``;`` 被 shell 解释。
对照写法 ``execFile("ping", ["-c", "1", host])`` 不经过 shell，参数里的分号只是普通字符。判断一个项目有没有命令注入，先看它用的是 ``exec`` 还是 ``execFile`` 与 ``spawn``。

反调试技巧
----------------------------------------
两种最小实现，常用于提高动态分析成本：
::

    console.log = function(){};                  // 让日志消失，掩盖行为
    setInterval(function(){ debugger; }, 1000);  // 定时断点，拖慢单步

应看到：控制台不再输出，DevTools 每秒停在断点处。判读时先恢复 ``console`` 原生实现（在 Console 里直接调 ``console.log`` 之前先打开一个新标签页更省事），再关掉断点按钮。

对象拷贝
----------------------------------------
浅拷贝只复制引用，源对象与副本指向同一份实体，一方改动另一方跟着变；深拷贝连引用指向的值一起复制，两者互相独立。
常见实现与边界：
- ``for...in``：只对第一层拷贝，嵌套对象仍是共享引用
- ``Object.assign()``：同样只有一层
- 展开运算符 ``...``：同上
- ``JSON.parse(JSON.stringify(obj))``：能深拷贝，但会丢掉函数、``undefined``、``Date`` 的原始类型，遇到循环引用直接抛错

安全含义有两个方向：浅拷贝会让"过滤后的字段"被嵌套对象重新带出来，深拷贝则会因为丢了类型而让下游校验失效。判断顺序永远是先看拷贝深度，再看拷贝后哪些字段还活着。

::

    const user = { name: "tom", secret: "TOKEN" };
    const shallow = { ...user };
    shallow.name = "jerry";
    console.log(user.name, shallow.name);   // tom jerry

    const nested = { a: { b: 1 } };
    const s2 = { ...nested };
    s2.a.b = 2;
    console.log(nested.a.b);                // 2，嵌套层仍共享

应看到：第一段输出 ``tom jerry``，第二段输出 ``2``。第二段说明"展开运算符不是深拷贝"，这是把敏感字段带出的常见原因。

常见 sink
----------------------------------------
- ``child_process``：``exec``、``execSync``、``spawn`` 的 shell 选项
- ``eval`` 与 ``new Function``：字符串变代码
- ``exec``：在 Web 框架里常指"执行子进程"的封装
- ``execSync``：同步执行，阻塞事件循环，检测特征更明显
- DOM 侧：``innerHTML``、``document.write``、``insertAdjacentHTML``

判读要点
----------------------------------------
- 参数可控 + ``exec`` 或 ``sh -c`` 组合，直接按命令执行评估
- 看到 ``console`` 被重写，先怀疑反调试，再继续
- 看到"过滤后再拷贝"，判断过滤发生在拷贝之前还是之后
- sink 清单用于快速定位，但危害仍取决于输入是否可控、编码是否经过转换

参考链接
----------------------------------------
- `Node.js child_process 文档 <https://nodejs.org/api/child_process.html>`_
- `OWASP：命令注入 <https://owasp.org/www-community/attacks/Command_Injection>`_
- `MDN：Object.assign <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/assign>`_
