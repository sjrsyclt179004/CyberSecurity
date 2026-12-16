Wireshark 使用
========================================

抓包准备
----------------------------------------
- 选择网卡时注意混杂模式与权限，Windows 上安装 Npcap 才能抓到本机流量
- 抓包过滤器（BPF）在抓取阶段生效，减少无关数据量
- 显示过滤器在分析阶段生效，可随时修改，两者不要混用
- 长时间抓包建议用环形缓冲（多个文件轮转），避免占满磁盘

常用显示过滤器
----------------------------------------
- ``ip.addr == 10.0.0.5``：按地址过滤，``ip.src`` / ``ip.dst`` 更精确
- ``tcp.port == 8080``、``udp.port == 53``：按端口过滤
- ``http.request.method == "POST"``：只看 POST 请求
- ``http contains "admin"``：按内容匹配，适合快速定位关键字
- ``tcp.flags.syn == 1 && tcp.flags.ack == 0``：找新建连接
- ``tls.handshake.extensions_server_name``：按 SNI 过滤 HTTPS 目标
- 组合用 ``&&``、``||``、``!``，括号控制优先级

常用分析功能
----------------------------------------
- 追踪流（Follow TCP/HTTP Stream）：还原一次会话的完整内容，看请求与响应的对应关系
- 统计 → 会话 / 端点：按流量大小与包数排序，快速发现异常主机
- 统计 → 协议分层：确认是否存在异常协议或非预期端口
- 统计 → HTTP → 请求：列出全部请求，适合梳理接口清单
- 导出对象（Export Objects）：从 HTTP/SMB 流量中导出文件，用于样本与证据提取
- 专家信息（Expert Information）：汇总重传、乱序、校验错误，判断链路质量

TLS 解密配置
----------------------------------------
- 前提是能拿到会话密钥，否则无法解密
- 浏览器场景：设置 ``SSLKEYLOGFILE`` 环境变量，让浏览器导出密钥
- Wireshark 中在 TLS 协议首选项里指定该密钥日志文件
- 服务端场景：可用私钥解密 RSA 密钥交换的会话，现代 TLS 1.3 与 ECDHE 不适用
- 中间人代理（如 mitmproxy）思路是让客户端信任代理证书，由代理侧导出明文

命令行 tshark
----------------------------------------

::

    tshark -D
    tshark -i eth0 -f "tcp port 80" -w capture.pcapng
    tshark -r capture.pcapng -Y "http.request" -T fields -e http.host -e http.request.uri
    tshark -r capture.pcapng -q -z conv,tcp
    tshark -r capture.pcapng --export-objects http,./exported

- ``-Y`` 是显示过滤器，``-f`` 是抓包过滤器
- ``-T fields -e`` 适合把结果导出成表格做统计
- ``-z`` 系列提供统计输出，便于快速摸底

常见问题
----------------------------------------
- 抓不到包：网卡选错、流量走了 VPN 或本地回环
- 看到大量重传：可能是抓包点位置导致的误判，不一定是网络问题
- HTTPS 只看到加密数据：缺少密钥日志或使用了密钥固定
- 文件过大打不开：先用 ``editcap`` 切分或按过滤条件裁剪再分析

参考链接
----------------------------------------
- `Wireshark User's Guide <https://www.wireshark.org/docs/wsug_html_chunked/>`_
- `Wireshark Display Filters <https://www.wireshark.org/docs/man-pages/wireshark-filter.html>`_
- `tshark Manual <https://www.wireshark.org/docs/man-pages/tshark.html>`_
