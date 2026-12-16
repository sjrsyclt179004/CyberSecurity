iOS 安全
========================================

IPA 结构
----------------------------------------
- ``IPA`` 是 zip，``Payload/`` 下是 ``.app`` 目录
- ``.app`` 内含 Mach-O 主二进制、``Info.plist``、``Frameworks/``、``PlugIns/``、资源与 ``Assets.car``
- ``Info.plist`` 记录 Bundle ID、权限用途描述、``NSAppTransportSecurity``、``CFBundleURLTypes``
- ``_CodeSignature/`` 保存资源清单与签名信息，``embedded.mobileprovision`` 是描述文件
- 从 App Store 下载的二进制经 FairPlay 加密，需砸壳（解密）后才能有效反编译

Mach-O 与 LC 命令
----------------------------------------
- Mach-O 由 ``header``、``load commands``、``segment`` 组成，常见段为 ``__TEXT``、``__DATA``、``__LINKEDIT``
- ``LC_SEGMENT_64`` 描述段与节布局，``__TEXT,__text`` 是代码段
- ``LC_SYMTAB`` 指向符号表与字符串表，``LC_DYSYMTAB`` 描述动态符号
- ``LC_LOAD_DYLIB`` 列出依赖的动态库，``LC_ENCRYPTION_INFO_64`` 标记是否加密及 ``cryptid``
- ``cryptid`` 为 0 表示已解密，为 1 表示仍加密，脱壳后该字段会被改写

::

    otool -l AppBinary | grep -A4 LC_ENCRYPTION_INFO
    otool -L AppBinary
    nm -m AppBinary | head -50

签名与描述文件
----------------------------------------
- 签名链：开发者证书到中间证书再到 Apple 根证书，设备校验 Team ID 与 entitlements
- 描述文件绑定证书、App ID、设备 UDID 与 entitlements，过期即安装失败
- 越狱设备可安装自签 IPA，测试时常用 ``codesign -f -s -`` 重签
- ``entitlements`` 决定能力（推送、Keychain 共享、App Groups），也是提权与横向的入口
- 校验发生在安装与启动，越狱环境下可被 patch 绕过，因此签名不能替代服务端校验

Keychain 与数据保护
----------------------------------------
- ``Keychain`` 通过 ``SecItem`` 接口访问，``kSecAttrAccessible`` 决定可访问时机
- ``kSecAttrAccessibleAlways`` 一类宽松属性在锁屏状态下也可读取
- ``NSUserDefaults`` 与沙箱内文件是明文，敏感数据不应直接写入
- 数据保护等级依赖设备密码，未设密码时保护形同虚设
- App Groups 共享容器在多应用间可读，注意越权读取

网络与 ATS
----------------------------------------
- ``NSAppTransportSecurity`` 默认禁止明文 HTTP，``NSAllowsArbitraryLoads`` 会整体放开
- 证书固定由 ``URLSessionDelegate`` 或第三方库实现，可在 hook 层绕过
- 部分应用使用自建 TLS 或双向认证，需要从客户端提取证书
- ``WKWebView`` 的 ``WKNavigationDelegate`` 未校验域名会导致任意加载

URL Scheme 与 Universal Link
----------------------------------------
- 自定义 Scheme 无法独占，任意应用可注册同名 Scheme 完成劫持
- Universal Link 依赖 ``apple-app-site-association`` 与域名归属校验，安全性更高
- 处理入口（``openURL``、``continueUserActivity``）需校验来源与参数，防止越权跳转
- 登录与支付回调若只依赖 Scheme，可被伪造请求或替换结果

越狱与非越狱的测试差异
----------------------------------------
- 非越狱：以静态分析为主，动态测试受限于重签与注入，需 ``frida-gadget`` 嵌入或临时签名
- 越狱：可完整 hook、读写沙箱、dump 内存，``frida-server`` 直接以 root 运行
- 常见工具：``class-dump`` 导出头文件，``Hopper``/``IDA``/``Ghidra`` 反编译，``frida`` 动态 hook，``objection`` 做常规绕过
- 建议先看 ``Info.plist``、entitlements、字符串与网络层实现，再决定是否动态验证

参考链接
----------------------------------------
- `OWASP MASTG <https://mas.owasp.org/MASTG/>`_
- `Frida <https://frida.re/>`_
- `Apple 平台安全 <https://support.apple.com/guide/security/welcome/web>`_
- `objection <https://github.com/sensepost/objection>`_