无线抓包与破解
========================================

本节导学
----------------------------------------

这一节只做一件事：把"空气里的帧"变成"手里的一个文件"，再从那个文件里得出一个确定的结论。学完你要能独立跑完 切监听模式 → 扫描 → 锁定 → 抓握手 → 离线验证 这条链路，并且知道每一步失败时该看哪个现象。前置是 ``wireless/wifi`` 里的帧与握手，工具侧的抓包基础见 ``network/sniffing``。工作位置上，这是无线评估里唯一必须动手、也最容易被现场条件卡住的一段。

原理
----------------------------------------

普通网卡在硬件层就把"不是发给我"的帧丢掉了，驱动只看目的 MAC 是否匹配自己，其余全部丢弃。监听模式做的是把这道过滤关掉：网卡进入混杂状态，把同信道里所有能解调的 802.11 帧原样交给系统，包括管理帧与别人的数据帧。

类比一下：正常上网像坐在工位上只接自己的分机，监听模式像把话机换成一台能监听整条线路的录音机——仍然只能录到这条线（这个信道）上的通话，跨了信道就录不到。

因果链是关键：口令验证不需要跟 AP 交互，是因为 PMK 只由口令和 SSID 决定，PTK 只由 PMK 和握手里的随机数决定。抓包的作用仅仅是"把随机数带回来"，所以验证可以完全离线、无限次重试。这也解释了两件事：为什么抓包质量比算力更影响结果，以及为什么 WPA3 的 SAE 让这条路走不通。

分类与判断
----------------------------------------

按采集目标分三类，判据是"手里有没有可验证的材料"：

- 完整握手：拿到带 MIC 的 EAPOL，可离线字典验证。判据是 Wireshark 里 ``eapol`` 过滤出四条且第二条 ``Key MIC`` 为 1。
- PMKID：不需要客户端，直接向 AP 索取，可离线验证。判据是 ``hcxpcapngtool`` 输出里出现 PMKID 行。
- 仅侦察：只有 Beacon 与 Probe，只能得出加密类型与厂商，不能验证口令。判据是文件里没有 EAPOL。

按触发方式分两类：被动等待（客户端自然重连、漫游、休眠唤醒）与主动触发（伪造去认证帧迫使重连）。前者的优点是安静，缺点是慢；后者快，但会在现场留下明显的管理帧痕迹。

按结果用途分两类：验证口令强度（需要字典与算力）与证明配置缺陷（只需要证明能抓到握手这一事实）。报告里要把这两件事分开写。

前置知识速查
----------------------------------------

- 看网卡能力：``iw list | grep -A 8 "Supported interface modes"``，必须出现 monitor。
- 看接口名：``iw dev`` 给出 ``phy`` 与接口名的对应关系，注入测试要看同一 ``phy``。
- 读扫描表：``airodump-ng`` 的 ``BSSID``、``CH``、``ENC``、``ESSID`` 四列是后续所有命令的输入。
- 认文件命名：``-w CAP_PREFIX`` 会生成 ``CAP_PREFIX-01.cap``、``-01.csv``、``-01.kismet.netxml``。
- 会看握手计数：``aircrack-ng CAP_FILE`` 输出的 ``(N handshake)`` 就是可用材料数量。

环境准备
----------------------------------------

- 一块支持监听与注入的 USB 网卡，芯片以 Atheros、Ralink、MediaTek 的常见型号为主，购买前先查驱动支持。
- Linux 环境（虚拟机即可），把 USB 网卡直通进去，避免动宿主系统的网络配置。
- 工具集：``aircrack-ng`` 套件、``hcxtools``（含 ``hcxdumptool`` 与 ``hcxpcapngtool``）、``hashcat``、``wireshark``。
- 一个自己搭的 AP（hostapd）与一台客户端，用于把整条链路先跑通，再去面对真实环境。
- 一个字典文件 ``WORDLIST``，先用小样本验证流程，再考虑大规模。

分步实操
----------------------------------------

Step 1：切到监听模式。先结束会抢占网卡的进程，再切模式，切完立刻确认。

::

    sudo airmon-ng check kill
    sudo airmon-ng start INTERFACE
    iw dev

应看到：``airmon-ng`` 输出里出现新接口，名字常带 ``mon`` 后缀，例如 ``INTERFACE_MON``。判读：``iw dev`` 里该接口的 ``type`` 必须是 ``monitor``；如果还是 ``managed``，说明有进程把它抢回去了，重复一次 ``check kill``。

手工方式等价于下面三步，适合 ``airmon-ng`` 行为不符合预期时使用：

::

    sudo ip link set INTERFACE down
    sudo iw dev INTERFACE set type monitor
    sudo ip link set INTERFACE up

Step 2：扫描周边，建立目标清单。不要一上来就锁信道，先看清全貌。

::

    sudo airodump-ng INTERFACE_MON

应看到：上方表按 BSSID 列出 AP，下方表列出已发现的客户端及其关联的 BSSID。判读：把目标的 ``BSSID``、``CH``、``ENC`` 记下来；``ENC`` 是 ``WPA2`` 且 ``AUTH`` 是 ``PSK`` 才值得继续，``SAE`` 直接换目标。

Step 3：锁定目标与信道，边抓边落盘。这一步开始，所有动作都要能复现。

::

    sudo airodump-ng -c CHANNEL --bssid BSSID -w CAP_PREFIX INTERFACE_MON

应看到：窗口顶部出现 ``CH CHANNEL``、``BSSID`` 与 ``ENC``，下方开始出现该 AP 的客户端列表。判读：文件已经在写，``CAP_PREFIX-01.cap`` 会持续增长；此时不要关窗口，关掉会中断采集。

Step 4：制造一次重连。客户端长期在线时，被动等握手可能等很久，主动触发一次最快。

::

    sudo aireplay-ng --deauth 5 -a BSSID -c CLIENT_MAC INTERFACE_MON

应看到：终端被踢下线后很快重新认证并握手，``airodump-ng`` 顶部出现 ``WPA handshake: BSSID``。判读：``-c`` 指定单个客户端，次数给 3 到 5 次即可；次数过多会长时间打断业务，也会让现场明显异常。

Step 5：确认材料是否够用。抓包结束后先验证，再谈破解。

::

    aircrack-ng CAP_FILE
    tshark -r CAP_FILE -Y eapol 2>/dev/null | head

应看到：``aircrack-ng`` 输出 ``(1 handshake)`` 之类的计数；``tshark`` 列出 EAPOL 帧，方向交替出现。判读：计数为 0 就先回 Step 3，不要急着换工具。

Step 6：离线验证，路线一用 aircrack-ng。适合中小字典与快速结论。

::

    aircrack-ng -w WORDLIST -b BSSID CAP_FILE

应看到：逐条试算的进度，命中时打印 ``KEY FOUND! [ ... ]``。判读：跑完没命中不代表目标安全，只代表这份字典里没有；报告要写清字典来源与规模。

Step 7：离线验证，路线二用 hashcat 走 GPU。适合大字典与多份抓包合并。

::

    hcxpcapngtool -o HASH_FILE CAP_FILE
    hashcat -m 22000 HASH_FILE WORDLIST

应看到：``hcxpcapngtool`` 打印转换出的握手与 PMKID 条数，``hashcat`` 显示速度与预计耗时，命中时给出 ``Status: Cracked`` 与明文。判读：转换条数为 0 说明抓包不合格；速度以 H/s 计，GPU 通常比 CPU 高两个数量级。

Step 8：PMKID 路线，不需要客户端在线。先用 ``hcxdumptool`` 被动收集，再转哈希。

::

    sudo hcxdumptool -i INTERFACE -o CAP_FILE --enable_status=1
    hcxpcapngtool -o HASH_FILE CAP_FILE
    hashcat -m 22000 HASH_FILE WORDLIST

应看到：``hcxdumptool`` 状态行里出现 ``PMKID`` 与目标 BSSID；转换后哈希文件非空。判读：成功率与 AP 实现强相关，部分厂商不返回 PMKID，此路不通就回到握手路线。

验证与判读
----------------------------------------

成功有三条独立证据：文件里有方向正确的 EAPOL 且第二条带 MIC；``aircrack-ng`` 或 ``hcxpcapngtool`` 报出的条数大于 0；用已知口令的对照实验能命中。第三条很重要——先用自己设的口令验证工具链，再怀疑目标。

失败时先查三件事：一是信道，采集时是否真的锁在 ``CHANNEL`` 上，跨信道会稳定漏帧；二是 BSSID 过滤，是不是写成了邻居的地址；三是客户端状态，目标终端在这段时间里是否真的重连过。

常见坑
----------------------------------------

- 现象：``airodump-ng`` 能扫到 AP，锁信道后客户端列表空了。原因：客户端在别的信道上，或 AP 开了多 BSSID，需要按 BSSID 逐个采集。
- 现象：抓到 EAPOL 但计数为 0。原因：只抓到 1 个帧，文件缺少带 MIC 的那一帧，属于材料不足而非工具问题。
- 现象：``hcxpcapngtool`` 报 0 条。原因：抓包文件是 pcapng 混入非 802.11 流量，或采集时网卡根本没进监听模式。
- 现象：``aireplay-ng`` 报 ``No such BSSID``。原因：``-a`` 与 ``-c`` 填反了，或者 AP 已换信道。
- 现象：破解跑了一夜没结果。原因：字典与目标无关，或者目标是 WPA3 与企业网络，路线从一开始就不对。
- 现象：结果无法复现。原因：没记录采集时间、地点、信道与客户端 MAC，缺了这些就无法判断两次结论差异来自哪里。

练习
----------------------------------------

1. 用自己搭的 AP 完整跑一遍 Step 1 到 Step 6，把 ``CAP_FILE`` 与命令记录一起归档。
2. 把同一份抓包分别用 aircrack-ng 与 hashcat 处理，比较两者的耗时与输出差异。
3. 故意只抓 1 个 EAPOL 帧，观察 ``aircrack-ng`` 的提示，写清"材料不足"与"口令错误"这两种情况在输出上的区别。
4. 在实验 AP 上开启 PMKID 支持与关闭 PMKID 支持各试一次，记录成功率差异。
5. 综合题：给一个客户端从不上线、AP 也不返回 PMKID 的目标，写出你的三条备选动作及各自的前置条件。

小结
----------------------------------------

原理上，抓包只是把随机数带回来，验证靠的是本地重算 PMK 与 MIC。判据上，看 EAPOL 帧数与 MIC 位决定材料是否够用。动作上，先锁信道与 BSSID，再触发重连，最后才开字典。

参考链接
----------------------------------------

- `aircrack-ng 文档 <https://www.aircrack-ng.org/doku.php>`_
- `hashcat 使用说明 <https://hashcat.net/wiki/>`_
- `hcxtools 项目 <https://github.com/ZerBea/hcxtools>`_
- `Wireshark 用户手册 <https://www.wireshark.org/docs/>`_
