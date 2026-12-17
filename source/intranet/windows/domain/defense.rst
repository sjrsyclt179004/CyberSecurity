防护
========================================

本节导学
----------------------------------------

学完本节，你能把域内防护拆成"收敛攻击面、覆盖检测面、保留响应能力"三件事，能逐项检查审计策略、特权组、LAPS、GPO 变更与日志保留，并给出一份可验证的加固清单。前置知识是 ``windows/domain/atkmap`` 的路径思路。真实工作中，防护的成败取决于"每一跳是否留痕"，而不是装了多少设备。

概念
----------------------------------------

域内防护不是"上一个设备"，而是三件事的组合：收敛攻击面（少给可被利用的入口）、覆盖检测面（每个入口都留下可判读的记录）、保留响应能力（发现后能定位、能回滚、能取证）。

类比：一家银行不会只装一道防盗门。它有门禁（身份与特权收敛）、有监控（审计与行为建模）、有巡查（频率异常告警）、有保险柜（凭据保护），还要有事后对账（日志留存与复盘）。任何一层缺失，损失都会从"未遂"变成"得手"。

因果链：域把身份集中，所以攻击者的最优路径一定是"拿一个低权限身份，再沿配置错误往上爬"。防护的重点因此不在堵漏洞，而在让每一跳都变贵：跳一次要留一条记录，跳两次就被频率模型抓住。

关键对象与属性
----------------------------------------

- 身份与特权：Domain Admins、Enterprise Admins、Protected Users 组、受管服务账户（gMSA）、LAPS 托管的本地管理员口令。
- 策略载体：组策略对象（GPO）用于统一下发安全选项、审计策略、防火墙规则与软件限制；域控等高危主机应单独建 OU 与 GPO 链接。
- 检测数据源：Windows 安全日志（4624、4625、4672、4768、4769、5136）、Sysmon、PowerShell 4104、目录服务访问日志，以及 ATA 或 Defender for Identity 这类身份侧产品。
- 网络侧控制：统一配置防火墙策略，限制 SMB 与 RDP 的东西向访问，关闭不必要的高危服务。
- 终端侧控制：杀毒软件与 EDR、应用白名单、补丁基线。
- 频率基线：对"大量尝试登录"和"大量信息查询"建立阈值，这是区分扫描与正常运维最有效的单一指标。
- 白名单行为管理：对域控等高危账号限定"只能从哪些主机登录、只能执行哪些操作"，这是把"账号被盗"降级为"账号被盗但用不了"的关键一层。
- 边界与信任：域信任关系、ADCS 证书模板、只读域控，都是既有功能也是攻击面，需要单独清点。

检测点速查
----------------------------------------

每个攻击动作都对应一条可判读的遥测，先建立这张对照，再谈布防：

- 凭据窃取：LSASS 访问（Sysmon 10）、``RunAsPPL`` 状态、4662 目录访问。
- 票据滥用：4768/4769 的加密类型与 SPN、异常的 TGT 请求频率。
- 横向移动：4624 类型 3 与 10、服务创建（7045）、计划任务创建。
- 策略持久化：GPO 变更事件、SYSVOL 内脚本文件写入、5145 共享访问。
- 权限提升：4672 特权登录、组变更 4728/4732、账户控制位修改 4738。
- 目录测绘：短时间内大量 LDAP 查询与 ``samr`` 枚举，集中出现在同一源地址。
- 中继与投毒：LLMNR/NBNS 应答、445 连接来源集中、NTLM 认证失败激增。
- 后门账户：4720 账户创建、4732 组变更、以及新出现的 ``$`` 结尾账户。

观察命令
----------------------------------------

::

    auditpol /get /category:*
    Get-ADGroupMember "Protected Users" -Recursive | Select-Object SamAccountName
    Get-ADUser -Filter * -Properties ms-Mcs-AdmPwd | Where-Object { $_.'ms-Mcs-AdmPwd' } | Select-Object -First 5
    Get-GPO -All | Select-Object DisplayName,GpoStatus,ModificationTime
    Get-MpComputerStatus | Select-Object RealTimeProtectionEnabled,AntivirusSignatureLastUpdated

应看到：``auditpol`` 里"登录/注销""账户管理""目录服务访问""策略更改"应处于成功与失败都记录的状态；``Get-ADGroupMember`` 列出受保护用户；``Get-ADUser`` 的过滤结果为空说明 LAPS 可能未部署或未生效。

再看行为频率与特权使用。

::

    Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625} -MaxEvents 200 | Group-Object {$_.Properties[5].Value} | Sort-Object Count -Descending | Select-Object -First 5
    Get-WinEvent -FilterHashtable @{LogName='Security';Id=4672} -MaxEvents 50 | Group-Object {$_.Properties[1].Value} | Sort-Object Count -Descending | Select-Object -First 5
    Get-ChildItem "\\DC_IP\SYSVOL\DOMAIN.LOCAL\scripts" -Recurse

应看到：4625 按目标账户分组后能直接看出暴力破解的形状；4672 列出被授予高特权登录的账户；SYSVOL 的 scripts 目录里出现非计划内的脚本文件，是"通过策略下发"的前置动作。

判读：审计策略缺项比缺设备更致命，没有日志就没有检测。LAPS 属性为空说明本地管理员口令仍是统一弱口令，一台机器被攻破就等于全部机器被攻破。

常见配置错误
----------------------------------------

- 审计策略只开"成功"，失败登录与失败授权全无记录，导致暴力破解与横向尝试不可见。
- 域控与普通工作站放在同一 OU，组策略基线相同，域控被下发了不必要的软件与脚本。
- 用商业化防护工具代替流程：装了 ATA 却不看告警，等于只买了监控摄像头不装存储。
- 高危账号改密、权限提升没有独立告警，只依赖人工发现。
- GPO 下发自启动与计划任务时不做签名校验，任何人能改 GPO 就拿到全域执行权。
- 补丁与高危服务清单没有基线：SMBv1、LLMNR、NBT-NS 等仍默认开启。
- 日志保留期过短：默认按大小滚动，覆盖后无法回溯，攻击窗口一过就没有证据。

加固与验证
----------------------------------------

- 收敛：把域管移入 Protected Users，禁止其登录普通工作站；本地管理员口令交给 LAPS；关闭 SMBv1 与 LLMNR，统一由 GPO 下发。
- 检测：开启高级审计中的"审核目录服务访问""审核策略更改""审核进程创建（含命令行）"；对提权、高危账号改密与重置单独建规则。
- 监控 GPO 变更本身：新增或修改 GPO 链接、修改 SYSVOL 内脚本，都是"通过策略下发持久化"的前置动作。
- 补丁与基线：建立季度补丁窗口与高危服务清单，逐项验证而不是逐项勾选。
- 应急准备：关键日志保留 30 天以上并异地存储，定期做恢复演练，保证出事时数据还在。

验证命令：

::

    Get-GPO -All | Where-Object { $_.ModificationTime -gt (Get-Date).AddDays(-7) }
    Get-ADUser -Filter * -Properties PasswordLastSet | Where-Object { $_.PasswordLastSet -lt (Get-Date).AddDays(-180) } | Measure-Object
    Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol,EnableSecuritySignature
    Get-WinEvent -ListLog Security | Select-Object MaximumSizeInBytes,LogMode,RecordCount

应看到：第一条列出近七天被改过的 GPO，正常环境应只有计划内的变更；第二条给出超期未改密账户数量；第三条的 ``EnableSMB1Protocol`` 应为 ``False``；第四条给出安全日志的容量与保留策略，按大小滚动时 ``LogMode`` 为 ``Circular``。

判读：四组输出都"干净"才算加固到位。任何一条出现意外项，都应回到"是配置漂移还是有人动手"这个判断上，并保留原始日志作为证据。

参考链接
----------------------------------------

- `高级安全审计策略设置 <https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-audit-policy-settings>`_
- `Protected Users 安全组 <https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/protected-users-security-group>`_
- `Windows LAPS 概述 <https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview>`_
- `Microsoft Defender for Identity <https://learn.microsoft.com/en-us/defender-for-identity/what-is>`_
