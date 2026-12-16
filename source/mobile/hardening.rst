加固与脱壳
========================================

加固的目标
----------------------------------------
加固把可读的代码与关键逻辑藏起来，提高分析成本。但客户端始终运行在攻击者控制的设备上，加固只能延缓分析，不能阻止；它必须与风控、服务端校验配合才有意义。

常见加固手段
----------------------------------------
- DEX 加密：安装后由壳在运行时解密并动态加载，磁盘上的 ``classes.dex`` 只是壳代码
- 方法抽取与指令转换：把方法字节码抽到 native 或私有格式，调用时再还原
- SO 加固：``.text`` 段加密、节区压缩、``JNI_OnLoad`` 之前自解密
- VMP：把关键逻辑翻译为自定义虚拟机指令，逆向需要先还原解释器
- 反调试：``ptrace`` 自附加、``TracerPid`` 检查、``debuggable`` 校验、时间差检测
- 完整性校验：签名校验、DEX/SO 摘要、``maps`` 校验、服务端校验
- 反 Frida / 反注入：扫描 ``/proc/self/maps``、线程名、端口 ``27042``、检测 hook 框架特征

脱壳思路
----------------------------------------
脱壳的本质是等壳把真正的代码还原到内存之后再取出来：

- 内存 dump：选择合适时机（``Application.onCreate`` 之后、目标类加载之后）dump dex 或 so 的内存段
- 类加载器 hook：hook ``DexClassLoader``、``InMemoryDexClassLoader``、``defineClass`` 拿到解密后的 ``DexFile``
- 主动调用：直接调用壳的解密函数，或触发目标类加载后立即导出
- 反射定位：读取 ``DexFile`` 的 ``mCookie`` 字段获取内存起始与大小
- 修复：dump 出的 DEX 常有头部损坏与方法体缺失，需要工具修复或补齐

常见观察点：

::

    frida-ps -Uai
    # hook 类加载入口，具体签名按目标版本调整
    Java.perform(function () {
      var D = Java.use("dalvik.system.DexClassLoader");
      var ms = D.$init.overload("java.lang.String", "java.lang.String",
                                "java.lang.String", "java.lang.ClassLoader");
      ms.implementation = function (a, b, c, d) {
        console.log("load dex: " + a);
        return ms.call(this, a, b, c, d);
      };
    });

绕过检测的切入点
----------------------------------------
- 先定位检测函数本身，而不是逐个 patch：签名校验、``maps`` 扫描、``TracerPid`` 读取通常集中在少数工具类
- 用 hook 替换返回值比修改文件更稳，能避免完整性校验连锁失败
- native 层检测需要 hook ``open``、``read``、``strstr`` 或直接改内存
- 注意时序：在 ``Application.onCreate`` 之前完成 hook 才能覆盖早期校验
- 检测往往多点冗余，改一处会引出另一处，需结合调用栈定位

加固不是安全的替代品
----------------------------------------
- 加固抬高的是分析成本，不能替代服务端鉴权与业务逻辑校验
- 下发到客户端的密钥、算法与令牌都必须视为可泄露
- 加固带来性能、兼容性与崩溃定位成本，需要权衡收益
- 风控应在服务端基于行为与设备上下文判断，客户端信号只作参考
- 评估应确认授权范围，dump 与 hook 只在自己的测试设备与授权应用上进行

参考链接
----------------------------------------
- `OWASP MASTG 逆向与防篡改 <https://mas.owasp.org/MASTG/>`_
- `Frida <https://frida.re/docs/android/>`_
- `Frida 代码仓库 <https://github.com/frida/frida>`_