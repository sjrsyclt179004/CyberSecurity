文件读取
========================================

这一页解决什么问题
----------------------------------------
它是一份"读到文件之后读什么"的清单。

当你已经拿到一个能读文件的位置（``?file=``、``?page=``、``?template=``、下载接口），或拿到任意文件读取（LFI）能力时，来这一页挑目标文件：哪些文件能直接变成凭据、哪些能变成 shell、哪些能确认环境。

判据只有一句：读到的东西必须"能用于下一步"。版本号、路径这类信息属于低价值；凭据、源码、私钥属于高价值。

按价值分级
----------------------------------------
- 高：私钥、配置文件里的数据库口令、云厂商 AK/SK、CI 令牌、``.git/config`` 里的远端凭据。
- 中：源码（能找出更多漏洞）、日志（能读到他人的 token 或会话）、``.env``、``web.xml``。
- 低：``/etc/passwd``、``/etc/hosts``、版本文件。它们用于确认"读取成立"与"环境形态"，不单独构成危害。

先读一个低价值文件确认读取成立，再直奔高价值文件，别在清单里按顺序硬扫。

清单
----------------------------------------
用户目录下的敏感文件：

- ``.bash_history``、``.zsh_history``：命令历史，常含数据库口令与部署命令。
- ``.profile``、``.bashrc``：环境变量与别名，可能硬编码密钥。
- ``.gitconfig``：提交者信息与凭据助手配置。
- ``.viminfo``：编辑过的文件路径，等于一份"这台机器上有什么"的索引。
- ``.ssh/id_rsa``、``.ssh/authorized_keys``：私钥与可信公钥，读到私钥即等于拿到登录能力。
- ``passwd``\ （用户目录下的副本）：某些备份里会残留。

应用的配置文件：

- ``/etc/apache2/apache2.conf``、``/etc/nginx/nginx.conf``：站点根目录、包含的配置文件、反向代理目标。
- ``/etc/nginx/conf.d/*.conf``：upstream 与内部服务地址。
- ``.env``、``config.php``、``application.yml``、``settings.py``：数据库口令与第三方密钥，价值最高的一类。

应用的日志文件：

- ``/var/log/apache2/access.log``、``/var/log/nginx/access.log``：请求里可能带他人的 token 与 Cookie。
- ``/var/log/auth.log``、``/var/log/secure``：登录记录，可用于确认有哪些账号。
- 应用自身日志：异常堆栈里常含绝对路径与 SQL 语句。

站点目录下的敏感文件：

- ``.svn/entries``、``.git/HEAD``、``.git/config``：源码版本信息，配合工具可整份还原源码。
- ``WEB-INF/web.xml``：Java 应用的 servlet 映射与初始化参数。
- ``web.config``：IIS 的连接串与认证配置。
- ``.htaccess``：重写规则与访问控制，可用来找被隐藏的路径。

备份与临时文件：

- ``.swp``、``.swo``：vim 交换文件，含未保存内容。
- ``.bak``、``.old``、``~``：编辑器备份，常是未被过滤的源码。
- ``index.php~``、``index.php.bak``、``index.php.save``：同一文件的三个常见备份名。

其他：

- ``__pycache__/__init__.cpython-35.pyc``：字节码，可反编译回源码。
- ``/proc/self/environ``：当前进程的环境变量，含注入的配置。
- ``/proc/self/cmdline``：启动命令，暴露配置文件路径。
- ``/etc/hosts``、``/etc/resolv.conf``：内网域名与 DNS 配置。
- 容器环境：``/var/run/secrets/kubernetes.io/serviceaccount/token``、``/.dockerenv``。

可复制的验证命令
----------------------------------------
先用一个必然不存在的文件确认参数用途，再读一个已知文件确认读取成立：

::

    curl -s "http://TARGET/download?file=zzq123.txt"
    应看到：404 或统一的错误页

    curl -s "http://TARGET/download?file=../../../../etc/passwd"
    应看到：root:x:0:0:root:/root:/bin/bash —— 读取成立

确认之后按价值直奔目标（以 Java 应用为例）：

::

    curl -s "http://TARGET/download?file=../../../../opt/app/WEB-INF/web.xml"
    curl -s "http://TARGET/download?file=../../../../opt/app/.env"
    应看到：数据源配置、第三方密钥；读到即等于拿到下一跳凭据

判读要点
----------------------------------------
- 读到 ``/etc/passwd`` 只证明"能读"，报告里要写清危害需要往下走一步（读配置或源码）。
- 读到源码后先找配置文件与硬编码密钥，而不是逐行读业务逻辑。
- 读到日志时搜 ``token``、``Authorization``、``Cookie``，这类内容直接就是他人凭据。
- ``.git`` 存在时，用目录还原工具整份拉源码，比逐个文件读效率高得多。
- 容器环境优先读环境变量与 service account token，横向价值高于宿主文件。

常见坑
----------------------------------------
- 只读 ``/etc/passwd`` 就结束。它几乎总是可读，但不能单独证明危害。
- 忽略相对路径层级。不同深度的入口需要不同数量的 ``../``，先用已知文件校准。
- 备份文件按固定后缀硬试。要结合站点实际文件名（``index.php`` 对应 ``index.php.bak``）。
- 读到源码不会用。源码里真正有价值的是配置与密钥，不是业务分支。
- 忘了权限。进程以低权限运行时，``/etc/shadow`` 与私钥读不到，别把"读失败"当成"不存在"。

参考链接
----------------------------------------
- `PortSwigger: File path traversal <https://portswigger.net/web-security/file-path-traversal>`_
- `OWASP: Testing for Local File Inclusion <https://owasp.org/www-project-web-security-testing-guide/>`_
- `GTFOBins <https://gtfobins.github.io/>`_