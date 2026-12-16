堆溢出
========================================

glibc 堆结构
----------------------------------------
- ``chunk`` 由 ``prev_size``、``size`` 与用户数据组成，``size`` 的低三位是标志位
- 标志位：``PREV_INUSE`` 为 0x1，``IS_MMAPPED`` 为 0x2，``NON_MAIN_ARENA`` 为 0x4
- 用户指针指向 chunk 头之后，可写长度由 ``size & ~0x7`` 决定
- ``bin`` 分类：``fastbin``\ （小且不合并）、``unsorted bin``、``small bin``、``large bin``
- ``tcache``\ （glibc 2.26 起）为每线程 64 个 bin，每个最多 7 个 chunk，单链表操作
- 分配与释放的合并逻辑构成攻击面：伪造 ``size`` 或 ``prev_size`` 可以欺骗 ``free``

常见利用原语
----------------------------------------
- UAF：释放后仍可读写，改写已释放对象的内容或其中的函数指针
- double free：同一 chunk 释放两次，形成可重复分配的链表
- off-by-one：越界写一字节，常用来改写相邻 chunk 的 ``size`` 制造重叠
- unsorted bin attack：改写 bin 链表指针，把较大值写到任意地址
- tcache poisoning：改写 ``next`` 指针，使下一次分配落在目标地址
- 堆风水：通过大量分配与释放把目标 chunk 摆到预期位置，是利用的前提

现代缓解的影响
----------------------------------------
- ``safe-linking``\ （glibc 2.32 起）：``next`` 指针与自身地址异或后存储，仅泄露地址不足以伪造
- ``tcache key``\ （glibc 2.29 起）：释放时写入随机 key 并校验，直接检测双释放
- ``tcache count``、``_int_free`` 中的对齐与 ``size`` 检查逐版本收紧
- 结论：先确认 libc 版本，再按该版本源码判断哪些原语仍然可用
- 高版本上更多依赖 info leak 配合部分覆盖，而非整链伪造

思路比细节更重要
----------------------------------------
- 先答四个问题：能写什么、写到哪、何时写、写完如何触发
- 找原语优先于背利用链：一次稳定的任意写配合函数指针即可拿到控制流
- 用调试器观察真实链表状态，不要凭记忆推演
- 记录每步分配释放序列，把 exp 写成可复现脚本

::

    # pwndbg 中观察堆布局
    heap
    bins
    vis_heap_chunks
    p main_arena

参考链接
----------------------------------------
- `How2Heap <https://github.com/shellphish/how2heap>`_
- `pwndbg <https://github.com/pwndbg/pwndbg>`_
- `pwntools <https://github.com/Gallopsled/pwntools>`_
