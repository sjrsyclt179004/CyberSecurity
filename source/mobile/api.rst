移动端接口安全
========================================

本节导学
----------------------------------------

这一节把移动端从"App 里点一点"，讲到能用脚本独立复现每一个请求。学完你要能做到三件事：让 pinning 失效并把完整请求落到文件；从请求里找出签名与指纹参数的生成位置；用两个不同身份的令牌证明一次越权。前置知识是 ``vuln/api/authorization`` 的越权模型与 ``network/http/http`` 的报文结构；工作位置上，移动端的攻击面几乎全在 API 上，这一节就是主线。

原理
----------------------------------------

移动端把业务接口完整暴露在客户端：每个页面背后都是可被抓取、可被重放的 HTTP 请求，登录、下单、改资料都只是不同的 ``ENDPOINT``。Web 端还有同源策略与表单令牌挡一挡，移动端没有浏览器，客户端本身就是攻击者手里的调试器，所以全部防线必须落在服务端。

因果链是这样一条：客户端要防篡改，于是自己算一个签名带上；签名密钥必须放在客户端，于是密钥可以被提取；为了让提取变难，厂商把算法挪进 ``so``、加壳、加证书固定。这条链决定了测试顺序：先解决传输可见（证书与 pinning），再解决参数可算（签名与指纹），最后才是业务逻辑（越权与重放）。顺序颠倒会浪费大量时间。

分类与判断
----------------------------------------

按可见性分：明文 HTTP、HTTPS 可解密、HTTPS 加 pinning、自建协议或双向认证。判据是代理能否看到完整 URL 与响应体。

按参数保护分：无签名、固定盐签名、时间戳加随机数签名、指纹参与签名、native 层签名。判据是把同一请求原样重放两次，看服务端是否拒绝第二次。

按身份载体分：``Cookie``、``Authorization`` 头、请求体里的 ``token``、URL 参数里的 ``token``。判据是令牌出现在哪一层，出现在 URL 里的会进日志与 Referer。

按业务位置分：查询类、写入类、资金类、管理类。判据是它改不改状态、动不动钱、能不能批量。

前置知识速查
----------------------------------------

- 起代理：``mitmproxy -p PORT``，手机设好代理后访问 ``mitm.it`` 装证书。
- 看请求：mitmproxy 界面按 ``Enter`` 看请求体与响应体，按 ``f`` 过滤域名。
- 复现请求：``curl -H "Authorization: Bearer TOKEN" https://TARGET/ENDPOINT`` 是最小可复现单元。
- 解 JWT：``cut -d. -f2 <<< TOKEN | base64 -d`` 看载荷里的角色与过期时间。
- 起注入：``frida -U -f PACKAGE --no-pause -l hook.js``。

环境准备
----------------------------------------

一套最小环境：mitmproxy（或 Burp）加一台可 root 的测试机（或带 gadget 的调试包）。先把代理链路跑通，再谈 hook：

::

    pip3 install mitmproxy
    mitmproxy -p PORT --set block_global=false
    adb shell pm list packages -3
    tail -f ~/.mitmproxy/mitmproxy.log

应看到手机发出的请求逐条进入界面。判读：只有明文 HTTP 能进来，说明证书未安装或 App 用了自建 TLS；Android 7 以上还需要应用内信任用户证书（``network_security_config``），这是最常见的卡点。目标开了 pinning 时，用一份按类名逐个替换校验回调的通用脚本（覆盖 ``CertificatePinner``、``X509TrustManager``）比从零写快得多。

分步实操
----------------------------------------

Step 1：提取接口。动态 hook 比静态 grep 准，因为你能拿到运行时完整请求。

::

    Java.perform(function () {
      var Request = Java.use("okhttp3.Request");
      Request.toString.implementation = function () {
        var s = this.toString();
        console.log("[REQ] " + s);
        return s;
      };
    });

应看到 ``Request{method=POST, url=https://TARGET/ENDPOINT, headers={...}}``。判读：出现的每个 ``ENDPOINT`` 都记进清单；只有路径没有参数时，再补一个拦截器 hook 打印 body。静态侧用 ``jadx -d out/ APP_FILE.apk`` 后 ``grep -rhoE "https?://[a-z0-9./_-]+" out/sources`` 捞隐藏接口，能补上尚未被触发的那部分。

Step 2：用 curl 复现一次请求。能独立复现，才算真正拿到这个接口。

::

    curl -s -X POST "https://TARGET/ENDPOINT" \
      -H "Authorization: Bearer TOKEN" \
      -H "Content-Type: application/json" \
      -d '{"userId":"USER_ID","page":1}'

应看到与 App 内一致的 JSON。判读：401 说明令牌无效或过期；结构不同说明缺必填头（常见 ``X-Device-Id``、``User-Agent``）；200 但字段变少，说明服务端按角色裁剪，属正常。

Step 3：还原签名参数。目标是拿到"输入到输出"的映射，不是猜算法。

::

    Java.perform(function () {
      Java.enumerateLoadedClasses({
        onMatch: function (n) { if (/[Ss]ign|encrypt|md5/.test(n)) console.log(n); },
        onComplete: function () {}
      });
    });

应看到类名清单，挑出与 ``sign`` 相关的类再 hook 其静态方法打印入参。判读：入参是"排序后的参数串 + 时间戳"，算法就是拼接加哈希；入参里有设备指纹字段，说明指纹参与签名，改设备会连带改签名，需要一并复现。

算法在 native 层时不必逆，直接 hook 导出函数拿入参与返回：

::

    var f = Module.findExportByName("libnative-lib.so", "Java_com_example_Native_sign");
    Interceptor.attach(f, {
      onEnter: function (a) { console.log("in ", a[2].readCString()); },
      onLeave: function (r) { console.log("out", r.readCString()); }
    });

应看到成对的明文与签名结果。判读：多组样本足以判断是 MD5 还是 HMAC 以及拼接顺序；时间戳变化而签名不变，说明时间戳没参与签名，重放窗口是开放的。

Step 4：越权验证。用两个身份对照，是最有说服力的判据。

::

    curl -s -H "Authorization: Bearer TOKEN_A" "https://TARGET/api/order/USER_ID_A"
    curl -s -H "Authorization: Bearer TOKEN_B" "https://TARGET/api/order/USER_ID_A"

应看到两次响应。判读：两次都是 200 且内容一致，就是水平越权；第二次 403 但换回 ``USER_ID_B`` 又通，说明鉴权只校验了"资源属于登录用户"这一层，仍可用遍历验证；拿普通令牌打 ``/api/admin/`` 一类路径则是垂直越权。

Step 5：查令牌缺陷。三条最容易命中的检查，逐条用 curl 验。

::

    # 1. 登出后旧令牌是否仍有效
    curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer TOKEN" "https://TARGET/api/profile"
    # 2. 令牌是否放在 URL 里（会进日志与 Referer）
    grep -o "token=[^&]*" ACCESS_LOG | head
    # 3. 载荷里的角色与过期时间
    cut -d. -f2 <<< TOKEN | base64 -d 2>/dev/null

应看到状态码、被记录的令牌与 JWT 载荷。判读：登出后仍返回 200 说明没有服务端吊销；``exp`` 缺失或十年后，说明令牌永不过期；载荷里带 ``role`` 且服务端信任它，就是权限提升的入口。

Step 6：指纹与频控。判据是"换维度之后限制是否还在"。

::

    for i in $(seq 1 20); do
      curl -s -o /dev/null -w "%{http_code} " -H "X-Device-Id: DEVICE_ID_$((i%3))" \
        "https://TARGET/api/sms/send?phone=PHONE"
    done

应看到一串状态码。判读：全 200 说明频控没生效或只按 IP 计；前几个 200 后面 429 说明按设备维度限速，此时把 ``X-Device-Id`` 换成随机值再跑一轮，若不再受限，说明指纹完全由客户端提供且未校验，风控形同虚设。

验证与判读
----------------------------------------

成功的标志是三条同时成立：能用 curl 独立复现至少一个业务请求；签名能由脚本生成且被服务端接受；越权或令牌缺陷有两次对照请求作证据。缺第二条，说明你复现的只是"能看不能改"的请求，所有篡改类结论都不成立。失败时按顺序查三件事：证书与 pinning、必填头与设备指纹、时间戳窗口。

常见坑
----------------------------------------

- 现象：App 能上网，代理里一条请求都没有。原因：证书未装进用户信任区，或用了自建 TLS/QUIC，需要 hook 到 socket 层。
- 现象：装了证书仍 ``SSL handshake failed``，或 curl 复现 401 而 App 正常。原因：前者是开了 pinning 要替换校验回调；后者是少了 ``X-Device-Id`` 一类必填头。
- 现象：签名算法看着是 MD5，复现对不上。原因：拼接顺序或大小写不一致，用三组样本对齐。
- 现象：越权测试响应体一模一样，以为是漏洞。原因：有缓存或统一错误页，要看状态码与响应长度。
- 现象：触发反调试后进程直接退出。原因：先完成证书与 pinning 处理再动业务逻辑。

练习
----------------------------------------

1. 在靶场 App 上抓出五个接口，写成"方法 + 路径 + 必填头"的清单，并用 curl 复现其中一个写操作，说明补了哪些头才成功。
2. 找到签名参数的生成位置，用三组样本判断算法类型与拼接顺序。
3. 用两个测试账号证明一次水平越权，给出两次请求与两次响应。
4. 综合题：给一个"签名带时间戳、指纹参与签名、令牌绑定设备"的接口，说明复现它要解决哪三件事，以及每件事的最小验证方法。

小结
----------------------------------------

原理上，移动端把接口完整暴露给客户端，密钥必须在客户端，于是所有防线最终落在服务端判定。判据上，看代理能否解密定起点，看重放是否被拒定签名强度，看两次身份对照定越权。动作上，先解决证书与 pinning，再复现请求与签名，最后用对照实验证明越权。

参考链接
----------------------------------------

- `OWASP API Security Top 10 <https://owasp.org/API-Security/>`_
- `OWASP MASTG <https://mas.owasp.org/MASTG/>`_
- `mitmproxy <https://mitmproxy.org/>`_
- `PortSwigger Web Security Academy <https://portswigger.net/web-security>`_
