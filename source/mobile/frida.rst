Frida
========================================

工作原理
----------------------------------------
Frida 通过注入把 ``frida-agent`` 加载进目标进程，在进程内运行 JavaScript，借助 ``Interceptor`` 改写函数入口，通过 ``Java`` / ``ObjC`` 桥访问运行时对象。Python 端负责连接设备、加载脚本与收发消息，JS 端负责实际 hook。

- 注入方式：``frida-server``\ （需 root 或越狱）、重打包嵌入 ``frida-gadget``、调试器附加
- 脚本运行时：QuickJS 或 V8，通过 ``rpc.exports`` 与 Python 互通
- 通信：默认监听 ``127.0.0.1:27042``，这也是被检测的常见特征
- 覆盖面：Java 层（ART）、native 层（``Interceptor.attach``）、ObjC 运行时

常用命令
----------------------------------------
- ``frida-ps -Uai``：列出设备上的应用与包名
- ``frida -U -f com.example -l hook.js``：启动即注入
- ``frida-trace -U -f com.example -m "-[NSURLSession dataTask]"``：跟踪方法调用
- ``frida-ls-devices``、``frida-discover``：查看设备与可 hook 的函数
- ``objection -g com.example explore``：常规绕过与枚举的交互入口

脚本骨架
----------------------------------------
Python 端负责加载与消息循环：

::

    import frida, sys

    JS = open("hook.js", encoding="utf-8").read()
    session = frida.get_usb_device().attach("com.example")
    script = session.create_script(JS)
    script.on("message", lambda m, d: print(m, d))
    script.load()
    sys.stdin.read()

JS 端按目标类型选择 hook 层：

::

    Java.perform(function () {
      var C = Java.use("com.example.Crypto");
      C.encrypt.overload("java.lang.String").implementation = function (s) {
        console.log("[in] " + s);
        var r = this.encrypt(s);
        console.log("[out] " + r);
        return r;
      };
    });

native 层用模块基址加偏移定位函数：

::

    var base = Module.findBaseAddress("libnative.so");
    Interceptor.attach(base.add(0x1a2c), {
      onEnter: function (args) { console.log(hexdump(args[0])); },
      onLeave: function (ret) { console.log("ret=" + ret); }
    });

常见用途
----------------------------------------
- 打印加解密入参与结果，据此定位算法与密钥
- 绕过 SSL Pinning：替换 ``TrustManager``、``CertificatePinner``、``SSLContext`` 的校验实现
- 统一打印网络请求：hook OkHttp 的 ``Interceptor`` 或 ``NSURLSession`` 的方法
- 逻辑绕过：把返回 ``false`` 的校验改为 ``true``，仅限授权测试
- 对象枚举：``Java.choose`` 遍历实例，``ObjC.classes`` 枚举类与协议

稳定性与检测对抗
----------------------------------------
- 时序：早于 ``Application.onCreate`` 加载脚本，否则会错过早期校验
- 线程：``Java.perform`` 必须在已附加到 ART 的线程执行，否则报错
- 版本：Frida 主版本需与 ``frida-server``、Python 绑定、gadget 一致
- 架构：按设备选择 ``arm64``、``x86_64`` 的 server 与 gadget，位数不匹配会崩溃
- 崩溃多由方法重载不唯一、递归 hook、签名不符引起，先用 ``overload`` 精确定位
- 检测侧常扫描 maps 与线程名、探测端口、检查内联 hook 特征；对抗手段包括改端口、改名、内嵌 gadget、隐藏线程名
- 稳定性优先：脚本只做观测时尽量不改动返回值，减少对业务状态的影响

参考链接
----------------------------------------
- `Frida 文档 <https://frida.re/docs/home/>`_
- `Frida Android <https://frida.re/docs/android/>`_
- `Frida 代码仓库 <https://github.com/frida/frida>`_
- `objection <https://github.com/sensepost/objection>`_
