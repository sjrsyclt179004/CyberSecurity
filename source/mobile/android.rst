Android 安全
========================================

本节导学
----------------------------------------

这一节把 Android 客户端拆成四层来看：文件层（APK 是什么）、信任层（签名保证什么）、接口层（组件怎么被外部调用）、数据层（权限与存储）。学完你要能独立完成一次静态分析，并用 adb 把清单里写着的暴露面真正调用一次。前置是 ``basic/os`` 里的进程与文件权限概念。工作位置上，这一节是移动端评估的入口：九成的结论都能在不 hook 的情况下拿到。

原理
----------------------------------------

APK 是一个 zip 容器，里面装的是可被 Dalvik/ART 执行的字节码、资源与清单。Android 之所以允许任何人解包，是因为它的执行模型需要校验与优化：安装时系统要读清单、拆 dex、按 ABI 取 so。可以把它类比成一份带公章的投标文件：内容谁都能翻，公章（签名）只保证"这份文件没被改过"，不保证"内容安全"。

因果链决定了两件事。其一，字节码是可读的中间表示，反编译成本极低，所以任何写进客户端的秘密都可视为已泄露。其二，组件模型允许跨进程调用，而"是否对外可见"由一个清单属性决定，这个属性一旦写错，等于把内部功能挂到了公共接口上。绝大多数客户端高危问题，都落在第二条链上。

术语速查：

- DEX：Dalvik Executable，Android 的字节码格式，多 dex 应用会有 ``classes2.dex`` 等。
- ABI：应用二进制接口，``arm64-v8a`` 与 ``x86_64`` 的 so 不能混用。
- exported：组件是否允许其他应用调用，Android 12 之后必须显式声明。
- intent-filter：组件愿意响应的动作与数据类型，声明了它通常意味着需要导出。
- 签名方案：v1 逐文件摘要、v2 整包摘要、v3 支持密钥轮换，三者可并存。

分类与判断
----------------------------------------

按风险位置分四类，每类给一句判据：

- 组件暴露类：清单里 ``exported="true"`` 或含 ``intent-filter``。判据是用 adb 能从外部拉起或查询。
- 数据存储类：``allowBackup``、外部存储、明文 ``SharedPreferences``。判据是能否在应用沙箱之外读到。
- 通信类：明文流量开关、证书固定实现、签名参数。判据是抓包能否看到明文与能否重放。
- 代码质量类：硬编码密钥、ECB 与固定 IV、调试日志。判据是反编译后能否检索到。

按签名状态分两类：debug 签名（同一台机器自动生成，谁都能重签）与 release 签名（私钥泄露等同应用被接管）。判据是 ``apksigner verify --print-certs`` 输出的证书主体。

按可分析性分两类：未加固（dex 可直接反编译）与加固（dex 只是壳）。判据是 jadx 打开后能看到多少有意义的类名与方法体。

前置知识速查
----------------------------------------

- 看包与入口：``aapt dump badging app.apk`` 给出包名、版本、权限与 launchable-activity。
- 装与看：``adb install app.apk`` 与 ``adb shell pm list packages -3`` 列出第三方包。
- 反编译：``apktool d app.apk -o out/`` 保留可回编的 smali 与明文清单。
- 读 Java：``jadx -d jadx_out app.apk`` 直接产出可搜索的 Java 源码树。
- 沙箱路径：``/data/data/PACKAGE/`` 下有 ``shared_prefs``、``databases``、``files``、``cache``。
- 调试开关：``debuggable`` 为 true 时 ``adb shell run-as PACKAGE`` 才能进沙箱。

环境准备
----------------------------------------

::

    # 工具链
    pip install frida-tools
    # apktool / jadx / aapt / dexdump 按发行版包管理器安装
    adb devices
    # 一台开启 USB 调试的测试机或模拟器

靶场优先用自己的 App：写一个带两个导出组件、一个 Provider、一个 Deep Link 的最小应用，后面每一步都能对照。没有自建靶场时，用开源 App 与 MobSF 的示例样本，不要拿线上生产应用练手。

分步实操
----------------------------------------

Step 1：解包并看清结构。先建立"文件在哪一层"的空间感。

::

    unzip -l app.apk | head -30
    apktool d app.apk -o out/
    tree -L 2 out/ | head -40

应看到：``classes.dex``、``resources.arsc``、``AndroidManifest.xml``、``lib/arm64-v8a/``、``META-INF/``。判读：有 ``lib/`` 说明存在 native 代码，后面要单独分析 so；``META-INF/`` 里有 ``CERT.RSA`` 说明带 v1 签名。

Step 2：验证签名与证书主体。判断这是 debug 包还是发布包。

::

    apksigner verify --print-certs app.apk
    keytool -printcert -jarfile app.apk | head -20

应看到：签名方案列表（v1/v2/v3 是否通过）与证书的主体、颁发者、有效期。判读：主体为 ``CN=Android Debug`` 基本可以确定是 debug 包；同时记下证书指纹，重打包后指纹必然变化。

Step 3：读清单，列出四类关键项。这是静态分析里信息密度最高的一步。

::

    grep -n -E "exported|permission|debuggable|allowBackup|usesCleartextTraffic|networkSecurityConfig" out/AndroidManifest.xml

应看到：每个组件标签上的 ``android:exported``、应用级的 ``debuggable``、``allowBackup``，以及是否引用了 ``networkSecurityConfig``。判读：``exported="true"`` 且无 ``permission`` 保护的组件就是第一批测试目标；``allowBackup="true"`` 意味着可以尝试整包备份导出。

Step 4：用 adb 调用一个导出 Activity。把清单里的声明变成一次真实调用。

::

    adb shell am start -n PACKAGE/.ExportedActivity --es key value
    adb shell am start -n PACKAGE/.ExportedActivity --ez debug true

应看到：Activity 被成功拉起，或者返回 ``Permission Denial`` 与 ``Error type 3``。判读：能拉起就证明外部可调用，接着看它是否接受参数、参数是否影响行为（是否显示隐藏页面、是否改变登录态）。

Step 5：查询一个导出 Provider。Provider 的问题往往是任意读。

::

    adb shell content query --uri content://PACKAGE.provider/users
    adb shell content query --uri content://PACKAGE.provider/users --where "1=1"

应看到：返回 ``Row: 0 _id=1, name=...`` 之类的数据行，或者 ``Permission Denial``。判读：能查出数据说明该 URI 没有读权限保护；再用 ``--where`` 试是否可注入拼接条件。

Step 6：验证 Deep Link。自定义 Scheme 常常把外部参数直接交给内部页面。

::

    adb shell am start -a android.intent.action.VIEW -d "scheme://open?url=http://example.com"
    adb shell am start -a android.intent.action.VIEW -d "scheme://web?target=javascript:alert(1)"

应看到：App 被拉起并跳转到目标页面，或者抛 ``ActivityNotFoundException``。判读：如果 ``url`` 参数被直接塞进 WebView，就得到了一次可控的页面加载；接着测是否携带会话头或本地文件权限。

Step 7：看存储与备份。数据层的结论往往比组件层更直接。

::

    adb shell run-as PACKAGE ls -l /data/data/PACKAGE/shared_prefs
    adb shell run-as PACKAGE cat /data/data/PACKAGE/shared_prefs/config.xml
    adb backup -f BACKUP_FILE PACKAGE

应看到：``run-as`` 在 ``debuggable`` 为 true 时能列出文件；``adb backup`` 在 ``allowBackup`` 为 true 时会生成备份文件。判读：``config.xml`` 里有明文 token 或口令，就是一次确定的数据泄露；备份文件可以用 ``abe`` 一类工具解开。

Step 8：静态检索密钥与弱实现。用 jadx 的源码树做全文检索，比逐个类翻快得多。

::

    grep -rIn -E "api_key|secret|token|accessKey|password" jadx_out --include=*.java | head -30
    grep -rIn -E "\"AES/ECB|IvParameterSpec\(new byte\[0\]|MD5" jadx_out --include=*.java | head -20

应看到：命中行带文件路径、类名与上下文，例如某个 ``Constants.java`` 里的一串 32 位字符。判读：命中后要判断这个密钥的用途与有效期——写死在客户端的长期密钥，等同于公开密钥。

验证与判读
----------------------------------------

成功的标志是三条：清单里的暴露面能被 adb 真实调用（不是"看起来能"）；静态检索至少有一处高置信命中，且能说明影响；存储侧能看到具体文件内容或拿到备份。

失败时先查三件事：一是包名与组件名，``-n`` 后面必须是 ``包名/完整类名``，相对写法只在同包时成立；二是权限前提，很多组件要求调用方持有某个 ``signature`` 级权限，普通测试 App 拿不到；三是加固，jadx 打开后如果只有壳类，说明静态路线到此为止，要转 ``mobile/frida`` 的动态路线。

常见坑
----------------------------------------

- 现象：``apktool d`` 成功但清单是二进制乱码。原因：用了 ``-r`` 跳过资源解码，或 apktool 版本太旧，换新版本重来。
- 现象：``adb install`` 报签名冲突。原因：设备上已有同包名的官方版本，先卸载再装，注意会丢数据。
- 现象：``run-as`` 报 ``package not debuggable``。原因：应用没开 ``debuggable``，只能走 root 或备份路线。
- 现象：``content query`` 一直返回空。原因：URI authority 写错，或 Provider 需要 ``grantUriPermissions`` 才会放行。
- 现象：检索到一堆误报。原因：词根太宽，``key`` 会命中 ``keyboard`` 一类无关标识，需要加边界或用高熵字符串模式。
- 现象：Deep Link 测试把 App 拉起来但没跳转。原因：``intent-filter`` 只匹配了 ``host`` 或 ``path`` 的一部分，参数没对上。

练习
----------------------------------------

1. 写一个含两个导出组件的最小 App，用 adb 分别调用并记录返回。
2. 对同一个 App 分别用 apktool 与 jadx 解包，比较两者在清单与资源上的差异。
3. 把 ``allowBackup`` 打开与关闭各试一次备份导出，说明差异。
4. 在 jadx 输出里找一处固定 IV 的 AES 用法，写出它为什么等价于没有加密。
5. 综合题：给一个只有 ``exported=true`` 的 Service 且无权限声明，设计三种利用路径并说明各自的验证方式。

小结
----------------------------------------

原理上，APK 可读是设计使然，签名只保证完整性，组件模型把"是否对外开放"压缩成一个清单属性。判据上，看 ``exported``、``allowBackup``、``debuggable``、``networkSecurityConfig`` 四项，再看检索命中。动作上，先解包读清单，再用 adb 真实调用，最后才谈 hook。

参考链接
----------------------------------------

- `OWASP MASVS <https://mas.owasp.org/MASVS/>`_
- `Android 安全最佳实践 <https://developer.android.com/privacy-and-security/security-tips>`_
- `apktool <https://github.com/iBotPeaches/Apktool>`_
- `jadx <https://github.com/skylot/jadx>`_
