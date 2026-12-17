Android 逆向
========================================

本节导学
----------------------------------------
- 学完能做到：把一个 APK 摊开看清楚它由哪些部件组成；用 jadx 在三分钟内定位到签名或加密的调用点；判断算法在 Java 层还是 native 层；用 Frida 把关键函数的入参与返回值打印出来。
- 前置知识：Java 基本语法与类/方法概念（见 basic/code）、APK 的 zip 结构、ELF 与 JNI 的常识（见 basic/code/asm）。
- 真实工作中的位置：移动端接口测试、风控评估、样本分析都要先过这一关。它和 JS 逆向的差别只在"代码在哪一层"，方法仍是"定入口 → 读结构 → 动态验证"。

原理
----------------------------------------
APK 就是一个 zip：``classes*.dex`` 是 Java 字节码，``resources.arsc`` 与 ``AndroidManifest.xml`` 是二进制资源与清单，``lib/<abi>/*.so`` 是原生库。安装时系统把 dex 编译成机器码，运行时由 ART 执行；native 库则由 ``System.loadLibrary`` 加载，通过 JNI 与 Java 互调。

类比：APK 像一栋楼。清单是门口的门牌图（有哪些房间、哪个是入口），dex 是大厅里的指示牌（谁调用谁），``so`` 是地下室机房（真正的机器常在这里）。大厅的指示牌会告诉你"去机房找张三"，但不会告诉你张三在里面怎么干活。

因果链：
1. 签名与加解密对性能敏感，还要与其它平台共用一套 C 实现，于是算法被下沉到 ``so``。
2. Java 层因此只剩"取参数、调用 native、拼进请求"的胶水逻辑，这部分最容易读。
3. 既然 Java 层能读到"调用了哪个 native 方法"，那么分析路径就是 Java 层 → JNI 边界 → so 内部。
4. 加固厂商在 dex 外面套壳，磁盘上的 dex 只剩加载器，所以必须先脱壳才能看到真实代码。

分类与判断
----------------------------------------
按算法位置分（决定你打开哪个工具）：
- Java 层：jadx 直接能读，判据是搜到的方法体里有完整的拼接与哈希调用。
- native 层：Java 层只有 ``native`` 声明，判据是方法签名前带 ``native`` 关键字且类里有 ``System.loadLibrary``。
- VMP/解释器：so 里是一个自定义虚拟机，判据是大量相似的 switch 分派与常量表。
- 服务端：客户端只带一个不透明 token，判据是本地变量里找不到任何算法痕迹。

按保护强度分：
- 无加固无混淆：jadx 打开即读，判据是类名、方法名有意义。
- 仅混淆：名字变成 ``a.a.a``，判据是可读但语义丢失。
- 加壳：``classes.dex`` 很小、``assets`` 里有可疑文件，判据是 jadx 里搜不到业务代码。
- 加反调试/完整性校验：Frida 一挂就崩，判据是附加进程后应用立刻退出。

按目标分：签名算法（参数排序 + 盐 + 时间戳）、加密参数（密钥与 IV 来源）、风控字段（设备指纹组成）、登录态（token 刷新与缓存位置）。

前置知识速查
----------------------------------------
1. 包结构：``unzip -l APP.apk`` 看清单，重点找 ``classes*.dex`` 与 ``lib/<abi>/*.so``。
2. jadx：``jadx -d OUT APP.apk`` 导出 Java 源码，支持全局搜索与"查找用法"。
3. JNI 命名：``Java_包名_类名_方法名``，包名里的 ``.`` 换成 ``_``；也可能在 ``JNI_OnLoad`` 里用 ``RegisterNatives`` 动态注册。
4. smali：``invoke-virtual`` 调对象方法，``invoke-static`` 调静态方法，``const-string`` 加载字符串。
5. Frida：``frida -U -f PACKAGE -l HOOK.js`` 启动并注入；``Java.perform`` 里才能用 Java API。

环境准备
----------------------------------------
准备一台可 root 的测试机或模拟器，并部署 frida-server（版本需与本地 frida 一致）：

::

    adb shell getprop ro.product.cpu.abi        # 确认架构，决定下哪个 so
    adb push frida-server /data/local/tmp/ && adb shell "chmod 755 /data/local/tmp/frida-server"
    adb shell "/data/local/tmp/frida-server &"
    frida-ps -U | head                           # 能看到进程列表说明通了

取一个无加固的开源应用当靶子，先跑一遍静态：

::

    unzip -l APP.apk | grep -E "classes|\.so"
    jadx -d OUT APP.apk
    grep -rn "sign\|encrypt\|loadLibrary" OUT/sources | head -30

应看到：``lib/arm64-v8a/libnative.so`` 一类原生库，以及 Java 层里对它的 ``loadLibrary`` 调用。
判读：有 ``so`` 且 Java 层只有 ``native`` 声明，说明主算法在 native 层，分析重心要转到 Ghidra；如果 Java 层方法体里就有完整算法，直接在 jadx 里读完即可。

分步实操
----------------------------------------
Step 1：先画包结构，别急着反编译
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
把"有哪些部件、算法可能在哪"先列出来：

::

    unzip -l APP.apk | awk '{print $4}' | grep -E "dex|so$|assets/" | head -40
    aapt dump badging APP.apk | head -10        # 包名与入口 Activity

应看到若干 ``classesN.dex``、按 abi 分目录的 ``so`` 与 ``assets`` 里的可疑文件。判读：``classes.dex`` 只有几十 KB 而应用功能很多，基本可判定加了壳；``assets`` 里有 ``.dat``、``.jar`` 一类非标准文件，多半是壳或 VMP 的数据。

Step 2：jadx 里搜关键词定位入口
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
搜索要按"业务词 + 算法词"两类一起搜：

::

    # jadx GUI：Ctrl+Shift+F
    sign  signature  token  timestamp  nonce
    AES  DES  RSA  HMAC  MessageDigest  Mac.getInstance
    loadLibrary  native

应看到命中的类里既有拼接逻辑，也有对 ``so`` 的调用。判读：命中 ``MessageDigest``/``Mac`` 说明算法在 Java 层，可以直接读；命中 ``loadLibrary`` 与 ``native`` 声明说明要进 so；两处都命中时先跟 Java 层调用链，确定"最终把哪个值发出去"。

Step 3：跟调用链到 JNI 边界
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
在 jadx 里对可疑方法用"查找用法"（Find Usages），一路跟到发请求的地方：

::

    # 从 MainActivity 的按钮回调 → RequestUtil.buildParams → SignUtil.sign → native sign
    # 记下三件事：类全名、方法名、参数类型

应看到：一条从 UI 事件到 ``native`` 方法的完整链路。
判据：链路终点是 ``native`` 方法时，它的 JNI 符号名就是 ``Java_包_类_方法``，这是下一步在 so 里要搜的字符串。

Step 4：在 so 里找对应实现
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
用 Ghidra 加载与设备同 abi 的 so，先看导出符号：

::

    nm -D lib/<abi>/libnative.so | grep -i "Java_"
    strings -a lib/<abi>/libnative.so | grep -iE "sign|aes|key|vip"

应看到直接的 ``Java_..._sign`` 导出符号，或只有 ``JNI_OnLoad``\ （说明是动态注册）。判读：有导出符号直接在 Ghidra 里跳到该函数；只有 ``JNI_OnLoad`` 时，在 ``RegisterNatives`` 处看它填的表（函数指针 + 名字 + 签名），据此找到真实函数地址。

Step 5：hook Java 层，先拿到"输入输出对"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
在还不知道算法细节时，先用 hook 建立对照表：

::

    // HOOK.js —— PACKAGE / CLASS / METHOD 是占位，按 Step 3 记录填写
    Java.perform(function () {
      var C = Java.use("PACKAGE.CLASS");
      C.METHOD.overload("java.lang.String").implementation = function (s) {
        var r = this.METHOD(s);
        console.log("[in ] " + s);
        console.log("[out] " + r);
        return r;
      };
    });

执行：

::

    frida -U -f PACKAGE -l HOOK.js

应看到应用每次发请求，控制台就打印一组明文与签名。判读：只打印 ``[in ]`` 不打印 ``[out]`` 说明方法抛异常或被内联；``Java.use`` 报 ``class not found`` 时先确认类名（混淆后可能带内部类后缀 ``$``）。

Step 6：hook native 函数，读寄存器与内存
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Java 层只做胶水时，把断点搬到 so 里：

::

    // 参数顺序：JNIEnv* args[0]、jobject args[1]、第一个业务参数 args[2]
    var p = Module.findExportByName("libnative.so", "Java_PACKAGE_CLASS_METHOD");
    Interceptor.attach(p, {
      onEnter: function (args) { console.log("arg = " + args[2].readUtf8String()); },
      onLeave: function (ret) { console.log("ret = " + ret); }
    });

应看到：每次调用打印出 native 收到的字符串；如果参数不是 ``jstring`` 而是 ``jbyteArray``，改用 ``Java.vm.getEnv().getByteArrayElements`` 一类方式读。
判读：拿到的输入输出对越多，越容易反推出算法；如果 ``findExportByName`` 返回 null，说明是动态注册，改用基址 + 偏移定位，或 hook ``RegisterNatives`` 打印注册表。

Step 7：遇到加固怎么办
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
按"先脱壳、再分析、最后才动态"的顺序处理：

::

    # 常见做法：在 dex 加载完成后从内存 dump
    frida -U -f PACKAGE -l dump_dex.js      # 或用 frida-dexdump 一类工具
    # 拿到真实 dex 后重新用 jadx 打开

应看到 dump 出来的 dex 比原始 ``classes.dex`` 大得多，且 jadx 里能搜到业务代码。判读：脱壳后仍有大量不可读代码，说明还有 VMP 或进一步混淆，此时改为"动态为主"：固定输入收集足够多的输入输出对，用查表或拟合的方式复现。反调试触发时先定位检测点（``ptrace``、``/proc/self/status`` 里的 ``TracerPid``、Frida 端口探测），处理掉再继续。

验证与判读
----------------------------------------
成功的最小证据链：包结构里找到 ``so`` 与 ``dex`` → jadx 里定位到调用链并记录类名方法名 → hook 打印出"明文 → 签名"配对 → 用本地脚本对同一输入得到同一输出。
失败时先查三件事：类名与方法签名是否精确（重载要用 ``overload`` 指定参数类型）；算法是否其实在服务端（那就只剩协议还原）；是否有反调试（一 attach 就退出，先解决检测）。

常见坑
----------------------------------------
- 用错 abi 的 so：设备是 ``arm64-v8a``，分析的却是 ``armeabi-v7a``，符号对不上。
- 忽略重载：同名方法有多个签名，不写 ``overload`` 会 hook 到错误的那一个。
- 混淆名当固定值：类名 ``a.a.a`` 只对当前版本有效，升级后必须重找。
- 先动态后静态：没搞清楚调用链就挂 Frida，日志刷屏但不知哪条有用。
- 改包代替 hook：完整性校验会让重打包的应用直接退出，优先用 hook 而不是改文件。

练习
----------------------------------------
1. 用 ``unzip -l`` 列出一个 APK 的部件，判断它有没有加壳，说明依据。
2. 在 jadx 里定位一个 ``native`` 方法的声明处，写出它对应的 JNI 符号名。
3. 用 Frida hook 一个 Java 层方法，打印入参与返回值，并说明为什么必须写 ``overload``。
4. hook 一个 native 导出函数，读出第一个业务参数（提示：``args[2]``）。
5. 组合题：应用一挂 Frida 就退出，设计一个"先定位检测点、再绕过、最后完成 hook"的顺序。

小结
----------------------------------------
原理是"Java 层是胶水、算法常在 so、壳只挡静态"，判据是"jadx 里能跟到 native 声明、hook 能打印出输入输出对"，动作是"看包结构 → jadx 定位 → 进 so → Frida 验证 → 本地复现"。

参考链接
----------------------------------------
- `jadx <https://github.com/skylot/jadx>`_
- `apktool <https://github.com/iBotPeaches/Apktool>`_
- `Frida <https://frida.re/docs/android/>`_
- `Ghidra <https://github.com/NationalSecurityAgency/ghidra>`_
