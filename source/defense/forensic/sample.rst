样本溯源
========================================

本节导学
----------------------------------------
学完这一节，你能拿到一个未知文件后完成溯源闭环：算哈希、判定真实类型、做静态初筛、找出外联与持久化特征，再回到主机与流量证据里确认“它是怎么进来的、什么时候被执行、影响了几台机器”。
前置知识：``host`` 与 ``disk`` 两节的采集方法、``traffic`` 一节的载荷还原、PE 与 ELF 文件结构的基本概念。
真实工作里，样本溯源解决的是“扩散范围”问题：一个样本出现在隔离区后，两小时内要能说出还有哪些主机中招。
深入的静态与动态分析放在样本分析相关章节，这一节只做溯源需要的那一层。

原理
----------------------------------------
样本溯源要回答两件事：这个文件是什么，以及它在这批主机上的生命周期。前者靠对文件本身的分析，后者靠主机与网络证据的关联。
类比：一枚指纹。指纹本身只能证明“同一个人碰过”，要把它变成案情，必须把它和出现在哪扇窗、什么时间对上。
因果链：攻击方要靠样本落地执行，执行就会留下进程与文件时间；执行后要回连，回连就会留下连接与 DNS 记录；为长期驻留会写持久化，持久化会在注册表与计划任务里留下痕迹。三条说明：样本只是起点，结论在关联里。
判断顺序：先确认是否恶意（哈希与情报、签名、字符串），再确认是否被执行（进程、预取、时间线），最后确认范围（按哈希全网检索）。

采集与保全
----------------------------------------
样本是活体证据，取的时候先想“会不会被我弄坏”。

- 来源记录：邮件附件（保留完整邮件头）、终端隔离区、流量还原、共享目录、内存转储，每种来源写法不同，都要记清。
- 命名规则：``CASE_ID_ENN_sha256前8位``，避免“样本1.exe”这类散落命名。
- 原件只读：放到受控目录并设只读，分析用副本；解压密码统一为 ``infected``，防止误触扫描器。
- 哈希双算法：SHA-256 必算，MD5 用于老系统比对。
- 隔离环境：静态分析可以在普通主机做，动态执行必须在断网沙箱。

分步实操
----------------------------------------
**Step 1 入库与哈希**

做什么：先固定，再分析。

::

    mkdir -p CASE_ID\samples
    cp SAMPLE CASE_ID\samples\CASE_ID_E001_SAMPLE
    chmod 444 CASE_ID\samples\CASE_ID_E001_SAMPLE
    sha256sum CASE_ID\samples\CASE_ID_E001_SAMPLE | tee CASE_ID\samples\E001.sha256
    md5sum CASE_ID\samples\CASE_ID_E001_SAMPLE >> CASE_ID\samples\E001.sha256

应看到：两条哈希各一行，文件权限为只读。判读：哈希没落地就打开文件，后续任何结论都无法证明“分析的是同一个文件”。

**Step 2 判真实类型**

做什么：不信扩展名，只看内容。

::

    file CASE_ID\samples\CASE_ID_E001_SAMPLE
    # Windows 侧可用 TrID 或 exiftool 看结构
    exiftool CASE_ID\samples\CASE_ID_E001_SAMPLE | head -20
    # 十六进制头
    xxd CASE_ID\samples\CASE_ID_E001_SAMPLE | head -4

应看到：真实类型（PE32 、ELF 64-bit、Zip、PDF）与文件头。判读：扩展名是 ``.jpg`` 但头是 ``MZ``，属于典型伪装；压缩包要逐层解开，记录每层的哈希。

**Step 3 静态初筛**

做什么：用最低成本取“能不能快速定性”的信息。

::

    strings -n 8 CASE_ID\samples\CASE_ID_E001_SAMPLE | grep -Eo "https?://[^ \"]+" | sort -u
    strings -n 6 -el CASE_ID\samples\CASE_ID_E001_SAMPLE | head -30
    # 结构与能力：加壳识别与能力归类
    capa CASE_ID\samples\CASE_ID_E001_SAMPLE 2>/dev/null | head -40

应看到：外联地址、互斥体名、注册表路径、能力条目（如“创建服务”“注入进程”）。判读：字符串全为空、节区名异常（``UPX0``、随机名）、熵值接近 8，说明加壳，先脱壳再继续；``capa`` 给出的能力要与后续主机行为对上，否则可能是误判。

**Step 4 找持久化与外联特征**

做什么：把“它会做什么”变成可检索的条件。

::

    strings CASE_ID\samples\CASE_ID_E001_SAMPLE | grep -Ei "Run|schtasks|CurrentVersion|/etc/cron|systemd"
    strings CASE_ID\samples\CASE_ID_E001_SAMPLE | grep -Eo "([0-9]{1,3}\.){3}[0-9]{1,3}" | sort -u
    # 写一条 YARA 固化特征
    yara -r CASE_ID\ioc\family.yar CASE_ID\samples\

应看到：自启动路径、命令行参数模板、硬编码地址。判读：持久化位置决定排查命令（注册表 Run 键查注册表，cron 查 ``/var/spool/cron``）；没有硬编码地址说明配置来自 C2 下发，此时要重点看流量。

**Step 5 关联主机**

做什么：用哈希与文件名在全网找同批落地。

::

    # EDR 或终端平台的哈希检索（示意：以本地导出清单比对）
    grep -i "E001\|$(cut -c1-16 CASE_ID\samples\E001.sha256 | head -1)" RESULT_LOG\edr_inventory.tsv
    # 文件系统侧：按名称与大小筛
    find / -xdev -type f -size 240k -name "SAMPLE" 2>/dev/null | head

应看到：命中主机清单与路径。判读：同名不同哈希说明有变体，要分别入库；同一路径出现在多台主机，说明有统一下发渠道（共享目录、软件分发、邮件组）。

**Step 6 确认执行时间**

做什么：把“落地”与“执行”分开。

::

    # 预取记录（Windows）：最近 8 次执行时间
    # PECmd.exe -f C:\Windows\Prefetch\SAMPLE.pf --csv CASE_ID\derived
    # Linux：审计与进程记录
    grep -i "SAMPLE" /var/log/audit/audit.log | head
    # 从内存时间线里找进程创建
    grep -i "SAMPLE" RESULT_LOG\ps.csv | head

应看到：执行时间与执行次数。判读：预取有记录但文件已删除，说明执行后被清理；只有落地没有执行记录，威胁等级要下调但要说明依据。

**Step 7 与流量对齐**

做什么：确认回连与数据外发。

::

    tshark -r TRAFFIC.pcap -Y "dns.qry.name contains \"example.com\"" -T fields -e frame.time -e ip.src
    tshark -r TRAFFIC.pcap --export-objects http,CASE_ID\net\objects
    sha256sum CASE_ID\net\objects\* | grep -i "$(cut -c1-16 CASE_ID\samples\E001.sha256 | head -1)"

应看到：解析时间、客户端地址，以及与样本哈希一致的还原文件。判读：还原对象哈希与样本一致，才能写“该文件经 HTTP 下发至该主机”；不一致时检查是否分块传输或经过压缩。

分析判读
----------------------------------------
成功判据：能回答“是什么、怎么进来的、在哪几台执行过、回连到哪、留了什么后门”，每条带证据编号。
失败时先查三件事：是否加壳导致静态特征为空；是否只看了样本没做主机关联（范围结论缺失）；是否把流量还原的对象直接当原件（哈希不一致）。
判读尺度：情报命中只能算线索；静态能力加主机执行记录算证据支持；三者（静态、主机、流量）一致才写“确认”。

常见坑
----------------------------------------
- 用扩展名判断类型：伪装图标与双扩展名是常规手法。
- 打开样本前没算哈希：结论无法对应到具体文件。
- 只做静态不做关联：报告里只有“疑似木马”，没有范围。
- 在联网主机上动态执行：等于替对手完成回连测试。
- 忽略加壳：字符串为空就下“无特征”结论，实际是没脱壳。
- 样本散落在个人目录：命名混乱，复核时找不到原件。

练习
----------------------------------------
1. 给一个 PE 文件，写出判类型、算哈希、取字符串的完整命令。
2. 从字符串里找出三条可用于检测的特征，并说明为什么不用哈希。
3. 用一条 YARA 规则在样本目录里做扫描，记录命中与误报。
4. 组合题：样本哈希与流量还原对象不一致、但主机上有执行记录。写出你的排查顺序与结论表述。

小结
----------------------------------------
原理是“样本只是起点、结论在关联里”，判据是静态特征、执行记录、网络痕迹三者是否一致，动作是先固证后分析、再从哈希扩到全网范围。

参考链接
----------------------------------------
- `VirusTotal <https://www.virustotal.com/>`_
- `YARA <https://github.com/VirusTotal/yara>`_
- `capa <https://github.com/mandiant/capa>`_
- `Eric Zimmerman 取证工具 <https://ericzimmerman.github.io/>`_