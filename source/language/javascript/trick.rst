Trick
========================================

本节导学
----------------------------------------
学完这一页，你能用纯内建对象造出括号与冒号，并解释每一步转换为什么发生。
前置知识：对象的隐式类型转换、``toString`` 的调用时机（见 ``javascript/scope``）。
工作中它出现在：判断过滤器为什么被绕过、读混淆载荷、写"到底该拦什么"的规则。

为什么安全从业者要看这一页
----------------------------------------
JavaScript 的隐式类型转换会调用对象的 ``toString``，而方法可以被"借用"到任意对象上。利用这一点，可以不用字母和数字就拼出括号、冒号这类符号，绕过只做字面量匹配的过滤器。
WAF 与前端过滤规则大多按字符集可疑度打分；能凭空造出符号，就等于绕过了"没有危险字符"这个前提。这一页给的是一类构造手法，jsfuck 风格载荷是它的极端形态。

原理
----------------------------------------
两个事实支撑整条链：
- ``RegExp.prototype.source`` 在原型对象上取值是 ``(?:)``，把它展开成对象就得到四个数字键，每个键的值刚好是一个符号
- ``obj + ""`` 会调用 ``obj.toString``；把别的函数赋给它，就让一个完全无关的函数替它做转换

类比：符号本身是"受管制品"，但工厂里到处都是能产出它的模具；过滤器只查成品，不查模具。

第一步：把正则源码展开成字符表
----------------------------------------
::

    console.log(RegExp.prototype.source);
    console.log({ ...RegExp.prototype.source });

应看到：先打印 ``(?:)``，再打印 ``{"0":"(","1":"?","2":":","3":")"}``。四个符号已经按序号摆在对象里了。

第二步：借一个函数当 toString
----------------------------------------
``Array.prototype.shift`` 的行为是"取出并删除第一个元素"，返回的就是索引 0 的值。把它挂成 ``toString``，加号运算时就会触发它。
::

    const empty = RegExp.prototype.flags;              // ""
    const regSource = { ...RegExp.prototype.source };
    regSource.toString = Array.prototype.shift;
    regSource.length = 4;

应看到：这一步没有输出，但对象的状态已经变了——它有四个字符、一个会把首元素弹出来的 ``toString``、以及 ``length`` 供 ``shift`` 计算。

第三步：一次一个符号
----------------------------------------
::

    const left  = regSource + empty;
    const quest = regSource + empty;
    const colon = regSource + empty;
    const right = regSource + empty;
    console.log(JSON.stringify(left + quest + colon + right));

应看到：``"(?:)"``。四次相加依次弹出 ``(``、``?``、``:``、``)``。到这里，四个符号已经由纯内建对象凭空造出，载荷里不需要出现任何可疑字符。

第四步：伪造一个正则实例
----------------------------------------
``RegExp.prototype.toString`` 按 ``/source/flags`` 的格式输出。把它借给普通对象，就能让任意对象"看起来像"正则。
::

    const xss = {};
    xss.source = "xss";
    xss.flags = "a";
    xss.toString = RegExp.prototype.toString;
    console.log(xss + "");

应看到：``/xss/a``。一个普通对象被转换成了正则字面量的文本形态。

判读要点
----------------------------------------
- 看到 ``.toString =`` 把内建方法赋给别的对象，先判断这段代码想伪造什么类型的转换结果
- 看到 ``{ ...RegExp.prototype.source }`` 或类似的展开，八成在做字符构造
- 看到大量 ``+""``、``[]+[]`` 一类表达式，按 jsfuck 风格去读，别逐字符找关键字
- 过滤器只做字面量匹配时，这类构造可以完整通过，判读要看"最终被求值的结果"而不是"输入里有没有黑名单字符"

常见坑
----------------------------------------
- 以为 ``RegExp.prototype.source`` 在实例上也一样：实例上取到的是它自己的模式串
- 忘了设 ``length``：``shift`` 依赖长度计算，不设就弹不出四次
- 把这类技巧当成漏洞本身：它只是"构造手段"，危害取决于构造出来的东西最后进到哪个 sink
- 在现代引擎上照抄老文章：部分借用手法已被收紧，实验前先按当前运行时验证一遍

参考链接
----------------------------------------
- `MDN：RegExp.prototype.source <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/RegExp/source>`_
- `MDN：对象到原始值的转换 <https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Data_structures>`_
- `jsfuck 项目 <https://jsfuck.com/>`_
