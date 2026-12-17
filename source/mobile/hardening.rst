加固与脱壳
========================================

本节导学
----------------------------------------

这一节回答一个问题：当 jadx 打开后只看到一层壳时，接下来怎么走。学完你要能判断一个 App 用了哪几类加固手段、说出它的解密入口大致在什么位置、并用类加载 hook 或内存 dump 拿到真实的 dex。前置是 ``mobile/android`` 的 APK 结构与 ``mobile/frida`` 的注入操作。工作位置上，这一节属于逆向里成本最高的一段：结论往往只有一句"能分析到什么程度"，但这一句决定了整个评估的可信度。

原理
----------------------------------------

加固的本质是"把真正的代码藏到一个壳里，等运行时再放出来"。安装包里的 ``classes.dex`` 只是壳，真正的业务 dex 被加密存在 assets 或 so 里，应用启动时由壳解密、在内存中加载。分析者的任务因此从"读文件"变成"等它解密之后再读内存"。

类比：这像一份用密码锁在保险箱里的合同。你可以撬锁（破解加密），也可以等对方打开保险箱的那一刻拍照（内存 dump 与类加载 hook）。后者的成本低得多，所以实战里绝大多数脱壳都是"等"出来的，不是"猜"出来的。

因果链：加固之所以只能延缓而不能阻止，是因为解密必须发生在客户端，而客户端的执行环境由使用者控制。壳把密钥藏得再深，最终也要在某个时刻以明文形式把 dex 交给 ART。这个"必然的明文时刻"就是所有脱壳方法的共同靶心。

分类与判断
----------------------------------------

按手段分五类，每类给一句判据——判据写的是"你在现象上看到什么"：

- DEX 加密与动态加载：``classes.dex`` 很小，``assets/`` 里有大体积的加密文件或 so。判据是 jadx 里只有几十个类，类名多为壳的命名规则。
- 方法抽取与指令转换：方法能反编译出签名但方法体为空或抛异常。判据是看到一个正常类里大量 ``native`` 方法或空实现。
- SO 加固：``lib/`` 下的 so 体积异常大、``.text`` 段熵很高、``JNI_OnLoad`` 之前有自解密。判据是静态看 so 时字符串极少、导入表被裁剪。
- VMP：关键方法被翻译为自定义字节码，反编译只能看到一个解释器入口。判据是类里出现一个巨大的 switch 或跳转表，且常量池里有大量数值。
- 反调试与反注入：``ptrace`` 自附加、读 ``TracerPid``、检查 ``debuggable``、扫描 ``/proc/self/maps``、探测 27042 端口。判据是挂上 frida 就崩，或用 ``frida-ps`` 能看到进程但一附加就退出。
- 完整性校验：签名校验、dex 与 so 的摘要校验、``maps`` 校验、服务端校验。判据是重打包后启动即退出或功能受限。

按检测位置分三类：Java 层（易 hook）、native 层（需 ``Interceptor``）、服务端（客户端无法绕过）。这条分类决定了绕过策略的上限。

前置知识速查
----------------------------------------

- 看包体结构：``unzip -l app.apk | sort -k1 -n -r | head`` 按体积排序，加密体往往最大。
- 看类数量：``jadx`` 打开后看包树，正常业务应用通常有上千个类。
- 看 so 信息：``readelf -S lib/arm64-v8a/libshell.so`` 看节区，``strings`` 看残留字符串。
- 看加载入口：``grep -rn "System.loadLibrary" jadx_out`` 找到壳加载 so 的位置。
- 看进程状态：``adb shell ps -A | grep PACKAGE`` 与 ``adb shell cat /proc/PID/status`` 里的 ``TracerPid``。

环境准备
----------------------------------------

- 一台 root 测试机或可用的模拟器，装 ``frida-server``。
- 脱壳辅助：``frida-dexdump`` 一类的内存 dump 脚本，或自己写的 ``DexFile`` 遍历脚本。
- 修复工具：能修 dex 头的脚本（常见做法是把 dump 出来的块按魔数切开再补头）。
- 静态工具：jadx、Ghidra 或 IDA（看 so）、``readelf``、``strings``。
- 一个自己加固过的测试 App：用开源壳或自己写一个"运行时解密 dex"的最小实现，比任何商业样本都好讲清原理。

分步实操
----------------------------------------

Step 1：判定壳的类型与强度。先看现象，再决定投入。

::

    unzip -l app.apk | sort -k1 -n -r | head -10
    jadx -d jadx_out app.apk >/dev/null 2>&1
    find jadx_out -name "*.java" | wc -l

应看到：``assets/`` 或 ``lib/`` 里有一个体积远超其余文件的条目；``jadx_out`` 里的 java 文件数量明显偏少（几百个以内）。判读：条目名带 ``jiagu``、``stub``、``shell`` 一类关键词，基本可以确认是商业壳；类数量与业务规模严重不匹配，说明主 dex 被加密。

Step 2：定位解密与加载入口。壳一定会调用系统的类加载器，这是绕不开的。

::

    grep -rn -E "DexClassLoader|InMemoryDexClassLoader|loadDex|defineClass" jadx_out | head -20
    grep -rn "System.loadLibrary" jadx_out | head -10

应看到：壳自己的 Application 类里出现 ``DexClassLoader`` 的构造或 native 方法声明。判读：拿到这个类名与方法签名，就是后面 hook 的落点；如果只有 native 声明，说明解密在 so 里，落点改成 ``JNI_OnLoad`` 与 ``dexFileOpen`` 一类符号。

Step 3：hook 类加载，记录解密产物。这是最稳的一条路，因为它不依赖解密时机猜测。

::

    // dexload.js
    Java.perform(function () {
      var D = Java.use("dalvik.system.DexClassLoader");
      var init = D.$init.overload("java.lang.String", "java.lang.String",
                                 "java.lang.String", "java.lang.ClassLoader");
      init.implementation = function (dexPath, opt, lib, parent) {
        console.log("[dex] " + dexPath);
        return init.call(this, dexPath, opt, lib, parent);
      };

      var ID = Java.use("dalvik.system.InMemoryDexClassLoader");
      ID.$init.overload("java.nio.ByteBuffer", "java.lang.ClassLoader").implementation =
        function (buf, parent) {
          console.log("[dex] in-memory size=" + buf.remaining());
          return this.$init(buf, parent);
        };
    });

应看到：启动过程中打印出 dex 路径或内存 dex 的大小。判读：路径落在应用私有目录的 ``.dex`` 文件，直接 ``adb pull`` 就能拿到；只有内存 dex 时，转入 Step 4。

Step 4：内存 dump。等解密完成后，把内存里的 dex 段取出来。

::

    # 用现成脚本（示例，参数按工具实际接口填）
    frida -U -f PACKAGE -l dexload.js
    frida-dexdump -U -f PACKAGE -o DUMP_DIR

应看到：``DUMP_DIR`` 下出现若干 ``.dex`` 文件，其中体积较大的那个包含业务类。判读：用 jadx 打开 dump 结果，能看到业务包名与真实类名就说明成功；如果全是壳类，说明 dump 时机太早，需要在目标类加载之后再取。

Step 5：修复与交叉验证。dump 出来的 dex 经常头部损坏或方法体缺失。

::

    # 常见修复：按 dex 魔数切开，补齐 header 的 checksum 与 signature
    python3 fix_dex.py DUMP_DIR/*.dex
    jadx -d dump_out DUMP_DIR

应看到：修复后 jadx 能正常解析，报错减少。判读：仍有方法体为空，说明命中了方法抽取型加固，需要结合运行时 hook 逐个还原，成本会显著上升。

Step 6：绕过检测的切入点。不要逐个 patch，先找"检测函数本身"。

- 签名校验与 ``maps`` 扫描通常集中在少数工具类里，先用字符串检索定位，再 hook 它们的返回值。
- 反调试常读 ``/proc/self/status`` 的 ``TracerPid``，hook ``open`` 与 ``read`` 比改文件更稳。
- 时序很关键：所有 hook 必须在 ``Application.onCreate`` 之前完成，用 ``-f`` 从启动注入。
- 检测往往多点冗余，改一处会引出另一处，遇到连环崩溃就顺着调用栈往上找共同入口。
- native 层检测要 hook ``strstr``、``strcmp`` 或直接改内存里的标志位。

应看到：绕过之后应用能正常进入主界面，且之前的崩溃点不再出现。判读：能进主界面只代表"过了启动校验"，业务过程中仍可能有第二层校验，需要边用边看日志。

验证与判读
----------------------------------------

成功的标志是三条：dump 出的 dex 能被 jadx 正常解析；其中的包名与类名与业务功能对得上；关键类的方法体不是空的。三条缺一条，都只算"拿到了壳的碎片"。

失败时先查三件事：一是 dump 时机，太早拿到的是壳，太晚可能已被释放；二是加固类型，方法抽取与 VMP 不是 dump 能解决的；三是校验，重打包或 hook 触发了完整性校验，进程被主动退出。

常见坑
----------------------------------------

- 现象：``frida-dexdump`` 输出的全是壳类。原因：dump 发生在解密之前，需要等目标类真正被加载。
- 现象：dump 出的 dex 打不开。原因：头部被壳改写过，需要按魔数重切并补 header。
- 现象：一附加 frida 应用就退出。原因：反调试或反注入生效，先做 Step 6 的绕过再谈 dump。
- 现象：重打包后装不上。原因：签名变化导致无法覆盖安装，且部分应用会自校验签名。
- 现象：静态看 so 全是乱码。原因：``.text`` 段加密，需要在运行时从内存取，或找 ``JNI_OnLoad`` 里的解密循环。
- 现象：绕过一处之后又崩在别处。原因：检测多点冗余，需要顺着调用栈找到公共的检测入口统一处理。

加固的边界
----------------------------------------

加固抬高的是分析成本，不是安全水位，这一条在报告里必须写清楚：

- 它不能替代服务端鉴权与业务逻辑校验，客户端的一切判断都可以被改写。
- 下发到客户端的密钥、算法与令牌都必须视为可泄露，长期密钥尤其如此。
- 它带来性能、兼容性与崩溃定位成本，收益要与这些成本一起评估。
- 风控应在服务端基于行为与设备上下文判断，客户端信号只能作为参考输入。
- 对分析者同样有边界：dump 与 hook 只在自己的测试设备与获授权的应用上进行，样本与产物要按证据管理。

练习
----------------------------------------

1. 用开源壳或自写的最小壳加固一个测试 App，重复 Step 1 到 Step 3，记录壳的类名规律。
2. 对一个加固样本做 ``unzip -l`` 体积排序，写出你判断"主 dex 被加密"的三条依据。
3. 实现一个只记录 ``DexClassLoader`` 路径的脚本，验证它在什么时机打印。
4. 给一个方法体为空的目标类，设计一条"运行时还原"的思路，说明需要 hook 哪个入口。
5. 综合题：目标同时有签名校验、``TracerPid`` 检测与内存 dex 加载，写出你的执行顺序与每步的失败信号。

小结
----------------------------------------

原理上，加固只在拖延"明文出现的时刻"，而那一刻必然发生在客户端内存里。判据上，看类数量、看 so 体积、看是否一附加就崩，三者足以定类型。动作上，先 hook 类加载记路径，再 dump 内存取 dex，最后才处理检测与修复。

参考链接
----------------------------------------

- `OWASP MASTG 逆向与防篡改 <https://mas.owasp.org/MASTG/>`_
- `Frida Android <https://frida.re/docs/android/>`_
- `Frida 代码仓库 <https://github.com/frida/frida>`_
- `jadx <https://github.com/skylot/jadx>`_
