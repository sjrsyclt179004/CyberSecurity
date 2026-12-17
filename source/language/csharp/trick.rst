C# 调用原生 API
========================================

本节导学
----------------------------------------
学完这一节，你能用 C# 调用任意 Windows API，能说清 P/Invoke 与 D/Invoke 在可执行文件里的差别，并能判断一段 C# 代码"为什么会被防护软件盯上"。
前置知识：C# 基础语法与委托见 ``language/csharp/ref``；进程与模块概念见 ``defense`` 章节的进程相关页面。
真实工作中这项技能用在两处：红队工具开发要用原生 API 完成文件、进程、内存操作；蓝队分析 .NET 样本时要能读出它调了哪些 API。

原理
----------------------------------------
C# 运行在托管环境里，本身不能直接调 Win32 函数。P/Invoke（Platform Invoke）是官方提供的桥：你用 ``[DllImport]`` 声明一个外部函数，编译器和运行时负责在调用时把参数按 ABI 摆好、跳到目标地址。

生活化的类比：P/Invoke 像在公司前台登记"我要找某个人"。登记簿（导入表）上会留下记录：找的是哪个部门、哪个名字。D/Invoke 则是先自己查内部通讯录（``GetProcAddress``），再直接拨分机号——总机（导入表）上不会出现这次通话。

因果链压成一句：``[DllImport]`` 声明 → 链接器在可执行文件的导入表写入 DLL 名与函数名 → 加载时由 loader 解析地址 → 安全产品读导入表就能知道这份程序会调什么 → 想要隐蔽就得把"解析地址"这一步搬到运行时自己做，这就是 D/Invoke。

导入表不是唯一线索：即便改用 D/Invoke，``GetProcAddress`` 与 ``GetModuleHandle`` 本身仍在导入表里，只是被调用的目标不再出现。所以 D/Invoke 降低的是"意图可见度"，不是"无痕"。

分类与判断
----------------------------------------
按调用方式分三类，判据是"导入表里能看到什么"。
- P/Invoke 直调：``[DllImport("kernel32.dll")] static extern ...``，判据是 dumpbin 的 imports 里出现目标 DLL 与函数名。
- 委托式动态调用：``Marshal.GetDelegateForFunctionPointer`` 加 ``GetProcAddress``，判据是导入表里只有 ``GetProcAddress`` 与 ``GetModuleHandle``。
- 内存直接执行：把 shellcode 写进可执行内存再跳过去，判据是导入表里出现 ``VirtualAlloc``、``VirtualProtect`` 与 ``CreateThread``。

按用途分两类，判据是"它想干什么"。
- 文件与进程操作：``CreateFileW``、``WriteFile``、``CreateProcessW``，常用在落地与横向。
- 内存与线程操作：``VirtualAlloc``、``VirtualProtect``、``CreateThread``、``NtCreateThreadEx``，常用在加载与注入。

前置知识速查
----------------------------------------
- 声明要点：``[DllImport("user32.dll", CharSet = CharSet.Unicode, SetLastError = true)]``，三个参数分别是对应 DLL、字符集、是否保留最后错误码。
- 函数后缀：Windows API 分 ``A`` 与 ``W`` 两版，``MessageBoxA`` 收 ANSI，``MessageBoxW`` 收宽字符，混用会出现乱码或失败。
- 调用约定：x64 只有一种约定，x86 默认 ``StdCall``，不一致会栈失衡并崩溃。
- 指针与句柄：``IntPtr`` 是平台相关的整数宽度，别用 ``int`` 接。
- 动态调用三件套：``GetModuleHandle`` 拿模块基址、``GetProcAddress`` 拿函数地址、``Marshal.GetDelegateForFunctionPointer`` 转成可调用的委托。

环境准备
----------------------------------------
- SDK：``dotnet --version`` 确认已装 .NET SDK，或直接用系统自带的 ``csc.exe``。
- 建工程：``dotnet new console -o api-demo``，在 ``Program.cs`` 里写代码。
- 编译运行：``dotnet run --project api-demo``。
- 观察工具：``dumpbin /imports FILE.exe``（VS 开发者命令行）、``strings FILE.exe``、Process Explorer 的模块视图。
- 隔离建议：实验一律在一次性虚拟机里做，不要在主工作机跑未知 API 调用。

第一步：写一个最小 P/Invoke
----------------------------------------
::

    using System;
    using System.Runtime.InteropServices;

    public class Program
    {
        [DllImport("user32.dll", CharSet = CharSet.Unicode, SetLastError = true)]
        private static extern int MessageBox(IntPtr hWnd, string lpText, string lpCaption, uint uType);

        public static void Main(string[] args)
        {
            MessageBox(IntPtr.Zero, "Command-line message box", "Attention!", 0);
        }
    }

应看到：运行后弹出一个标题为 ``Attention!`` 的对话框，点确定后程序结束。判读要点：``DllImport`` 里的名字与实际导出名一致即可，不必写 ``MessageBoxW``，``CharSet`` 会决定运行时绑定哪个版本。

第二步：确认导入表留下了痕迹
----------------------------------------
::

    # 在 VS 开发者命令行里执行
    dumpbin /imports api-demo\bin\Debug\net8.0\api-demo.dll

    # 或直接用字符串粗看
    strings api-demo\bin\Debug\net8.0\api-demo.dll | findstr /i user32

应看到：导入表里出现 ``user32.dll`` 与 ``MessageBoxW``（或 ``MessageBox``）。判读要点：这条记录是静态可读的，任何人拿到文件都能知道你调了什么，这就是 P/Invoke 的暴露面。

第三步：改成动态调用
----------------------------------------
::

    using System;
    using System.Runtime.InteropServices;

    public class Program
    {
        [DllImport("kernel32.dll", SetLastError = true, CharSet = CharSet.Ansi)]
        private static extern IntPtr GetModuleHandle(string lpModuleName);

        [DllImport("kernel32.dll", SetLastError = true, CharSet = CharSet.Ansi)]
        private static extern IntPtr GetProcAddress(IntPtr hModule, string lpProcName);

        [UnmanagedFunctionPointer(CallingConvention.StdCall, CharSet = CharSet.Unicode)]
        private delegate int MessageBoxW(IntPtr hWnd, string lpText, string lpCaption, uint uType);

        public static void Main()
        {
            IntPtr h = GetModuleHandle("user32.dll");
            IntPtr p = GetProcAddress(h, "MessageBoxW");
            var f = (MessageBoxW)Marshal.GetDelegateForFunctionPointer(p, typeof(MessageBoxW));
            f(IntPtr.Zero, "hi", "t", 0);
        }
    }

应看到：功能与第一步完全一样，但导入表里已经没有 ``user32.dll``，只剩 ``kernel32.dll`` 的 ``GetModuleHandle`` 与 ``GetProcAddress``。判读要点：隐蔽性提升来自"目标函数名不再出现"，而这两个解析函数本身仍是显式特征。

第四步：验证两者差异
----------------------------------------
::

    dumpbin /imports api-demo\bin\Debug\net8.0\api-demo.dll | findstr /i "user32 kernel32"

应看到：第一次编译的产物里 ``user32.dll`` 相关条目消失，``kernel32.dll`` 的两条解析函数还在。判读要点：如果连这两条也不想留，就要走更深的路线（自己解析 PEB 找模块），那就超出本页范围，属于样本分析方向。

第五步：处理常见的类型与约定问题
----------------------------------------
::

    // 返回值为结构体或需要接收缓冲区时，用 out 与 StringBuilder
    [DllImport("kernel32.dll", CharSet = CharSet.Unicode, SetLastError = true)]
    private static extern bool GetComputerName(StringBuilder lpBuffer, ref uint nSize);

    // 需要函数地址作为参数时，用 IntPtr 而不是委托
    [DllImport("kernel32.dll", SetLastError = true)]
    private static extern IntPtr VirtualAlloc(IntPtr lpAddress, uint dwSize, uint flAllocationType, uint flProtect);

应看到：``GetComputerName`` 正常返回机器名，``VirtualAlloc`` 返回非零地址。判读要点：``StringBuilder`` 是"调用方分配、被调方填充"的惯用写法；忘记 ``ref`` 或容量给小了会得到 ``ERROR_MORE_DATA``。

验证与判读
----------------------------------------
- 成功的判据是"功能跑通且导入表符合预期"，只看功能会漏掉隐蔽性判断。
- 失败先查三件事：调用约定是否匹配架构、``CharSet`` 与函数后缀是否对应、参数是否用了错误的整数宽度。
- 崩溃且无异常信息，多半是栈失衡，先核对 ``CallingConvention``。
- 返回 ``IntPtr.Zero`` 时立刻读 ``Marshal.GetLastWin32Error()``，不要把零当成功。

常见坑
----------------------------------------
- 现象：调用后进程直接退出。原因：x86 下用了默认约定以外的 ``CallingConvention``，栈被破坏。
- 现象：字符串参数变成乱码。原因：``CharSet`` 写成 ``Ansi`` 却调了 ``W`` 版本函数。
- 现象：``GetProcAddress`` 返回 0。原因：模块名或函数名拼错，且没有检查 ``GetModuleHandle`` 是否为 0。
- 现象：64 位下句柄被截断。原因：用 ``int`` 接 ``IntPtr``，改成 ``IntPtr`` 或 ``long``。
- 现象：委托调用抛 ``MarshalDirectiveException``。原因：委托签名与被调函数不一致，参数个数或类型对不上。

练习
----------------------------------------
1. 用 P/Invoke 调用 ``GetSystemTime`` 并打印年份，说明结构体如何声明
2. 把练习 1 改成 D/Invoke，比较两次编译产物的导入表差异
3. 解释 ``MessageBoxA`` 与 ``MessageBoxW`` 的区别，写出两个版本的声明
4. 用 ``VirtualAlloc`` 分配一页内存并写入数据，说明哪些参数会出现在导入表里
5. 组合题：目标环境对 ``GetProcAddress`` 有监控，设计一条仍能拿到函数地址的思路

小结
----------------------------------------
原理：P/Invoke 把外部函数写进导入表，D/Invoke 把地址解析搬到运行时。
判据：``dumpbin /imports`` 的结果就是可执行文件的"意图清单"。
动作：先写通 P/Invoke，再改成委托式动态调用，最后用导入表验证隐蔽性是否提升。

参考链接
----------------------------------------
- `.NET: Platform Invoke 概览 <https://learn.microsoft.com/en-us/dotnet/standard/native-interop/pinvoke>`_
- `.NET: 委托与 Marshal.GetDelegateForFunctionPointer <https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.marshal.getdelegateforfunctionpointer>`_
- `.NET: 互操作的最佳实践 <https://learn.microsoft.com/en-us/dotnet/standard/native-interop/best-practices>`_
- `Emulating Covert Operations - Dynamic Invocation <https://thewover.github.io/Dynamic-Invoke/>`_