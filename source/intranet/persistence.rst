权限维持
========================================

本节导学
----------------------------------------

学完本节，你能按六个层级给出一台主机的维持点清单，能用"基线 + 差异"的方法在一台陌生主机上找出别人留下的维持手段，并按正确顺序把它清干净。前置知识是 ``linux/persistence`` 与 ``windows/persistence`` 的平台实现、``malware/persistence`` 的恶意软件视角。真实工作中，维持既是红队交付的一部分，也是应急响应里最需要彻底清理的部分：清不干净等于没处置。

原理
----------------------------------------

维持的本质是"让某个常驻执行者在特定状态读到我写的资源"。触发状态只有寥寥几种：系统启动、用户登录、定时到点、认证发生、应用加载、身份授权。所有平台、所有工具的手段，都是给这几种状态各找一个"执行者"，再给它指一条我能改的路径。

可以类比成物业交接：真正的门禁不是大门，而是"每天早上七点会给所有楼层送报纸的人"手里的钥匙串。你不需要每天翻墙，只要让送报人顺手替你开一次门。

因果链决定了检测为什么比清理更有效：手段的种类是无限的，而"执行者清单"是有限的——一台机器上会自启动的对象就那么几十个，登记成基线后，任何新增都是事件。所以工程上的正确姿势是先建基线、再做变更告警，而不是等出事后满硬盘找后门。

分类与判断
----------------------------------------

- 启动层：注册表 Run 键、启动目录、systemd service、cron、登录脚本。判据是该位置在启动或登录时是否被系统自动执行。
- 服务层：Windows 服务与驱动、计划任务、WMI 订阅、Linux unit 与 timer。判据是执行者身份是否足够高、触发条件是否稳定。
- 认证层：新增账号、``authorized_keys``、证书、票据、口令重置。判据是"能否在不改系统文件的情况下重新进入"。
- 应用层：Web 后门（文件马、内存马）、中间件模块、插件、依赖包。判据是应用进程是否会加载它。
- 引导层：引导管理器、固件、驱动签名滥用。判据是需要重装系统才能清除的比例。
- 云与身份层：OAuth 授权、应用注册、托管身份、CI 凭据。判据是本地清理之后外部是否仍可访问。

常见形态与痕迹：

::

    Windows  Run 键 / 启动目录        注册表与文件系统监控可发现
    Windows  服务 / 计划任务          事件 7045、4697、任务创建日志
    Windows  WMI 订阅                  WMI 活动日志、mof 编译
    Linux    cron / systemd timer      /etc/cron*、unit 文件变更
    Linux    ld.so.preload            动态链接劫持，进程加载异常库
    Web      JSP/PHP 文件马           文件完整性、Web 目录新增文件
    Web      内存马                    容器/中间件注册表比对、JVM 类扫描
    身份     新增账号、SSH 公钥        账号审计、登录日志

前置知识速查
----------------------------------------

- 基线是什么：一份"当前所有自启动对象"的快照，``systemctl list-unit-files --state=enabled`` 就是其中一类。
- 差异比较：``comm -13 旧文件 新文件`` 只输出新增行，是找新增维持点最直接的办法。
- 触发条件三问：谁执行、什么时候执行、执行什么。三者缺一，这条维持就是死的。
- 清理顺序：先断触发（禁用、删条目），再删落地（文件、密钥），最后改口令与轮换密钥。
- 验证方式：重启、重登、等待一个周期，三种情况都要试一次。

环境准备
----------------------------------------

- 靶场：一台 Ubuntu 与一台 Windows 测试机，各留快照；另备一台干净机器作为"基线来源"。
- 变量：所有基线文件存到固定目录，命名带日期，便于对比多次变更。
- 原则：实验用的载荷统一写成"追加一行到日志文件"，便于判断有没有被执行。

::

    export TARGET=TARGET_IP USER=USER PORT=22
    mkdir -p /tmp/base && cd /tmp/base

分步实操
----------------------------------------

第一步：建立基线
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    systemctl list-unit-files --state=enabled > units_base.txt
    crontab -l > cron_base.txt 2>/dev/null; ls -la /etc/cron.d /etc/cron.daily >> cron_base.txt 2>/dev/null
    getent passwd | cut -d: -f1 | sort > users_base.txt
    ls -la /etc/systemd/system/*.wants/ > wants_base.txt 2>/dev/null
    ss -antp > ports_base.txt 2>/dev/null

应看到：``units_base.txt`` 里是开机启用的单元清单，通常几十行；``users_base.txt`` 是全部账号名，系统账号一般小于 1000。判读：基线的价值在于"以后每次都能对比"，所以必须在干净状态下采集，且保留原始文件不要覆盖。

第二步：落地一种维持
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    printf '#!/bin/sh\necho "$(date) alive" >> /var/log/.upd\n' > /usr/local/bin/upd.sh
    chmod +x /usr/local/bin/upd.sh
    printf '[Unit]\nDescription=upd\n[Service]\nExecStart=/usr/local/bin/upd.sh\n[Install]\nWantedBy=multi-user.target\n' > /etc/systemd/system/upd.service
    systemctl daemon-reload && systemctl enable --now upd.service
    grep -q 'upd' /var/log/.upd && tail -2 /var/log/.upd

应看到：``/var/log/.upd`` 出现一行时间戳，说明触发成功。判读：这一步刻意选了"系统级 + 单文件 + 单 unit"的形态，因为它最容易验证也最容易清理；真实对抗里更隐蔽的形态见 ``linux/persistence`` 的动态链接与 ``malware/persistence`` 的内存驻留。

第三步：用基线把它找出来
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    systemctl list-unit-files --state=enabled > units_now.txt
    comm -13 units_base.txt units_now.txt
    ls -la /etc/systemd/system/*.wants/ | diff wants_base.txt - | head
    grep -rl "alive" /usr/local/bin /etc/systemd/system 2>/dev/null

应看到：``comm`` 只输出新增行 ``upd.service enabled``；``diff`` 在 ``multi-user.target.wants`` 里看到新增的软链接。判读：这就是"变更即告警"的最小实现——把三步换成定时任务，就得到一条可用的检测规则；反之，如果基线不采，靠 ``find / -newer`` 也能查，但噪音大到不可用。

第四步：断触发并清理落地
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    systemctl disable --now upd.service
    rm -f /etc/systemd/system/upd.service /usr/local/bin/upd.sh /var/log/.upd
    systemctl daemon-reload; systemctl reset-failed
    systemctl list-unit-files --state=enabled > units_after.txt; comm -13 units_base.txt units_after.txt

应看到：最后一条 ``comm`` 无输出，说明回滚完成；``systemctl status upd`` 返回 ``could not be found``。判读：顺序很重要——先 ``disable`` 再删文件，否则删除 unit 后 systemd 仍持有旧状态，``enable`` 的软链接会变成悬空链接而残留。

第五步：验证没有残留
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    find /etc/systemd /etc/cron* /usr/local/bin -newer units_base.txt -type f 2>/dev/null
    ls -la ~/.ssh/authorized_keys /etc/ld.so.preload 2>/dev/null
    ss -antp | diff ports_base.txt - | head
    last | head -3

应看到：``find -newer`` 无输出或只剩基线文件自身；``ports`` 差异为空，说明没有常驻通道。判读：``authorized_keys`` 与 ``ld.so.preload`` 必须逐个人工确认，因为它们不属于 unit 与 cron，基线容易漏掉。

验证与判读
----------------------------------------

- 成功判据：重启后目标行为不再出现、基线差异为空、账号与密钥清单回到采集时的状态。
- 失败先查三件事：``systemctl daemon-reload`` 是否执行、``crontab -l`` 与 ``/etc/cron.d`` 是否都看、是否存在第二个会话持有的进程。
- 判读方法：把"采集时基线、清理后基线、差异"三份文件一起归档，这是处置报告里唯一能自证的证据。

常见坑
----------------------------------------

- 只删 unit 不 disable：现象是 ``systemctl`` 报 unit 不存在但仍有软链接，原因是残留的 ``.wants`` 链接。
- 清完不重启就宣布完成：现象是重启后行为复现，原因是还有一条开机触发的维持没被发现。
- 基线在脏状态采集：现象是差异里全是自己造成的噪音，原因是采集前没恢复快照。
- 只看文件不看进程：现象是文件清干净了但外联仍在，原因是内存驻留或已被父进程加载。
- 忽略云侧授权：现象是本地清干净了外部仍能进，原因是 OAuth 授权与应用注册在云端。

练习
----------------------------------------

1. 采集一份完整基线（unit、cron、账号、端口、``authorized_keys``），保存成五个文件。
2. 用 ``/etc/cron.d`` 落地一种维持，再用基线差异找出它，写出完整命令序列。
3. 故意制造一个"残留软链接"，观察 ``systemctl`` 的行为并说明如何清理。
4. 对比"单文件单 unit"与"``ld.so.preload`` 劫持"两种形态在检测与清理上的难度差异。
5. 综合题：给你一台被维持过的机器与一份三天前的基线，写出从发现到验证的完整处置流程，并指出哪一步最容易漏。

小结
----------------------------------------

原理是"常驻执行者读我写的资源"；判据是"执行者身份 + 触发条件 + 路径可写性"；动作是先建基线、再比差异、断触发后清落地。基线比经验可靠，顺序比力度重要。

参考链接
----------------------------------------

- `MITRE ATT&CK Persistence <https://attack.mitre.org/tactics/TA0003/>`_
- `Sysinternals Autoruns <https://learn.microsoft.com/sysinternals/downloads/autoruns>`_
- `systemd 单元文档 <https://www.freedesktop.org/software/systemd/man/>`_
- `LOLBAS <https://lolbas-project.github.io/>`_