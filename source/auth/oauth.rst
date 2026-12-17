OAuth
========================================

本节导学
----------------------------------------
学完这一节，你能说清四种授权模式各自的适用场景，能完整跑通一次授权码加 PKCE 的流程，能对 ``redirect_uri`` 与 ``state`` 做篡改实验并判读结果，还能列出令牌的常见泄露路径与对应修复。
前置知识：HTTP 重定向与 URL 参数（见 ``network/http``）、JWT 的三段结构（见本页之后直接读 ``jwt``）。
工作中它出现在：第三方登录与企业 SSO 的接入评审、回调白名单的错误配置、以及"登录 CSRF"这一类常被漏掉的问题。

原理
----------------------------------------
OAuth 2.0 在客户端与资源之间加了一层授权：客户端不接触用户密码，只拿一个带范围与期限的令牌。
类比：住酒店时你不把身份证交给保洁，而是拿一张只开你房间、只在入住期间有效的房卡。授权服务器是前台，房卡是 access_token，退房时间就是 expires_in。
四个角色：资源所有者、客户端、授权服务器、资源服务器。因果链：用户把授权交给客户端 → 客户端用授权换令牌 → 令牌决定能访问什么 → 令牌被第三方拿到，等于那张房卡被复制。

四种授权模式与适用场景
----------------------------------------
- 授权码模式：有后端服务的标准做法，code 走浏览器、token 走后端，判据是"客户端能保密"
- 简化模式：纯前端，令牌直接落在 URL 片段里，判据是"没有后端"，现已被 PKCE 取代
- 密码模式：用户把口令交给客户端，判据是"客户端是自家第一方应用"，第三方绝不该用
- 客户端模式：没有用户，取应用自身权限，判据是"机器对机器调用"

授权码模式：五步走完
----------------------------------------
1. 客户端把用户导向授权端点，带上 response_type、client_id、redirect_uri、scope、state
2. 用户在授权服务器上登录并同意授权
3. 授权服务器把浏览器重定向回 redirect_uri，附上 code 与 state
4. 客户端后端拿 code 换 token，同时带上 redirect_uri 与客户端凭证
5. 授权服务器返回 access_token 与 refresh_token

::

    # A：授权请求
    GET /authorize?response_type=code&client_id=CLIENT_ID&state=STATE
        &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcb&scope=read HTTP/1.1

    # C：重定向回来，code 只能用一次，state 必须与请求时一致
    HTTP/1.1 302 Found
    Location: https://app.example.com/cb?code=CODE&state=STATE

    # D：后端换令牌，redirect_uri 必须与 A 步完全相同
    POST /token HTTP/1.1
    Authorization: Basic BASE64_OF_CLIENT_ID_AND_SECRET
    Content-Type: application/x-www-form-urlencoded

    grant_type=authorization_code&code=CODE&redirect_uri=https%3A%2F%2Fapp.example.com%2Fcb

    # E：响应里 access_token 访问资源，refresh_token 用于续期
    {"access_token":"AT","token_type":"Bearer","expires_in":3600,"refresh_token":"RT"}

其余三种模式的最小请求
----------------------------------------
::

    # 简化模式：response_type=token，令牌在 URL 片段里，浏览器与历史记录可见
    GET /authorize?response_type=token&client_id=CLIENT_ID&state=STATE&redirect_uri=https%3A%2F%2Fapp.example.com%2Fcb
    # 密码模式：口令直接交给客户端，仅限第一方应用
    POST /token
    grant_type=password&username=USER&password=PASS&scope=read
    # 客户端模式：没有用户参与，取应用自身权限
    POST /token
    grant_type=client_credentials&scope=read

判读要点：模式本身没有对错，错在"用错场景"——把密码模式给第三方应用、把简化模式用在有后端的系统上，都是把攻击面主动放大。

OIDC 与 PKCE
----------------------------------------
- OIDC 在 OAuth 之上加一层身份：``id_token`` 证明"这是谁"，``access_token`` 用于访问资源，两者职责不能混
- ``nonce`` 防重放，``state`` 防 CSRF，二者不能互相替代；校验时还要核对签名与算法、``iss``、``aud``、``exp``、``azp``
- ``/.well-known/openid-configuration`` 暴露端点与支持的算法，是测试的起点
- PKCE 用 ``code_verifier`` 与 ``code_challenge`` 给公共客户端的授权码加锁；服务端不校验 verifier 等同于没启用

前置知识速查
----------------------------------------
- 302 与 Location：整套流程靠重定向推进，只看 302 的 Location 就能还原全部参数；同一 code 第二次换令牌必须失败，这是判断实现是否规范最快的办法
- 回调比对：缺陷多出在"前缀匹配"与"子域通配"，而不是完全放行
- state 的作用：把这次授权与这个浏览器会话绑定，缺失就等于允许别人塞一个 code 给你
- Bearer 令牌：任何持有者都能用，泄露即失陷，与是否加密传输无关

环境准备
----------------------------------------
- 本地授权服务器：Keycloak 或任意 OIDC demo，容器起在 PORT，建一个 public client
- 本地客户端：一个能打印回调参数的页面，回调地址写 ``http://127.0.0.1:PORT/cb``
- 工具与靶场：浏览器开发者工具看 302 链、curl 做换令牌与重放；PortSwigger 的 OAuth 关卡专门练回调与 state

第一步：抓一次完整授权码流程
----------------------------------------
打开授权地址，全程只看 302 的 Location。

::

    # 手工发起授权请求，记下返回的 code 与 state
    curl -i 'http://TARGET:PORT/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=openid&state=STATE'

应看到：302 指向 ``redirect_uri?code=CODE&state=STATE``。把 code 与 state 抄下来，后面每一步都要用。

第二步：换令牌并验证 code 只能用一次
----------------------------------------
::

    # 换令牌
    curl -s -X POST 'http://TARGET:PORT/token' \
      -d 'grant_type=authorization_code&code=CODE&redirect_uri=REDIRECT_URI&client_id=CLIENT_ID&client_secret=SECRET'
    # 再把同一个 code 提交一次
    curl -s -X POST 'http://TARGET:PORT/token' \
      -d 'grant_type=authorization_code&code=CODE&redirect_uri=REDIRECT_URI&client_id=CLIENT_ID&client_secret=SECRET'

应看到：第一次返回 access_token；第二次返回 ``invalid_grant``。若第二次仍然成功，说明授权码可重放，这本身就是一条可写进报告的缺陷。

第三步：PKCE 的完整实验
----------------------------------------
::

    # 1) 生成 verifier 与 challenge
    code_verifier=$(openssl rand -base64 32 | tr -d '=+/' | cut -c1-43)
    code_challenge=$(printf '%s' "$code_verifier" | openssl dgst -sha256 -binary \
        | openssl base64 | tr '+/' '-_' | tr -d '=')
    # 2) 授权请求带上 challenge，方法固定 S256
    curl -i "http://TARGET:PORT/authorize?response_type=code&client_id=CLIENT_ID\
    &redirect_uri=REDIRECT_URI&code_challenge=$code_challenge&code_challenge_method=S256&state=STATE"
    # 3) 换令牌时必须带回原始 verifier
    curl -s -X POST 'http://TARGET:PORT/token' -d "grant_type=authorization_code&code=CODE\
    &redirect_uri=REDIRECT_URI&client_id=CLIENT_ID&code_verifier=$code_verifier"

应看到：带正确 verifier 时换到令牌；把 verifier 改一个字符，服务端应拒绝。若服务端不校验 verifier，则 PKCE 形同虚设——此时截获 code 就能换令牌。

第四步：篡改 redirect_uri
----------------------------------------
只改一个字符，观察是否被接受。四种写法按成功率排序。
1. 追加路径穿越：``REDIRECT_URI/../../evil``，看服务端是否只做前缀比对
2. 换子域：``https://evil.example.com/cb``，看是否用通配
3. 附加参数：``REDIRECT_URI?next=https://evil.example.com``，看后面是否还有开放重定向
4. 换端口与协议：``http`` 与 ``https`` 互换、加 ``:8080``

::

    # 一次性把四种写法都发一遍，只看是否 302 到你的地址
    for u in "$R/../../evil" "https://evil.example.com/cb" "$R?next=https://evil.example.com" "${R/http:/https:}"; do
      curl -si "http://TARGET:PORT/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=$u&state=STATE" | grep -i '^location'
    done

应看到：只要有一行 Location 指向你的地址，code 就会送到你手里。此时即使拿不到 client_secret，配合 PKCE 未启用也能直接换令牌。

第五步：state 缺失与固定值
----------------------------------------
- 把请求里的 ``state`` 删掉再走一遍，看授权服务器是否仍然继续
- 用固定值 ``state=1`` 反复发起，看是否被接受
- 把别人流程里的 code 拼到自己的回调上，看客户端是否校验 state 与本地会话的绑定

应看到：state 缺失仍能完成流程，说明登录 CSRF 成立——攻击者可以把自己的授权结果塞进受害者的会话，让受害者的账号绑上攻击者的第三方身份。

第六步：令牌泄露路径检查
----------------------------------------
- 前端存储：``localStorage`` 与 ``sessionStorage`` 里的令牌可被任意 XSS 读取
- URL 泄露：简化模式的片段会进浏览器历史；带令牌的 URL 会经 Referer 传给第三方资源
- 日志与监控：网关访问日志、APM 采样里常出现完整 Authorization 头
- 第三方脚本：页面引入的分析、客服、广告脚本同源执行，可读同源存储；移动端则要关注 WebView 与剪贴板

第七步：修复要点
----------------------------------------
- 回调地址做全等比对，不接受前缀、通配与路径穿越；确需多地址时建白名单表
- 强制 ``state`` 并绑定会话，缺失即拒绝；公共客户端强制 PKCE 且真正校验 verifier
- 授权码一次有效、有效期控制在分钟级、与 client_id 绑定
- 令牌短有效期加刷新轮换，登出时同时失效刷新令牌；令牌不放 URL，前端尽量走 BFF 模式并用 HttpOnly Cookie 承载会话

验证与判读
----------------------------------------
- 成功的证据是"你拿到了别人的 code 或令牌"，或"用别人的 code 换到了令牌"，不是页面上出现了报错
- 302 跳到你的地址但 code 换不了令牌：说明有 PKCE 或 client 绑定，继续测绑定是否可绕
- state 被接受但不影响登录：可能只做了日志记录，未做会话绑定，需要构造跨账号场景验证
- 失败时先查三件事：code 是否已过期、回调是否被全等比对、客户端类型是否真的按 public 处理

常见坑
----------------------------------------
- 现象：code 换令牌报 ``invalid_grant``。原因：code 已用过或超时，重新走一遍授权。
- 现象：回调篡改无效。原因：服务端做了全等比对，转去测参数污染与开放重定向。
- 现象：PKCE 加了却没用。原因：服务端只记录 challenge 不校验 verifier。
- 现象：拿到 code 也换不到令牌。原因：客户端是机密类型，需要 client_secret。
- 现象：测试环境正常、生产异常。原因：生产回调白名单更严，或前置代理改写了 Host。

练习
----------------------------------------
1. 完整走一遍授权码流程，画出五步时序并标注每步的参数来源
2. 验证 code 只能使用一次，并说明重放成功意味着什么
3. 实现一次 PKCE 流程，再故意改错 verifier，记录服务端的错误码
4. 用四种写法篡改回调地址，记录哪一种被接受并解释原因
5. 组合题：目标启用 PKCE 但 state 固定，设计一条仍能完成登录 CSRF 的路径并给出修复方案

小结
----------------------------------------
原理：OAuth 用授权码与令牌把"用户授权"和"客户端访问"解耦，每一跳都靠参数传递信任。
判据：回调是否全等比对、state 是否绑定会话、PKCE 是否真的校验。
动作：先抓流程，再逐参数篡改，最后按修复清单复验。

参考链接
----------------------------------------
- `RFC 6749: OAuth 2.0 <https://www.rfc-editor.org/rfc/rfc6749>`_
- `RFC 7636: PKCE <https://www.rfc-editor.org/rfc/rfc7636>`_
- `OpenID Connect Core <https://openid.net/specs/openid-connect-core-1_0.html>`_
- `PortSwigger: OAuth 2.0 攻击面 <https://portswigger.net/web-security/oauth>`_
