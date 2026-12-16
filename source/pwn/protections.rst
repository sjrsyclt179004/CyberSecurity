保护机制
========================================

NX
----------------------------------------
- 栈与堆标记为不可执行，注入的 shellcode 无法直接运行
- 检查：``checksec`` 输出中的 ``NX enabled``，等价于 ``readelf -lW`` 里 ``GNU_STACK`` 不含 ``RWE``
- 绕过方向：ROP、ret2libc、ret2csu，复用已有代码而非注入
- 关闭方式仅用于本地实验，编译参数为 ``-z execstack``

PIE
----------------------------------------
- 位置无关可执行文件，程序基址随机化，代码地址不再固定
- 检查：``checksec`` 的 ``PIE enabled``，``readelf -h`` 中类型为 ``DYN``
- 绕过方向：先泄露一个代码段或 libc 地址，算出基址后动态拼链
- 实践建议：本地先用 ``-no-pie`` 打通逻辑，再处理地址随机化

Canary
----------------------------------------
- 栈保护：函数返回前校验栈上的哨兵值，被覆盖即调用 ``__stack_chk_fail``
- 检查：``checksec`` 的 ``Canary found``，反汇编中可见 ``fs:0x28`` 的读取与比较
- 绕过方向：泄露 canary 后原样写回、改写 GOT 等不经过校验的结构、劫持不返回的控制流
- 弱点：只保护含数组或大缓冲区的函数，其余函数没有哨兵

ASLR
----------------------------------------
- 系统级随机化：栈、堆、共享库与可执行文件的加载基址
- 检查：``cat /proc/sys/kernel/randomize_va_space``，值为 2 表示完全随机化
- 影响：与 PIE 叠加后必须依赖信息泄露，关闭仅用于本地调试
- 相关：``ulimit -s unlimited`` 等配置会间接影响某些场景的可利用性

RELRO
----------------------------------------
- 部分 RELRO：``.got.plt`` 可写，GOT 劫持可用
- 完全 RELRO：GOT 启动后只读，需改 ``__free_hook``、``__malloc_hook``、``exit`` 处理链或返回地址
- 检查：``checksec`` 的 ``Full RELRO``，``readelf -lW`` 中存在 ``GNU_RELRO`` 段
- 结论：GOT 是否可写直接决定利用路径的选择

FORTIFY
----------------------------------------
- ``_FORTIFY_SOURCE`` 在编译期把部分函数替换为带长度检查的版本
- 检查：二进制中出现 ``__printf_chk``、``__memcpy_chk`` 一类符号
- 影响：检查失败直接 abort，但只在长度可静态推断时生效
- 绕过方向：寻找未经检查的调用路径，或利用检查逻辑自身的缺陷

如何选择利用路径
----------------------------------------

::

    checksec --file=./vuln
    readelf -hW ./vuln | grep Type
    readelf -lW ./vuln | grep -E "GNU_STACK|GNU_RELRO"
    objdump -d ./vuln | grep -c stack_chk

按顺序判断：

- NX 关闭：优先 shellcode，成本最低
- NX 开启、PIE 关闭：ret2text 或 ROP，地址固定
- PIE 开启：必须有泄露点，先做任意读或栈泄露
- Canary 存在：先泄露 canary，或找不触发校验的写入点
- 完全 RELRO：放弃 GOT，转向 hook、``exit`` 链或返回地址
- 存在 seccomp：改用 ORW 读取 flag

参考链接
----------------------------------------
- `checksec <https://github.com/slimm609/checksec.sh>`_
- `pwntools <https://github.com/Gallopsled/pwntools>`_
- `pwndbg <https://github.com/pwndbg/pwndbg>`_
- `How2Heap <https://github.com/shellphish/how2heap>`_