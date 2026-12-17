WAF
========================================

本节导学
----------------------------------------
学完这一节，你能独立部署一套 ModSecurity 加核心规则集，让一条注入请求被挡住，也能证明它挡的是规则而不是运气。
前置知识：``rasp`` 一节的应用层防护定位、``vulnmgmt`` 一节的虚拟补丁思路。
真实工作里 WAF 不修复漏洞，只抬高攻击成本，因此必须与代码层修复配合；它的成败在于规则覆盖、日志可读与误报治理，而不在于买了哪家。

原理
----------------------------------------
WAF（Web Application Firewall）工作在 HTTP 层，用规则匹配、语义解析和频率统计识别并阻断针对 Web 应用的攻击流量。WAF 的原理、规则体系与常见绕过方向详见 ``misc/waf``，本节侧重部署位置、运营与"怎么验证它真的生效"。

类比：WAF 像地铁安检机。它看得见每个包（请求）的形状，能拦住明显违禁的东西；但它不知道你包里那张纸写的是什么（业务逻辑漏洞），也挡不住把违禁品拆成三次带进去（分块、分步注入）。

因果链：因为 HTTP 是有结构的文本，所以能解析；因为能解析，才能做语义判断而不只是关键字匹配；因为判断会误伤正常业务，所以要先观察后阻断；因为阻断会被人研究绕过，所以要持续补规则并看日志。

类型与区别
----------------------------------------
- 云 WAF：以 DNS 或 CNAME 接入，流量先到厂商节点再回源。上线快、有托管规则与共享情报；缺点是回源地址可能被打穿，私有协议与长连接支持有限。
- 硬件 WAF：串接或旁路部署在机房入口，性能稳定、策略可控；扩容与变更周期长，通常需要专门的运维投入。
- 软件 WAF：ModSecurity、Nginx 加 Lua 模块等，随应用一起部署，灵活但强依赖规则维护水平。
- RASP：以 Agent 形式运行在应用进程内，能拿到函数级参数与调用栈，检测精度高于流量侧设备，代价是语言与框架适配以及性能开销。判据：能改代码就优先修代码，WAF 用于争取时间。

部署位置与流量路径
----------------------------------------
- 边缘接入：域名解析到云 WAF，WAF 回源到源站地址，源站安全组只放行回源网段，禁止公网直连。
- 机房入口：四层负载均衡之后、七层反向代理之前，或者直接充当反向代理。
- 检测旁路：只在镜像流量上分析、不阻断，用于上线前的规则观察与调优。
- 真实客户端 IP 必须经由 ``X-Forwarded-For`` 一类头部传递，并在应用与风控侧正确解析，否则限频与封禁会误伤代理后的正常用户。
- 流量路径要画清楚：客户端、CDN、WAF、负载均衡、应用、数据库，每一跳的解析差异既是绕过点也是误报源。

规则类型
----------------------------------------
- 签名规则：匹配已知 payload 特征，成本与误报都低，但变形即失效。
- 语义规则：先解析 HTTP 结构与 SQL、命令等语法，再判断语义是否越界，对注释、空白、大小写变形更稳。
- 行为规则：基于频率、顺序与会话状态判断，例如短时间内的登录失败次数、下单接口的调用节奏。
- 频率与爬虫规则：按 IP、账号、设备指纹做限速，常与验证码联动。
- 虚拟补丁：漏洞披露后先由 WAF 拦截，为研发争取修复时间，属于临时措施而不是修复。

部署与配置要点
----------------------------------------
用 Nginx 加 ModSecurity 加 OWASP CRS 起一套最小环境：

::

    # 安装（Debian 系）
    sudo apt install nginx libnginx-mod-http-modsecurity
    sudo git clone https://github.com/coreruleset/coreruleset /opt/crs
    # 启用 CRS
    sudo cp /opt/crs/crs-setup.conf.example /opt/crs/crs-setup.conf
    # nginx 配置片段
    # modsecurity on;
    # modsecurity_rules_file /etc/nginx/modsec/main.conf;
    sudo nginx -t && sudo systemctl reload nginx

应看到：``nginx -t`` 通过，``main.conf`` 里包含 ``Include /opt/crs/rules/*.conf``。判读：规则文件路径写错时 Nginx 起不来，先看 ``error.log`` 里的 include 报错。

分步实操
----------------------------------------
**Step 1 先用观察模式跑起来**

做什么：``SecRuleEngine DetectionOnly``，只记录不阻断。

::

    # main.conf
    # SecRuleEngine DetectionOnly
    # SecRequestBodyAccess On
    # SecAuditLog /var/log/modsec/audit.log
    # SecAuditLogParts ABIFHZ

应看到：请求正常通过，``audit.log`` 里有命中记录。判读：没有审计日志说明 ``SecRuleEngine`` 没生效或被多层 include 覆盖，用 ``nginx -T | grep -i secrule`` 核对最终配置。

**Step 2 制造一次攻击并确认命中**

做什么：用典型注入与扫描特征请求，观察规则命中。

::

    curl -s "http://TARGET:PORT/?id=1%27%20or%201%3D1--" | head -3
    curl -s -A "sqlmap/1.7" "http://TARGET:PORT/?id=1" -o /dev/null -w '%{http_code}\n'
    sudo tail -20 /var/log/modsec/audit.log | grep -Ei 'id "942|id "913'

应看到：审计日志出现规则 ID（如 942100 一类注入规则）。判读：请求被 403 但审计日志为空，说明是应用或前置网关拦的，不是 WAF。

**Step 3 切阻断并验证业务不受影响**

做什么：改成 ``On``，同时把所有正常业务接口跑一遍。

::

    # SecRuleEngine On
    sudo systemctl reload nginx
    # 正常请求应 200
    curl -s -o /dev/null -w 'normal:%{http_code}\n' "http://TARGET:PORT/health"
    # 攻击请求应 403
    curl -s -o /dev/null -w 'attack:%{http_code}\n' "http://TARGET:PORT/?id=1%27%20or%201%3D1--"

应看到：``normal:200`` 与 ``attack:403``。判读：正常请求也 403，先查上限（``SecRequestBodyLimit``）与 multipart 解析，富文本与上传接口是常见误伤点。

**Step 4 写一条自建规则补业务缺口**

做什么：针对自家接口的参数做一条精确规则。

::

    # 例：只允许 id 参数为数字
    # SecRule ARGS:id "!@rx ^[0-9]{1,10}$" \
    #   "id:1000001,phase:2,deny,status:403,log,msg:'LOCAL id must be numeric'"

应看到：非数字 id 返回 403 并带自定义 ``msg``。判读：规则放在 CRS 之前会先命中，注意 ``phase`` 与顺序，避免自建规则被 CRS 的 ``SecRuleRemoveById`` 覆盖。

**Step 5 日志与误报治理**

做什么：按规则 ID 统计命中，逐条决定放行、调优、保留。

::

    # 统计命中规则 Top 10
    grep -oE 'id "[0-9]{6}"' /var/log/modsec/audit.log | sort | uniq -c | sort -rn | head -10
    # 针对确认误报放行（最小范围：只放行某接口的某参数）
    # SecRuleUpdateTargetById 942100 "!ARGS:content"

应看到：命中集中在少数规则，且业务误报逐周下降。判读：整站放行（去掉某条规则全局）是最危险的做法，必须收敛到接口与参数级。

判读与效果验证
----------------------------------------
怎么证明 WAF 真的生效，用四条证据：

- 拦得住：注入、命令注入、扫描器 UA 三类测试请求返回 403，审计日志有对应规则 ID。
- 放得通：正常业务接口、上传、富文本提交全部 200，无 403 误伤。
- 真实 IP 可还原：日志里的客户端 IP 是真实用户 IP，而不是负载均衡地址。
- 规则可追溯：每条自建规则有编号、目的、误报说明与负责人。

失败时先查三件事：``nginx -T`` 的最终生效配置是否含你的规则文件；请求是否根本没到 WAF（DNS 或安全组绕行）；``SecRuleEngine`` 是否被某个 location 覆盖。

常见绕过方向
----------------------------------------
- 编码与解析差异：URL 双重编码、Unicode、畸形 ``Content-Type`` 与超大字段，让 WAF 与应用解析出不同内容。
- 分块传输与请求走私：利用 ``Transfer-Encoding`` 与 ``Content-Length`` 的不一致，使前后端看到不同的请求边界。
- 参数污染：同名参数重复提交，WAF 取第一个、应用取最后一个。
- 白名单字段：富文本、JSON、上传接口常被配置为不检查，成为注入入口。
- 协议差异：HTTP/2 伪头部、非常规方法名写法、畸形路径与超长 URI。

日志与误报治理
----------------------------------------
- 至少记录时间、源 IP、真实 IP、域名、URL、方法、命中规则 ID、动作、响应码与请求体摘要。
- 先用观察模式跑一段时间，按规则 ID 统计命中量与业务侧的真实性，逐条决定放行、调优或保留。
- 业务白名单要收敛到接口与方法级别，避免整站放行；每次变更留痕并设置有效期。
- 与研发约定误报上报通道，把误报当作缺陷跟踪，否则运维会习惯性关规则。

与测试工作的关系
----------------------------------------
在授权测试中，WAF 相关的工作限于绕过验证：确认规则覆盖哪些攻击类型、哪些变形能穿过、拦截是否影响正常业务。测试过程要控制频率、避免破坏性 payload，发现绕过及时同步给防护侧补规则，而不是把穿过 WAF 当作终点。

常见坑
----------------------------------------
- 一上线就阻断：业务被误伤，第二天整站关掉 WAF。
- 只买规则不调优：CRS 全开加自建规则冲突，告警与 403 同时爆炸。
- 源站仍可直连：攻击者绕过 WAF 直接打源 IP，防护形同虚设。
- 不记录请求体又把 WAF 当修复：事故无法复盘是哪个 payload 触发的，虚拟补丁跑了一年而代码漏洞仍在。

练习
----------------------------------------
1. 起一套 Nginx 加 ModSecurity 加 CRS，用观察模式跑通并确认审计日志。
2. 让一条注入请求在观察模式命中、在阻断模式返回 403，记录规则 ID。
3. 写一条只允许数字参数的自建规则，验证正常与异常输入的表现。
4. 组合题：针对富文本接口设计一条既不误伤又覆盖脚本注入的规则，说明为什么不能整接口放行。

小结
----------------------------------------
原理是在 HTTP 层做解析与语义判断并阻断，判据是拦得住、放得通、真实 IP 可还原、规则可追溯，动作是先观察后阻断、把误报收敛到参数级。

参考链接
----------------------------------------
- `OWASP ModSecurity Core Rule Set <https://owasp.org/www-project-modsecurity-core-rule-set/>`_
- `ModSecurity 参考手册 <https://github.com/owasp-modsecurity/ModSecurity/wiki>`_
- `OWASP Web Security Testing Guide <https://owasp.org/www-project-web-security-testing-guide/>`_
- `MITRE ATT&CK：Impair Defenses <https://attack.mitre.org/techniques/T1562/>`_