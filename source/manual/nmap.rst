Nmap 使用
========================================

主机发现
----------------------------------------
- ``-sn``：只做存活探测，不发端口扫描，适合快速摸清网段
- ``-Pn``：跳过发现直接扫端口，目标禁 ping 时常用
- ARP 扫描在同网段最可靠，跨网段则依赖 ICMP 与 TCP 探测
- 常见组合：先用 ``-sn`` 得到存活列表，再对列表做端口扫描

端口扫描类型
----------------------------------------
- ``-sS``：SYN 半开扫描，快且相对隐蔽，需要权限
- ``-sT``：全连接扫描，无需特权，日志中会留下完整连接
- ``-sU``：UDP 扫描，慢，重点看 DNS、SNMP、NTP
- ``-p``：指定端口，``-p-`` 全端口，``--top-ports`` 常用端口集
- ``-sV``：版本识别，``-O`` 操作系统识别，``--script`` 脚本探测

服务与版本识别
----------------------------------------

::

    nmap -sV -p TARGET_PORTS TARGET
    nmap -sV --version-intensity 9 -p 80,443,8080 TARGET

- 版本识别靠指纹匹配，结果有误差，需结合 banner 与页面确认
- 遇到过滤或代理时，版本识别可能退化为 ``tcpwrapped``
- 对 Web 端口再用 httpx 或浏览器确认中间件与框架

NSE 脚本
----------------------------------------
- 分类：``auth``、``default``、``discovery``、``safe``、``vuln``、``intrusive``
- 常用：``--script=http-title``、``http-headers``、``ssl-cert``、``smb-os-discovery``
- 漏洞类脚本会主动发包，可能造成影响，务必在授权范围内使用
- 脚本参数通过 ``--script-args`` 传入，例如指定路径或凭据

输出格式
----------------------------------------
- ``-oN`` 普通文本、``-oX`` XML、``-oG`` grepable、``-oA`` 三种同时输出
- XML 便于后续脚本处理，长期项目建议始终用 ``-oA``
- 报告中附命令原文与输出，保证结果可复现

速率与隐蔽性
----------------------------------------
- ``-T0`` 到 ``-T5`` 是时序模板，生产环境建议 ``-T2`` 到 ``-T3``
- ``--min-rate`` / ``--max-rate`` 精确控制发包速率
- ``--max-retries`` 减少重试可降低噪音，但可能漏报
- 分片、诱饵、随机化等手法在受控演练中使用，普通测试不必刻意隐蔽
- 权衡原则：先保证目标稳定，再考虑速度；扫描过猛导致服务异常是最常见的失误

典型组合
----------------------------------------

::

    nmap -sn 192.168.1.0/24 -oA alive
    nmap -sS -sV -p- --min-rate 1000 -oA full TARGET
    nmap -sU --top-ports 50 TARGET
    nmap -p 80,443,8080 --script http-title,http-headers TARGET
    nmap -sV -p TARGET_PORTS --script vuln TARGET

- 先用轻量探测确认存活与开放端口，再对开放端口做深度识别
- 全端口扫描耗时长，可先 ``--top-ports 1000`` 再补扫

参考链接
----------------------------------------
- `Nmap Reference Guide <https://nmap.org/book/man.html>`_
- `Nmap NSE Documentation <https://nmap.org/nsedoc/>`_
- `Nmap <https://nmap.org/>`_
