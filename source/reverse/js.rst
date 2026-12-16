JS 逆向
========================================

目标
----------------------------------------
JS 逆向的目标是把页面或客户端里的关键逻辑还原成可读、可复现的代码：找到加密入口，弄清参数如何生成，然后在本地得到与浏览器一致的结果。

- 定位加密入口：搜索参数名以及 ``encrypt``、``sign``、``md5``、``CryptoJS`` 等关键字
- 理清调用链：从发请求的位置反推，区分签名参数、加密体与普通字段
- 还原算法：把混淆代码整理成等价实现，用已知输入输出比对
- 复现环境：在 Node 中补齐浏览器对象，把同一段逻辑跑通

方法
----------------------------------------
- 格式化与去混淆：先美化与重命名，再处理字符串数组、控制流平坦化与死代码
- 断点调试：在 Sources 面板下 XHR/fetch 断点，回溯调用栈定位发请求的代码
- hook 关键函数：重写 ``JSON.stringify``、``XMLHttpRequest.send``、``window.btoa`` 打印入参
- 替换实现：把加密函数换成打印版本，直接观察明文与密文的对应关系
- 全局搜索：按参数名与算法特征串搜索，常见于打包后的 vendor 文件

::

    // 在浏览器控制台 hook 请求，打印方法、地址与响应
    var _open = XMLHttpRequest.prototype.open;
    XMLHttpRequest.prototype.open = function (m, u) {
      this.addEventListener("load", function () {
        console.log(m, u, this.responseText.slice(0, 200));
      });
      return _open.apply(this, arguments);
    };

常见混淆与反混淆
----------------------------------------
- 字符串数组与解码函数：把 ``_0x1a2b('0x3')`` 一类调用批量求值后替换成字面量
- 控制流平坦化：用 switch 分派打乱顺序，需要还原状态机或借助符号执行
- 花指令与死代码：不影响语义，可先剥离再分析主干
- 动态生成代码：``eval``、``Function`` 与 ``atob`` 组合使用，需要在运行时截获实参
- ``Proxy`` 与 ``defineProperty`` 会让常规 hook 失效，需改为拦截更底层的调用

Node 环境复现
----------------------------------------
- 抽出算法函数，补齐 ``window``、``document``、``navigator``、``localStorage`` 等依赖
- 固定随机源：替换 ``Math.random`` 与 ``Date.now``，否则每次输出都不同
- 用同一组输入对比浏览器与本地结果，逐字段确认拼接顺序与编码方式
- Base64、URL 编码与字符集差异是最常见的“结果不一致”原因

注意事项
----------------------------------------
- 只在授权范围内分析，不绕过登录、不批量抓取、不干扰业务
- 保留原始文件与对照记录，修改只作用于本地副本
- 结论以可复现的最小脚本交付，避免整段拷贝受版权保护的代码

参考链接
----------------------------------------
- `Chrome DevTools <https://developer.chrome.com/docs/devtools/>`_
- `Node.js API <https://nodejs.org/docs/latest/api/>`_
- `OWASP MASTG <https://mas.owasp.org/MASTG/>`_