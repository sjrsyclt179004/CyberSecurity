ROP
========================================

基本原理
----------------------------------------
ROP（Return-Oriented Programming）在 NX 开启、栈不可执行时复用已有代码片段：每个 gadget 以 ``ret`` 结尾，栈上的返回地址被逐条消费，效果等价于一段自定义指令序列。

- 栈上的地址串就是链，执行流按链的顺序跳转
- gadget 来自程序中已有的指令序列，不需要注入新代码
- 构造本质是“先用 pop 设置寄存器，再跳到目标函数”
- 与 JOP 相比，ROP 最稳定，也最容易自动化生成

gadget 搜索
----------------------------------------
- ``ROPgadget --binary ./vuln --only "pop|ret"``：列出常用 gadget
- ``ropper --file ./vuln --search "pop rdi"``：语义检索并可直接构链
- pwntools 的 ``ROP`` 模块可按 ELF 自动构建链
- 关注副作用：``pop rdi; ret`` 干净，而 ``add rsp, 8; ret`` 会吞掉一个元素
- 静态链接程序 gadget 多，动态链接可借用 libc 中的 gadget

::

    ROPgadget --binary ./vuln --only "pop|ret" | grep rdi
    ropper --file ./vuln --search "pop rdi; ret"
    one_gadget /lib/x86_64-linux-gnu/libc.so.6

链构造
----------------------------------------
以调用 ``system("/bin/sh")`` 为例：

::

    payload  = b"A" * OFFSET
    payload += p64(pop_rdi) + p64(binsh)
    payload += p64(ret)                  # 栈对齐
    payload += p64(system)

- 参数超过寄存器数量时继续放栈，遵循调用约定
- 连续调用多个函数时保证每段之间栈平衡
- 常见模式是“泄露地址、返回主函数、再打一次”，把一次漏洞用两遍

ret2csu 与 SROP
----------------------------------------
- ret2csu：借用 ``__libc_csu_init`` 中的两段代码设置 ``rdi``、``rsi``、``rdx`` 并调用函数指针，适用于 gadget 稀缺的静态程序
- SROP：通过 ``sigreturn`` 让内核按伪造的 ``sigcontext`` 恢复寄存器，一次即可设置全部寄存器
- SROP 前提是能触发 ``sigreturn``\ （``syscall`` gadget 配合 ``rax=15``）并控制栈上的帧
- 两者都是 gadget 不足时的替代方案，核心仍是先控制寄存器再触发系统调用

栈迁移
----------------------------------------
- 可控空间不足时，把栈搬到堆或 ``bss`` 上更大且可控的缓冲区
- 典型片段是 ``leave; ret``：``rsp`` 取 ``rbp``，随后 ``pop rbp`` 并 ``ret``
- 需要先让 ``rbp`` 指向伪造栈，常用 ``pop rbp; ret`` 配合已知的可写地址
- 迁移后原链全部失效，需在新栈上重新排布

绕过 NX 与 PIE 的组合
----------------------------------------
- NX 开启、PIE 关闭：直接 ROP 到 ``plt`` 或程序内 gadget，地址固定
- NX 与 PIE 均开启：先泄露某函数实际地址，算出基址后动态拼链
- 有 Canary：先泄露 canary 再溢出，注意 canary 末字节为 0
- 有 seccomp：改用 ORW 链读取 flag，只调用被允许的系统调用

参考链接
----------------------------------------
- `ROPgadget <https://github.com/JonathanSalwan/ROPgadget>`_
- `ropper <https://github.com/sashs/Ropper>`_
- `pwntools <https://github.com/Gallopsled/pwntools>`_
- `ROP Emporium <https://ropemporium.com/>`_
