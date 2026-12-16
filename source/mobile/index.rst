移动安全
========================================

简介
----------------------------------------
移动端是业务的主要入口之一，也是很多企业安全评估的空白区。其安全问题集中在三个方面：客户端本身可被直接反编译、接口在移动端往往缺少额外防护、隐私合规要求严格。

本章以 Android 为主，iOS 与小程序只做要点说明，重点在于建立一套可复用的测试流程：先解包读结构与清单，再抓包看接口，最后用动态 hook 验证关键校验是否只存在于客户端。

包结构与工具链
----------------------------------------
Android：

- ``APK``：本质是 zip，包含 ``classes.dex``、``res/``、``AndroidManifest.xml``、``lib/<abi>/*.so``
- ``AAB``：上架格式，需转换为 APK 或直接分析拆分模块
- ``DEX``：Dalvik 字节码，可反编译为 smali 或 Java
- ``so``：native 代码，需要 IDA / Ghidra 分析

常用工具：

::

    apktool d app.apk -o out/            # 解包、反编译资源与清单
    jadx -d jadx_out app.apk             # 反编译为 Java
    dexdump -d classes.dex | less         # 查看字节码
    aapt dump badging app.apk             # 包名、权限、入口 Activity

iOS：

- ``IPA``：zip 包，主二进制为 Mach-O，需 ``class-dump`` / ``Hopper`` / ``IDA``
- ``Info.plist``：权限描述、URL Scheme、ATS 配置
- 越狱设备可用 ``frida``、``objection``、``cycript``

清单与组件暴露
----------------------------------------
Android 的组件暴露是最常见的客户端问题：

- ``exported=true`` 的 Activity / Service / Receiver / Provider 可被第三方应用调用
- ``Intent`` 重定向：把外部传入的 Intent 转交给内部组件
- ``PendingIntent`` 使用不当导致权限提升
- ``Content Provider`` 未做权限校验，可被读取或写入
- ``Deep Link`` / ``App Link`` 未校验来源，可被劫持到任意页面并携带参数

检查方式：

::

    # 清单中查找 exported 组件与 intent-filter
    grep -n "exported" out/AndroidManifest.xml
    # 用 drozer 或 adb 直接调用导出组件
    adb shell am start -n com.example/.ExportedActivity
    adb shell am start -a android.intent.action.VIEW -d "example://path?url=http://evil"

网络与凭据
----------------------------------------
- ``network_security_config``：是否允许明文 HTTP、是否信任用户证书
- 证书固定（pinning）：实现方式（OkHttp ``CertificatePinner``、TrustManager、native 校验）
- 硬编码密钥与令牌：AK/SK、API Key、第三方推送密钥
- 加解密实现：固定 IV、ECB 模式、自定义弱算法
- 日志与崩溃上报中的敏感信息
- 接口鉴权：是否只依赖可伪造的设备标识

动态分析与加固对抗
----------------------------------------
- 反调试与反 Frida 检测：端口扫描、``/proc/self/maps`` 中的 frida 特征、ptrace
- Root / 越狱检测及其绕过
- 模拟器检测与设备指纹
- 加固壳：DEX 加密、VMP、SO 加固、运行时自解密
- 完整性校验：签名校验、文件校验、服务端校验

脱壳与逆向属于另一类工作，通常从内存 dump、类加载器 hook、动态解密入口入手，需结合具体加固方案分析，细节见「加固与脱壳」。

::

    frida-ps -U                          # 枚举进程
    objection -g com.example explore     # 授权环境下的常见绕过入口
    # android sslpinning disable
    # android root disable

WebView 与混合开发
----------------------------------------
- ``addJavascriptInterface`` 暴露的对象方法是否可被页面任意调用
- ``setAllowFileAccess`` / ``setAllowUniversalAccessFromFileURLs`` 导致本地文件读取
- 加载外部 URL 时未校验域名，形成钓鱼或令牌泄露
- ``shouldOverrideUrlLoading`` 未拦截自定义 Scheme
- JS Bridge 的签名与来源校验

小程序与隐私合规
----------------------------------------
- 小程序 ``wxapkg`` 可解包得到 JS 与配置，云开发存在函数与数据库权限规则
- ``web-view`` 域名白名单与业务域名校验；``code`` 换 ``openid`` 的接口是否存在越权
- 敏感接口是否只依赖前端校验
- 权限申请与实际使用是否一致（最小必要）
- SDK 采集清单：设备信息、位置、通讯录、剪贴板
- 首次启动的隐私政策同意流程（拒绝后是否仍采集）
- 个人信息导出与删除渠道、第三方 SDK 的数据共享声明

加固建议
----------------------------------------
- 组件最小暴露：非必要不导出，导出的组件做权限与来源校验
- 网络：全量 HTTPS、开启证书固定、禁止信任用户证书、关闭明文流量
- 密钥：不下发长期密钥，使用服务端签发的短时令牌；必要密钥放入 KeyStore / Keychain
- 存储：敏感数据加密存储，避免明文写入 ``SharedPreferences`` / ``NSUserDefaults``
- 代码：开启混淆与资源压缩，移除调试开关与日志
- 校验：签名校验、完整性校验、服务端风控联动
- 流程：把客户端纳入 SDL，发布前做组件与隐私扫描

测试清单
----------------------------------------
- 解包后检查清单中的导出组件、权限、调试开关
- 抓包确认是否存在明文传输、弱证书校验
- 检查硬编码密钥与日志输出
- 尝试 Deep Link 与 Intent 注入
- 检查 WebView 配置与 JS Bridge
- 尝试动态 hook 验证关键校验逻辑是否只在客户端
- 核对隐私合规项

本章内容
----------------------------------------

.. toctree::
   :maxdepth: 1

   android
   ios
   hardening
   frida
   api
   malware

参考链接
----------------------------------------
- `OWASP Mobile Application Security <https://mas.owasp.org/>`_
- `MobSF <https://github.com/MobSF/Mobile-Security-Framework-MobSF>`_
- `Frida <https://frida.re/>`_
- `jadx <https://github.com/skylot/jadx>`_