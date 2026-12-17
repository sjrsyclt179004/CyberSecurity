iOS 安全
========================================

本节导学
----------------------------------------

这一节把 iOS 应用从"一个 ipa 文件"讲到能拆结构、能判断是否加密、能在真机上 hook 到关键函数。学完你要能做到三件事：解开一个 ipa 并说清二进制、签名、权限三块各自在哪；用一条 otool 命令判断这个二进制需不需要砸壳；在越狱或重签环境下把 ``SecItemCopyMatching`` 与网络回调 hook 起来，看到明文。前置知识是 ``mobile/android`` 的 App 结构对照与 ``manual/frida`` 的注入操作；工作位置上，这一节对应移动端渗透、App 合规检测与客户端加固验收。

原理
----------------------------------------

iOS 应用的安全模型压在三个东西上：代码签名、沙箱、数据保护。签名保证"这段代码来自这个开发者且没被改过"，沙箱保证"这个应用读不到别人的文件"，数据保护保证"文件密钥与设备密码绑定"。类比一下：签名是防伪标签，沙箱是每户独立的门锁，数据保护是把保险箱钥匙和设备密码焊在一起。

因果链是这样的：App Store 的二进制在下载时是加密的（FairPlay），只有设备能解；解密的动作发生在内核加载时，因此磁盘上的文件是密文；想静态分析就必须先在真机上把解密后的内存 dump 出来，这个动作叫砸壳。另一条链是签名：安装与启动都要验签，所以任何改动（注入 dylib、改 Info.plist）都必须重签，而重签又需要证书与描述文件——越狱环境把这两道校验都绕开了，这正是测试环境与生产环境的差别所在。

术语速查：IPA 本质是 zip，``Payload/`` 下是 ``.app`` 目录；Mach-O 由 header、load commands、segment 组成；``cryptid`` 是 ``LC_ENCRYPTION_INFO_64`` 里的加密标志，1 为加密、0 为已解密；entitlements 是签名里声明的能力（推送、Keychain 共享、App Groups）；描述文件 ``embedded.mobileprovision`` 绑定证书、App ID、设备 UDID 与 entitlements；ATS 默认禁止明文 HTTP，由 ``Info.plist`` 配置；Universal Link 依赖域名归属校验，比自定义 Scheme 更难劫持。

分类与判断
----------------------------------------

按获取方式分：App Store 包（加密，需砸壳）、企业签名包（多半未加密）、自签调试包（未加密，带 get-task-allow）。判据是 ``cryptid`` 与描述文件里的 ``ProvisionedDevices``。

按测试条件分：非越狱加重签注入、越狱跑 frida-server、模拟器三条路。判据是能否 ``frida-ps -U`` 列出进程；模拟器只能跑模拟切片，很多加固逻辑不触发。

按风险面分：存储（Keychain、NSUserDefaults、沙箱文件）、传输（ATS、证书固定、双向认证）、入口（URL Scheme、Universal Link、粘贴板）、能力（entitlements 越权）。判据是这四类里哪一类有明确的攻击路径。

按加固程度分：无加固、仅字符串混淆、带反调试与完整性校验、带商用加固壳。判据是 ``strings`` 里能否直接搜到业务域名与类名。

前置知识速查
----------------------------------------

- 拆包：``unzip -o APP_FILE.ipa -d out/``，得到 ``out/Payload/APP.app``。
- 读 plist：``plutil -p out/Payload/APP.app/Info.plist``，直接看 Bundle ID 与权限描述。
- 看加密标志：``otool -l APP_BINARY | grep -A5 LC_ENCRYPTION_INFO``。
- 看依赖与符号：``otool -L APP_BINARY`` 列出动态库，加固壳与埋点 SDK 一眼可见；``nm -m APP_BINARY | head -50`` 在未 strip 时能直接看到方法名。
- 列设备进程：``frida-ps -Ua``，``-U`` 走 USB，``-a`` 只列应用。

环境准备
----------------------------------------

静态分析只要 macOS 加 Xcode 命令行工具；动态分析需要一台测试设备（越狱机或已注册 UDID 的开发者机）。把工具一次装齐：

::

    xcode-select --install
    brew install ios-deploy
    pip3 install frida-tools objection
    frida --version
    frida-ps -U

应看到 ``frida`` 版本号与设备上的应用列表。判读：``frida-ps -U`` 报 ``unable to connect`` 说明设备上没有 frida-server 或未越狱，此时只能做静态分析加重签注入。

越狱设备上装 frida-server 并放到 ``/usr/sbin/``，用 ``launchctl`` 或直接后台运行；非越狱设备把 ``FridaGadget.dylib`` 注入重签后的包里，效果相同但需要每次重签。

分步实操
----------------------------------------

Step 1：拆包看结构。先把三块东西定位：二进制、签名、权限。

::

    unzip -o APP_FILE.ipa -d out/
    ls out/Payload/APP.app/
    plutil -p out/Payload/APP.app/Info.plist | head -40

应看到主二进制（与 ``.app`` 同名）、``Info.plist``、``Frameworks/``、``PlugIns/``、``_CodeSignature/``、``embedded.mobileprovision``。判读：``CFBundleIdentifier`` 就是后面 hook 要用的 ``BUNDLE_ID``；``CFBundleURLTypes`` 里列出的就是自定义 Scheme；没有 ``Frameworks/`` 说明这个包没有内嵌动态库，加固壳通常不在这里。

Step 2：判断是否需要砸壳。这一步决定后面能不能静态分析。

::

    otool -l out/Payload/APP.app/APP_BINARY | grep -A5 LC_ENCRYPTION_INFO

应看到 ``cryptoff``、``cryptsize``、``cryptid`` 三个字段。判读：``cryptid 1`` 表示仍是 App Store 的加密版本，``__TEXT`` 段是密文，反编译只能得到垃圾；``cryptid 0`` 表示已解密，可以直接上 Hopper 或 Ghidra。砸壳用 ``frida-ios-dump`` 在真机上跑，产物会落在本机目录。

Step 3：静态读依赖、符号与字符串。不求全，只找三类线索：加固壳、网络库、可疑域名。

::

    otool -L out/Payload/APP.app/APP_BINARY
    nm -m out/Payload/APP.app/APP_BINARY | head -50
    strings -a out/Payload/APP.app/APP_BINARY | grep -iE "api|token|sign" | head -30

应看到依赖列表、符号表与命中的字符串。判读：出现 ``libjiagu``、``libsgmain`` 一类名字说明有商用加固；出现 ``AFNetworking``、``OkHttp`` 说明网络层可直接 hook；字符串里能直接看到 ``/api/v1/`` 与 ``sign`` 说明未做字符串加密，接口测试可以立刻开始。

Step 4：读签名与权限。这一步回答"这个包凭什么能力运行"。

::

    codesign -dv --entitlements :- out/Payload/APP.app
    security cms -D -i out/Payload/APP.app/embedded.mobileprovision | plutil -p -

应看到 Team ID、签名类型与 entitlements 字典。判读：``get-task-allow`` 为 ``true`` 说明是可调试的调试包，任何设备都能挂调试器；``application-identifier`` 与 ``keychain-access-groups`` 决定它能访问哪些共享容器，跨应用读 Keychain 的问题就从这里判断。

Step 5：重签并安装。改了任何东西都必须重签，否则连启动都不行。

::

    codesign -f -s - --entitlements ENT_FILE.plist out/Payload/APP.app
    ios-deploy --bundle out/Payload/APP.app

应看到 ``replacing existing signature`` 与安装成功的提示。判读：安装失败先看描述文件是否包含本机 UDID、是否过期；能装但闪退，多半是 entitlements 与描述文件不匹配（比如加了描述文件里没有的 ``aps-environment``）。

Step 6：动态 hook 存储与网络。这是把静态结论坐实的一步。

::

    frida -U -f BUNDLE_ID --no-pause

::

    // 存进脚本文件后 load，观察 Keychain 查询与写入
    if (ObjC.available) {
      var q = ObjC.classes.NSMutableDictionary;
      Interceptor.attach(ObjC.classes.NSUserDefaults["- setObject:forKey:"].implementation, {
        onEnter: function (args) {
          console.log("NSUserDefaults", ObjC.Object(args[3]).toString(), ObjC.Object(args[2]).toString());
        }
      });
      var Sec = Module.findExportByName("Security", "SecItemCopyMatching");
      Interceptor.attach(Sec, {
        onEnter: function (args) { console.log("Keychain query", ObjC.Object(args[0]).toString()); },
        onLeave: function (ret) { console.log("Keychain ret", ret.toInt32()); }
      });
    }

应看到每一次偏好写入的键值与每一次 Keychain 查询的字典。判读：令牌、手机号、设备指纹被写进 ``NSUserDefaults`` 就是明文落盘；Keychain 查询里 ``kSecAttrAccessible`` 为 ``Always`` 一类宽松值，说明锁屏状态下也能读。

Step 7：验证传输与入口。ATS 与 URL Scheme 是两条最常被忽略的路径。

::

    plutil -p out/Payload/APP.app/Info.plist | grep -A6 NSAppTransportSecurity
    nscurl --ats-diagnostics https://example.com --verbose

应看到 ``NSAllowsArbitraryLoads`` 的值与 ATS 诊断结果。判读：该值为 ``true`` 说明全局放开了明文 HTTP；诊断里出现 ``ATS failed`` 但应用仍能请求，说明它自己实现了例外域或用了自建 TLS。入口侧再看 ``CFBundleURLTypes``：自定义 Scheme 谁都能注册，登录或支付回调若只靠 Scheme 传递结果，就可以被伪造。

验证与判读
----------------------------------------

成功的标志是三条同时成立：``cryptid`` 已为 0（或确认只能在动态侧分析）；能列出至少一个敏感数据的落盘位置或 Keychain 属性；hook 到的请求与静态看到的域名能对上。缺第三条，说明你看到的只是代码里的字符串，没有运行时证据。失败时按顺序查三件事：目标是否加固包（hook 未触发通常是壳更早退出）；符号是否被 strip（用 ``frida-trace`` 按类名模糊匹配）；签名与描述文件是否匹配（重签后闪退九成在这里）。

常见坑
----------------------------------------

- 现象：Hopper 打开主二进制全是乱码，或重签后启动即闪退。原因：前者是 ``cryptid`` 仍为 1 没有砸壳；后者是 entitlements 与描述文件不匹配，或注入的 dylib 架构不对（arm64 与 arm64e）。
- 现象：``frida-ps -U`` 看不到目标应用。原因：设备未越狱且未注入 gadget，或 frida-server 版本与本地 frida 不一致。
- 现象：hook 到 ``NSURLSession`` 却看不到请求体。原因：body 是流式上传或已在上层加密，改 hook 更底层或找到加密函数本身。
- 现象：证书固定导致抓包全失败，或同一份脚本在模拟器上完全无效。原因：pinning 在 delegate 或原生层实现，要 hook 校验回调；加固逻辑按真机分支，模拟器走另一条路径。

练习
----------------------------------------

1. 拆一个公开的演示 ipa，画出目录结构并标注 ``_CodeSignature`` 与描述文件的作用；再用 ``otool`` 判断三个不同来源的包是否加密，写出各自的判断依据。
2. 读出一个包的 entitlements，指出其中哪一项可以被用来做跨应用数据读取。
3. 在越狱设备上 hook ``SecItemCopyMatching``，记录一次登录前后 Keychain 查询的差异。
4. 综合题：给一个开启证书固定且带反调试的包，设计一条"先静态定位校验函数、再动态绕过、最后验证请求可见"的路径，说明每步失败时的替代方案。

小结
----------------------------------------

原理上，iOS 靠签名、沙箱、数据保护三层，App Store 包在磁盘上是密文，改动必须重签。判据上，看 ``cryptid`` 定能否静态分析，看 entitlements 定能力边界，看 ATS 与 Scheme 定入口风险。动作上，先拆包定位三块结构，再判断加密，最后在真机上 hook 存储与网络取证。

参考链接
----------------------------------------

- `OWASP MASTG <https://mas.owasp.org/MASTG/>`_
- `Frida <https://frida.re/>`_
- `Apple 平台安全 <https://support.apple.com/guide/security/welcome/web>`_
- `objection <https://github.com/sensepost/objection>`_
