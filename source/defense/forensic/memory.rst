内存取证
========================================

内存里保存着正在运行的进程、加载的模块、网络连接、解密后的凭据与未落盘的载荷。攻击者可以删掉磁盘上的文件、清理日志，但运行态的东西只存在于内存，直到关机或进程退出。

为什么内存最关键
----------------------------------------
- 无文件攻击：脚本、反射式加载、内存马只存在于进程内存中，磁盘上没有对应文件。
- 注入痕迹：合法宿主进程里挂着不属于它的可执行内存页与异常线程。
- 凭据与密钥：内存中的口令哈希、票据、会话凭据、解密后的配置与私钥。
- 运行状态：进程树、完整命令行、网络连接、已删除但仍被打开的文件句柄。
- 时间信息：进程创建与退出时间在内存中更精确，便于与磁盘时间线对齐。

获取方式
----------------------------------------
- Windows：用 WinPmem 生成原始内存镜像与分页文件镜像，支持从远端 Agent 拉取。
- Linux：LiME 以内核模块方式导出内存，或通过 ``/proc/kcore``\ 配合工具采集。
- 虚拟化平台：先做快照再导出内存，能同时保留磁盘与电源状态，证据最干净。
- 云主机：优先使用平台提供的内存转储能力，没有则退化为进程、网络与关键文件的现场采集。
- 采集要点：记录开始与结束时间、内存大小、工具版本，镜像与哈希同时产出。

分析框架
----------------------------------------
以 Volatility 3 为主，镜像版本与符号表要匹配：

::

    vol -f [MEMORY_IMAGE] windows.pslist
    vol -f [MEMORY_IMAGE] windows.pstree
    vol -f [MEMORY_IMAGE] windows.netscan
    vol -f [MEMORY_IMAGE] windows.cmdline
    vol -f [MEMORY_IMAGE] windows.malfind
    vol -f [MEMORY_IMAGE] windows.dlllist --pid [PID]
    vol -f [MEMORY_IMAGE] windows.hashdump

- 插件选择：先看进程与网络定位可疑 PID，再用内存页与命令行深入。
- 命中处理：把可疑内存区域 dump 成文件，算哈希后送静态与沙箱分析。
- Linux 镜像使用对应的插件前缀，重点关注隐藏进程、内核模块与网络连接。
- 结论要标注数据来源插件与偏移，便于他人复核。

时间线重建
----------------------------------------
- 用进程创建与退出时间、连接建立时间、注册表最后写入时间、文件时间戳交叉排序。
- 内存中的时间多为系统本地时间或 UTC，先统一时区再与磁盘时间线合并。
- 输出按时间排序的事件表，标注证据来源与提取方式，矛盾之处单独列出。

参考链接
----------------------------------------
- `Volatility 3 <https://github.com/volatilityfoundation/volatility3>`_
- `The Volatility Foundation <https://www.volatilityfoundation.org/>`_
- `WinPmem <https://github.com/Velocidex/WinPmem>`_
- `LiME <https://github.com/504ensicsLabs/LiME>`_