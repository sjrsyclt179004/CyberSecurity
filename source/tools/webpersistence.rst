Web持久化
========================================

WebShell管理工具
----------------------------------------
- `菜刀 <https://github.com/Chora10/Cknife>`_
- `antSword <https://github.com/antoor/antSword>`_
- `冰蝎 <https://github.com/rebeyond/Behinder>`_ 动态二进制加密网站管理客户端
- `weevely3 <https://github.com/epinna/weevely3>`_ Weaponized web shell
- `Altman <https://github.com/keepwn/Altman>`_ the cross platform webshell tool in .NET
- `Webshell Sniper <https://github.com/WangYihang/Webshell-Sniper>`_ Manage your website via terminal
- `quasibot <https://github.com/Smaash/quasibot>`_ complex webshell manager, quasi-http botnet

WebShell
----------------------------------------
- `webshell <https://github.com/tennc/webshell>`_
- `PHP backdoors <https://github.com/bartblaze/PHP-backdoors>`_
- `php bash - semi-interactive web shell <https://github.com/Arrexel/phpbash>`_
- `Python RSA Encrypted Shell <https://github.com/Eitenne/TopHat.git>`_
- `b374k - PHP WebShell Custom Tool <https://github.com/b374k/b374k>`_
- `JSP Webshells <https://github.com/threedr3am/JSP-Webshells>`_
- `MemShellDemo <https://github.com/jweny/MemShellDemo>`_

内存马
----------------------------------------
内存马指不落地文件、直接注入运行中 Web 容器的后门。与 JSP WebShell 相比，它不产生新文件，重启后失效，但存活期间很难通过文件扫描发现。

常见类型（以 Java 为例）：

- Servlet / Filter / Listener 动态注册
- Tomcat Valve、Pipeline 注入
- Spring Interceptor / Controller 动态注册
- Agent 型：通过 ``java.lang.instrument`` 修改已加载类
- 反序列化型：借助漏洞在处理链上注册可控组件

流量特征：

- 冰蝎类：请求与响应为加解密后的二进制，密钥来自协商或内置
- 哥斯拉类：固定格式的加密载荷，常见特定参数名与 Cookie
- 通用特征：同一 URL 的请求体与响应体长度呈现规律、UA 固定、不加载静态资源

检测方向：

- 对比容器与框架的注册表，找出非预期的 Filter / Servlet / Listener
- JVM 层排查：用 ``arthas`` 的 ``sc``、``jad`` 查看可疑类的来源
- 查杀工具：基于内存遍历的 memshell scanner 一类工具
- 运行时检测：动态注册组件、新增类加载、异常的加解密调用

排查时先做内存快照与类列表导出，再重启服务，避免直接删文件导致线索丢失。

Web后门
----------------------------------------
- `pwnginx <https://github.com/t57root/pwnginx>`_
- `Apache backdoor <https://github.com/WangYihang/Apache-HTTP-Server-Module-Backdoor>`_
- `SharpGen <https://github.com/cobbr/SharpGen>`_  .NET Core console application that utilizes the Rosyln C# compiler to quickly cross-compile .NET Framework console applications or libraries
- `IIS-Raid <https://github.com/0x09AL/IIS-Raid>`_ A native backdoor module for Microsoft IIS
