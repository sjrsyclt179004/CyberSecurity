检测工程
========================================

本节导学
----------------------------------------
学完这一节，你能把"我们有日志"变成"我们能发现攻击"：选数据源、写逻辑、产出告警、用攻击模拟验证，再按指标治理告警质量。
前置知识：``logs`` 一节的日志采集、``siem`` 一节的检索语法、``att8ck`` 一节的战术与技术编号。
真实工作里，检测工程是安全运营的核心产能：同样一批日志，有的团队只能事后翻记录，有的团队能在一分钟内定位入口与影响面，差别就在这套流程。

原理
----------------------------------------
检测工程是把攻击行为转化为稳定、可维护、可回归验证的告警能力的过程。一条合格的检测规则必须同时具备五件事：明确的数据源、可解释的逻辑、已知的误报来源、对应的响应动作、能证明它会触发的测试用例。
类比：像工厂的质检线。原料（日志）要先检验合格，工序（逻辑）要写清标准，成品（告警）要能追溯到工序，出厂前还要抽样测试（攻击模拟）。缺任何一环，质检就变成"看起来在检查"。
因果链：因为日志是原始事实，所以要先有数据源；因为事实太多，所以要有筛选逻辑；因为逻辑会误判，所以要有误报说明与分级；因为规则会随环境漂移，所以要有回归测试。四步是因果关系，不是文档顺序。

分类与判断
----------------------------------------
按检测类型分：签名型（匹配已知字符串与哈希）、行为型（匹配进程、命令行、注册表动作）、异常型（偏离基线，如非工作时间登录）、关联型（多事件在时间窗内组合）。判据：签名型抗变形差但误报低，关联型覆盖广但调参难，两者要分层部署。
按数据源分：终端（进程、模块、注册表、服务）、网络（DNS、代理、NetFlow、TLS 指纹）、身份（登录、Kerberos、MFA）、云（控制台审计、IAM 变更）、应用（认证失败、批量导出）。判据：一项技术若没有任何数据源覆盖，就不是"检测不到"，而是"根本没看"。
按成熟度分：实验（仅有逻辑，未验证）、稳定（有测试用例与误报说明）、生产（有负责人、有 SLA、有回归）。判据：没有测试用例的规则一律按实验对待，不允许直接阻断。

前置知识速查
----------------------------------------
- Sysmon 常用事件：1 进程创建、3 网络连接、7 模块加载、11 文件创建、13 注册表写入、22 DNS 查询。
- 进程创建字段：``Image``、``CommandLine``、``ParentImage``、``User``、``IntegrityLevel``，四五个字段组合就够写一条规则。
- Sigma 结构：``logsource`` 声明数据来源，``detection`` 声明选择条件，``condition`` 声明组合方式，``falsepositives`` 与 ``level`` 声明运维信息。
- 转换工具：``sigma convert`` 把同一份规则转成 Lucene、KQL、SPL 等后端语法，避免为每个平台重写。
- 原子测试：``Invoke-AtomicTest T1059.001`` 在本机执行一个技术的最小实现，用来验证"规则是否真的会响"。

环境准备
----------------------------------------
最小可用环境：一台测试机装 Sysmon 并把日志送到 Elastic，Kibana 建一个索引模式，本地装 Sigma 工具链。

::

    docker run -d -p PORT:9200 -p PORT2:5601 elasticsearch:8.13.0
    # 测试机上确认 Sysmon 在写日志
    Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 1
    # 装 Sigma 工具链
    pip install sigma-cli

应看到：ES 与 Kibana 端口可访问、Sysmon 有事件、``sigma --version`` 正常。判读：Sysmon 没有事件说明服务没装或用的是精简配置，先修数据源，后面写什么都没意义。

分步实操
----------------------------------------
**Step 1 盘点数据源，先承认"看不见什么"**

做什么：把要检测的技术列出来，逐条标注数据源与保留期。

::

    # 例：确认关键事件是否在采集
    Get-WinEvent -ListLog "Microsoft-Windows-Sysmon/Operational" | Select-Object LogName,RecordCount,MaximumSizeInBytes
    # 例：确认安全日志是否记录命令行
    auditpol /get /subcategory:"Process Creation"

应看到：事件数与日志上限，以及"包括命令行"是否开启。判读：``RecordCount`` 为 0 就是没数据；未开启命令行审核时，4688 只有进程名，行为型规则几乎全部失效。

盘点时按六类逐条过一遍，缺哪类就先补哪类：

- 终端：进程创建（含命令行）、模块加载、注册表、文件写入、服务与计划任务、驱动加载。
- 网络：DNS 查询、代理访问日志、NetFlow、TLS 指纹、流量镜像。
- 身份：域控登录事件、Kerberos 请求、MFA 日志、IdP 审计、条件访问。
- 云与应用：控制台审计日志、对象存储访问、IAM 变更；认证与授权失败、异常参数、批量导出、风控拦截。
- 开发与协作：代码仓库审计、CI 流水线日志、制品推送、邮件网关与钓鱼举报。

**Step 2 写一条完整规则**

做什么：按"来源—选择—条件—运维信息"四段写，先不追求覆盖，先追求可解释。

::

    title: Suspicious PowerShell Encoded Command
    id: 3f2a1c9e-0001-4b3a-9a11-000000000001
    status: experimental
    description: 检测带编码参数的 PowerShell 调用，常见于脚本投递链
    references:
      - https://attack.mitre.org/techniques/T1059/001/
    author: lab
    date: 2025/01/01
    tags:
      - attack.execution
      - attack.t1059.001
    logsource:
      product: windows
      service: powershell
    detection:
      selection:
        EventID: 4104
        ScriptBlockText|contains:
          - 'FromBase64String'
          - 'IEX'
      filter_admin:
        ScriptBlockText|contains:
          - 'Invoke-Expression -Command (Get-Content'
      condition: selection and not filter_admin
    falsepositives:
      - 运维脚本中的合法编码命令
      - 部分安装程序的初始化脚本
    level: medium

应看到：一条带 id、tags、falsepositives 的规则。判读：``id`` 是规则的身份证，改内容不改 id 便于追踪；``filter`` 段是误报治理的入口，没有它就等着告警淹没值班员。

**Step 3 转换并在后端验证语法**

做什么：把规则转成本环境能跑的查询，先验证语法再上生产。

::

    sigma check rules/encoded_ps.yml
    sigma convert -t lucene -p ecs_windows rules/encoded_ps.yml
    sigma convert -t kusto -p sentinel rules/encoded_ps.yml

应看到：一条 Lucene 查询与一条 KQL 查询。判读：转换失败通常是字段名不在映射里，先补 pipeline 再做规则，别在后端手改写，否则同一规则会出现多个版本。

**Step 4 造数据、看它真的会响**

做什么：用原子测试触发行为，回查告警。

::

    Invoke-AtomicTest T1059.001 -TestNumbers 1
    # 回查
    curl -s "http://TARGET:PORT/logs-*/_search" -H 'Content-Type: application/json' -d '
    {"query":{"match_phrase":{"ScriptBlockText":"FromBase64String"}},"size":3}'

应看到：告警或原始事件里出现带编码参数的 PowerShell 调用。判读：事件有、告警无，说明规则逻辑或字段映射有问题；事件也没有，说明采集链路断了，先修链路。

**Step 5 覆盖度评估**

做什么：用 ATT&CK 做骨架，逐技术标注"有数据、有规则、已验证"。

::

    # 逐个技术跑原子测试，记录是否告警
    Invoke-AtomicTest T1053.005
    Invoke-AtomicTest T1543.003
    # 结果记成三态：告警 / 无告警 / 无数据
    Get-Content RESULT_LOG\coverage.csv | Group-Object status

应看到：三态的分布，以及一份缺口清单。判读：覆盖度不等于规则数量，一条高置信规则胜过十条噪音规则；"无数据"要单列，它是采集问题，不是检测问题。

**Step 6 告警分级与富化**

做什么：按影响面分级，把处理所需信息自动挂上。

::

    # 分级原则：单主机 / 多主机 / 域控与身份系统 / 生产数据 / 云账号
    # 富化字段：资产归属、责任人、进程签名、历史告警、情报命中
    Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 20 |
        Where-Object Id -eq 1 | Select-Object TimeCreated,
        @{n='Image';e={($_.Message -split "`n" | Select-String 'Image:').Line}}

应看到：告警条目自带主机、用户、命令行与时间。判读：按规则等级分级会让值班员先处理"高危但无害"的告警；按影响面分级，才与业务损失对齐。

**Step 7 度量与治理**

做什么：每周统计一次，决定加、改、下线。

::

    # 需要持续跟踪的五个数
    MTTD / MTTR            平均发现与响应时间
    覆盖度                 关键技术在实验环境被检出的比例
    告警质量               precision、每条规则日均告警量、人工确认比例
    演练结果               紫队演练中"未被发现"的技术清单
    数据健康               关键日志的完整性、延迟、丢失率

应看到：五个数都有趋势线，而不是单点值。判读：precision 低于三成的规则要么加约束要么下线；MTTD 变长往往是采集延迟变大，而不是攻击变隐蔽。

验证与判读
----------------------------------------
成功判据：一条规则走完"数据存在 → 逻辑正确 → 能转换 → 能被测试触发 → 有人负责"五关。
失败时先查三件事：字段名是否与后端映射一致；事件是否被采样或过滤（很多采集器默认丢弃高频事件）；测试是否在规则的时间窗之外执行。

常见坑
----------------------------------------
- 只匹配字符串不看参数顺序：加个空格或换个别名就绕过。
- 条件过宽：运维正常操作天天命中，两周后没人再看这条告警。
- 依赖单一事件：不做时间窗关联，拆步攻击完全隐形。
- 没有 falsepositives：没人敢关，也没人敢信。
- 规则不进版本库：改了没人知道，出问题无法回滚。

练习
----------------------------------------
1. 写一条检测"服务安装"的 Sigma 规则，说明选择字段与误报来源。
2. 用原子测试验证一条已有规则，记录触发时间与查询语句。
3. 组合题：给一条 precision 只有 20% 的规则设计两条过滤条件，再设计"文档进程拉脚本宿主并外联"的关联规则，说明时间窗为什么取 60 秒。

小结
----------------------------------------
原理是"数据源—逻辑—告警—验证"的因果链，判据是规则能否被测试触发且有人负责，动作是先修数据源再调逻辑。

参考链接
----------------------------------------
- `Sigma <https://github.com/SigmaHQ/sigma>`_
- `Sigma CLI 文档 <https://github.com/SigmaHQ/sigma-cli>`_
- `Atomic Red Team <https://github.com/redcanaryco/atomic-red-team>`_
- `MITRE ATT&CK <https://attack.mitre.org/>`_
