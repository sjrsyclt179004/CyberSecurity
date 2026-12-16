PCAP 分析
========================================

PCAP 是抓包结果的落盘格式，分析工作的一半其实是文件层处理：切分、合并、过滤、导出。把文件处理对了，协议分析才有意义。

文件格式
----------------------------------------
- pcap：24 字节全局头（magic、主次版本、snaplen、linktype）加每包 16 字节记录头，头后跟原始链路层帧。
- pcapng：块结构，支持多接口、注释与纳秒精度，Wireshark 与 dumpcap 的默认格式。
- magic 决定字节序，linktype 决定链路层解析方式；linktype 读错时会解析出一堆看起来“协议错误”的垃圾。
- snaplen 决定每包截断长度，截断后载荷不完整，但协议头与指纹分析通常仍然可用。

读取与切分命令
----------------------------------------
::

    tcpdump -r in.pcap -nn -c 20
    tcpdump -r in.pcap -w out.pcap 'tcp port 443'
    tshark -r in.pcap -Y 'http.request' -T fields -e ip.src -e http.host
    tshark -r in.pcap -q -z conv,tcp
    tshark -r in.pcap -Y 'tcp.stream==12' -w one.pcap
    capinfos in.pcap
    editcap -c 100000 in.pcap part.pcap
    editcap -A "2024-01-01 00:00:00" -B "2024-01-01 01:00:00" in.pcap slice.pcap
    mergecap -w all.pcap a.pcap b.pcap

过滤器语法
----------------------------------------
- BPF 是抓取阶段的过滤器，写法如 ``tcp port 80 and host 10.0.0.5``，效率高但语法受限，写错过严会静默漏包。
- 显示过滤器只作用于已捕获数据，tshark 用 ``-Y``，Wireshark 用过滤栏，例如 ``http.request.method == "POST"``、``dns.qry.name contains "example"``。
- 两者不能混用：给 tcpdump 传显示过滤语法只会报语法错误，给 tshark ``-Y`` 传 BPF 语法则匹配不到任何包。
- 常用组合：``tcp.flags.syn==1 && tcp.flags.ack==0`` 找新建连接，``tls.handshake.extensions_server_name`` 提取 SNI。

提取文件与凭证
----------------------------------------
- 导出对象：Wireshark 的 File 菜单下 Export Objects，tshark 用 ``--export-objects http,outdir``。
- 批量取字段：``-T fields -e http.authorization``、``-e ftp.request.arg``、``-e smb2.filename``。
- 明文凭证：先按协议过滤，再对载荷做 ``strings``，注意 gzip 与分块传输会打散内容。
- 证书与指纹：``tshark -r in.pcap -Y 'tls.handshake.type==11' -T fields -e x509sat.printableString`` 可批量取证书主体。

时间线重建
----------------------------------------
- 单次交互看流：Follow TCP Stream，重点是对称的请求响应序列与错误码。
- 跨主机会话按时间排序，把 DNS 查询、TCP 握手、TLS 握手、应用请求与响应四层对齐。
- 关键指标：首次出现时间、持续时长、上下行字节比、重传与 RST 比例、异常端口。
- 还原“先解析、再连接、后外带”的链条时，DNS 时间戳往往是最早的锚点。

大流量处理技巧
----------------------------------------
- 先统计后细读：capinfos 看规模与时间范围，io,stat 找峰值区间，再决定切哪一段。
- 按流切分：先用 ``-q -z conv,tcp`` 找出大流或异常流，再用 ``tcp.stream`` 单独导出。
- 抓取阶段截断：``-s 96`` 只留头部，体积下降一个数量级，协议与指纹分析几乎不受影响。
- 环形缓冲：``tcpdump -C 100 -W 10 -w ring.pcap`` 控制磁盘占用，适合长期值守。
- 采样要谨慎：随机丢包会破坏流完整性，导致重组失败，优先按流或按时间切分而不是随机采样。

参考链接
----------------------------------------
- `tcpdump and libpcap <https://www.tcpdump.org/>`_
- `pcap-savefile manual page <https://www.tcpdump.org/manpages/pcap-savefile.5.txt>`_
- `Wireshark User's Guide <https://www.wireshark.org/docs/>`_
