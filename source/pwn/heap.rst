堆利用
========================================

本节导学
----------------------------------------
- 学完能做到：说清一个 chunk 从分配到释放经历了什么；在本地跑出 UAF 与 double free 两个最小实验；用 pwndbg 看见 tcache 链表被改写；解释 safe-linking 为什么让"直接写目标地址"失效。
- 前置知识：C 语言的指针与 ``malloc``/``free`` 语义（见 basic/code/c）、栈溢出的偏移概念（见 ``stack``）、gdb 基本命令（见 ``debug``）。
- 真实工作中的位置：堆漏洞是浏览器、解析器、物联网固件里最常见的一类。CTF 中级题几乎都从堆开始，因为堆上没有现成的"返回地址"可覆盖，必须自己造出一个原语。

原理
----------------------------------------
堆是程序运行时向内核"要一块地"的机制。glibc 的 ``malloc`` 不是每次都要，而是先要一大片（top chunk），再切成小格子发出去；每格前面有 16 字节的管理头，叫 chunk header。用户拿到的指针指向头之后。

类比：堆像快递柜。每个格子门上有一块牌子，写着"上一格在哪、本格多大、本格是否空闲"。你取走包裹（``free``）后，柜子不会把格子拆掉，只是把牌子改成"空闲"，然后把这格挂进一个"待用清单"。下次有人要同样大小的格子，管理员从清单上取一个给你。问题就出在：清单本身也是写在格子里的，谁能改格子内容，谁就能改清单。

chunk 的文字版布局（以 malloc(0x20) 为例）：

::

    +------------------+
    | prev_size        |  前一个 chunk 空闲时才有意义
    +------------------+
    | size             |  低三位是标志位：PREV_INUSE / IS_MMAPPED / NON_MAIN_ARENA
    +------------------+
    | user data        |  <- malloc 返回的指针指向这里
    |   ...            |
    +------------------+

因果链：
1. 空闲 chunk 需要用链表串起来，而链表指针只能存在 chunk 自己的用户区里（没有别的空间）。
2. 因此"已释放但还能写"（UAF）就等于"能改链表"，能改链表就等于"下一次分配的地址由我决定"。
3. 分配器为了性能做各种优化（tcache 不检查太多、fastbin 不合并），每一条优化都是一个可利用的宽松点。
4. 反过来，每个版本补上的检查（tcache key、safe-linking、对齐校验）都在收紧这些宽松点。

分类与判断
----------------------------------------
按原语分（决定你能做什么）：
- UAF：指针释放后没置空，仍可读写，判据是 free 之后还能用同一指针打印出或写入数据。
- double free：同一块释放两次，判据是第二次 free 触发 ``double free detected`` 或被接受后出现重复项。
- off-by-one：越界写一字节，常用来改相邻 chunk 的 ``size``，判据是写满缓冲区后下一个 chunk 头被改动。
- 溢出覆盖：直接写穿到下一个 chunk 的头，判据是 ``vis_heap_chunks`` 里出现异常的 size。

按版本分（决定打法是否成立）：
- glibc 2.27 及更早：没有 tcache key，没有 safe-linking，最简单，多数经典题在此。
- glibc 2.29 ~ 2.31：tcache 加了 key 与 count 校验，double free 要绕（如先改 key）。
- glibc 2.32 及以后：``next`` 指针按 ``next ^ (pos >> 12)`` 存储，必须先泄露堆地址才能伪造。
- glibc 2.34 及以后：``__free_hook`` 与 ``__malloc_hook`` 被移除，控制流目标转向 ``exit`` 处理链、``_IO_FILE`` 结构与程序自身的函数指针。

按目的分：改 ``next`` 造"分配到任意地址"；改 ``size`` 造 chunk 重叠；改对象内容直接改函数指针。

前置知识速查
----------------------------------------
1. chunk 头大小：64 位下为 16 字节，``malloc(n)`` 实际占用 ``(n+8+15) & ~15`` 字节，最小 0x20。
2. size 低三位：``0x1`` 表示前一个 chunk 在用（PREV_INUSE 置 1 表示"前一个不空闲"），``0x2`` 表示由 mmap 分配，``0x4`` 表示非主线程 arena。
3. tcache：glibc 2.26 引入，每线程每种大小最多缓存 7 个，单链表，LIFO，操作几乎不检查。
4. bin：fastbin（小于 0x80 且不合并）、unsorted bin（刚释放先进这里）、small/large bin（按尺寸归架）。
5. 关键命令：``heap``、``bins``、``vis_heap_chunks``、``x/8gx ADDR``、``p main_arena``。

环境准备
----------------------------------------
准备一个同时能演示 UAF 与 double free 的程序，存成 ``heap.c``：

::

    #include <stdio.h>
    #include <stdlib.h>
    #include <string.h>

    int main(void) {
        char *a = malloc(0x20);
        char *b = malloc(0x20);
        strcpy(a, "AAAA");
        free(a);                              /* 释放后指针未置空 */
        printf("read after free: %s\n", a);   /* UAF：读 */
        strcpy(a, "BBBB");                    /* UAF：写 */
        free(a);                              /* double free：再释放一次 */
        printf("a=%p b=%p\n", a, b);
        return 0;
    }

编译并跑在固定版本的环境里（堆行为与 libc 版本强绑定，不要在宿主机上得到结论就下判断）：

::

    gcc -g -o heap heap.c
    docker run -it --rm -v "$PWD":/work ubuntu:22.04 bash    # glibc 2.35
    docker run -it --rm -v "$PWD":/work ubuntu:18.04 bash    # glibc 2.27

应看到：2.35 上第二次 ``free`` 直接报 ``free(): double free detected in tcache 2`` 并 abort；2.27 上程序正常跑完，且 ``a == b`` 一类输出说明指针复用。
判读：同一个程序在两个版本上结论不同，这就是"堆利用必须带版本"的直接证据。

分步实操
----------------------------------------
Step 1：看清 chunk 头与用户指针的关系
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
在第一次 ``malloc`` 之后下断点，观察真实内存：

::

    gdb -q ./heap
    (gdb) b main+40
    (gdb) run
    (gdb) p a
    (gdb) x/8gx a-0x10
    (gdb) vis_heap_chunks

应看到：``a-0x10`` 处第一个 8 字节是 ``prev_size``（通常 0），第二个 8 字节是 ``size``，末尾带 ``1``（如 ``0x31``），说明请求 0x20 字节实得 0x30。``vis_heap_chunks`` 会把每个 chunk 的地址、大小、标志位画成一行。
判读：``0x31`` 的 ``0x1`` 位表示"前一个 chunk 正在使用"，不是大小的一部分；算大小要 ``size & ~0xf``。用户指针永远指向 ``size`` 字段之后 8 字节处。

Step 2：做一次 UAF，证明"释放不等于失效"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
继续跑，看 ``free`` 之后还能不能读写：

::

    (gdb) b main+80
    (gdb) continue
    (gdb) bins
    (gdb) x/8gx a-0x10

应看到：``bins`` 里 ``tcachebins`` 出现 ``0x30 [1]: 0x...`` 一行，指向刚释放的 chunk；``x/8gx a-0x10`` 里用户区第一个 8 字节变成了指向下一个空闲 chunk 的指针（此时通常为 0）。
判读：程序侧 ``printf("read after free: %s")`` 仍打印出内容，说明对象已释放但内存还在。能读就有信息泄露，能写就能改链表——这就是堆利用的起点。

Step 3：观察 double free 两种结局
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
分别在两个容器里执行同一份二进制：

::

    ./heap                      # glibc 2.27：正常结束
    ./heap                      # glibc 2.35：double free detected in tcache 2

应看到：2.27 上不报错，tcache 链里同一地址出现两次；2.35 上程序 abort。
判读：2.29 起每个空闲 tcache 项写入一个随机 ``key`` 指向 tcache 结构本身，``free`` 时发现"这一格的 key 已经指向 tcache"就判定重复释放。绕过思路是先把这个 key 改掉（通常借 UAF 写），再释放第二次。

Step 4：用 tcache 投毒改分配地址
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
在 2.27 环境里，用 UAF 改写空闲 chunk 的前 8 字节（即 ``next``），再连续分配两次：

::

    a -> next = TARGET_ADDR              # 用 UAF 写入，TARGET_ADDR 是想要写入的位置
    malloc(0x20)                         # 拿回 a 本身
    malloc(0x20)                         # 拿回 TARGET_ADDR

应看到：第二次 ``malloc`` 的返回值等于 ``TARGET_ADDR``，pwndbg 里 ``bins`` 显示 tcache 链被"截断"到目标地址。
判读：成功的关键是目标地址要满足对齐要求（16 字节对齐），否则新版本会以 ``malloc(): unaligned tcache chunk detected`` 直接退出。拿到"分配到任意地址"后，把目标选成函数指针、``__free_hook``（2.34 之前）或 ``exit`` 链上的结构，就能接控制流。

Step 5：在 2.32 以上处理 safe-linking
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
同一份代码换到 2.35 环境，直接写 ``TARGET_ADDR`` 会失败。原因是链表中存的不再是真实地址：

::

    stored_next = next ^ (pos >> 12)     # pos 是存放该指针的 chunk 地址

应看到：``x/8gx a-0x10`` 里第一个 8 字节看起来像乱码，而不是一个 0x0000 开头的堆地址。
判读：要伪造就把公式反过来算：``fake = TARGET_ADDR ^ (pos >> 12)``，其中 ``pos`` 必须是"这块 chunk 的地址"，所以必须先泄露一个堆地址（UAF 读出来即可）。结论：safe-linking 并没有让堆利用消失，只是把"任意写"降级成"需要先泄露堆地址的部分覆盖"。

验证与判读
----------------------------------------
成功的最小证据链：``bins`` 能看到自己释放的 chunk → UAF 读写有回显 → 两次 ``malloc`` 返回地址可控（或等于目标地址）→ 把该地址接到一个会被调用的函数指针上。
失败时先查三件事：libc 版本对不对（``ldd --version``）；tcache 是否已满 7 个（满了会走 fastbin/unsorted，行为完全不同）；目标地址是否 16 字节对齐且可写。

常见坑
----------------------------------------
- 在宿主机直接下结论：堆行为随 libc 版本变，务必在题目给的版本里复现。
- 忘了 tcache 上限：每种大小只缓存 7 个，第 8 次释放会进入 fastbin，链表结构就换了。
- 目标地址没对齐：新版本直接 abort，表现为"payload 没错却退出了"。
- 只盯着 hook：2.34 起 ``__free_hook`` 已被移除，老 writeup 照抄必然失败。
- 不看 how2heap 的版本目录：同一原语在不同版本下有不同脚本，选错目录等于看错题。

练习
----------------------------------------
1. 用 ``vis_heap_chunks`` 记录 Step 2 前后同一 chunk 的三个字段变化，写一句话解释每个字段。
2. 在 2.35 上把 double free 改成"先释放 A、再释放 B、再释放 A"，观察是否仍被拦截，并说明为什么。
3. 在 2.27 上把 ``TARGET_ADDR`` 设为程序里某个函数指针的地址，完成一次控制流劫持。
4. 在 2.35 上实现同样的劫持：先泄露堆地址，再按 ``next ^ (pos >> 12)`` 伪造，比较两次 payload 的差别。
5. 组合题：给你一个只有"申请、编辑、释放、查看"四个功能的菜单程序，写出泄漏堆地址与 libc 地址的顺序。

小结
----------------------------------------
原理是"空闲 chunk 的链表指针就存在用户数据区"，判据是"``bins`` 里能看到可控的 next、两次分配返回目标地址"，动作是"确认版本 → 找 UAF 或 double free → 改链表 → 对齐目标地址 → 接控制流"。

参考链接
----------------------------------------
- `How2Heap <https://github.com/shellphish/how2heap>`_
- `pwndbg <https://github.com/pwndbg/pwndbg>`_
- `pwntools <https://github.com/Gallopsled/pwntools>`_
