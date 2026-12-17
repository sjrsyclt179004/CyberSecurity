Sink
========================================

本节导学
----------------------------------------
学完这一页，你能把这份清单当检索表用：看到源码里的函数名就判断它是不是执行点，看到一条可利用记录就知道该回查哪个通道。
前置知识：``eval``、``assert``、``system`` 的差别见 ``language/php/webshell``；禁用机制见 ``language/php/disablefunc``。
本页只做索引与判据，不重复推导原理，需要过程时直接跳到对应正文页。

用途与判据
----------------------------------------
本页是执行类函数的速查清单，用在两个场合：审源码时把它当作"搜什么"的关键字表；写 payload 时按"目标还剩哪个通道"回来查。
判据只有一条：函数的参数是否会最终变成"一段 PHP 源码"或"一条系统命令"。是，就是 sink；否，就只是数据搬运。判断某个 sink 能不能用，再问三件事：函数是否存在、是否被 ``disable_functions`` 禁用、参数是否真的可控。

任意代码执行
----------------------------------------
- ``eval``：语言结构不是函数，禁不掉，参数是 PHP 源码
- ``assert``：PHP 7.2 起不再接受字符串表达式，8.0 起彻底不支持执行代码
- ``create_function``：内部就是 ``eval``，PHP 8.0 已移除
- ``call_user_func``：第一个参数是可控函数名时等价于任意调用
- ``call_user_func_array``：同上，参数以数组传入
- ``preg_replace``：``/e`` 修饰在 PHP 7.0 被移除，仍见于老系统
- ``mb_ereg_replace``：e 模式在 PHP 7.1 被废弃
- ``include`` 与 ``require``：配合伪协议可执行远程或内存中的数据

执行系统命令
----------------------------------------
- ``pcntl_exec``：需要 ``pcntl`` 扩展，常被漏禁
- ``exec``：返回最后一行输出，需要显式 echo
- ``passthru``：直接输出二进制安全的结果
- ``popen``：开一个管道，配合 ``fread`` 读结果
- ``shell_exec``：返回完整输出字符串
- ``system``：直接输出并返回最后一行
- ``proc_open``：最灵活，可控制 stdin、stdout、stderr
- 反引号：等价于 ``shell_exec``，纯符号形态更难匹配

Magic 函数
----------------------------------------
- ``__construct()``：构造对象时被调用，反序列化不会触发
- ``__destruct()``：销毁对象或脚本结束时被调用，POP 链最常见入口
- ``__call()``：调用不可访问或不存在的方法时被调用
- ``__callStatic()``：调用不可访问或不存在的方法时被调用
- ``__get()``：读取不可访问或不存在属性时被调用
- ``__set()``：给不可访问或不存在属性赋值时被调用
- ``__isset()``：对不可访问或不存在属性调用 ``isset`` 或 ``empty()`` 时被调用
- ``__unset()``：对不可访问或不存在属性进行 ``unset`` 时被调用
- ``__sleep()``：对象序列化时被调用
- ``__wakeup()``：对象反序列化时被调用；序列化串里声明的属性个数大于真实个数时会跳过它
- ``__toString()``：对象被转换成字符串时被调用
- ``__invoke()``：对象被以函数方式调用时被调用
- ``__set_state()``：调用 ``var_export()`` 导出类时被调用
- ``__clone()``：对象被 clone 时被调用
- ``__debugInfo()``：调用 ``var_dump()`` 打印对象时被调用

文件相关敏感函数
----------------------------------------
- ``move_uploaded_file``：上传落盘的最后一步，路径可控即任意写
- ``file_put_contents`` 与 ``file_get_contents``：读写一体，最常用的落地与读取点
- ``unlink``：删文件，配合 phar 时也是反序列化触发器
- ``fopen`` 与 ``fgets``：逐行读取，常用于读配置
- ``copy``：复制文件，两个参数都可控时可写任意位置

SSRF
----------------------------------------
- ``file_get_contents()``：支持 ``http://`` 与 ``file://``，最容易被当成"只是读文件"
- ``fsockopen()``：可打任意 TCP 端口，用于探测内网服务
- ``curl_exec()``：支持多种协议，且 ``file://`` 不受 ``open_basedir`` 约束
- ``fopen()``：与 ``file_get_contents`` 同源
- ``readfile()``：直接输出，适合把内网页面回显给攻击者

phar 触发点
----------------------------------------
只要参数能拼成 ``phar://``，下面这些函数都会解析归档里的 metadata。
- 元数据：``fileatime``、``filectime``、``filemtime``、``stat``、``fileinode``、``fileowner``、``filegroup``、``fileperms``
- 读写：``file``、``file_get_contents``、``readfile``、``fopen``、``parse_ini_file``、``unlink``、``copy``
- 判断存在：``file_exists``、``is_dir``、``is_executable``、``is_file``、``is_link``、``is_readable``、``is_writeable``、``is_writable``
- exif：``exif_thumbnail``、``exif_imagetype``
- gd：``imageloadfont``、``imagecreatefrom***``
- hash：``hash_hmac_file``、``hash_file``、``hash_update_file``、``md5_file``、``sha1_file``
- 文件与 URL：``get_meta_tags``、``get_headers``
- standard：``getimagesize``、``getimagesizefromstring``

原生类利用
----------------------------------------
- XSS：``Error`` 与 ``Exception`` 的 ``__toString`` 会把消息原样输出
- SSRF：``SoapClient`` 在反序列化时按 ``location`` 发起请求
- 读目录绕 ``open_basedir``：``DirectoryIterator`` 结合 ``glob://``
- XXE：``SimpleXMLElement`` 在解析外部实体时读文件

用法提示
----------------------------------------
- 搜源码时把关键词按"执行类 → 回调类 → 文件类"三组分别 grep，比一次全搜更容易定位。
- 找到 sink 只算一半，还要确认数据从入口到 sink 的路径上没有过滤，``trim``、``intval``、白名单都会断链。
- 判断"能不能执行代码"，看的是参数是不是源码；判断"能不能执行命令"，看的是参数是不是 shell 命令，两者不要混。

参考链接
----------------------------------------
- `PHP: 程序执行函数 <https://www.php.net/manual/en/ref.exec.php>`_
- `PHP: 魔术方法 <https://www.php.net/manual/en/language.oop5.magic.php>`_
- `PHP: 文件系统函数 <https://www.php.net/manual/en/ref.filesystem.php>`_
- `OWASP: PHP 安全配置速查 <https://cheatsheetseries.owasp.org/cheatsheets/PHP_Configuration_Cheat_Sheet.html>`_
