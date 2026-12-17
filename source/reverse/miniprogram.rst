小程序逆向
========================================

本节导学
----------------------------------------

这一节把一个小程序从"点开就能用"，讲到能拿到它的全部前端代码并说清哪一层才是安全边界。学完你要能做到三件事：在设备或 PC 上定位并取出 ``wxapkg`` 包；把包解成可读的 js、json 与页面结构；判断某个校验逻辑是写在客户端（可改）还是写在云函数（不可改）。前置知识是 ``reverse/js`` 的 JavaScrip 阅读技巧与 ``mobile/api`` 的接口分析；工作位置上，这一节对应小程序渗透、电商风控评估与前端逻辑审计。

原理
----------------------------------------

小程序不是网页也不是原生应用：它由宿主（微信）负责渲染与网络，业务代码以 ``wxapkg`` 形式下发到本地缓存，运行时由宿主的 JS 引擎执行。类比一下：小程序像一份装在快递柜里的说明书，柜子（宿主）帮你保管、帮你跑腿，但说明书本身是明文放在柜子里的，你能拿到就能读。

包结构决定了你能看到什么：

- ``wxapkg`` 是带索引的压缩包，不是标准 zip，必须按索引解；``app-service.js`` 承载全局逻辑与服务注册，是主战场。
- ``app-config.json`` 定义页面路径、窗口配置、分包与插件引用；页面目录下是 ``wxml``、``wxss`` 与页面 js。
- 主包与分包是独立文件，按需下载，只解主包一定漏逻辑。

因果链是这样的：小程序的代码必须下发到客户端才能运行，因此所有前端逻辑对使用者都是可读的；厂商于是把真正的判断挪到云函数与数据库权限规则里，客户端只留展示与控制。这条链决定了分析目标不是"破解混淆"，而是"分清哪段逻辑是装饰，哪段逻辑是闸门"。

分类与判断
----------------------------------------

按代码位置分：主包逻辑、分包逻辑、插件逻辑、``web-view`` 里的 H5。判据是 ``app-config.json`` 里的 ``subPackages`` 与 ``plugins`` 字段。

按混淆程度分：未混淆（变量名可读）、压缩（单字母变量、无换行）、字符串数组化（字符串集中在数组里按下标取）、控制流重排。判据是打开 ``app-service.js`` 第一眼的可读性。

按安全边界分：客户端校验（可绕过）、云函数校验、数据库规则、开放接口签名（后三者均在服务端）。判据是这段逻辑在解包代码里，还是在 ``wx.cloud.callFunction`` 的参数里。

按目标分：登录态换取、加密参数、接口鉴权、业务规则（优惠、积分、抽奖）。判据是它影响到钱还是只影响体验。

前置知识速查
----------------------------------------

- 认包名：``adb shell pm list packages | grep tencent``，微信包名固定。
- 找缓存：``adb shell ls -l /data/data/com.tencent.mm/MicroMsg/*/appbrand/pkg/``，需要 root。
- 拉文件：``adb pull REMOTE_PATH LOCAL_DIR``，一次拉整个 pkg 目录最省事；``xxd -l 64 APP_FILE.wxapkg`` 能看到头部标志位与索引长度。
- 格式化与搜接口：``js-beautify app-service.js -o pretty.js`` 先把压成一行的代码拆开，再 ``grep -oE '"https?://[^"]+"' pretty.js | sort -u``。

环境准备
----------------------------------------

需要 Node 环境跑解包脚本，以及一台已 root 的测试机（或 PC 端微信的缓存目录）。用自己注册的开发者账号或已获授权的目标做练习：

::

    node --version
    npm i -g js-beautify
    mkdir -p work/pkg && cd work
    adb shell "ls -l /data/data/com.tencent.mm/MicroMsg/*/appbrand/pkg/"

应看到若干 ``*.wxapkg`` 与它们的字节数。判读：主包通常最大（几百 KB 到数 MB），分包以数字命名；``__APP__.wxapkg`` 是主包；同名但大小不同的多份是不同版本，按修改时间取最新的那组。PC 端没有 root 也能拿到，微信的缓存目录在 ``WeChat Files/Applet/<appid>/<version>/`` 下，同样是一组 ``wxapkg``。

分步实操
----------------------------------------

Step 1：取包。先把主包与全部分包一起拉下来，缺一个后面就会得出错误结论。

::

    adb shell "su -c 'cp /data/data/com.tencent.mm/MicroMsg/*/appbrand/pkg/*.wxapkg /sdcard/pkg/'"
    adb pull /sdcard/pkg/ ./pkg/
    ls -l pkg/

应看到一组 ``.wxapkg``。判读：只有 ``__APP__.wxapkg`` 而没有数字包，说明该小程序没有分包，逻辑全在主包；有多个数字包说明按页面拆分，要全解。

Step 2：解包。按索引解出目录树，注意输出到独立目录便于比对。

::

    # wxappUnpacker 一类脚本，参数按所选实现调整
    node wuWxapkg.js pkg/__APP__.wxapkg -o out_main
    node wuWxapkg.js pkg/SUB_PACKAGE.wxapkg -o out_sub

应看到 ``out_main/app-service.js``、``out_main/app-config.json`` 与页面目录。判读：报 ``Error: magic header`` 说明拿到的不是完整包（传输截断或版本不匹配）；只解出 json 没有 js，说明 js 被单独拆在分包里，回 Step 1 补拉。

Step 3：读配置，先建立地图。不要一上来就读业务代码，先知道有哪些页面、哪些分包、哪些插件。

::

    python3 -m json.tool out_main/app-config.json | head -60
    grep -oE '"[a-zA-Z0-9_/]+"' out_main/app-config.json | sort -u | head -40

应看到 ``pages``、``subPackages``、``plugins``、``window`` 等字段。判读：``subPackages`` 里的 ``root`` 就是分包目录，决定你要解哪几个包；``plugins`` 里有第三方插件时，插件逻辑是加密的独立包，能看调用点但看不到实现。

Step 4：格式化并还原字符串。压缩代码的第一道墙是字符串数组，先把字面量还原成人能读的形式。

::

    js-beautify out_main/app-service.js -o pretty.js
    grep -nE 'https?://' pretty.js | head -20
    grep -nE 'sign|encrypt|md5|AES' pretty.js | head -20

应看到成行的代码、接口地址、加密相关调用。判读：接口地址是明文 ``example.com`` 时可直接进接口测试；只看到 ``request({url: t})`` 而 ``t`` 来自数组下标，说明字符串被集中管理，先把数组打印出来再回填。

Step 5：定位登录态与加密参数。这是小程序的"闸门"所在，也是唯一值得细读的部分。

::

    grep -nE 'wx.login|code2Session|callFunction|token' pretty.js | head -30
    grep -nE 'sort\(\)|join\("&"\)|JSON.stringify' pretty.js | head -20

应看到 ``wx.login`` 换 ``code`` 的流程与签名拼接的痕迹。判读：``code`` 直接发给自家后端（``/api/login``）时，``code2Session`` 在服务端完成，客户端拿不到 ``session_key``，这条链是安全的；若在客户端看到 ``appid``、``secret`` 或固定的 ``key``，则是严重问题。签名拼接出现 ``sort().join("&")`` 说明算法是"字典序拼接再加盐"，盐值就在附近。

Step 6：动态验证。静态看到的是"可能"，跑起来才是"确定"。

::

    # 真机上 hook 宿主发出的请求
    frida -U -f com.tencent.mm --no-pause -l hook_wx.js

::

    // hook_wx.js：打印小程序发出的每个请求
    Java.perform(function () {
      var R = Java.use("com.tencent.mm.plugin.appbrand.network.RequestTask");
      if (R) {
        R.run.implementation = function () {
          console.log("[WX-REQ] " + this.toString());
          return this.run();
        };
      }
    });

应看到带完整 URL 与参数的请求行。判读：类名随微信版本变化，抓不到就换 ``okhttp3.Request`` 一层；拿到请求后用 ``curl`` 复现，把服务端响应与客户端展示对照，才能判断哪一层做了判断。

Step 7：区分客户端逻辑与服务端边界。同一个"抽奖必中"的结论，写法完全不同：

::

    # 客户端如果有本地随机与阈值判断，就是可绕过的展示逻辑
    grep -nE 'Math.random|probability|chance|rate' pretty.js | head -20
    # 服务端调用只能看到名字与参数
    grep -nE 'callFunction\(\{[^}]*name' pretty.js | head -20

应看到本地概率常量与云函数调用点。判读：本地有概率常量且没有服务端复核，说明结果可被改写；只有 ``callFunction`` 加参数，说明判定在云端，客户端改不了，攻击面转到云函数的入参校验与数据库权限规则。

验证与判读
----------------------------------------

成功的标志是三条同时成立：主包与全部分包都已解开；能指出至少一个接口或云函数调用点的完整参数；能明确说清某个校验在客户端还是服务端。缺第三条，说明你只做了"看代码"，没做"定边界"。失败时按顺序查三件事：包是否完整（截断的包会缺文件，先比大小）；版本是否匹配（用 PC 端同版本缓存对照）；是否只有插件与 H5（真正逻辑在 ``web-view`` 里）。

常见坑
----------------------------------------

- 现象：解包脚本报索引越界，或 ``app-service.js`` 打开只有一行。原因：前者是包没拉全或拉的是旧版本残留，重拉整个 ``pkg`` 目录；后者是未格式化的压缩产物，先 ``js-beautify``。
- 现象：改了本地 js 但小程序行为不变。原因：代码来自服务端下发，本地改动不影响下次加载，且校验在云端。
- 现象：hook 类名报 ``class not found``。原因：微信版本升级改了类名，改用更稳定的网络层或按方法名模糊匹配。
- 现象：只解主包就得出了"没有鉴权"的结论。原因：登录与鉴权逻辑常在分包或插件里，漏包必错。

练习
----------------------------------------

1. 取出一个自有小程序的主包与全部分包，列出每个包的文件数与大小，再从 ``app-config.json`` 画出页面与分包结构，标出哪几个页面属于分包。
2. 格式化 ``app-service.js``，找出全部接口地址与至少一处签名拼接代码。
3. 用 hook 抓到一次真实请求，并用 ``curl`` 复现同样的响应。
4. 综合题：给一段"本地判断是否中奖"的代码，说明如何验证服务端是否复核，以及验证失败时你会看哪两个地方。

小结
----------------------------------------

原理上，小程序代码必须下发到客户端，所以前端逻辑一律可读，真正的闸门只能在云函数与数据库规则里。判据上，看 ``app-config.json`` 定包与页面，看字符串数组定混淆程度，看 ``callFunction`` 与本地常量定边界。动作上，先全量取包解包，再格式化搜接口，最后用 hook 复现请求并与服务端响应对照。

参考链接
----------------------------------------

- `微信小程序开发文档 <https://developers.weixin.qq.com/miniprogram/dev/framework/>`_
- `OWASP MASTG <https://mas.owasp.org/MASTG/>`_
- `Frida <https://frida.re/>`_
