Android 安全
========================================

应用结构
----------------------------------------
- ``APK``：zip 容器，含 ``classes*.dex``、``resources.arsc``、``res/``、``lib/<abi>/*.so``、``META-INF/``
- ``AAB``：上架格式，测试时可用 ``bundletool`` 生成设备对应的 APK 集合
- ``DEX``：Dalvik 字节码，可反编译为 Java 或 smali，多 dex 需要全部展开
- ``so``：native 实现，按 ``arm64-v8a``、``armeabi-v7a``、``x86_64`` 分目录，需 IDA / Ghidra
- ``AndroidManifest.xml``：包名、权限、组件、``debuggable``、``networkSecurityConfig``、``usesCleartextTraffic``

解包与反编译是第一步，``apktool`` 保留可回编的 smali 与清单，``jadx`` 便于快速读 Java：

::

    apktool d app.apk -o out/
    jadx -d jadx_out app.apk
    aapt dump badging app.apk
    adb shell pm list packages -3

签名机制
----------------------------------------
- v1：``META-INF/`` 中的 ``MANIFEST.MF``、``CERT.SF``、``CERT.RSA``，逐文件摘要，易被替换
- v2：对整个 APK 计算摘要，签名块在 ``APK Signing Block``，校验失败拒绝安装
- v3：在 v2 基础上支持密钥轮换，附带签名谱系
- debug 签名：``debug.keystore`` 自动生成，任何人都能用同名证书重签
- release 签名：私钥泄露等同应用被接管；重签后签名变化，无法覆盖安装官方包

::

    apksigner verify --print-certs app.apk
    keytool -printcert -jarfile app.apk
    adb shell run-as com.example ls          # 仅 debuggable 为 true 时可用

组件与导出
----------------------------------------
四类组件都可能被外部调用：

- ``Activity``：``android:exported="true"`` 或含 ``intent-filter`` 时可被拉起，注意未授权页面与参数注入
- ``Service``：导出后可被绑定，检查 ``onBind`` 返回的接口与是否声明权限
- ``BroadcastReceiver``：导出后任意应用可发送广播，注意动态注册与默认 ``exported``
- ``ContentProvider``：``grantUriPermissions``、``path-permission`` 配置错误导致任意读

Intent 与 Deep Link 的风险点：

- 隐式 ``Intent`` 可被劫持，敏感跳转应使用显式 ``Intent``
- ``PendingIntent`` 未指定 ``FLAG_IMMUTABLE`` 时可被第三方篡改
- Deep Link 需校验 ``host``、``path`` 与参数来源，``App Link`` 依赖 ``assetlinks.json`` 验证
- 重定向参数（``url=``、``redirect=``）常导致 WebView 加载任意域名

::

    adb shell am start -n com.example/.ExportedActivity --es key value
    adb shell am start -a android.intent.action.VIEW -d "example://open?url=http://evil"
    adb shell content query --uri content://com.example.provider/users

权限模型
----------------------------------------
- 安装权限与运行时权限分离，``dangerous`` 权限需动态申请
- ``protectionLevel`` 为 ``signature`` 的权限只有同签名应用可获得
- 自定义权限未声明 ``protectionLevel`` 时默认为 ``normal``，任意应用可声明并获得
- 存储与媒体权限在 Android 10 之后按分区与媒体类型细分
- ``QUERY_ALL_PACKAGES`` 等敏感权限属于风控关注点
- 权限申请与实际使用需一致，隐私合规会核查

存储与沙箱
----------------------------------------
- 应用私有目录 ``/data/data/<pkg>/``：``shared_prefs/``、``databases/``、``files/``、``cache/``
- 外部存储 ``/sdcard/Android/data/<pkg>/`` 可被同设备其他应用读取
- ``allowBackup=true`` 时可用 ``adb backup`` 导出私有数据
- 密钥应放入 ``AndroidKeyStore``，避免硬编码或明文写入 ``SharedPreferences``
- ``MODE_WORLD_READABLE`` 已废弃，老应用中仍可能存在

测试流程与工具
----------------------------------------
- 解包读清单：导出组件、权限、``debuggable``、``allowBackup``、网络安全配置
- 静态扫描：硬编码密钥、日志、弱加密（``ECB``、固定 IV）、WebView 配置
- 抓包：确认 HTTPS 与证书固定策略，必要时 hook 校验函数
- 动态验证：``adb`` 调用组件、``frida`` hook 关键判断、``drozer`` 批量枚举攻击面
- 接口测试：把客户端当作 API 文档，转向越权与业务逻辑

参考链接
----------------------------------------
- `OWASP MASVS <https://mas.owasp.org/MASVS/>`_
- `Android 安全最佳实践 <https://developer.android.com/privacy-and-security/security-tips>`_
- `apktool <https://github.com/iBotPeaches/Apktool>`_
- `jadx <https://github.com/skylot/jadx>`_