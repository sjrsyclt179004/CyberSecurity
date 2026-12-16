资产测绘与攻击面管理
========================================

简介
----------------------------------------
信息收集的目标不是“收集得越多越好”，而是建立一份可持续维护的资产清单，并回答三个问题：有哪些资产暴露在互联网、哪些资产属于目标、哪些资产存在可利用的弱点。

现代企业的资产边界已经很难用“主域名 + 子域名”描述：业务分布在多个云账号、CDN、对象存储、Serverless 函数、移动端 App、开放平台 API 以及第三方 SaaS 中。因此需要把资产按类型建模，再按类型选择收集手段。

资产模型
----------------------------------------
- 域名类：主域、子域、泛解析、国际化域名（IDN）、历史解析记录
- 网络类：IP 段、ASN、开放端口、协议指纹、VPN 与边界设备
- 应用类：Web 站点、管理后台、API 端点、小程序、App、开放平台
- 云资源类：对象存储桶、云数据库、容器镜像仓库、函数计算、Kubernetes 集群
- 证书类：证书透明日志中的域名、证书指纹、签发机构
- 组织类：子公司、品牌、供应链厂商、外包团队、公开的组织与人员信息

域名与证书资产
----------------------------------------
证书透明（Certificate Transparency）日志是最稳定的被动来源：任何公开签发的证书都会记录在案，其中包含主域与全部 SAN 域名。

::

    # 证书透明查询
    curl -s "https://crt.sh/?q=%25.example.com&output=json" | jq -r '.[].name_value' | sort -u

    # 被动 DNS / 历史解析（示意，按所选数据源替换接口）
    curl -s "https://api.hackertarget.com/hostsearch/?q=example.com"

常见的子域枚举组合：

- 被动收集：``subfinder``、``amass enum -passive``、证书日志、公开 DNS 数据集
- 主动爆破：``dnsx`` + 字典、``shuffledns``、``massdns``
- 置换与变体：``altdns``、``dnsgen`` 生成候选后统一验证
- 泛解析处理：先解析随机子域判断是否存在泛解析，再过滤结果

::

    subfinder -d example.com -all -silent | dnsx -silent -a -resp
    dnsgen subs.txt | massdns -r resolvers.txt -t A -o S -w resolved.txt

空间测绘引擎
----------------------------------------
空间测绘引擎（FOFA、Hunter、Quake、Shodan、Censys）本质是“全球范围的端口与指纹快照数据库”，适合做资产发现与指纹归类。使用时注意：

- 优先用证书、body 特征、favicon 哈希等“强特征”，避免只用标题关键词
- 结合 ``cert="example.com"`` 一类的证书字段，能覆盖 CDN 后的真实资产
- 记录查询语句与时间点，便于复现和去重
- 遵守目标授权范围，只对确认属于目标的资产继续测试

::

    # 语法示意（各引擎字段名不同）
    cert="example.com" && protocol="https"
    domain="example.com" && country="CN"
    body="example.com" && port!="80" && port!="443"

指纹识别
----------------------------------------
- 应用指纹：``whatweb``、``wappalyzer``、favicon 哈希（``mmh3`` + base64）
- 协议指纹：``nmap -sV``、TLS 指纹（JA3/JA4）、JARM
- 框架指纹：错误页特征、静态资源路径、Cookie 名称、默认文件
- 云厂商特征：CNAME 指向、响应头、证书签发机构、对象存储域名格式

::

    # favicon 哈希用于批量匹配同源系统
    python3 -c "import mmh3,base64,requests;print(mmh3.hash(base64.encodebytes(requests.get('https://example.com/favicon.ico').content)))"

    # JARM 指纹
    python3 jarm.py example.com

CDN 与真实 IP
----------------------------------------
CDN 场景下解析到的是边缘节点，真实源站通常通过以下途径暴露：

- 历史 DNS 记录（曾直连源站）
- 证书透明日志与空间测绘中的证书匹配
- 邮件头中的 Received 字段、SPF/MX 指向的自建邮件服务器
- 子域未接入 CDN（如 ``dev``、``test``、``mail``、``vpn``）
- 源站探测：对候选 IP 直接访问并带上目标 ``Host`` 头比对响应
- 对象存储、CI 日志、错误页堆栈泄露的内网地址

::

    curl -k -H "Host: www.example.com" https://CANDIDATE_IP/ -I

子域接管
----------------------------------------
子域接管的本质是“DNS 记录仍指向已释放的第三方资源”。攻击者注册同名资源即可在该子域下提供内容，从而获得目标域下的可信来源。

常见易接管服务：

- 对象存储：S3、OSS、COS、Azure Blob
- 静态托管：GitHub Pages、Netlify、Vercel、Heroku、Surge
- SaaS 与建站平台：Shopify、Unbounce、Cargo、Tumblr
- 云服务：Azure CloudApp、Traffic Manager、AWS Elastic Beanstalk

判定流程：

1. 收集 CNAME 与 A 记录，识别第三方服务特征
2. 访问子域，观察是否返回服务商的“未绑定/未找到”默认页
3. 用服务商 API 或注册流程验证名称是否可被他人注册
4. 只在授权范围内做“证明可控”的最小验证（例如上传一个标识文件），不做实质利用

::

    dig +short sub.example.com CNAME
    curl -s -I https://sub.example.com | head -20

云资源发现
----------------------------------------
- 对象存储桶枚举：按企业命名习惯生成候选（公司名、项目名、环境后缀），判断是否存在与权限
- 代码与配置泄露：GitHub / Gitee 搜索 AK/SK、``.env``、``kubeconfig``、CI 配置
- 云账号枚举：登录页、租户 ID、SSO 域名、``.well-known`` 配置
- 云原生资产：暴露的 Kubernetes API Server、kubelet、etcd、镜像仓库、函数计算网关

需要强调的是，桶名存在不等于可读，可读也不等于在授权范围内，验证前先确认资产归属。

变更监测
----------------------------------------
一次性的收集结果很快过期，攻击面管理的关键是持续化：

- 定期重跑被动源与证书日志，做新增/消失差集
- 对关键资产做端口与指纹变更告警
- 监测 DNS 记录变化，尤其是 CNAME 指向的第三方服务
- 维护“资产 - 归属 - 责任人 - 授权状态”的台账

参考链接
----------------------------------------
- `Certificate Transparency Search <https://crt.sh/>`_
- `Shodan <https://www.shodan.io/>`_
- `ProjectDiscovery subfinder <https://github.com/projectdiscovery/subfinder>`_
- `can-i-take-over-xyz <https://github.com/EdOverflow/can-i-take-over-xyz>`_