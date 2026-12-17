Kerberos的Windows实现
========================================

本节导学
----------------------------------------

学完本节，你能说清 Windows 域里一次认证要交换几次票据、SPN 注册在不同账户类型下意味着什么，能自己枚举域内 SPN 并判读票据里的加密类型，也能解释为什么"服务账户口令弱"会直接导致域内横向。前置知识是 ``windows/domain/domain`` 的域控定位与 ``windows/domain/user`` 的账户与组。真实工作中，Kerberos 相关的票据是域内最常被滥用、也最容易被审计发现的凭证形态。

原理
----------------------------------------

Kerberos 是域内的默认认证协议，权威服务是 KDC，也就是域控。它用"票据"代替口令反复传输：客户端先证明一次身份，拿到一张身份票；再用身份票去换具体服务的访问票；最后拿服务票访问服务。

生活化类比：进游乐园先验身份证换一张园区通票（TGT），想玩某个项目再用通票换该项目的入场券（服务票）。项目名就是 SPN——服务主体名称（ServicePrincipal Names），是服务实例（如 HTTP、SMB 等）的唯一标识符。

SPN 有两种注册位置：

- 注册在活动目录的机器账户下：当一个服务的权限为 Local System 或 Network Service 时，SPN 注册在机器账户下。
- 注册在活动目录的域用户账户下：当一个服务的权限为一个域用户时，SPN 注册在域用户账户下。

因果链：服务票是用**服务账户的口令派生密钥**加密的，而任何人只要能向 KDC 请求某服务的票据，就能拿到这段密文。于是"服务账户口令强度"变成了可离线攻击的环节——这就是 Kerberoasting 的全部逻辑。

分类与判断
----------------------------------------

按票据类型分：TGT（身份票，换票用）、服务票 TGS（访问某个 SPN）、票据授权票。判据是 ``klist`` 输出里 ``服务`` 列显示 ``krbtgt/DOMAIN.LOCAL`` 还是具体 SPN。

按 SPN 注册位置分：机器账户下（口令自动轮换、强度高）、用户账户下（口令人工设定、常偏弱）。判据是 ``setspn -Q`` 之后确认账户类型。

按加密类型分：RC4-HMAC（etype 23）、AES128/AES256（etype 17/18）。判据是票据请求事件的加密类型字段，RC4 出现在现代环境里本身就是可疑信号。

按账户可控性分：需要预认证的账户、被设置为"不需要 Kerberos 预认证"的账户。判据是 ``userAccountControl`` 是否含 ``DONT_REQ_PREAUTH``，这类账户可直接请求 AS-REP 密文。

前置知识速查
----------------------------------------

- 票据缓存：``klist`` 列出当前会话票据，``klist purge`` 清空。
- 域名与 KDC：``nltest /dsgetdc:DOMAIN.LOCAL``，或 ``Get-ADDomain | Select-Object PDCEmulator``。
- SPN 查询：``setspn -T DOMAIN.LOCAL -Q */*``。
- 账户属性：``Get-ADUser USER -Properties servicePrincipalName,userAccountControl``。
- 时间同步：``w32tm /monitor``，Kerberos 默认容忍 5 分钟偏差。

环境准备
----------------------------------------

- 靶场：自建实验域 ``DOMAIN.LOCAL``，域控 ``DC_IP``；一台入域成员机跑 IIS 或 MSSQL，用其服务账户注册 SPN。
- 账户：普通域用户 ``DOMAIN\USER`` / ``PASS``；服务账户 ``svc_sql``，口令设为弱口令用于复现（实验结束后改回强口令）。
- 工具：Impacket 的 ``GetUserSPNs`` 与 ``GetNPUsers``、Rubeus、``setspn``。
- 前提：所有机器与域控时间偏差控制在 5 分钟内，否则连 TGT 都拿不到。

分步实操
----------------------------------------

第一步：确认 KDC 与时间
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    nltest /dsgetdc:DOMAIN.LOCAL
    w32tm /monitor
    Get-ADDomain | Select-Object DNSRoot,PDCEmulator

应看到：``nltest`` 返回 ``DC: \\DC01``；``w32tm /monitor`` 给出与域控的时间偏差，正常应在秒级。

判读：时间不同步时 Kerberos 直接拒绝，报错通常是 ``KRB_AP_ERR_SKEW``。这一步是所有后续操作的前提，跳过它会把时间问题误判成凭证问题。

第二步：查看当前票据
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    klist
    klist purge
    net use \\DC_IP\SYSVOL

应看到：``klist`` 里 ``krbtgt/DOMAIN.LOCAL`` 是 TGT，``cifs/DC_IP`` 是访问共享时自动换到的服务票；``klist purge`` 后列表清空，再访问共享会重新换票。

判读：票据缓存是"活凭证"。拿到一台机器的管理员权限后，缓存里的 TGT 可以直接复用，不需要知道口令——这正是票据窃取类攻击的价值所在。

第三步：枚举 SPN
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    setspn -T DOMAIN.LOCAL -Q */*
    Get-ADUser -Filter { ServicePrincipalName -ne "$null" } -Properties ServicePrincipalName,userAccountControl | Select-Object Name,ServicePrincipalName

应看到：形如 ``MSSQLSvc/host.DOMAIN.LOCAL:1433`` 的 SPN 列表；若同一个 SPN 出现在多个账户上，说明存在重复注册。

判读：SPN 注册在用户账户下的条目是重点关注对象，因为该账户的口令由人工维护。``userAccountControl`` 里若含 ``DONT_REQ_PREAUTH``，该账户还能被直接请求 AS-REP 密文。

第四步：请求服务票据并判读
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    impacket-GetUserSPNs DOMAIN/USER:PASS -dc-ip DC_IP -request
    Rubeus.exe kerberoast /outfile:hashes.txt

应看到：输出中每个 SPN 一行，后面跟着以 ``$krb5tgs$`` 开头的密文；密文头部标注了加密类型，``23`` 表示 RC4。

判读：这段密文是用服务账户密钥加密的，可离线爆破。判据是"能不能请求到票据"，而不是"能不能解密"——请求本身是合法操作，因此这类行为在日志里表现为正常的 4769 事件，检测要靠"同一账户短时间内大量不同 SPN 请求"这类频率特征。

第五步：不需要预认证的账户
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    impacket-GetNPUsers DOMAIN/USER:PASS -dc-ip DC_IP -request
    Get-ADUser -Filter { userAccountControl -band 4194304 } -Properties userAccountControl

应看到：``GetNPUsers`` 输出以 ``$krb5asrep$`` 开头的密文；LDAP 过滤条件命中账户控制位含 4194304 的账户，该位即 ``DONT_REQ_PREAUTH``。

判读：这类账户的 AS-REP 可以被任何人请求，密文同样可离线爆破，且不需要任何域内凭据就能发起（只要知道用户名）。判据是账户控制位，修复方式是重新启用预认证。

第六步：委派与票据用途
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    Get-ADComputer -Filter { TrustedForDelegation -eq $true } -Properties TrustedForDelegation
    Get-ADUser -Filter { TrustedToAuthForDelegation -eq $true } -Properties TrustedToAuthForDelegation
    Get-ADObject -Filter { ObjectClass -eq "computer" } -Properties msDS-AllowedToDelegateTo | Select-Object Name,msDS-AllowedToDelegateTo

应看到：被标记为可委派的机器与账户；``msDS-AllowedToDelegateTo`` 列出"可以代表用户去访问哪些 SPN"。

判读：委派把"一张票"升级成"以他人身份访问指定服务"的能力。约束委派配得越宽，横向路径越短；资源型约束委派则由目标机器侧控制谁能代表谁来访问。

第七步：用票据做认证
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

    impacket-getTGT DOMAIN/USER:PASS -dc-ip DC_IP
    set KRB5CCNAME=USER.ccache
    impacket-psexec -k -no-pass DC_IP

应看到：``getTGT`` 生成本地 ccache 文件，后续命令以票据而非口令完成认证；失败时会提示找不到票据或 SMB 签名要求。

判读：票据认证不传口令，因此不受"口令已改"的影响，但受票据有效期限制。默认 TGT 有效期 10 小时、可续期 7 天，这两个数字决定了你在目标环境里的操作窗口。

验证与判读
----------------------------------------

- 成功判据：能用票据而非口令完成一次远端认证，或能对某 SPN 拿到可离线爆破的密文。
- 失败先查三件事：时间偏差是否超过 5 分钟；SPN 是否注册在预期账户上；请求的加密类型是否被域策略禁用（RC4 常被关）。
- 日志判据：4768 是 TGT 请求，4769 是服务票请求，4771 是预认证失败。三条事件配合 ``klist`` 的本地视图，可以把"谁换了什么票"还原出来。
- 防御判据：服务账户改用 gMSA（口令自动轮换且 240 字节随机），SPN 尽量注册在机器账户下，禁用 RC4 并强制 AES。

常见坑
----------------------------------------

- 报 ``KRB_AP_ERR_SKEW``：现象是认证直接失败，原因是时间偏差超限，先同步时间。
- ``klist`` 为空却能用域账户访问：现象是看似无票据，原因是使用了 NTLM 而非 Kerberos。
- 请求服务票返回"找不到 SPN"：现象是 KDC 报错，原因是 SPN 拼写或端口不符。
- 爆破得到的口令无效：现象是解出明文却登录失败，原因是票据对应的是机器账户，口令由系统轮换。
- 忽略票据有效期：现象是操作到一半突然认证失败，原因是 TGT 过期未续。

练习
----------------------------------------

1. 用 ``klist`` 观察访问一次共享前后的票据变化，指出哪一张是 TGT、哪一张是服务票。
2. 枚举域内全部 SPN，按账户类型分成两类，说明哪一类更值得关注。
3. 对一个服务账户请求服务票并说明密文的加密类型，给出降低风险的两条措施。
4. 找出一个不需要预认证的账户，解释它的风险与修复方式。
5. 综合题：在用票据完成认证的前提下，说明为什么"改口令"无法终止已有会话，以及该怎样处置。

小结
----------------------------------------

原理是"一次身份票换多次服务票，服务票用服务账户密钥加密"，判据是"SPN 注册位置与加密类型"，动作是先同步时间、再枚举 SPN、最后按票据有效期规划操作窗口。

参考链接
----------------------------------------

- `Kerberos 身份验证概述 <https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview>`_
- `MITRE ATT&CK T1558 Steal or Forge Kerberos Tickets <https://attack.mitre.org/techniques/T1558/>`_
- `Impacket <https://github.com/fortra/impacket>`_
- `Rubeus <https://github.com/GhostPack/Rubeus>`_
