NAT：谁可以先发起连接
========================================

本节导学
----------------------------------------
学完本节，你能用 ``conntrack`` 与 ``iptables -t nat`` 说出一条连接的地址被改写成了什么，能判断目标处在哪种 NAT 类型下、能不能被打洞，并能按固定顺序排查"映射了端口还是不通"。前置是 route 的转发与 tcp 的四元组。真实工作中这一页决定了远程控制与隧道为什么几乎总是反向连接。

能做什么
----------------------------------------
NAT 在转发路径上改写地址与端口，解决地址复用与拓扑隐藏两个问题。对隧道与远程控制来说，NAT 真正决定的是"谁可以先发起连接"，这是绝大多数连通性方案的设计前提。

两种改写方向，判据是"改的是源还是目的"：

- SNAT：改写源地址，用于内网访问外网与多对一复用出口 IP；MASQUERADE 是源地址取出口地址的动态变体。
- DNAT：改写目的地址，用于把外部请求送进内网服务，端口映射就是 DNAT 的特例。
- 两者可以组合成双向 NAT，也可以只改端口，形成 PAT。
- 状态由连接跟踪表维护，观察手段是 ``conntrack -L`` 与 ``/proc/net/nf_conntrack``。

NAT 类型按"外部谁能进来"分四种，这是打洞能不能成功的关键：

- 全锥形：任意外部主机都能通过映射端口访问内网主机。
- 受限锥形：只有内网主机先访问过的外部 IP 才能进入，端口不限。
- 端口受限锥形：源 IP 与源端口都要匹配。
- 对称型：每个目的地址端口组合分配不同映射，穿透难度最高。

判定方法是对同一 STUN 服务从不同目标发两次请求，比较映射地址与端口是否随目标变化；对称型下端口会变。多层 NAT 与运营商级 NAT（CGNAT）下根本不存在可映射的公网端口。

环境准备
----------------------------------------
一台做网关的 Linux 主机加一台内网机器就够用，或用 docker 的默认 bridge 直接观察 SNAT：

::

    docker network create --subnet 172.28.0.0/24 lab-net
    docker run -d --name lab-svc --network lab-net -p PORT:80 nginx:alpine
    sudo apt install -y conntrack

应看到：``docker ps`` 里端口映射为 ``0.0.0.0:PORT->80/tcp``；``sudo conntrack -L | head`` 能列出当前连接。

分步实操
----------------------------------------
第一步：看清一条连接被改写成什么
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：NAT 的真相全在连接跟踪表里，先学会读它。

::

    curl -s -o /dev/null http://TARGET:PORT/
    sudo conntrack -L | grep PORT
    cat /proc/net/nf_conntrack | grep PORT | head -3

应看到：一条 ``tcp 6 ... src=192.0.2.10 dst=172.28.0.2 sport=5xxxx dport=80 src=172.28.0.2 dst=192.0.2.10 sport=80 dport=5xxxx`` 形式的两行记录，前后两个方向各一套地址。判读要点：``conntrack`` 里同时保存"原始方向"与"回复方向"的地址，这就是 NAT 能自动反解的原因；条目消失则回包无法匹配，连接表现为"突然断"。

第二步：读 NAT 规则
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：确认改写规则是谁写的、在哪个链。

::

    sudo iptables -t nat -L -n -v
    sudo nft list ruleset | head -40

应看到：``DOCKER`` 链里有 ``DNAT tcp -- 0.0.0.0/0 0.0.0.0/0 tcp dpt:PORT to:172.28.0.2:80``，``POSTROUTING`` 里有 ``MASQUERADE all -- 172.28.0.0/24 0.0.0.0/0``。判读要点：DNAT 在 PREROUTING，SNAT 在 POSTROUTING；顺序错了规则不生效，计数器列为 0 就是没匹配上。

第三步：判断 NAT 类型与可打洞性
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：用同一个 STUN 服务发两次查询，比较映射端口。

::

    sudo apt install -y stun-client
    stun TARGET STUN_PORT
    stun TARGET STUN_PORT

应看到：两次返回的 ``Mapped address`` 若完全一致，属锥形；若端口每次都变，属对称型。判读要点：对称型下打洞成功率极低，只能走中继；CGNAT 下连映射地址都不是公网地址，直接放弃直连方案。

第四步：验证出向放行、入向受限
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：这是"为什么用反弹 shell"的实验依据。

::

    nc -l -p PORT
    nc TARGET_IP PORT
    ss -tan | grep PORT

应看到：内网发起的出向连接成功；从外部主动连内网端口则超时。判读要点：绑定在 0.0.0.0 的监听器在 NAT 之后不可达，除非显式做端口映射；映射的存活依赖 conntrack 条目与上游设备，长时间空闲会被回收，需要心跳保活。

第五步：按顺序排查"映射了端口还是不通"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
做什么：固定四步顺序，绝大多数失败卡在第三步与第四步之间。

::

    ss -ltnp | grep PORT
    ip route get TARGET_IP
    sudo iptables -t nat -L -n -v | grep PORT
    sudo conntrack -L | grep PORT
    sudo netsh interface portproxy show all
    Get-NetNat

应看到：四步分别对应"本机在听没有""路由对不对""本机有没有改写规则""条目是否真的建立"。判读要点：Windows 侧用后两条命令；``socat TCP-LISTEN:8080,fork TCP:127.0.0.1:80`` 可在没有防火墙权限时临时做一次端口转发验证链路。

验证与判读
----------------------------------------
成功判据：你能说出一次连接的原始四元组、改写后四元组、以及承担改写的设备。失败时先查三件事：

1. 规则计数器是否为 0（没匹配上就等于没配）。
2. conntrack 条目是否存在（不存在说明包没到或没被跟踪）。
3. 上游是否还有一层 NAT（CGNAT 下映射不存在）。

常见穿透思路，按"方向与 NAT 允许的方向是否一致"排序：反向连接（目标主动连出到公网节点，隧道方向与 NAT 允许的方向一致，最稳定）；端口复用（把隧道流量藏进已放行的端口，例如与 Web 服务共享 443，靠协议分流区分）；UDP 打洞（双方先向同一 STUN 服务发起请求形成映射，再互发报文打开通路，对称型下成功率极低）；UPnP 与 NAT-PMP（内网设备可请求网关自动开放映射，暴露面因此无感扩大，排查时要确认网关是否开启该功能）；中继（直连不可行时用第三方节点承载流量，代价是延迟与可观测性上升）。

常见坑
----------------------------------------
- 只在本机看监听就认为外网可达：还要看网关映射与上游 NAT。
- 把端口映射当双向 NAT：多数场景只需 DNAT 加 SNAT 回程修正。
- 忽略 conntrack 超时：空闲连接被回收，长连接需要保活。
- 认为内网看到的源地址是真实来源：日志与访问控制按网关地址判断会误判。
- 在 CGNAT 下坚持做入向映射：根本不存在可映射的公网端口。

练习
----------------------------------------
1. 用 ``conntrack -L`` 找出一条你刚建立的连接，抄下两个方向的地址与端口。
2. 用 ``iptables -t nat -L -n -v`` 指出 DNAT 与 MASQUERADE 各在哪条链。
3. 用两次 STUN 查询判断你所处网络的 NAT 类型，并说明能不能打洞。
4. 从外部连内网端口失败，按四步顺序排查并记录每步输出。
5. 组合题：某内网只有 443 出向放行，要求建立一条可交互的通道，写出你会在 443 上做什么协议分流、如何验证、以及为什么反向连接比正向监听更可行。

小结
----------------------------------------
NAT 改写地址与端口，并把"谁能先发起"变成硬约束。判据是 conntrack 条目与 NAT 链计数器，动作是按"监听、路由、规则、上游"四步固定排查。

参考链接
----------------------------------------
- `RFC 3022 Traditional IP Network Address Translator <https://www.rfc-editor.org/rfc/rfc3022>`_
- `RFC 4787 Network Address Translation Behavioral Requirements for Unicast UDP <https://www.rfc-editor.org/rfc/rfc4787>`_
- `netfilter conntrack tools <https://conntrack-tools.netfilter.org/>`_
- `RFC 5389 Session Traversal Utilities for NAT (STUN) <https://www.rfc-editor.org/rfc/rfc5389>`_