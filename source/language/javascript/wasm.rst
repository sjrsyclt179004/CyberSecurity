WebAssembly
========================================

本节导学
----------------------------------------
学完这一节，你能用几十个字节的模块跑通"定义—实例化—调用"，能读出导出表与线性内存的边界，并能说清 Wasm 的各项安全措施分别挡掉了什么。
前置知识：浏览器执行模型、``Uint8Array``、模块导入导出（见 ``javascript/engine``）。
工作中它出现在：分析钓鱼页里异常的内嵌 Wasm、审计用 Wasm 做前端加密或风控的实现、判断 Wasm 能不能突破页面沙箱。

原理
----------------------------------------
Wasm 是一种分发格式，不是处理器指令。它被编译成中间字节码，浏览器加载时再转成机器码，所以比同等 JavaScript 快；代价是它必须寄生在 JavaScript 的沙箱里。
类比：Wasm 是集装箱，装卸全程由码头负责；集装箱再有杀伤力，也只能停在码头划好的堆场里。
因果链：Wasm 没有系统调用能力 → 输入输出必须经过宿主提供的导入函数 → 网络、DOM、文件全由 JS 侧的导入决定 → 因此 Wasm 的安全边界等于"你给了它哪些导入"。
内存是另一条链：Wasm 的线性内存是一块 ``ArrayBuffer``，由宿主创建或由模块声明；Wasm 只能看到自己那块，返回字符串时返回的是偏移量而不是引用。

分类与判断
----------------------------------------
按加载形态分，判据是"代码怎么进页面"。
- 独立 ``.wasm`` 文件：``fetch`` 后 ``instantiateStreaming``，可以单独抓下来分析
- 内嵌字节数组：字符串或 base64 藏在 JS 里，静态扫描要解一层
- 现场生成：少见但存在，抓不到固定文件，只能从运行时下手
按导入面分，判据是"宿主给了什么能力"。
- 只给 ``memory`` 与数学函数：能力最小
- 给了网络请求包装：能力被放大，攻击面转移到该包装函数
- 给了 DOM 写入：等于把 XSS 的 sink 交给 Wasm 的调用方
按利用视角分，判据是"边界在谁手上"。
- 内存越界：Wasm 侧直接 trap，不会静默读写宿主内存
- 表调用：只能调函数表里的编号，类型签名不符即失败
- 宿主导入：唯一能出圈的通道，也是真实风险最集中的地方

前置知识速查
----------------------------------------
- 模块头四字节 ``00 61 73 6d``，紧接着四字节版本 ``01 00 00 00``
- 段结构：id、长度（LEB128）、内容；顺序固定，重复段非法
- ``WebAssembly.Module`` 只做校验，``WebAssembly.Instance`` 才可调用
- ``instance.exports`` 里是函数与内存，``instance.exports.memory.buffer`` 是 ``ArrayBuffer``
- 越界访问抛 ``RuntimeError: memory access out of bounds``

环境准备
----------------------------------------
- Node.js 18 以上即可，完整支持 ``WebAssembly``，本节实验不需要浏览器
- 可选工具：``wabt`` 的 ``wat2wasm``，把可读文本编译成字节
- 浏览器：Chrome DevTools，用于观察 ``instantiateStreaming`` 与导入对象
- 靶场：把 ``.wasm`` 放本地 HTTP 根目录，地址写 TARGET:PORT

第一步：手写一个最小模块并调用
----------------------------------------
::

    // wasm1.js
    const bytes = new Uint8Array([
      0,97,115,109,1,0,0,0,          // \0asm 与版本 1
      1,7,1,96,2,127,127,1,127,      // type 0: (i32,i32)->i32
      3,2,1,0,                       // func: 使用 type 0
      7,7,1,3,97,100,100,0,0,        // export "add" -> func 0
      10,9,1,7,0,32,0,32,1,106,11    // code: local.get 0/1、i32.add、end
    ]);
    const mod = new WebAssembly.Module(bytes);
    const inst = new WebAssembly.Instance(mod, {});
    console.log(Object.keys(inst.exports));
    console.log(inst.exports.add(1, 2));

应看到：先打印 ``[ 'add' ]``，再打印 ``3``。四十个字节里已经包含函数签名、导出表、函数体三样东西，这是后面所有分析的骨架。

第二步：把导入面显式画出来
----------------------------------------
Wasm 想输出一行字，必须由宿主提供函数。下面这个模块导入 ``env.log``，导出 ``run``：
::

    const A = new Uint8Array([
      0,97,115,109,1,0,0,0,
      1,5,1,96,1,127,0,                     // type: (i32)->()
      2,11,1,3,101,110,118,3,108,111,103,0,0, // import env.log -> func 0
      3,2,1,0,                               // func 1 使用 type 0
      7,7,1,3,114,117,110,0,1,               // export "run" -> func 1
      10,8,1,6,0,32,0,16,0,11                // local.get 0、call 0、end
    ]);
    const inst = new WebAssembly.Instance(new WebAssembly.Module(A), {
      env: { log: (n) => console.log("wasm says:", n) }
    });
    inst.exports.run(7);
    console.log(WebAssembly.Module.imports(new WebAssembly.Module(A)));

应看到：``wasm says: 7``，随后打印导入表，其中 ``module`` 为 ``env``、``name`` 为 ``log``。
这条调用就是"出圈通道"的全部，审计 Wasm 时先列 ``imports``，就知道它能把什么送出去。

第三步：跑在线性内存边界上
----------------------------------------
::

    const mem = new WebAssembly.Memory({ initial: 1 });   // 1 页 = 64 KiB
    let view = new Uint8Array(mem.buffer);
    console.log("size:", view.length);
    view[0] = 65;
    console.log("first byte:", view[0]);
    mem.grow(1);
    view = new Uint8Array(mem.buffer);
    console.log("after grow:", view.length);

应看到：``size: 65536``、``first byte: 65``、``after grow: 131072``。
``grow`` 会替换 ``buffer``，旧视图随之失效——这是写 Wasm 工具时最常见的 bug，必须重新取视图。

第四步：观察越界 trap
----------------------------------------
下面这个模块声明 1 页内存，导出的 ``boom`` 故意读一个远离边界的偏移：
::

    const B = new Uint8Array([
      0,97,115,109,1,0,0,0,
      1,5,1,96,0,1,127,          // type: ()->i32
      3,2,1,0,
      5,3,1,0,1,                 // memory: min 1 页
      7,8,1,4,98,111,111,109,0,0,// export "boom" -> func 0
      10,12,1,10,0,65,191,141,134,4,40,2,0,11  // i32.const 8488639、i32.load、end
    ]);
    const inst = new WebAssembly.Instance(new WebAssembly.Module(B), {});
    try { inst.exports.boom(); } catch (e) { console.log(e.constructor.name, "-", e.message); }

应看到：``RuntimeError - memory access out of bounds``。这是 Wasm 与传统 native 漏洞的分水岭：越界是受控失败，不会悄悄改写别人的内存。

第五步：从浏览器侧看加载链
----------------------------------------
::

    const resp = await fetch("http://TARGET:PORT/mod.wasm");
    const { instance } = await WebAssembly.instantiateStreaming(resp, { env: { log: console.log } });
    console.log(Object.keys(instance.exports));

应看到：Network 面板出现一条 ``mod.wasm`` 请求，响应类型是 ``application/wasm``。
MIME 不对时 ``instantiateStreaming`` 会失败，改用 ``instantiate(await resp.arrayBuffer())`` 可以绕开，这一条在分析异常页面时很实用。

验证与判读
----------------------------------------
- 成功标志：``instance.exports`` 里有预期函数，且调用返回值与签名一致。
- 失败先查三件事：段的顺序与长度是否写错（最常见是 ``CompileError``）、导入对象的键名是否与 ``imports`` 一致、``memory`` 增长后是否还在用旧视图。
- 判读技巧：拿到可疑 ``.wasm`` 先跑 ``WebAssembly.Module.imports()`` 与 ``exports()``，两张表就能给出"它能做什么"的边界。

常见坑
----------------------------------------
- 认为 Wasm 能读写宿主内存：它只有自己的线性内存，越界即 trap。
- 以为二进制就安全：字节码可反编译成近似源码，字符串常量与导入表尤其明显。
- 忘了 ``instantiateStreaming`` 的 MIME 要求，把加载失败误判为目标防护。
- ``grow`` 之后继续用旧 ``Uint8Array``，读到全零还以为数据被清空。
- 只审 JavaScript：真正的能力边界在导入函数上，JS 侧给了求值包装才是问题。

练习
----------------------------------------
1. 用 ``wat2wasm`` 写一个导出 ``sub`` 的模块，与第一步的字节数组对照，指出每一段的 id。
2. 给模块加一个 ``memory`` 导出，在 JS 里写入字符串，再让 Wasm 函数按偏移读第一个字节。
3. 写脚本：输入任意 ``.wasm`` 文件，打印全部 imports 与 exports。
4. 构造一个导入求值函数的宿主，说明这属于什么级别的风险，以及它和 Wasm 本身有没有关系。
5. 抓一个真实站点上的 ``.wasm``，用第三步的方法定位其中的明文常量，写出判读结论。

小结
----------------------------------------
Wasm 快，是因为它被编译成机器码；它安全，是因为所有出圈动作都要经过宿主导入。审计顺序永远是导入表、导出表、线性内存里的常量。

参考链接
----------------------------------------
- `WebAssembly 安全模型 <https://webassembly.org/docs/security/>`_
- `MDN：WebAssembly <https://developer.mozilla.org/zh-CN/docs/WebAssembly>`_
- `Node.js WebAssembly 支持 <https://nodejs.org/api/globals.html>`_
