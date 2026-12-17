物联网协议与固件
========================================

本节导学
----------------------------------------

这一节要解决两个问题：这个设备在说什么，以及这个设备的镜像里藏了什么。学完你要能对 MQTT、CoAP、Modbus、BLE 分别跑通一次最小交互，能用一个固件文件走到文件系统层并检索出至少一处凭据。前置是 ``basic/os`` 里的文件系统基础与 ``network/basic`` 里的端口概念。工作位置上，这一节是物联网评估的第一天：不知道协议就无法构造请求，不知道固件就无法解释为什么设备有个没文档的接口。

原理
----------------------------------------

物联网协议的共同取舍是"用最小的开销完成通信"。受限设备的内存以 KB 计，处理器主频以百兆计，于是协议被压到极简：报文头短、没有握手、常常没有认证。Modbus 的设计目标是"一根串口线上接几十个从站，主站轮询"，它连"你是谁"这个问题都不问，只认从站地址。

类比：IT 协议像公司前台，进门要登记、要刷卡、要确认预约；物联网协议像车间里的对讲机，按下就喊，谁在频道里谁就听得见。安全边界因此在物理侧而不在协议里。

因果链也很清楚：成本压力导致没有安全启动与固件签名，于是升级包可以被替换；生产便利导致出厂口令与调试接口被保留，于是同型号设备共用一组口令；通信带宽受限导致不做 TLS，于是控制指令与状态上报都是明文。固件分析之所以有效，正是因为上面这些决策都被固化在镜像里了。

分类与判断
----------------------------------------

按是否有认证分两类，判据是有没有办法表达"我是谁"：

- 有身份概念：MQTT（用户名口令或客户端证书）、BLE（配对与绑定）、LoRaWAN（AppKey 入网）。
- 无身份概念：Modbus、CoAP 的多数部署、大量私有 TCP 协议。这类目标的判据是"连上即可读写"。

按传输层分两类，判据是看抓包里有没有握手：

- TCP 承载：MQTT（1883/8883）、Modbus TCP（502），连接建立后是长连接或轮询。
- UDP 承载：CoAP（5683）、大多数传感器上报，无连接，容易伪造源地址。

按固件封装分三类，判据是 binwalk 的输出：

- 带标准文件系统：SquashFS、Cramfs、JFFS2，解包后目录结构完整。
- 带闪存卷：UBI/UBIFS，需要专门的提取工具再解卷。
- 加密或私有封装：binwalk 只看到一个整体块，需要先找解密逻辑或从设备内存取。

前置知识速查
----------------------------------------

- 端口与服务：``nmap -sV -p PORT TARGET_IP`` 能给出版本猜测，物联网设备常把管理面放在 80/8080/23/22。
- 发布订阅模型：主题是斜杠分隔的层级，``+`` 匹配一层，``#`` 匹配多层，越权常出在通配符订阅。
- 寄存器概念：Modbus 的保持寄存器是 16 位，地址偏移有 0 基与 1 基两种习惯，读出来的值要按设备文档解释。
- 文件系统识别：``file ROOTFS_IMAGE`` 与 ``binwalk ROOTFS_IMAGE`` 能直接说出类型。
- 字符串检索：``strings -n 6 BINARY`` 丢掉短串，能显著降低噪声。

环境准备
----------------------------------------

- 一台 Linux 主机，装上 ``mosquitto`` 与 ``mosquitto-clients``、``libcoap`` 的 ``coap-client``、``pymodbus``、``bluez``。
- 一台树莓派或开发板当被测试设备；没有硬件时用仿真器顶上。
- 固件样本：优先用 OpenWrt 或厂商官网公开的升级包，避免来源不明的镜像。
- 工具：``binwalk``、``unsquashfs``、``ubireader``、``qemu-user``、``firmwalker`` 之类的检索脚本。
- 一份检索词表 ``KEYWORD_LIST``，包含 passwd、secret、token、key、admin 等常见词根。

分步实操
----------------------------------------

Step 1：跑通 MQTT 的最小交互。先订阅，再发布，确认主题层级与载荷。

::

    mosquitto_sub -h BROKER_HOST -p 1883 -t 'TOPIC/#' -v
    mosquitto_pub -h BROKER_HOST -p 1883 -t 'TOPIC/dev1/status' -m 'online' -q 1

应看到：订阅端打印 ``TOPIC/dev1/status online``，``-v`` 让主题与载荷一起显示。判读：能收到就说明 broker 允许匿名或凭据有效；如果 ``TOPIC/#`` 能收到别的设备的主题，说明没有按租户做 ACL，这是最常见的越权点。

Step 2：跑通 CoAP 的最小交互。CoAP 是 UDP 上的请求响应模型，注意它是无连接的。

::

    coap-client -m get coap://TARGET_IP:5683/RESOURCE
    coap-client -m get coap://TARGET_IP:5683/.well-known/core

应看到：第一条返回资源内容，第二条返回资源发现列表，格式类似 ``</sensors/temp>;rt="temperature"``。判读：``/.well-known/core`` 能列出来，等于拿到了一份接口清单，接着逐个试 GET 与 PUT。

Step 3：跑通 Modbus 的只读采集。只读功能码是 3 与 4，绝不碰写功能码。

::

    python3 -c "from pymodbus.client import ModbusTcpClient as C; \
    c=C('TARGET_IP', port=PORT); r=c.read_holding_registers(0, count=10, slave=UNIT_ID); \
    print(r.registers)"

应看到：打印出十个 16 位整数，例如 ``[0, 0, 1234, 0, ...]``。判读：能读出来就说明没有访问控制；值的含义要结合设备手册，不要凭猜测下结论。

Step 4：枚举并读写一个 BLE 特征值。先用扫描确认地址，再连上去列服务。

::

    bluetoothctl
    # 在交互界面里
    scan on
    connect BLE_MAC
    list-attributes

应看到：列出 ``Service`` 与 ``Characteristic`` 的 UUID 与句柄，可读的会标 ``read``，可写的标 ``write``。判读：带 ``write`` 的特征值就是控制通道，接着用句柄写一个值并回读确认：

::

    gatttool -b BLE_MAC --char-write-req -a HANDLE -n 0100
    gatttool -b BLE_MAC --char-read -a HANDLE

应看到：写入成功后回读的值变成 ``01 00``。判读：如果未配对就能写，说明该特征值没设加密权限，任何人靠近即可控制。

Step 5：用 binwalk 逐层拆固件。先看不拆，再拆一层，再递归。

::

    file FIRMWARE
    binwalk FIRMWARE
    binwalk -e FIRMWARE

应看到：第一条给出封装类型，第二条列出镜像内部各段的偏移与类型（常见 ``Squashfs filesystem``、``uImage``、``gzip compressed data``），``-e`` 之后生成 ``_FIRMWARE.extracted/`` 目录。判读：偏移量要记下来，后面手工 ``dd`` 取段时会用到；提取失败多半是签名不认识，加 ``-M`` 做递归扫描。

Step 6：解开文件系统。认出类型后对症下药。

::

    unsquashfs ROOTFS_IMAGE
    file ROOTFS_IMAGE
    ubireader_extract_images UBI_IMAGE

应看到：``unsquashfs`` 输出解压统计并生成 ``squashfs-root/``，里面有 ``etc/``、``bin/``、``www/``、``lib/``。判读：能看到完整目录就说明拿到了真正的根文件系统；只有一层壳说明还有一层压缩，回到 Step 5 对解出来的块再跑一次 binwalk。

Step 7：检索硬编码凭据。这是固件分析里投入产出比最高的一步，按四个位置依次查。

::

    # 1. 配置与启动脚本
    grep -rIn -iE "passwd|password|secret|token|api_key" SQUASHFS_ROOT/etc
    # 2. 二进制里的字符串
    strings -n 6 SQUASHFS_ROOT/usr/sbin/HTTPD | grep -iE "admin|passwd|key"
    # 3. Web 目录里的认证逻辑
    grep -rIn -iE "login|auth" SQUASHFS_ROOT/www | head -50
    # 4. 证书与私钥
    find SQUASHFS_ROOT -name "*.pem" -o -name "*.key" -o -name "*.crt"

应看到：命中行的文件名、行号与上下文，例如 ``etc/config/system`` 里的一行口令，或 ``www/cgi-bin/login.cgi`` 里的比较逻辑。判读：命中不等于可用，要回到设备上验证一次；同时看凭据是"默认口令"还是"每台唯一"，前者影响全部同型号设备。

Step 8：在本地把服务跑起来验证。能跑起来，结论才算闭环。

::

    file SQUASHFS_ROOT/usr/sbin/HTTPD
    qemu-mipsel -L SQUASHFS_ROOT SQUASHFS_ROOT/usr/sbin/HTTPD
    # 或直接 chroot 进 rootfs 起服务

应看到：进程启动并监听端口，或者报缺库。判读：报缺库就用 ``-L`` 指定 rootfs 做动态链接；能起来就用浏览器或 curl 访问，验证 Step 7 找到的凭据。

验证与判读
----------------------------------------

成功的标志是三条：协议侧能稳定拿到一次响应，且能说明请求与响应的字段含义；固件侧解到了文件系统层，能看到完整的目录结构；凭据侧至少有一处命中，并且在设备或仿真环境里验证可用。

失败时先查三件事：一是网络可达性，UDP 协议尤其容易被中间设备丢掉；二是封装层次，固件常常是"镜像套镜像"，只解一层不够；三是凭据是否被加密或混淆，加密配置需要先找到解密函数，硬猜没有意义。

常见坑
----------------------------------------

- 现象：``binwalk -e`` 什么都没解出来。原因：镜像带签名或使用了非标准封装，需要先手工 ``dd`` 取段再分析。
- 现象：解出的 rootfs 目录不全，只有几个文件。原因：只解了外层，或者 SquashFS 用了较新的压缩算法，工具版本太旧。
- 现象：``grep`` 搜不到任何口令。原因：配置被加密、被压缩，或凭据只存在于 NVRAM 与启动参数里。
- 现象：MQTT 订阅收不到任何消息。原因：broker 关了匿名接入，或者主题前缀写错，``TOPIC`` 与实际层级不一致。
- 现象：Modbus 读寄存器超时。原因：从站地址 ``UNIT_ID`` 不对，或设备只允许特定源地址访问。
- 现象：BLE 连上但列不出特征值。原因：设备要求先配对绑定，或者需要先写 CCCD 打开通知。

练习
----------------------------------------

1. 在自建 broker 上开两个主题层级，用通配符订阅，验证 ACL 是否真的按租户隔离。
2. 对一个公开固件跑完 Step 5 到 Step 7，输出一张"凭据命中表"，包含路径、类型、是否每台唯一。
3. 用 qemu 把 Step 7 里的 Web 服务跑起来，用找到的口令登录一次。
4. 用 ``coap-client`` 对一个仿真 CoAP 服务做资源发现，列出全部可读资源。
5. 综合题：给一个只有串口、没有网络接口的设备，写出你获取其固件的两条路径与各自的取证注意事项。

小结
----------------------------------------

原理上，物联网协议用"省略认证"换低成本，固件用"省略签名"换生产效率，两者共同把风险推到物理侧。判据上，看协议有没有身份概念、看固件能不能解到文件系统。动作上，先跑通最小交互，再逐层拆镜像，最后回到设备验证。

参考链接
----------------------------------------

- `OWASP 物联网项目 <https://owasp.org/www-project-internet-of-things/>`_
- `binwalk 项目 <https://github.com/ReFirmLabs/binwalk>`_
- `MQTT 官方站点 <https://mqtt.org/>`_
- `pymodbus 文档 <https://pymodbus.readthedocs.io/>`_
