主机取证
========================================

主机取证回答的是“这台机器上发生了什么”。原则是先取易失数据、再取磁盘，动作全程留痕，结论可以复现。

采集对象
----------------------------------------
- 进程与线程：PID、父进程、命令行、镜像路径、启动时间、属主、加载模块。
- 网络连接：监听端口、已建立连接、对应进程、DNS 缓存、ARP 表、路由表。
- 登录会话：当前登录用户、登录类型、来源地址、登录时间、失败记录。
- 服务与驱动：名称、状态、可执行路径、启动类型、签名状态。
- 持久化位置：计划任务、启动项、Run 键、WMI 订阅、SSH 授权密钥、cron。
- 应用数据：浏览器历史与下载、邮件客户端、即时通信、最近打开文件。

易失性数据优先
----------------------------------------
内存、进程、网络连接、登录会话在关机或重启后消失；磁盘上的日志与文件相对稳定。通常顺序是内存、进程与网络、日志、磁盘镜像，每一步记录时间、执行人与结果哈希。

Windows 命令示例
----------------------------------------

::

    tasklist /v /fo csv > [CASE_DIR]\tasklist.csv
    netstat -anob > [CASE_DIR]\netstat.txt
    Get-CimInstance Win32_Service | Export-Csv [CASE_DIR]\services.csv
    schtasks /query /fo LIST /v > [CASE_DIR]\tasks.txt
    reg export "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" [CASE_DIR]\run.reg
    wevtutil epl Security [CASE_DIR]\security.evtx

Linux 命令示例
----------------------------------------

::

    ps -eo pid,ppid,user,lstart,cmd --forest > [CASE_DIR]/ps.txt
    ss -antp > [CASE_DIR]/ss.txt
    systemctl list-units --type=service --all > [CASE_DIR]/services.txt
    crontab -l -u [USER] > [CASE_DIR]/cron_[USER].txt
    cat /proc/[PID]/maps > [CASE_DIR]/maps_[PID].txt
    cp /var/log/auth.log [CASE_DIR]/

哈希与完整性记录
----------------------------------------
- 每个采集物计算 SHA-256，写入清单文件，清单本身再算一次哈希。
- 清单字段：案件编号、主机名与 IP、采集时间（UTC）、采集人、工具与版本、命令、输出哈希。
- 打包时保留原始权限与时间戳，存到只读介质或写保护盘，工作副本与归档副本分开。
- 不在受害机上直接运行分析工具，避免改变文件访问时间与系统状态。
- 现场照片、截图与命令输出一并保留，作为过程证据。

参考链接
----------------------------------------
- `Sysinternals Suite <https://learn.microsoft.com/en-us/sysinternals/>`_
- `NIST SP 800-86：电子取证指南 <https://csrc.nist.gov/pubs/sp/800/86/final>`_
- `MITRE ATT&CK：Live Off the Land <https://attack.mitre.org/techniques/T1218/>`_