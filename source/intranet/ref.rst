参考链接
========================================

本节导学
----------------------------------------

这一页是本章的延伸阅读清单，按"Windows 单机 → 域渗透 → 提权 → 协议 → 红队 → 内网 → C2 框架"分组，每条注明主题，方便你按当前卡住的位置直接跳转。它不是必读，而是"某个点想深挖时先去哪里"的索引；正文里的判据与命令，仍然以 ``info``、``lateral``、``persistence`` 为准。

使用判据
----------------------------------------

- 想搞清机制（为什么能打）→ 读协议与认证类文章，例如 Kerberos、MSRPC、NTFS 文件流。
- 想抄作业（怎么打）→ 读工具仓库与实战笔记，例如 UACMe、adsec、RedTeamManual。
- 想防御（怎么发现）→ 读官方文档与检测工程类博客，优先微软文档与 ATT&CK。
- 判断链接是否还值得读：看它有没有给出可复现的命令与日志字段，只有结论没有过程的尽量跳过。
- 二手笔记容易过期（工具改名、API 变更），关键结论一律回到官方文档复验。

Windows
----------------------------------------

- `Windows 威胁防护 <https://docs.microsoft.com/zh-cn/windows/security/threat-protection/>`_
- `文件寄生 NTFS文件流实际应用 <https://gh0st.cn/archives/2017-03-29/1>`_
- `Windows中常见后门持久化方法总结 <https://xz.aliyun.com/t/6461>`_
- `LOLBAS <https://lolbas-project.github.io/#>`_
- `渗透技巧 Windows单条日志的删除 <https://3gstudent.github.io/3gstudent.github.io/%E6%B8%97%E9%80%8F%E6%8A%80%E5%B7%A7-Windows%E5%8D%95%E6%9D%A1%E6%97%A5%E5%BF%97%E7%9A%84%E5%88%A0%E9%99%A4/>`_
- `windows取证 文件执行记录的获取和清除 <https://xz.aliyun.com/t/7155>`_
- `Getting DNS Client Cached Entries with CIM/WMI <https://www.darkoperator.com/blog/2020/1/14/getting-dns-client-cached-entries-with-cimwmi>`_
- `Windows单机Persistence <https://lengjibo.github.io/Persistence/>`_
- `Dumping RDP Credentials <https://pentestlab.blog/2021/05/24/dumping-rdp-credentials/>`_

域渗透
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- `绕过域账户登录失败次数的限制 <https://nosec.org/home/detail/2510.html>`_
- `域渗透总结 <https://mp.weixin.qq.com/s?__biz=Mzg3NzE5OTA5NQ==&mid=2247483807&idx=1&sn=59be50aa5cc735f055db596269a857ce>`_
- `got domain admin on internal network <https://medium.com/@adam.toscher/top-five-ways-i-got-domain-admin-on-your-internal-network-before-lunch-2018-edition-82259ab73aaa>`_
- `Mitigating Pass-the-Hash (PtH) Attacks <http://download.microsoft.com/download/7/7/A/77ABC5BD-8320-41AF-863C-6ECFB10CB4B9/Mitigating%20Pass-the-Hash%20(PtH)%20Attacks%20and%20Other%20Credential%20Theft%20Techniques_English.pdf>`_
- `域渗透学习笔记 <https://github.com/uknowsec/Active-Directory-Pentest-Notes>`_
- `Fundamentals of Active Directory Trust Relationships <https://qomplx.com/qomplx-knowledge-fundamentals-of-active-directory-trust-relationships/>`_
- `Kerberos的黄金票据详解 <https://www.cnblogs.com/backlion/p/8127868.html>`_
- `DCShadow explained <https://blog.alsid.eu/dcshadow-explained-4510f52fc19d>`_
- `Active Directory Security <https://adsecurity.org>`_
- `Kerberos AD Attacks Kerberoasting <https://blog.xpnsec.com/kerberos-attacks-part-1/>`_
- `Kerberos之域内委派攻击 <https://xz.aliyun.com/t/7517>`_
- `adsec：Active Directory 安全入门 <https://github.com/cfalta/adsec>`_
- `Attacking Active Directory <https://zer1t0.gitlab.io/posts/attacking_ad/>`_
- `Certified Pre-Owned：滥用 ADCS <https://www.specterops.io/assets/resources/Certified_Pre-Owned.pdf>`_
- `Microsoft Advanced Threat Analytics <https://docs.microsoft.com/zh-cn/advanced-threat-analytics/what-is-ata>`_

权限提升
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- `Windows内网渗透提权 <https://www.freebuf.com/articles/system/114731.html>`_
- `UACMe：绕过 Windows 用户账户控制 <https://github.com/hfiref0x/UACME>`_

协议
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- `DCERPC 协议资料 <https://github.com/dcerpc/dcerpc>`_
- `The dark side of Microsoft RPC protocols <https://redcanary.com/blog/msrpc-to-attack/>`_

RedTeam
----------------------------------------

- `RedTeamManual <https://github.com/klionsec/RedTeamManual>`_

内网
----------------------------------------

- `内网安全检查 <https://xz.aliyun.com/t/2354>`_
- `我所知道的内网渗透 <https://www.anquanke.com/post/id/92646>`_
- `从零开始内网渗透学习 <https://github.com/l3m0n/pentest_study>`_
- `渗透技巧 从Github下载安装文件 <https://xz.aliyun.com/t/1649/>`_
- `privileged file operation abuse on Windows <https://offsec.provadys.com/intro-to-file-operation-abuse-on-Windows.html>`_
- `脚本维权tips <https://xz.aliyun.com/t/4522>`_

C2 与框架
----------------------------------------

- `Cobalt Strike 系列笔记 <http://blog.leanote.com/post/snowming/Cobalt-Strike>`_
- `Cobalt Strike 免杀与纵深防御对抗 <https://xz.aliyun.com/t/4191>`_
- `MITRE ATT&CK Command and Control <https://attack.mitre.org/tactics/TA0011/>`_