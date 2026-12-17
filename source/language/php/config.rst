安全配置项
========================================

本节导学
----------------------------------------
学完这一页，你能对着一个 php.ini 逐项判断"这项该不该收紧"，并说清每项对应的利用面。
前置知识：函数禁用的实现见 ``language/php/disablefunc``；目录限制见 ``language/php/basedir``。
本页是配置速查，给的是"看哪几项、凭什么判断"，原理推导在各自的正文页。

用途与判据
----------------------------------------
本页是 PHP 安全相关配置项的速查表，用在两处：审计时逐项核对 php.ini 与目录级配置；拿 shell 后判断"还剩哪些限制"。
判据是"配置项有没有收紧到默认值之外"：``disable_functions`` 为空、``open_basedir`` 为空、``allow_url_include`` 为 On、``display_errors`` 为 On，四项里命中任何一项，就有对应的利用面。

函数与类限制
----------------------------------------
可通过 ``disable_functions`` 与 ``disable_classes`` 限制 PHP 可调用的函数和类。
::

    disable_functions = system,exec,shell_exec,passthru,popen,proc_open
    disable_classes = DirectoryIterator

实现上不是删除，而是把函数处理器换成报错 stub，所以运行时 ``ini_set`` 无效；绕过与判读见 ``language/php/disablefunc``。

目录访问限制
----------------------------------------
可通过 ``open_basedir`` 限制 PHP 可访问的目录，多个目录用冒号（Linux）或分号（Windows）分隔。
::

    open_basedir = /var/www/html:/tmp

它只约束走 PHP 文件函数的行为，子进程与部分扩展不受限；绕过见 ``language/php/basedir``。

远程引用限制
----------------------------------------
可通过 ``allow_url_include`` 限制远程文件包含，默认关闭。
可通过 ``allow_url_fopen`` 限制打开远程文件，默认开启。
::

    allow_url_fopen = Off
    allow_url_include = Off

两者作用不同：前者管 ``include`` 类语句，后者管 ``fopen``、``file_get_contents``。只关前者时 SSRF 仍成立，只关后者时 ``data://`` 仍可执行。

Session.Save
----------------------------------------
PHP 的 Session 默认 handler 为文件，存储在 php.ini 的 ``session.save_path`` 中，若存在任意读写文件的权限，则可修改或读取 session。从 ``phpinfo`` 中可获得 session 位置。
::

    session.save_path = /var/lib/php/sessions
    session.serialize_handler = php

判据：能读到 session 文件且写入内容可控，就等于可控一段序列化数据；``session.serialize_handler`` 为 ``php`` 时文件内容本身就是序列化串。

Session.Upload
----------------------------------------
PHP 默认开启 ``session.upload_progress.enabled``，该选项会导致生成上传进度文件，其存储路径可以在 ``phpinfo`` 中获得。
::

    session.upload_progress.enabled = On
    session.upload_progress.prefix = upload_progress_
    session.upload_progress.cleanup = On

那么可以构造特别的报文向服务器发送，在有 LFI 的情况下即可利用：请求里带上 ``PHP_SESSION_UPLOAD_PROGRESS``，PHP 会把文件名写进 progress 文件，配合包含点即可读到内容。``cleanup`` 为 On 时文件在请求结束即删，需要边传边包含。

其它常见项
----------------------------------------
- ``display_errors``：线上为 On 时错误信息直接回显路径与 SQL，是最省事的信息收集口
- ``expose_php``：为 On 时响应头带 ``X-Powered-By``，直接泄露版本
- ``log_errors`` 与 ``error_log``：决定错误是否落盘，落盘位置也常被写马
- ``file_uploads`` 与 ``upload_tmp_dir``：决定上传能力与临时文件位置
- ``max_execution_time``：限制长任务，做时间盲注时要考虑
- ``include_path``：相对路径 include 的查找顺序，被改过就等于被劫持

判读顺序
----------------------------------------
1. 先读 ``phpinfo`` 或 ``ini_get_all()``，把上面几项现状抄下来
2. 再区分"全局配置"与"目录级配置"，``.user.ini`` 与 ``.htaccess`` 可能覆盖前者
3. 最后看 SAPI，``mod_php`` 与 ``php-fpm`` 读的配置来源不同，改错文件等于没改

参考链接
----------------------------------------
- `PHP: 核心 php.ini 指令 <https://www.php.net/manual/en/ini.core.php>`_
- `PHP: Session 配置项 <https://www.php.net/manual/en/session.configuration.php>`_
- `PHP: 上传进度配置 <https://www.php.net/manual/en/session.upload-progress.php>`_
- `OWASP: PHP 配置速查 <https://cheatsheetseries.owasp.org/cheatsheets/PHP_Configuration_Cheat_Sheet.html>`_
