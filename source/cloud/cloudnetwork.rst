云网络原理与连通性排查
========================================

本节导学
----------------------------------------
学完本节能按"地址、路由、策略"三层顺序，把一个"通不了"的云上网络问题定位到具体一层，并能用厂商 CLI 与实例内命令交叉验证。前置知识是云的责任共担模型（见 ``history``）。工作中这是云上渗透与运维都绕不开的一环：拿下一台机器后能摸到哪些网段，取决于 VPC 的地址规划与安全组，而不是你的扫描器开得多快。

原理
----------------------------------------
主流云把网络切成相互隔离的虚拟网络：AWS 叫 VPC，Azure 叫 VNet，阿里云与腾讯云也叫 VPC。每个虚拟网络有自己的地址段、子网、路由表和安全策略，跨虚拟网络默认不通。

类比：VPC 是一个封闭小区，子网是按楼栋划分的片区，路由表是小区里的路牌，安全组是每户的门锁，网络 ACL 是片区大门的保安。路牌说"往哪走"，门锁说"让不让进"，两者互不替代。

理解云网络的关键是分清三层，三层出错的表现完全不同：

- 地址规划：决定谁能和谁通信。地址段重叠会让对等连接直接失败。
- 路由：决定流量往哪走。表内最长前缀优先，默认路由决定出网方向，本地路由负责虚拟网络内部互通。
- 策略：决定流量是否被允许。安全组是有状态的实例级策略，网络 ACL 是无状态的子网级策略，两者叠加生效。

因果链：默认拒绝入站 + 每层都可覆盖 → 排障必须自下而上逐层确认 → 只看安全组不看路由，会出现"策略全开却仍然不通"的假象。

要素展开，按用途理解比按名字记更省力：

- 子网：按可用区与用途切分。公有子网有指向互联网网关的路由，私有子网只有指向 NAT 网关或对等连接的路由。
- 网关：互联网网关、NAT 网关、VPN 网关、专线网关，各自承担不同的出口职责。
- 高可用：NAT 网关与防火墙通常按可用区部署，单可用区部署会形成隐性单点。
- 对等连接：把两个虚拟网络连起来，但不会自动打通路由与策略，还要在两侧加路由条目、在安全组放行。
- 专线与 VPN：用于连接本地数据中心。VPN 走公网，依赖加密与密钥管理；专线走物理链路，带宽稳定但成本高。
- 出网设计：私有子网访问互联网需要 NAT 网关或以代理形式集中出口。集中出口可以统一做域名白名单与流量记录，分散出口则很难回答"某实例访问了什么"。

分步实操
----------------------------------------
Step 1：摸清地址与子网
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    aws ec2 describe-vpcs --query 'Vpcs[].[VpcId,CidrBlock,IsDefault]'
    aws ec2 describe-subnets --filters Name=vpc-id,Values=VPC_ID \
      --query 'Subnets[].[SubnetId,CidrBlock,AvailabilityZone,MapPublicIpOnLaunch]'

    gcloud compute networks subnets list --filter="network:VNET_NAME"
    az network vnet subnet list --resource-group RESOURCE_GROUP --vnet-name VNET_NAME

应看到：VPC 的 ``CidrBlock`` 一般是 ``10.0.0.0/16`` 或 ``172.16.0.0/16``；子网按可用区分散，``MapPublicIpOnLaunch`` 为 ``true`` 的子网是公有子网。若两个 VPC 的地址段重叠，后续对等连接一定失败，先记下这一点。

Step 2：看路由表
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    aws ec2 describe-route-tables --filters Name=vpc-id,Values=VPC_ID \
      --query 'RouteTables[].[RouteTableId,Associations[].SubnetId,Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId]]'

    az network route-table route list --resource-group RESOURCE_GROUP --route-table-name RT_NAME

应看到：公有子网的表里有 ``0.0.0.0/0 -> igw-xxx``，私有子网的表里是 ``0.0.0.0/0 -> nat-xxx``；还应有 ``local`` 路由覆盖 VPC 自身地址段。若私有子网缺 ``0.0.0.0/0``，表现是"能内网通、出不了网"，这时先查 NAT 而不是查安全组。

Step 3：看策略，安全组与 ACL 一起看
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    aws ec2 describe-security-groups --group-ids SG_ID \
      --query 'SecurityGroups[].IpPermissions[].[IpProtocol,FromPort,ToPort,IpRanges[].CidrIp]'
    aws ec2 describe-network-acls --filters Name=vpc-id,Values=VPC_ID \
      --query 'NetworkAcls[].[NetworkAclId,Entries[].[RuleNumber,Egress,RuleAction,CidrBlock]]'

应看到：安全组入站里出现 ``0.0.0.0/0`` 配 ``22``、``3389``、``3306`` 就是高危；ACL 必须同时有入站与出站的 ``ALLOW``，缺一侧的表现是"请求发出去了但回不来"。

Step 4：确认出网路径
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    aws ec2 describe-nat-gateways --filter Name=vpc-id,Values=VPC_ID \
      --query 'NatGateways[].[NatGatewayId,SubnetId,State]'
    aws ec2 describe-internet-gateways --filters Name=attachment.vpc-id,Values=VPC_ID

应看到：NAT 网关 ``State`` 为 ``available``，且其所在子网是公有子网。若 NAT 部署在私有子网，路由此处会形成环路，表现为出网全部超时。

Step 5：对等连接与混合云链路
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    aws ec2 describe-vpc-peering-connections \
      --query 'VpcPeeringConnections[].[PeeringConnectionId,Status.Code,RequesterVpcInfo.CidrBlock,AccepterVpcInfo.CidrBlock]'
    aws ec2 describe-vpn-connections --query 'VpnConnections[].[VpnConnectionId,State,VgwTelemetry[].Status]'

应看到：对等连接状态必须是 ``active``，``pending-acceptance`` 说明对方还没接受；VPN 的 ``VgwTelemetry`` 两条隧道都要 ``UP``，只有一条 UP 时链路可用但没有冗余。

Step 6：在实例内做最终验证
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    ip addr show
    ip route get DEST_ADDR
    traceroute -n DEST_ADDR
    nc -zv TARGET PORT
    curl -s -m 3 http://169.254.169.254/latest/meta-data/
    curl -s -m 3 -o /dev/null -w '%{http_code}\n' http://example.com

应看到：``ip route get`` 会明确回答"这个目的地址走哪张网卡、哪个网关"，比看路由表更接近事实；``nc -zv`` 输出 ``succeeded`` 说明端口可达，``Connection timed out`` 多半是安全组或 ACL 丢包，``Connection refused`` 说明网络通了但服务没监听。
出网验证看最后一条：返回 ``200`` 说明 NAT 与 DNS 都通，返回 ``000`` 是超时或解析失败，返回 ``403`` 说明出口存在代理。

验证与判读
----------------------------------------
把三层结论写成一行，问题就不会反复：地址段是否重叠、路由是否有对应条目、策略是否放行双向流量。

- 内网通、出网不通：查私有子网默认路由与 NAT 状态。
- 出网通、内网不通：查 ``local`` 路由与安全组是否只放了外网段。
- 单向不通：ACL 无状态，回程端口没放行；安全组有状态，一般不需要单独放回程。
- 只有某可用区不通：查该可用区的子网路由表关联与 NAT 部署。
- 能 ping 不能连端口：ICMP 与 TCP 是不同规则，别用 ping 通就下结论。

失败时先查三件事：子网关联的是哪张路由表、目标安全组是否放行来源网段、实例内的监听地址是不是 ``127.0.0.1``。

常见坑
----------------------------------------
- 管理端口对 ``0.0.0.0/0`` 放行：SSH、RDP、数据库端口直接暴露在互联网。
- 跨环境互通：测试、预发与生产通过网络对等连成一片，一个环境的失陷影响全部。
- 公网负载均衡直连后端：后端实例带公网地址，绕过负载均衡的鉴权与限流。
- 为排障临时加的 any any 规则忘了回收：安全组越用越宽，最终等于没有策略。
- 默认路由串环境：私有路由表误指向对等连接，流量跨环境绕行。
- 日志缺失：VPC 流日志未开启，出现横向移动时没有任何记录。

练习
----------------------------------------
- 用两张路由表加两个子网，构造"同 VPC 内两个子网互不通"的最小场景，并说明是哪条规则导致的。
- 把私有子网的 ``0.0.0.0/0`` 从 NAT 改成对等连接，观察哪些出网请求失败，解释原因。
- 用 ``nc -zv`` 区分 ``timed out`` 与 ``refused``，各构造一个能稳定复现的配置。
- 组合题：安全组全开、ACL 全开，但仍然连不上目标端口，列出三个可能原因并给出验证命令。

小结
----------------------------------------
云网络排障按地址、路由、策略三层自下而上；``ip route get`` 与 ``nc`` 是判断事实的最后一公里，路由表与安全组只是意图。

参考链接
----------------------------------------
- `Amazon VPC 文档 <https://docs.aws.amazon.com/vpc/>`_
- `Azure 虚拟网络文档 <https://learn.microsoft.com/azure/virtual-network/>`_
- `Google Cloud VPC 文档 <https://cloud.google.com/vpc/docs>`_
- `NIST SP 800-125 虚拟化安全指南 <https://csrc.nist.gov/pubs/sp/800/125/final>`_
