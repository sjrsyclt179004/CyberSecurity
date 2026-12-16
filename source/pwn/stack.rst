栈溢出
========================================

栈帧与返回地址
----------------------------------------
- 调用约定：x86-64 下前六个整型参数依次走 ``rdi``、``rsi``、``rdx``、``rcx``、``r8``、``r9``，其余压栈
- 函数入口执行 ``push rbp; mov rbp, rsp; sub rsp, N`` 建立栈帧，局部缓冲区位于 ``rbp-N``
- 返回地址保存在 ``rbp+8``，``leave; ret`` 时从栈上弹出
- 写入超过缓冲区长度就会覆盖保存的 ``rbp`` 与返回地址
- 32 位环境参数走栈，偏移计算与 64 位不同，不能混用

溢出点识别
----------------------------------------
- 危险函数：``strcpy``、``strcat``、``sprintf``、``gets``、长度可控的 ``memcpy``、``read``
- 手写循环拷贝缺少边界检查，栈上变长数组（VLA）长度未校验
- 编译期信号：是否开启 ``-fstack-protector``，是否用 ``-z execstack`` 放开栈执行
- 用 ``objdump -d`` 或反编译确认缓冲区大小，据此推断可控数据与返回地址的距离

偏移计算
----------------------------------------
用固定模式确定覆盖长度：

::

    cyclic 200 > pattern.txt
    gdb -q ./vuln
    (gdb) run < pattern.txt
    (gdb) cyclic -l 0x6161616c

偏移确定后 payload 结构为：填充加新返回地址，再加后续参数或 ROP 链。

利用思路
----------------------------------------
- ret2text：返回到程序内已有的后门函数或 ``system@plt``，需 PIE 关闭或已知基址
- ret2shellcode：栈或可写段可执行时直接跳转 shellcode，需 NX 关闭
- ret2libc：泄露 libc 中某函数的实际地址，算出基址后返回 ``system`` 与 ``/bin/sh``
- ret2csu：缺少合适 gadget 时借用 ``__libc_csu_init`` 的片段设置寄存器
- 栈迁移：可控空间不足时用 ``leave; ret`` 把栈搬到更大的缓冲区

利用脚本骨架
----------------------------------------

::

    from pwn import *

    context(arch="amd64", os="linux", log_level="debug")
    io = process("./vuln")                # 远程改为 remote("HOST", PORT)

    OFFSET = 0x48
    pop_rdi = 0x4012a3
    binsh = 0x402010
    system_plt = 0x401050

    payload = b"A" * OFFSET + p64(pop_rdi) + p64(binsh) + p64(system_plt)
    io.sendlineafter(b"> ", payload)
    io.interactive()

走 ret2libc 时，先用 ``puts`` 或 ``write`` 泄露 ``got`` 表中的真实地址，按已知偏移算出 libc 基址，再分两次交互完成利用。

常见坑
----------------------------------------
- 栈对齐：x86-64 的 ``movaps`` 要求 16 字节对齐，调用 ``system`` 前多放一个 ``ret`` 即可
- 坏字符：``0x0a``、``0x00`` 可能被输入函数截断，改用 ``send`` 而不是 ``sendline``
- 保护未确认：PIE 开启需先泄露地址，Canary 存在需先泄露 canary
- seccomp：沙箱只放开部分系统调用，``execve`` 不可用时改用 ``open``、``read``、``write`` 读 flag
- libc 不匹配：本地与远程 libc 版本不同会导致偏移错误，用题目提供的 libc 校验

参考链接
----------------------------------------
- `pwntools <https://github.com/Gallopsled/pwntools>`_
- `ROP Emporium <https://ropemporium.com/>`_
- `libc database <https://libc.rip/>`_