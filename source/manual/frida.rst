Frida 使用
========================================

安装与版本匹配
----------------------------------------
- 客户端：``pip install frida-tools``，服务端是被注入进程所在设备上的 ``frida-server``
- 版本必须一致：``frida --version`` 与设备上的 ``frida-server`` 版本不同会直接失败
- Android：推送对应架构的 ``frida-server`` 到 ``/data/local/tmp`` 并赋可执行权限，用 root 启动
- iOS：越狱设备通过 Cydia/Sileo 源安装，或使用开发者方式注入
- 降级或升级时两端一起换，混用是最常见的报错来源

基础命令
----------------------------------------

::

    frida-ps -U
    frida-ps -Ua
    frida-trace -U -f com.example.app -i "open*"
    frida -U -f com.example.app -l hook.js --no-pause
    frida -U -n process_name

- ``frida-ps`` 列进程，``-U`` 表示 USB 设备，``-a`` 只看应用
- ``frida-trace`` 自动生成并追踪指定函数的调用，适合快速摸底
- ``frida -f`` 冷启动应用，``-n`` 附加到已运行进程
- 脚本末尾加 ``--no-pause`` 可让应用启动后立即运行

Hook 模板
----------------------------------------

::

    Java.perform(function () {
        var Target = Java.use("com.example.app.CryptoUtil");
        Target.encrypt.implementation = function (input) {
            console.log("[*] encrypt input: " + input);
            var out = this.encrypt(input);
            console.log("[*] encrypt output: " + out);
            return out;
        };
    });

    Interceptor.attach(Module.findExportByName(null, "strcmp"), {
        onEnter: function (args) {
            console.log("strcmp a=" + Memory.readUtf8String(args[0]));
            console.log("strcmp b=" + Memory.readUtf8String(args[1]));
        }
    });

- Java 层用 ``Java.use`` 与 ``implementation`` 替换方法实现
- Native 层用 ``Interceptor.attach``，``onEnter`` / ``onLeave`` 取参数与返回值
- 修改返回值直接 ``return`` 新值，注意类型要与原方法一致
- 重载方法用 ``.overload("java.lang.String")`` 明确签名

常见用途
----------------------------------------
- 打印参数与返回值，快速定位加密、签名与校验逻辑
- 绕过 SSL 证书固定，让流量可以进入代理
- 绕过 root 检测与调试检测，便于后续分析
- 修改关键判断的返回值，验证业务分支
- 与网络库结合做请求与响应的实时改写

与 objection 的配合
----------------------------------------
- objection 基于 Frida，提供现成命令，省去写脚本的时间
- 常用：``android sslpinning disable``、``android root disable``、``env``、``memory list modules``
- 先注入目标进程再执行命令；不支持的场景再退回自己写脚本
- 复杂逻辑仍要自己写 Hook，objection 只解决高频通用问题

常见错误排查
----------------------------------------
- ``Failed to spawn`` / ``unable to connect``：设备未授权、server 未启动、端口被占
- 版本不匹配：两端 ``--version`` 对比，必须完全一致
- ``java.lang.ClassNotFoundException``：类名写错、类加载器不对或进程还没加载到该类
- 应用闪退：Hook 的函数签名错误或返回值类型不符，先只打印不改返回值
- 高版本 Android 的隐藏 API 限制与 SELinux 限制，需要调整注入方式
- 反调试检测到 frida 特征：改名 server、换端口、延迟注入都是常规做法

参考链接
----------------------------------------
- `Frida Documentation <https://frida.re/docs/home/>`_
- `Frida CodeShare <https://codeshare.frida.re/>`_
- `OWASP MASTG <https://mas.owasp.org/MASTG/>`_
