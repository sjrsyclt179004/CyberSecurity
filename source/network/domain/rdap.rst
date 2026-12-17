RDAP 查询速查
========================================

什么时候查这一页
----------------------------------------
当你要脚本化查询域名、IP 或自治系统的注册信息时查这一页。RDAP（Registration Data Access Protocol）协议是 Whois 协议的后继，和 Whois 协议类似，RDAP 协议提供了域名、自治系统、IP 地址的信息查询；区别是它跑在 HTTP 上、返回 JSON、有统一的错误码与访问控制。本节导学的目标是让你两条 curl 就能拿到结构化数据，而不是解析 whois 的自由文本。

三种查询对象
----------------------------------------
- 域名：``/domain/example.com``，返回注册商、状态、事件（注册、到期、最后变更）、名称服务器与联系人。
- IP 地址：``/ip/192.0.2.1``，返回所属网段、分配机构、滥用联系方式。
- 自治系统：``/autnum/64496``，返回 AS 号、名称、所属机构。

判据是路径前缀：``domain``、``ip``、``autnum`` 三段固定，其余都是对象标识符。

怎么找到正确的服务端
----------------------------------------
RDAP 用 bootstrap 机制自动发现：先查 IANA 的引导文件，按 TLD 或地址段找到对应 RDRS 服务地址，再发查询。两种做法：

::

    # 交给客户端自动 bootstrap
    whois -h rdap.org example.com

    # 手动两步：先查引导文件，再请求
    curl -sS 'https://data.iana.org/rdap/dns.json' | head -40
    curl -sS 'https://rdap.example.com/domain/example.com'

应看到：引导文件是一个 JSON，``services`` 数组里每项是"TLD 列表加服务地址列表"；第二条返回带 ``handle``、``status``、``events``、``nameservers`` 的 JSON。判读要点：引导文件里的地址可能有多条（负载均衡），任选一条即可；ccTLD 常只提供网页查询，此时 ``whois`` 是唯一路径。

一次完整查询
----------------------------------------
::

    curl -sS -H 'Accept: application/rdap+json' \
      'https://rdap.example.com/domain/example.com' | jq '{handle, status, events, nameservers}'
    curl -sS 'https://rdap.example.com/ip/192.0.2.1' | jq '.name, .startAddress, .endAddress, .remarks'

应看到：域名对象里有 ``status`` 数组（例如 ``client transfer prohibited``）、``events`` 里三个时间点、``nameservers`` 里是 NS 名字；IP 对象里有起止地址与备注。判读要点：``status`` 里的 ``prohibited`` 系列表示该域被锁，转移或删除都会被拒——接管评估要先看这一项。

判读要点
----------------------------------------
- 时间字段：``registration``、``expiration``、``last changed`` 三个事件是取证的锚点，过期临近的域是接管高风险。
- 状态字段：``clientHold``、``serverHold`` 表示解析已被停止；``pendingDelete`` 表示即将释放。
- 名称服务器：与 ``dig NS`` 的结果比对，不一致说明注册数据与区数据脱节。
- 访问控制：RDAP 允许按身份隐藏联系人字段，返回里没有邮箱不代表不存在，只代表被脱敏。
- 错误码：404 表示对象不存在，403 表示被策略拒绝，429 表示限速——三者含义完全不同，别混为一个"查不到"。

环境准备
----------------------------------------
::

    sudo apt install -y jq whois curl

应看到：``whois --version`` 与 ``jq --version`` 均可执行。判读要点：老版本 whois 不带 RDAP 支持，需要 ``-h rdap.org`` 显式指定；新版本会自动优先 RDAP。

常见坑
----------------------------------------
- 直接拼 ``https://rdap.example.com`` 当服务地址：真实地址来自 bootstrap，不是拼出来的。
- 把空字段当"没有注册人"：多数注册数据已按政策脱敏。
- 用 whois 的文本解析脚本处理 RDAP 输出：格式完全不同，要按 JSON 键取值。
- 忽略限速：批量查询需要加间隔，否则 429 会被当成"域不存在"。
- 认为 RDAP 覆盖全部 TLD：部分 ccTLD 仍只有网页或 whois。

练习
----------------------------------------
1. 取一次引导文件，找出 ``com`` 与 ``jp`` 各自的服务地址。
2. 查一个域名的三个时间字段，判断它离到期还有多久。
3. 用 ``jq`` 取出 ``nameservers`` 列表，与 ``dig NS`` 的结果比对。
4. 故意查一个不存在的域，记录状态码并说明它代表什么。
5. 组合题：写三行命令，输入一个域名输出"注册商、到期时间、名称服务器"三列。

参考链接
----------------------------------------
- `RFC 9082 Registration Data Access Protocol (RDAP) Query Format <https://www.rfc-editor.org/rfc/rfc9082>`_
- `RFC 9083 JSON Responses for the Registration Data Access Protocol (RDAP) <https://www.rfc-editor.org/rfc/rfc9083>`_
- `ICANN RDAP <https://www.icann.org/rdap>`_