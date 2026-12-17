PCAP 分析：文件层到结论
========================================

本节导学
----------------------------------------
学完本节，你能判断一个抓包文件为什么"解析出来全是协议错误"，能用 editcap 加 mergecap 把大文件切成可分析的小段，能按流导出并用字段提取把一次会话还原成时间线。前置是 traffic 的抓包位置与 tcp 的连接概念。真实工作中这一页决定你面对一个几个 G 的文件时，是先有结论还是先崩溃。

能做什么
----------------------------------------
PCAP 是抓包结果的落盘格式，分析工作的一半其实是文件层处理：切分、合并、过滤、导出。把文件处理对了，协议分析才有意义。三种常见格式的差别：

- pcap：24 字节全局头（magic、主次版本、snaplen、linktype）加每包 16 字节记录头，头后跟原始链路层帧。
- pcapng：块结构，支持多接口、注释与纳秒精度，是 Wireshark 与 dumpcap 的默认格式。
- magic 决定字节序，linktype 决定链路层解析方式；linktype 读错时会解析出一堆看起来"协议错误"的垃圾。
- snaplen 决定每包截断长度，截断后载荷不完整，但协议头与指纹分析通常仍然可用。

环境准备
----------------------------------------
一条命令装齐工具，再准备一份样本文件（自己抓或从官方样本集取）：

::

    sudo apt install -y tcpdump tshark wireshark-common
    tshark -G fields | wc -l
    capinfos CAP_FILE

应看到：``tshark -G fields`` 输出数万行字段定义（说明解析器完整）；``capinfos`` 打印 ``File type``、``Encapsulation type``、``Number of packets``、``Capture duration``。

分步实操
----------------------------------------
第一步：先看文件，不急着看包
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：确认格式、链路类型、时间范围与是否被截断。

::

    capinfos CAP_FILE
    tshark -r CAP_FILE -c 3 -V | head -40

应看到：``Encapsulation type: Ethernet`` 说明 linktype 正确；``Packet size limit`` 小于 1500 说明抓包时用了 ``-s`` 截断；前三个包的 ``-V`` 展开里有 Ethernet II、IP、TCP 三层。判读要点：linktype 显示为 ``Linux cooked`` 或 ``Raw IP`` 时，用 ``-y`` 或重新确认抓包接口，否则后面所有字段名都对不上。

第二步：按需切分，别一次读全
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把大文件拆成"能一条命令读完"的粒度。

::

    tshark -r CAP_FILE -q -z io,stat,60
    editcap -A "2024-01-01 00:00:00" -B "2024-01-01 01:00:00" CAP_FILE slice.pcap
    editcap -c 100000 CAP_FILE part.pcap
    mergecap -w all.pcap part.pcap slice.pcap

应看到：``io,stat,60`` 按 60 秒一列打印帧数与字节数，峰值区间一眼可见；``editcap -c`` 生成 ``part_00000.pcap`` 这类分片；``mergecap`` 合并后 ``capinfos`` 的包数等于两者之和。判读要点：先定位峰值区间再切时间窗，比随机抽样可靠得多。

第三步：把 BPF 与显示过滤器用对
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：一个在抓取阶段生效，一个只作用于已抓到的数据，写错就静默漏包。

::

    tcpdump -r CAP_FILE -nn -c 20 'tcp port 443 and host TARGET_IP'
    tshark -r CAP_FILE -Y 'http.request.method == "POST"'
    tshark -r CAP_FILE -Y 'tcp.flags.syn == 1 and tcp.flags.ack == 0' -T fields -e ip.src -e ip.dst -e tcp.dstport | sort | uniq -c | sort -rn | head

应看到：第一条只打印命中 BPF 的前 20 个包；第二条列出所有 POST 请求；第三条给出"谁在扫哪些端口"的统计。判读要点：把显示过滤语法传给 tcpdump 会直接报错，把 BPF 传给 ``-Y`` 则匹配不到任何包——两者报错方式完全不同，别混。

第四步：按流导出与字段提取
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把一条会话单独拿出来，按字段拼出时间线。

::

    tshark -r CAP_FILE -q -z conv,tcp
    tshark -r CAP_FILE -Y 'tcp.stream == 12' -w one.pcap
    tshark -r CAP_FILE -Y 'http.request' -T fields -e frame.time -e ip.src -e http.host -e http.request.uri -e http.user_agent

应看到：``conv,tcp`` 给出每条流的包数与字节数；``one.pcap`` 只含那一条流；字段表按时间排好，可直接粘进报告。判读要点：``tcp.stream`` 编号只在本文件内有效，换文件要重新取。

第五步：导出对象与凭证
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：把文件、证书、认证头一次性拿出来。

::

    mkdir -p outdir
    tshark -r CAP_FILE --export-objects http,outdir
    tshark -r CAP_FILE -Y 'http.authorization or ftp.request.arg or smb2.filename' -T fields -e http.authorization -e ftp.request.arg -e smb2.filename
    tshark -r CAP_FILE -Y 'tls.handshake.type == 11' -T fields -e x509sat.printableString | sort -u

应看到：``outdir`` 里出现还原的文件（保留原始文件名）；``http.authorization`` 列有 ``Basic ...`` 或 ``NTLM ...``；最后一条列出证书里的主体名。判读要点：明文凭证先按协议过滤再 ``strings``，注意 gzip 与分块传输会把内容打散。

第六步：大流量下的取舍
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用参数换体积，而不是无脑全量。

::

    tcpdump -i INTERFACE -s 96 -C 100 -W 10 -w ring.pcap 'tcp port 443'
    tshark -r CAP_FILE -Y 'tcp.analysis.retransmission' -T fields -e ip.src | wc -l

应看到：``ring.pcap`` 按 100MB 轮转、只保留 10 个文件；重传计数能直接量出链路质量。判读要点：``-s 96`` 只留头部，体积降一个数量级，协议与指纹分析几乎不受影响；随机采样会破坏流完整性，优先按流或按时间切。

验证与判读
----------------------------------------
成功判据：你能对任意一个抓包文件说出它的格式、时间范围、峰值区间，并能在一条命令内取出想看的那条流。失败时先查三件事：

1. linktype 是否与实际链路一致。
2. 过滤器是 BPF 还是显示过滤器，用错了不会报错只会漏。
3. 文件是否被 ``-s`` 截断到关键字段之外。

常见坑
----------------------------------------
- 直接 ``-V`` 打开几 G 的文件：先 ``capinfos`` 和 ``io,stat`` 定位再细读。
- 把显示过滤器当 BPF：``tcpdump 'http.request'`` 必然失败。
- 用随机采样压缩数据：流被切断，重组与统计全失效。
- 忽略 ``tcp.stream`` 的作用域：编号只在单个文件内唯一。
- 导出对象覆盖同名文件：先分目录，再按需改名。

练习
----------------------------------------
1. 用 ``capinfos`` 与 ``-V`` 判断一个样本的 linktype 与是否被截断。
2. 用 ``io,stat,60`` 找出流量峰值的那一分钟，切出该时间窗并说明包数变化。
3. 取一条流的 ``tcp.stream`` 编号，导出后重放一次 ``conv,tcp`` 对比字节数。
4. 用字段提取列出一个 HTTP 会话的完整时间线（时间、源、Host、URI、状态码）。
5. 组合题：给你一个 8GB 的抓包，要求在不读全文件的前提下找出"某内网主机向外部单一地址持续上传"，写出四步命令与每步的判据。

小结
----------------------------------------
PCAP 分析先做文件层再做协议层：格式与 linktype 决定能不能解析，切分与过滤决定读不读得完。判据是时间窗、流编号与字段表，动作是先统计再细读。

参考链接
----------------------------------------
- `tcpdump and libpcap <https://www.tcpdump.org/>`_
- `pcap-savefile manual page <https://www.tcpdump.org/manpages/pcap-savefile.5.txt>`_
- `Wireshark User's Guide <https://www.wireshark.org/docs/>`_
- `Wireshark display filter reference <https://www.wireshark.org/docs/dfref/>`_