加固检查
========================================

本节导学
----------------------------------------
学完这一节，你能对一台刚交付的服务器做完一轮系统加固，并用三条验证命令证明"改的配置真的生效"，而不是改完就算。
前置知识：``baseline`` 一节的基线条目管理、``vulnmgmt`` 一节的闭环思路。
真实工作里，加固的难点不是不知道要改什么，而是"改完没人验证、改错没人发现、下次交付又回到默认值"。

原理
----------------------------------------
加固检查是把默认配置里"为了易用而牺牲安全"的部分，逐项改到符合业务风险的取值，并把这个取值固化进交付流程。

类比：像新房交付后的水电验收。开发商给的是"能通电通水"，你要按自己家的用电负荷换成合适的空开、加装漏电保护、标好回路。不换也能住，但出问题就是大事。

因果链：因为默认配置面向通用场景，所以必然有放宽项；因为放宽项会被批量扫描利用，所以要逐项收敛；因为收敛会带来业务影响，所以要分级与灰度；因为变更会漂移，所以要能自动复验。四步走完，加固才是流程而不是一次性的运动。

分类与判断
----------------------------------------
按对象分四类，判据看"谁能改"：

- 网络设备：版本、管理面暴露、权限分级、日志、ICMP 响应。判据：管理面暴露在公网即高危。
- 操作系统：账号、口令策略、文件权限、日志、补丁、自启动。判据：空口令账号与 777 权限优先处理。
- 应用与中间件：FTP、SSH、数据库的认证与权限，以及版本隐藏、HTTP 动词、目录遍历、管理控制台。判据：匿名访问、root 直连、管理台可匿名访问都必须先关。

加固清单
----------------------------------------
网络设备：

- 及时检查系统版本号；敏感服务设置访问 IP/MAC 白名单；开启权限分级控制。
- 关闭不必要的服务；打开操作日志；配置异常告警；关闭 ICMP 回应。

Linux：

- 无用用户与用户组检查；空口令账号检查；用户密码策略（``/etc/login.defs``、``/etc/pam.d/system-auth``）。
- 敏感文件权限配置：``/etc/passwd``、``/etc/shadow``、``~/.ssh/``、``/var/log/messages``、``/var/log/secure``、``/var/log/maillog``、``/var/log/cron``、``/var/log/spooler``、``/var/log/boot.log``。
- 日志是否打开；及时安装补丁；开机自启（``/etc/init.d``）；检查系统时钟。

Windows：

- 异常进程、启动项、服务监控；配置系统日志。
- 用户账户：设置口令有效期、口令强度限制、口令重试次数；安装 EMET；启用 PowerShell 日志。
- 限制敏感后缀的下载与执行：ade, adp, ani, bas, bat, chm, cmd, com, cpl, crt, hlp, ht, hta, inf, ins, isp, job, js, jse, lnk, mda, mdb, mde, mdz, msc, msi, msp, mst, pcd, pif, reg, scr, sct, shs, url, vb, vbe, vbs, wsc, wsf, wsh, exe, pif。
- 限制会调起 wscript 的后缀：bat, js, jse, vbe, vbs, wsf, wsh。
- 域：限制将计算机加入域的权限；域账户使用最小权限原则；减少非必要高权限账户数量。

应用服务：

- FTP：禁止匿名登录；修改 Banner。
- SSH：是否禁用 root 登录；是否禁用密码连接。
- MySQL：文件写权限设置；用户授权表管理；日志是否启用；版本是否最新。

Web 中间件：

- Apache：版本号隐藏；版本是否最新；禁用部分 HTTP 动词；关闭 Trace；禁止 ``server-status``；上传文件大小限制；目录权限设置；是否允许路由重写；是否允许列目录；日志配置；配置超时时间防 DoS；非属主用户文件读写限制（httpd.conf、access.log、error.log）。
- Nginx：禁用部分 HTTP 动词；禁用目录遍历；检查重定向配置；配置超时时间防 DoS。
- IIS：版本是否最新；日志配置；用户口令配置；ASP.NET 功能配置；配置超时时间防 DoS。
- JBoss：jmx console 配置；web console 配置。
- Tomcat：禁用部分 HTTP 动词；禁止列目录；禁止 manager 功能；用户密码配置；用户权限配置；配置超时时间防 DoS。

密码管理策略：长度不少于 8 个字符；不存在于已有字典之中；不使用基于知识的认证方式。

关键动作清单
----------------------------------------
- 一份可执行清单：每项写检查命令、修复命令、影响面、是否可自动化。
- 一台样机先改：所有条目先在样机验证，再批量下发；分批重启，保留回滚脚本与旧配置文件。
- 复验命令与交付卡点：每条修复都配一条验证命令，固化进巡检脚本；新机器必须通过检查才能进生产。

落地步骤
----------------------------------------
**Step 1 先做账号与口令基线**

做什么：清掉无用与空口令账号，收紧口令策略。

::

    awk -F: '($2==""){print "EMPTY:"$1}' /etc/shadow
    awk -F: '($3==0){print "UID0:"$1}' /etc/passwd
    chage -l root | grep -Ei 'maximum|expires'
    grep -E '^PASS_MAX_DAYS|^PASS_MIN_LEN' /etc/login.defs

应看到：无 EMPTY、无多余 UID0、口令有效期与长度合理。判据：命令没输出不代表合规，还要跑 ``awk -F: '($7!~/nologin|false/)'`` 看可登录账号。

**Step 2 收敛 SSH**

做什么：禁 root 直登、禁密码认证、限来源。

::

    sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
    sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
    sshd -t && systemctl reload sshd
    sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'

应看到：``sshd -T`` 显示 ``no`` 与 ``no``。判据：配置文件改了但 ``sshd -T`` 仍是 yes，说明被 ``Include`` 的其它文件覆盖。

**Step 3 文件权限与日志**

做什么：敏感文件只给必要权限，确认日志在写。

::

    chmod 600 /etc/shadow && chmod 644 /etc/passwd
    stat -c '%a %n' /etc/shadow /etc/passwd ~/.ssh; systemctl is-active rsyslog auditd; grep -c "" /var/log/secure

应看到：权限为 600/644，服务 active，日志有内容。判据：``~/.ssh`` 为 755 时私钥可能被其他用户读取。

**Step 4 中间件加固**

做什么：隐藏版本、关危险功能、限上传。

::

    # Nginx
    server_tokens off;
    autoindex off;
    client_max_body_size 10m;
    # Apache
    ServerTokens Prod
    TraceEnable Off
    # Tomcat：删除 webapps 下的 manager 与 docs

应看到：``curl -sI https://TARGET`` 不返回具体版本号。判据：改了配置未 reload，验证时看到的还是旧行为。

**Step 5 批量下发与复验**

做什么：用配置管理批量执行，并跑巡检脚本。

::

    ansible-playbook -i inventory harden.yml --check
    ansible-playbook -i inventory harden.yml
    bash verify_hardening.sh | tee RESULT_LOG/harden_$(date +%F).log

应看到：复验结果与清单逐条对应。判据：批量执行后有主机差异，说明有手工改动，要查变更记录。

效果验证
----------------------------------------
怎么证明加固真的生效，用四条证据：

- 命令可证：``sshd -T``、``stat``、``curl -I`` 三类输出与清单一致。
- 扫描可证：用基线扫描器（如 Lynis 或 OpenSCAP）复扫，命中项数量下降到目标值；对外端口与服务数量减少，管理面无法从公网直连。
- 交付不漂移：新交付的三台机器复验结果与标准完全一致。

失败时先查三件事：改的是不是最终生效文件（include 覆盖）；服务是否 reload；是否有配置管理工具在下次运行时把改动覆盖回去。

常见坑
----------------------------------------
- 只改配置不 reload：以为加固了，实际仍在跑旧配置。
- 一次性运动：今天加固完，三个月后新机器全是默认值。
- 禁用密码认证但没先铺密钥：把自己锁在门外。
- 关服务不评估依赖、权限改得太狠：前者业务第二天报障，后者日志目录属主变了写不进去，故障时没有日志。

练习
----------------------------------------
1. 对一台测试机跑账号与口令基线检查，列出三个问题并修复。
2. 关闭 SSH 的 root 直登与密码认证，用密钥成功登录一次。
3. 加固 Nginx（隐藏版本、关目录列表、限制上传大小）并逐条验证。
4. 组合题：写一个复验脚本覆盖 SSH、权限、日志、中间件四类共八项，输出通过/失败统计。

小结
----------------------------------------
原理是把默认放宽项按风险逐条收敛并固化进交付流程，判据是命令可证、扫描可证、攻击面收敛、交付不漂移，动作是先样机后批量、每改一条配一条验证。

参考链接
----------------------------------------
- `CIS Benchmarks <https://www.cisecurity.org/cis-benchmarks>`_
- `Microsoft 安全基线 <https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines>`_
- `Nginx 安全控制 <https://nginx.org/en/docs/>`_
- `MITRE ATT&CK：账户发现 <https://attack.mitre.org/techniques/T1087/>`_