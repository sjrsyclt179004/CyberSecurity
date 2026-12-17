指纹
========================================

本节导学
----------------------------------------
学完这一节，你能在浏览器控制台里采出一份六维指纹，能说明哪些维度靠清除 cookie 消不掉，能用 JA3 在服务端识别客户端栈，并能判断一套风控系统是靠"哪一维"把两个请求认成同一个人的。
前置知识：浏览器开发者工具与控制台（见 ``manual/browser``）、HTTP 头结构（见 ``network/http``）、TLS 握手流程（见 ``network/tls``）。
工作中它出现在：反爬与风控对抗、账号关联分析、以及判断"换 IP 之后为什么还是被封"。

原理
----------------------------------------
指纹指用一组与身份无关的软硬件特征组合，把一次访问稳定地映射到同一台设备或同一个客户端栈上。它不依赖登录态，也不依赖 cookie。
类比：门卫不问你叫什么，但他记得"一米八、左脚有点跛、说话带口音、总在下午三点来"。四个特征叠起来，你换个名字也没用。
因果链：HTTP 本身无状态 → 业务需要识别"同一个使用者" → cookie 可被清除、IP 会变 → 转向设备与运行环境里不易更改的属性 → 单个属性熵很低（比如时区只有几十种），组合后熵极高 → 出现"唯一可识别"的稳定标识。

浏览器指纹的六个维度
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- 软件细节：``navigator`` 各项、已安装插件、浏览器支持的特性、CSS 支持、JavaScript 特性、已安装字体
- WebGL 信息：GL 版本、纹理大小、渲染缓冲区、WebGL 扩展
- 硬件信息：电池 API、传感器 API、WebRTC 取流媒体设备、系统性能指标
- 持久化存储：cookie、localStorage、indexedDB、sessionStorage
- 系统设置：时钟偏移
- 主动探测：构造特定的 DNS 请求并发送，看它是否被解析

分类与判断
----------------------------------------
按能否被用户更改分：环境属性（屏幕、时区、字体）几乎不可改；软件属性（UA、插件列表）改起来简单；网络属性（出口 IP、TLS 栈）需要工具。
按熵高低分：UA 加语言加时区是低熵，几十万人才重复一次；canvas 与 WebGL 渲染器组合是高熵，常直接唯一。
按采集位置分：前端可采集（JS 能读到的）、服务端可采集（头序、JA3、时序）、外部可采集（DNS 解析路径）。一句判据：如果换 IP、清 cookie、换 UA 之后仍被关联，说明命中的是环境属性或渲染结果。

前置知识速查
----------------------------------------
- ``navigator`` 常用项：``userAgent``、``language``、``hardwareConcurrency``、``deviceMemory``
- Canvas 指纹：把同一段文字与图形画出来再取像素，不同 GPU 驱动与字体会得到不同结果
- WebGL 指纹：``UNMASKED_RENDERER_WEBGL`` 直接暴露显卡与驱动版本
- 时区与语言：``Intl.DateTimeFormat().resolvedOptions().timeZone`` 常用来识别代理与真实所在地的错位
- JA3 与头序：JA3 把 TLS ClientHello 里的版本、加密套件、扩展按固定顺序拼串再取 MD5；真实浏览器发头有固定顺序，脚本工具往往顺序不同

环境准备
----------------------------------------
- 浏览器：Chrome 或 Firefox，打开开发者工具的控制台
- 命令行：``curl``、``openssl``、``python3``，用于服务端视角
- 抓包：``tcpdump`` 与任意 JA3 计算脚本，占位 IFACE
- 对照站：BrowserLeaks、AmIUnique、EFF 的 Cover Your Tracks，用来验证采集结果

第一步：采软件细节
----------------------------------------
::

    // 控制台逐行执行，把结果记成 JSON
    JSON.stringify({
      ua: navigator.userAgent,
      lang: navigator.language,
      langs: navigator.languages,
      cores: navigator.hardwareConcurrency,
      mem: navigator.deviceMemory,
      plugins: [...navigator.plugins].map(p => p.name),
      screen: [screen.width, screen.height, screen.colorDepth, devicePixelRatio],
      tz: Intl.DateTimeFormat().resolvedOptions().timeZone,
      touch: navigator.maxTouchPoints
    })

应看到：一段 JSON，十几项取值。注意 ``cores`` 与 ``mem`` 是近似值，仅作参考；``screen`` 与 ``devicePixelRatio`` 一起能区分同型号不同缩放的设备。

第二步：算 canvas 指纹
----------------------------------------
::

    // 画固定文本与渐变，取像素哈希；同一设备多次结果应一致
    const c = document.createElement('canvas');
    c.width = 300; c.height = 60;
    const x = c.getContext('2d');
    x.textBaseline = 'top';
    x.font = '16px Arial';
    x.fillStyle = '#069';
    x.fillText('fingerprint-测试-123', 2, 2);
    x.fillStyle = 'rgba(102,204,0,0.7)';
    x.fillText('fingerprint-测试-123', 4, 18);
    c.toDataURL();

应看到：一长串 base64。把其中哈希部分截出来，多次刷新应完全相同；换一个浏览器或换一块显卡就会变。这是风控里最常见的"清 cookie 也躲不掉"的一维。

第三步：读 WebGL 与显卡
----------------------------------------
::

    const gl = document.createElement('canvas').getContext('webgl');
    const dbg = gl.getExtension('WEBGL_debug_renderer_info');
    [gl.getParameter(dbg.UNMASKED_VENDOR_WEBGL),
     gl.getParameter(dbg.UNMASKED_RENDERER_WEBGL),
     gl.getParameter(gl.MAX_TEXTURE_SIZE),
     gl.getSupportedExtensions().length]

应看到：形如厂商名与渲染器名（含驱动版本）、一个纹理上限数字、扩展数量。渲染器字符串常常直接暴露显卡型号与驱动，是无头浏览器最容易露馅的地方。

第四步：硬件、传感器与时钟
----------------------------------------
::

    // WebRTC 设备枚举、电池、时钟偏移
    navigator.mediaDevices.enumerateDevices().then(d => d.length)
    performance.now() - Date.now()

应看到：设备数量（麦克风与摄像头个数）、一个负数偏差。无头环境设备数为 0 或 1；时钟偏移在虚拟机与容器里往往异常大，这一点可用于识别代理池里的机器。

第五步：检查持久化存储
----------------------------------------
::

    // 清 cookie 之后这些通常还在
    Object.keys(localStorage).length
    indexedDB.databases().then(d => d.map(x => x.name))

应看到：被清过 cookie 的浏览器仍有 localStorage 与 indexedDB 条目。很多"已退出登录仍被关联"的案例，问题就出在这两层没清。

第六步：服务端视角——JA3 与头序
----------------------------------------
::

    # 抓一个 ClientHello 并算 JA3
    tcpdump -i IFACE -w tls.pcap 'tcp port 443'
    # 用脚本或 zeek 的 ja3 字段替换下面这一步

    # 直接看头序与默认值
    curl -s -D - -o /dev/null https://example.com

应看到：JA3 是一个 32 位十六进制串，同一个客户端栈多次连接结果一致，换 curl 与换 Chrome 结果完全不同；头序里 ``User-Agent`` 声称为 Chrome 但头序是 curl 顺序，就是典型的不一致。

第七步：主动探测 DNS
----------------------------------------
::

    # 用唯一子域判断客户端是否走了你控制的解析路径
    dig +short probe-<RANDOM>.example.com

应看到：无论解析成功还是 NXDOMAIN，只要请求到达你控制的权威服务器，日志里就有这条记录。这就是"构造特定 DNS 请求并发送"的主动探测，代理与直连会给出不同的解析来源。

验证与判读
----------------------------------------
- 成功判据：同一设备两次采集的核心维度完全一致，不同设备至少三维不同
- 换 IP 仍被关联：查 canvas、WebGL、字体、时区四处
- 清 cookie 仍被关联：查 localStorage、indexedDB、ETag 与缓存；失败时先查三件事：采集脚本是否被注入脚本篡改、是否有 ``if`` 判断识别了无头环境、是否读的是被 mock 过的对象

常见坑
----------------------------------------
- 现象：canvas 每次结果都不同。原因：站点或插件加了随机噪声，或你在无头模式下用了软件渲染。
- 现象：``navigator.plugins`` 为空。原因：新版 Chrome 已冻结该字段，插件列表不再是可靠维度。
- 现象：改了 UA 仍被识别。原因：UA 只是一个维度，头序与 JA3 没跟着改。
- 现象：时钟偏移异常大。原因：容器或虚拟机的计时器精度被限制，反而成了识别特征。

练习
----------------------------------------
1. 采集本机指纹并存成 JSON，重启浏览器后再采一次，比较差异
2. 用 canvas 与 WebGL 两项组成一个短标识，验证换设备后会变
3. 用 tcpdump 抓一次 ClientHello，解释 JA3 里的加密套件顺序为什么稳定
4. 清空 cookie 后检查 localStorage 与 indexedDB，说明哪些数据仍在
5. 组合题：给一套"只换 IP"的爬虫方案，指出它会在哪几维暴露，并给出最小改动清单

小结
----------------------------------------
原理：指纹是把多个低熵属性叠加成高熵标识，越靠近硬件越难改。
判据：换 IP 无效看环境属性，清 cookie 无效看本地存储，UA 不符看 JA3 与头序。
动作：先在控制台采全六维，再从服务端补 TLS 与头序，最后按命中维度决定改哪一层。

参考链接
----------------------------------------
- `BrowserLeaks <https://browserleaks.com/>`_
- `AmIUnique <https://amiunique.org/>`_
- `JA3 <https://github.com/salesforce/ja3>`_
- `EFF Cover Your Tracks <https://coveryourtracks.eff.org/>`_
