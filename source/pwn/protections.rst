保护机制
========================================

本节导学
----------------------------------------
- 学完能做到：跑一次 ``checksec`` 就把六项结果翻译成"这条题缺什么保护、该走哪条利用路线"，并能用 ``readelf``、``objdump`` 交叉验证，不被工具的误读带偏。
- 前置知识：栈溢出与偏移（见 ``stack``）、ROP 的动机（见 ``rop``）、ELF 的段与节概念（见 basic/code/asm）。
- 真实工作中的位置：拿到样本第一件事就是判保护，它决定后面几小时的方向。判错一次，payload 会一直在错的方向上调，时间全浪费。

原理
----------------------------------------
保护机制不是"让漏洞消失"，而是"让某一种利用手法失效"。攻击者的每一步都依赖一个前提：代码能执行、地址可预测、返回值不被检查、写入目标可写。每一项保护正好掐掉其中一个前提，于是利用方式被迫往下一层退化。

类比：像一栋楼的安保。NX 是把走廊铺成不能滑行的地面（你带的滑板用不了），PIE 是每天换楼号（你记不住目标门牌），Canary 是门框上贴了封条（动过就报警），RELRO 是把配电箱焊死（改不了线路），ASLR 是整栋楼随机搬家。每一道都不阻止"进门"，但都让"进门之后按计划行动"变难。

因果链：
1. NX 让"注入并执行自己的代码"这条路消失 → 只能复用已有代码（ROP）。
2. PIE 与 ASLR 让"地址写死"这条路消失 → 必须先泄露一个真实地址。
3. Canary 让"一路覆盖到返回地址"这条路消失 → 要么先泄露哨兵，要么改别的目标（GOT、函数指针）。
4. RELRO 让"改 GOT"这条路消失 → 转向 hook、``exit`` 链、返回地址。
5. 于是现代利用的固定套路是：找泄露 → 算基址 → 找一个可写且会被调用的指针 → 拼链。

分类与判断
----------------------------------------
按生效时机分：
- 编译期决定：Canary（``-fstack-protector``）、FORTIFY（``-D_FORTIFY_SOURCE``）、NX（``-z execstack`` 可关）。
- 链接/装载期决定：PIE（``-pie``/``-no-pie``）、RELRO（``-z relro`` 与 ``-z now``）。
- 运行期由系统决定：ASLR（``/proc/sys/kernel/randomize_va_space``）。

按"防注入"还是"防劫持"分：NX 防注入执行；Canary 防栈上连续覆盖；PIE 与 ASLR 防地址预测；RELRO 防 GOT 改写；FORTIFY 防长度失控的库函数调用。判据是：把这一项关掉，某种 payload 是否立刻变简单——会变简单，说明它正是拦这条路的那一项。

前置知识速查
----------------------------------------
1. ``checksec --file=BINARY``：输出 ``RELRO``、``Stack``、``NX``、``PIE``、以及 pwntools 版的 ``Canary``、``FORTIFY``。
2. ``readelf -hW BINARY | grep Type``：``EXEC`` 表示非 PIE，``DYN`` 表示 PIE 或共享库。
3. ``readelf -lW BINARY | grep -E "GNU_STACK|GNU_RELRO"``：``GNU_STACK`` 带 ``RWE`` 说明栈可执行。
4. ``objdump -d BINARY | grep -c stack_chk``：出现 ``__stack_chk_fail`` 说明启用了 Canary。
5. ``cat /proc/sys/kernel/randomize_va_space``：``0`` 关闭，``1`` 部分，``2`` 完全随机化。

环境准备
----------------------------------------
用同一份有溢出的源码，编出四种保护组合的样本：

::

    gcc -o c0 BINARY.c                                              # 发行版默认
    gcc -fno-stack-protector -no-pie -z execstack -o c1 BINARY.c    # 最弱：栈可执行
    gcc -fstack-protector-all -no-pie -o c2 BINARY.c                # 加 Canary
    gcc -fPIE -pie -fstack-protector-all -Wl,-z,relro,-z,now \
        -D_FORTIFY_SOURCE=2 -O2 -o c3 BINARY.c                      # 最强组合

逐份跑一遍对比：

::

    for f in c0 c1 c2 c3; do echo "== $f"; checksec --file=$f; done

应看到：``c1`` 的 ``NX disabled``、``c2`` 的 ``Canary found``、``c3`` 的 ``Full RELRO`` 与 ``PIE enabled``。
判读：四个样本的差别只在编译参数，代码逻辑完全一样。这说明保护是"环境属性"，讨论漏洞能不能利用必须先说清环境。

分步实操
----------------------------------------
Step 1：逐项读 checksec 输出
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
先建立"每行看什么"的固定顺序，避免扫一眼就下结论：

::

    checksec --file=BINARY

应看到类似六行：``Arch``、``RELRO``、``Stack``、``NX``、``PIE``、``FORTIFY``（pwntools 里叫 ``Canary``）。
判读：``RELRO: Partial`` 表示 ``.got.plt`` 仍可写，GOT 劫持可用；``Full`` 表示启动后只读。``Stack: No canary found`` 表示可以一路覆盖。``NX: NX enabled`` 表示不能执行注入数据。``PIE: No PIE`` 表示代码地址固定，可以直接写死。

Step 2：用系统工具交叉验证
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
工具会误读，尤其对静态链接、非标准加载器的样本。三条命令各查一项：

::

    readelf -hW BINARY | grep Type
    readelf -lW BINARY | grep -E "GNU_STACK|GNU_RELRO"
    objdump -d BINARY | grep -c stack_chk

应看到：``Type: EXEC`` 对应非 PIE；``GNU_STACK`` 一行末尾是 ``RW`` 表示栈不可执行（若是 ``RWE`` 则 NX 关闭）；``GNU_RELRO`` 存在说明至少是部分 RELRO；``stack_chk`` 计数大于 0 说明有 Canary。
判读：``Full RELRO`` 还要看 ``readelf -dW BINARY | grep BIND_NOW``，有 ``BIND_NOW`` 才是立即绑定、GOT 只读。只有部分 RELRO 而没有 ``BIND_NOW`` 时，``.got.plt`` 依然可写。

Step 3：把 PIE 与 ASLR 分开看
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
两者常被混为一谈，实际一个是文件属性、一个是系统开关：

::

    cat /proc/sys/kernel/randomize_va_space       # 2 = 完全随机
    setarch $(uname -m) -R ./BINARY               # -R 关掉本次运行的 ASLR
    for i in 1 2 3; do ./BINARY; done             # 观察打印出的栈地址是否变化

应看到：``randomize_va_space`` 为 2 时，程序里打印的栈地址每次不同；``setarch -R`` 之后同一程序的栈地址固定，但 PIE 样本的代码基址也随之固定（因为基址随机化也依赖它）。
判读：本地调试想让地址稳定，用 ``setarch -R`` 或 gdb 里 ``set disable-randomization on``；远程不可能关，所以远程题必须先泄露。

Step 4：认出 FORTIFY 与 Canary 的痕迹
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
FORTIFY 不是段属性，只能从符号上看：

::

    nm -D BINARY | grep -E "__.*_chk"
    objdump -d BINARY | grep -A3 "fs:0x28" | head -20

应看到：``__printf_chk``、``__memcpy_chk``、``__sprintf_chk`` 一类符号，以及若干处 ``mov rax, qword ptr fs:[0x28]``。
判读：``_chk`` 函数说明编译期把库函数换成了带长度检查的版本，超长直接 abort；``fs:0x28`` 是 Canary 的读取点，它出现在哪个函数，哪个函数就有哨兵，没出现的函数仍然可以安全覆盖。

Step 5：按组合选路线
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
把六项结果拼成决策，按顺序判断，命中即停：

- 栈可执行（``NX disabled``）：优先 ret2shellcode，成本最低。
- ``NX enabled``、``No PIE``、``No canary``：ret2text 或 ret2plt，地址写死即可。
- ``NX enabled``、``No PIE``、``Canary found``：先泄露 canary（格式化字符串或溢出配合回显），或找不经过返回地址的写入点（GOT、函数指针）。
- ``NX enabled``、``PIE enabled``：必须有泄露点，先做任意读或栈泄露，再算基址。
- ``Full RELRO``：放弃 GOT，转向 ``__free_hook``（2.34 之前）、``exit`` 处理链、``_IO_FILE`` 结构或程序自身的函数指针。
- 存在 seccomp（``seccomp-tools dump ./BINARY`` 可查）：``execve`` 不可用，改 ORW 链读 flag。
- ``FORTIFY`` 开启：找长度无法静态推断的调用点，或改用不经 ``_chk`` 的函数（``read``、手写循环）。

Step 6：一次误判的复盘
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
最常见的误判是把"部分 RELRO"当成"GOT 只读"：

::

    readelf -dW BINARY | grep -E "BIND_NOW|FLAGS"
    gdb -q BINARY -ex "start" -ex "p/x &printf" -ex "info proc mappings"

应看到：没有 ``BIND_NOW`` 时，``.got.plt`` 所在页的权限是 ``rw-p``。
判读：权限是 ``rw-`` 就说明能改；如果是 ``r--``，说明确实全 RELRO，别再往 GOT 上使劲。这一个判断错了，后面整条格式化字符串链都是白做。

验证与判读
----------------------------------------
成功的判据：你对每一项的结论都能用第二步的系统命令复现；你选出的路线在后续 payload 里确实用到了对应手法（泄露、对齐、hook）。
失败时先查三件事：样本是否就是你分析的那一份（``md5sum``）；``checksec`` 与 ``readelf`` 是否矛盾（矛盾时以 ``readelf`` 与运行时映射为准）；运行时映射与文件属性是否不一致（``Full RELRO`` 的程序在 ``gdb`` 里看得到 ``r--`` 页才算数）。

常见坑
----------------------------------------
- 把 ``Partial RELRO`` 当只读：默认编译就是 Partial，多数题的 GOT 都能改。
- 把 ASLR 当 PIE：ASLR 是系统开关，PIE 是文件属性，两者都开时才必须泄露。
- 只看 ``checksec`` 不看运行时：容器、静态链接、自研加载器都会让工具读错。
- 忽略 seccomp：保护列表里没有它，但它决定你能不能用 ``execve``。
- 认为 Canary 保护所有函数：只有含数组或大缓冲区的函数才有哨兵，其余函数照旧可打。

练习
----------------------------------------
1. 把 ``c1`` 到 ``c3`` 四份样本的保护逐项列表，各写一句"这份样本最可能的利用路线"。
2. 用 ``readelf`` 判断一个 ``Type: DYN`` 的文件是 PIE 可执行文件还是共享库，说明依据。
3. 写一条 shell 循环，自动对目录下所有 ELF 生成"保护组合 + 建议路线"的清单。
4. 找一个 ``Full RELRO`` 的样本，验证 GOT 页在运行时只读，并列出三个替代写入目标。
5. 组合题：给一个 ``Full RELRO + PIE + Canary + seccomp`` 的样本，写出你的完整路线（提示：先泄露，再 ORW）。

小结
----------------------------------------
原理是"每项保护掐掉一个利用前提"，判据是"``checksec`` 六项与 ``readelf``/运行时映射三者一致"，动作是"先判保护 → 再定路线 → 再用 payload 里的具体手法印证"。

参考链接
----------------------------------------
- `checksec <https://github.com/slimm609/checksec.sh>`_
- `pwntools 文档 <https://docs.pwntools.com/>`_
- `pwndbg <https://github.com/pwndbg/pwndbg>`_
- `How2Heap <https://github.com/shellphish/how2heap>`_