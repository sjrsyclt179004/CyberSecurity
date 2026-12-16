Android 逆向
========================================

结构回顾
----------------------------------------
- ``APK`` 是 zip：``classes*.dex``、``resources.arsc``、``AndroidManifest.xml``、``lib/<abi>/*.so``
- 清单与资源经过二进制处理，需 ``apktool`` 或 ``androguard`` 还原
- 关键算法常下沉到 ``so``，Java 层只负责调用与拼装
- 加固应用需先脱壳，否则磁盘上的 dex 只是壳代码

反编译
----------------------------------------
- ``jadx``：直接产出 Java，支持全文搜索与交叉引用，适合快速定位
- ``apktool d``：得到 smali 与可回编工程，适合改逻辑与重打包
- ``dexdump``、``baksmali``：查看字节码细节与寄存器操作
- 搜关键字：参数名、URL 路径、``AES``、``HMAC``、``MessageDigest``

::

    jadx -d out app.apk
    apktool d app.apk -o smali_out
    grep -rn "sign" smali_out/smali | head -30

so 分析
----------------------------------------
- 用 ``Ghidra`` 或 ``IDA`` 加载对应 abi 的 ``so``，先看导出符号与 ``JNI_OnLoad``
- JNI 函数按 ``Java_包名_类名_方法名`` 命名，也可能在 ``JNI_OnLoad`` 中动态注册
- 关注字符串常量、加密表与 ``memcmp`` 比较点，通常就是校验入口
- 符号被混淆时可借助 ``frida`` 在运行时打印 ``dlopen``、``dlsym`` 的调用与参数

动态调试
----------------------------------------
- 先 hook Java 层方法，打印入参与返回值，确认调用顺序
- 再 hook native 导出函数，用 ``Interceptor.attach`` 读寄存器与内存
- 常用断点位置：签名生成、参数拼接、风控字段组装
- 静态与动态交替：动态拿到函数地址与调用时机，静态读懂算法细节

::

    Java.perform(function () {
      var U = Java.use("com.example.SignUtil");
      U.sign.overload("java.lang.String").implementation = function (s) {
        var r = this.sign(s);
        console.log(s + " -> " + r);
        return r;
      };
    });

加固场景下的思路
----------------------------------------
- 先脱壳拿到真实 dex，再做静态分析，避免在壳代码上空转
- 算法在 VMP 中时以动态观测为主，用固定输入收集足够的输入输出对
- 反调试触发时先处理检测点，再继续分析，否则脚本会被中断
- 完整性校验会导致重打包失败，优先用 hook 而不是修改文件

常见目标
----------------------------------------
- 签名算法：参数排序、盐值、时间戳的拼接规则
- 加密参数：密钥与 IV 的来源，是否硬编码或由服务端下发
- 风控字段：设备指纹的组成项与生成顺序
- 登录态：token 的刷新条件与本地缓存位置

参考链接
----------------------------------------
- `jadx <https://github.com/skylot/jadx>`_
- `apktool <https://github.com/iBotPeaches/Apktool>`_
- `Ghidra <https://github.com/NationalSecurityAgency/ghidra>`_
- `Frida Android <https://frida.re/docs/android/>`_