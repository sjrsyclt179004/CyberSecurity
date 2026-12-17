参考链接
========================================

本节导学
----------------------------------------
学完这一页，你能在两个链接之间快速定位方向：官方文档查行为与签名，社区文章查思路与手法。
前置知识：无特殊要求，读之前最好已经过一遍 ``language/php/index`` 的知识地图。
本页按主题分组，失效链接按标题搜索即可，不要停在打不开的页面上。

用途与判据
----------------------------------------
本页是 PHP 安全方向的资料索引，按主题分组，用来在"知道要看什么但不知道去哪找"时定位原文。
判据是"读哪一组"：要绕过限制看 Bypass 组；要写 webshell 看 WebShell 组；要查内核行为看运行机制组。链接会失效，遇到打不开的直接按标题搜索，不要停留在失效页面上。

Bypass
----------------------------------------
- `How to bypass disable_functions and open_basedir <https://www.tarlogic.com/blog/how-to-bypass-disable-functions-and-open_basedir/>`_
- `Bypass Disable Functions Shell <https://github.com/l3m0n/Bypass_Disable_functions_Shell>`_
- `Linux 提权与 LD_PRELOAD 说明 <https://man7.org/linux/man-pages/man8/ld.so.8.html>`_

Tricks
----------------------------------------
- `PHP wrappers 与流封装协议 <https://www.php.net/manual/en/wrappers.php>`_
- `PHP 反序列化与原生类利用 <https://www.php.net/manual/en/language.oop5.magic.php>`_
- `Surprising CTF task solution using php://filter <https://gynvael.coldwind.pl/?id=671>`_
- `PHP 类型比较表 <https://www.php.net/manual/en/types.comparisons.php>`_

WebShell
----------------------------------------
- `PHP htaccess 注入备忘单 <https://github.com/sektioneins/pcc/wiki/PHP-htaccess-injection-cheat-sheet>`_
- `PHP WebShell 变形技术总结 <https://www.freebuf.com/articles/web/155891.html>`_
- `不含数字和字母的 webshell <https://www.leavesongs.com/PENETRATION/webshell-without-alphanum.html>`_
- `PHP 恶意代码分析实践 <https://blog.manchestergreyhats.co.uk/2018/11/07/php-malware-examination/>`_

Phar
----------------------------------------
- `Black Hat 2018: PHP Unserialization Vulnerability <https://i.blackhat.com/us-18/Thu-August-9/us-18-Thomas-Its-A-PHP-Unserialization-Vulnerability-Jim-But-Not-As-We-Know-It-wp.pdf>`_
- `Phar 与 Stream Wrapper 造成 PHP RCE 的挖掘 <https://blog.zsxsoft.com/post/38>`_
- `PHP: Phar 与对象元数据 <https://www.php.net/manual/en/phar.using.object.php>`_
- `利用 phar 扩展反序列化漏洞攻击面 <https://paper.seebug.org/680/>`_

运行机制
----------------------------------------
- `PHP Internals Book: 生命周期 <https://www.phpinternalsbook.com/php7/extensions_design/php_lifecycle.html>`_
- `PHP 7 内核剖析 <https://github.com/pangudashu/php7-internal>`_
- `php-src 源码仓库 <https://github.com/php/php-src>`_

加固与配置
----------------------------------------
- `PHP: 核心 php.ini 指令 <https://www.php.net/manual/en/ini.core.php>`_
- `PHP: 文件系统安全 <https://www.php.net/manual/en/security.filesystem.php>`_
- `OWASP: PHP 配置速查 <https://cheatsheetseries.owasp.org/cheatsheets/PHP_Configuration_Cheat_Sheet.html>`_

版本与公告
----------------------------------------
- `PHP: 8.0 不兼容变更 <https://www.php.net/manual/en/migration80.incompatible.php>`_
- `PHP: 已废弃功能列表 <https://www.php.net/manual/en/deprecated.php>`_

使用建议
----------------------------------------
1. 先读官方手册对应章节，把行为与版本搞清楚，再看二手文章里的技巧
2. 技巧类文章要注意写作时的 PHP 版本，7.0 之后 ``/e``、``assert`` 字符串、``create_function`` 都已失效
3. 内核类文章用于解释"为什么会这样"，不是用来直接抄 payload 的
4. 引用结论时带上版本与出处，避免把某个老版本的特性当成通用结论

参考链接
----------------------------------------
- `PHP 官方手册 <https://www.php.net/manual/en/>`_
- `OWASP Cheat Sheet Series <https://cheatsheetseries.owasp.org/>`_
- `PHP Internals Book <https://www.phpinternalsbook.com/>`_
