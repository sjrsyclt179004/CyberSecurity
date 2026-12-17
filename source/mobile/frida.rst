Frida
========================================

本节导学
----------------------------------------

这一节把"客户端的关键校验只存在于本地"这句话变成可验证的结论。学完你要能完成三个递进实验：打印一个方法的入参与返回值、hook 一个加密函数拿到明文与密钥、绕过证书固定后抓到明文流量。前置是 ``mobile/android`` 里的组件与静态分析，以及 JS 的基本语法。工作位置上，这一节解决的是静态分析看到断点之后的那一段：加固、动态解密、签名参数，都只能在这里回答。

原理
----------------------------------------

Frida 做的是"把一段脚本注入到别人的进程里，并在函数边界上插桩"。它把一个 agent 注入目标进程，agent 加载 JS 运行时，再通过运行时的桥接层去改写方法入口：Java 层通过 ART 的方法替换，native 层通过改写函数序言跳到自己的 trampoline。Python 端只负责连接设备、加载脚本、收发消息。

类比：这像是给一位正在做手术的医生配一个翻译兼记录员。医生还是那个人，手术照做，但每一次下刀都先被记录一遍，而且记录员可以在中途把"剪刀"换成"镊子"。

因果链解释了它为什么几乎无解：hook 发生在进程内部，处于应用自己的地址空间，任何"检查自己是否被 hook"的逻辑都要先跑在同一个被改写过的环境里。于是防守方只能提高发现概率（扫描 maps、检测特征、校验代码段），不能从原理上禁止。反过来，这也说明 frida 的使用边界：它不改变服务端的事实，只改变客户端的判断。

分类与判断
----------------------------------------

按注入方式分三类，判据是"设备是否需要 root"：

- ``frida-server``：以 root 运行在设备上，通过 adb 转发或 USB 连接。能力最全，需要 root 或已越狱。
- ``frida-gadget``：把 gadget 作为 so 嵌进 APK，由应用自己加载。不需要 root，需要重打包与重签名。
- 调试器附加：通过调试端口接管进程，受 ``debuggable`` 与反调试影响。

按 hook 层分三类，判据是"目标逻辑在哪一层"：

- Java 层：``Java.use`` 加方法替换，适用于业务逻辑、加解密封装、网络框架。
- Native 层：``Interceptor.attach`` 加模块基址偏移，适用于 so 里的算法与校验。
- ObjC 层：``ObjC.classes`` 与 ``Interceptor``，适用于 iOS。

按用途分三类，判据是"你要观测还是要改变"：观测（打印参数、返回值、调用栈）风险最低；改变（修改返回值、替换实现）需要说明影响；注入（主动调用方法、构造对象）最容易引起状态异常。

前置知识速查
----------------------------------------

- 列设备与应用：``frida-ps -Uai`` 输出已安装应用与包名，``-U`` 表示 USB 设备。
- 启动即注入：``frida -U -f PACKAGE -l hook.js`` 在应用启动时加载脚本，能覆盖早期校验。
- 附加到运行中进程：``frida -U PACKAGE``，适合已经过了启动阶段的目标。
- 看与方法签名：``Java.use("CLASS").method.overloads`` 会列出全部重载，重载不唯一是崩溃的头号原因。
- 转发端口：``adb forward tcp:27042 tcp:27042``，或直接用 USB 连接避开端口特征。

环境准备
----------------------------------------

版本必须对齐，否则连不上或连上就崩：

::

    # 本机
    pip install --upgrade frida frida-tools
    frida --version
    # 设备（需 root）
    adb push frida-server-Android-ARCH /data/local/tmp/frida-server
    adb shell "chmod 755 /data/local/tmp/frida-server"
    adb shell "/data/local/tmp/frida-server &"
    frida-ps -U

应看到：``frida --version`` 与所推 server 的主版本一致；``frida-ps -U`` 能列出设备上的进程。判读：连不上先看架构（``arm64`` 与 ``x86_64`` 不能混用），再看 server 是否真的有执行权限。

分步实操
----------------------------------------

实验一：hook 一个方法，打印入参与返回值
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

目标是用最小改动建立"脚本能生效"的信心，并学会定位重载。

::

    // hook1.js：观测一个普通方法
    Java.perform(function () {
      var C = Java.use("CLASS");
      C.targetMethod.overload("java.lang.String").implementation = function (s) {
        console.log("[in ] " + s);
        var r = this.targetMethod(s);
        console.log("[out] " + r);
        return r;
      };
    });

::

    # 加载
    frida -U -f PACKAGE -l hook1.js --no-pause

应看到：控制台在方法被调用时打印 ``[in ]`` 与 ``[out]``，且应用行为不变。判读：能看到成对输出就说明注入成功、重载匹配正确；如果一条都没有，先确认这个方法是否真的被调用（比如只在某个页面触发）。

实验二：hook 加密函数，拿到明文与密钥
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

目标是回答"数据在离开客户端之前长什么样"。关键在于处理 ``byte[]`` 与编码。

::

    // hook2.js：观测加解密
    function toHex(arr) {
      var b = Java.array("byte", arr);
      var s = "";
      for (var i = 0; i < b.length; i++) {
        s += ("0" + (b[i] & 0xff).toString(16)).slice(-2);
      }
      return s;
    }

    Java.perform(function () {
      var C = Java.use("CLASS");
      C.encrypt.overload("[B", "[B").implementation = function (data, key) {
        console.log("[plain] " + Java.use("java.lang.String").$new(data));
        console.log("[key  ] " + toHex(key));
        var r = this.encrypt(data, key);
        console.log("[cipher] " + toHex(r));
        return r;
      };
    });

应看到：每条请求前后各打印一行明文与一行密钥，密文是一串十六进制。判读：拿到明文与密钥后，就可以在本地复现算法；如果只看到密文没有明文，说明这个方法是"再加密一层"的外层，需要继续往里找真正处理业务字段的那一层。

实验三：绕过 SSL Pinning
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

本实验的目标是把"抓不到包"变成"抓得到"，让抓包工具重新看到明文。分两种实现，先试系统默认的 TrustManager，再试 OkHttp。

::

    // hook3.js：替换证书校验
    Java.perform(function () {
      // 1) 系统 TrustManager
      var TMImpl = Java.use("com.android.org.conscrypt.TrustManagerImpl");
      TMImpl.verifyChain.implementation = function (untrusted, ts, host, clientAuth, ocsp) {
        console.log("[pinning] bypass verifyChain: " + host);
        return untrusted;
      };

      // 2) OkHttp CertificatePinner
      try {
        var Pinner = Java.use("okhttp3.CertificatePinner");
        Pinner.check.overload("java.lang.String", "java.util.List").implementation =
          function (host, peer) {
            console.log("[pinning] bypass pinner: " + host);
          };
      } catch (e) {
        console.log("[pinning] no okhttp pinner: " + e);
      }
    });

应看到：加载脚本后，抓包工具里原本显示 ``Certificate pinning failure`` 的请求变成正常明文；控制台打印出被绕过的域名。判读：如果仍然抓不到，说明 pinning 在 native 层（常见于自研网络库），需要转向 ``Interceptor.attach`` 去 hook ``SSL_write`` 与校验函数，或者直接 hook 业务层的序列化函数。

验证与判读
----------------------------------------

成功的标志是三条：脚本加载后控制台有预期输出且应用不崩；观测结果与静态分析对得上（类名、方法签名一致）；改变类实验的行为变化可复现（同样的操作稳定得到同样的结果）。

失败时先查三件事：一是版本，主版本不一致会直接连不上；二是重载，``overload`` 参数类型写错就挂不上，先用 ``.overloads`` 打印全部签名；三是时序，脚本加载晚于校验执行，就只能看到后续调用。

常见坑与排错清单
----------------------------------------

- 现象：``Failed to spawn: unable to find process``。原因：包名写错，或应用有多个用户配置（工作资料），需要指定 ``--uid``。
- 现象：脚本挂上但一条日志都没有。原因：方法没被调用，或 hook 的是父类而实际调用在子类，需要 hook 具体实现类。
- 现象：应用一启动就闪退。原因：递归 hook（在 implementation 里又调用了自己）或重载不唯一被错误匹配。
- 现象：``Java.perform`` 里报 ``no current thread attached``。原因：在非 ART 线程里执行，需要包在 ``Java.perform`` 内并由主线程触发。
- 现象：hook 生效但请求仍失败。原因：校验发生在更早的时机（如 ``Application.onCreate`` 之前），要用 ``-f`` 从启动就注入。
- 现象：一切都对但服务端拒绝。原因：服务端还在校验签名与时间戳，客户端侧绕过不等于业务可用。
- 现象：换一台设备就不行。原因：架构不同（``arm64`` 与 ``x86_64``）、系统版本不同导致类名不同，脚本要做兼容分支。

练习
----------------------------------------

1. 用自己的测试 App 完成实验一，故意把 ``overload`` 参数写错，观察报错并记录正确写法。
2. 在实验二里把 ``[B`` 换成 ``java.lang.String`` 版本，比较两种重载的差异与适用场景。
3. 实现一个只观测不改返回值的脚本，用它定位一个请求的签名参数生成位置。
4. 在实验三基础上补一个 native 层的 hook 思路，说明该 hook 哪个函数、看什么参数。
5. 综合题：目标同时有 TrustManager 校验与自研 native 校验，写出你的绕过顺序与每一步的判据。

小结
----------------------------------------

原理上，frida 在进程内改写函数入口，因此能绕过一切"运行在同一进程里的判断"。判据上，看注入方式决定是否需要 root，看 hook 层决定脚本形态。动作上，先对齐版本，再用最小脚本验证通路，最后才动返回值。

参考链接
----------------------------------------

- `Frida 文档 <https://frida.re/docs/home/>`_
- `Frida Android <https://frida.re/docs/android/>`_
- `Frida 代码仓库 <https://github.com/frida/frida>`_
- `objection <https://github.com/sensepost/objection>`_
