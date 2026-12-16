调试与利用脚本
========================================

gdb 与插件
----------------------------------------
- ``pwndbg`` 与 ``gef`` 提供 ``checksec``、``heap``、``telescope``、``cyclic`` 等命令
- fork 型程序需 ``set follow-fork-mode child`` 才能跟进子进程
- 断点定位：``b *main+42``、``b *0x4011a2``、``catch syscall execve``
- 查看内存：``x/40gx $rsp``、``telescope $rsp 40``、``x/s ADDRESS``
- 其他常用：``info registers``、``vmmap``、``search -t string "/bin/sh"``

::

    gdb -q ./vuln
    (gdb) set follow-fork-mode child
    (gdb) b *main+42
    (gdb) run
    (gdb) telescope $rsp 40
    (gdb) vmmap
    (gdb) x/s 0x402010

core dump 分析
----------------------------------------
- ``ulimit -c unlimited`` 后崩溃会生成 core，用 ``gdb ./vuln core`` 直接回到崩溃现场
- ``bt`` 看调用栈，``frame N`` 切栈帧，``info frame`` 看保存的返回地址
- 崩溃地址可反推覆盖偏移：``cyclic -l ADDRESS``
- 容器中需确认 ``/proc/sys/kernel/core_pattern`` 与磁盘配额，否则 core 不会落地

pwntools 常用 API
----------------------------------------
- 进程与连接：``process``、``remote``、``gdb.debug``、``gdb.attach``
- 交互：``send``、``sendline``、``sendlineafter``、``recvuntil``、``recvline``
- 打包：``p32``、``p64``、``u32``、``u64``，``flat`` 自动拼接与填充
- 地址：``ELF`` 的 ``plt``、``got``、``symbols``，``ROP`` 的 ``find_gadget``
- 泄露处理：读 6 字节补零再解包，是 x86-64 地址泄露的标准写法

::

    from pwn import *

    context(log_level="info")
    elf = ELF("./vuln")
    libc = ELF("./libc.so.6")
    io = remote("HOST", PORT)            # 本地调试改为 process("./vuln")

    io.recvuntil(b"name: ")
    io.sendline(b"%7$p")
    leak = int(io.recvline().strip(), 16)
    libc.address = leak - libc.symbols["puts"]
    print(hex(libc.address))
    io.interactive()

本地与远程衔接
----------------------------------------
- 同一份脚本用参数切换 ``process`` 与 ``remote``，避免两份代码逐渐不一致
- 本地用题目提供的 libc 与对应的 ``ld`` 复现远程环境，减少偏移误差
- 差异排查顺序：libc 版本、``ldd`` 输出、编译选项，最后才怀疑脚本逻辑
- 远程无回显时先确认网络与端口，再检查超时、重连与缓冲区大小

脚本工程化
----------------------------------------
- 偏移、gadget、函数地址定义为常量或从 ``ELF`` 读取，不写死在 payload 里
- 每个阶段单独成函数（泄露、打链、取 shell），便于替换与复用
- 打印中间值并保留日志，失败时能定位是哪一步与预期不符
- 只在授权靶场与自有环境中运行，远程目标需明确边界与时间窗口

参考链接
----------------------------------------
- `pwntools 文档 <https://docs.pwntools.com/>`_
- `pwndbg <https://github.com/pwndbg/pwndbg>`_
- `gef <https://github.com/hugsy/gef>`_