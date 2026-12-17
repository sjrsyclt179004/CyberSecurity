参考链接
========================================

本节导学
----------------------------------------
学完这一页，你能按主题找到资料：官方文档用来核对签名与行为，社区文章用来理解思路。
前置知识：互操作的基本概念见 ``language/csharp/trick``。
本页是索引，链接失效时按标题搜索，不要停留在打不开的页面上。

用途与判据
----------------------------------------
本页是 C# 与 .NET 安全方向的资料索引，按主题分组。
判据是"要查什么"：查 API 用法看官方文档，查隐蔽性手法看利用技巧组，查语言特性看运行时组。官方文档给行为与签名，社区文章给思路，两者不要混着用——凡是文章里的签名，都要回官方文档核对一次。

.NET 基础
----------------------------------------
- `.NET 文档入口 <https://learn.microsoft.com/en-us/dotnet/fundamentals/>`_
- `C# 语言参考 <https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/>`_

互操作与原生调用
----------------------------------------
- `Platform Invoke 概览 <https://learn.microsoft.com/en-us/dotnet/standard/native-interop/pinvoke>`_
- `Marshal.GetDelegateForFunctionPointer <https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.marshal.getdelegateforfunctionpointer>`_
- `互操作最佳实践 <https://learn.microsoft.com/en-us/dotnet/standard/native-interop/best-practices>`_

利用技巧
----------------------------------------
- `Emulating Covert Operations - Dynamic Invocation <https://thewover.github.io/Dynamic-Invoke/>`_
- `Delegate 与匿名方法 <https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/>`_

程序集与加载
----------------------------------------
- `反射与程序集加载 <https://learn.microsoft.com/en-us/dotnet/fundamentals/reflection/reflection>`_
- `程序集加载上下文 <https://learn.microsoft.com/en-us/dotnet/standard/assembly/load-context>`_
- `Assembly.Load 与字节数组加载 <https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assembly.load>`_

序列化
----------------------------------------
- `BinaryFormatter 的安全指南与移除计划 <https://learn.microsoft.com/en-us/dotnet/standard/serialization/binaryformatter-security-guide>`_
- `System.Text.Json 概览 <https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/overview>`_
- `OWASP: 反序列化速查 <https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html>`_

分析工具
----------------------------------------
- `ILSpy <https://github.com/icsharpcode/ILSpy>`_：反编译 .NET 程序集，看源码级结构
- `dnSpy 的替代与继任项目 dnSpyEx <https://github.com/dnSpyEx/dnSpy>`_：调试与动态修改
- `Sysinternals 工具集 <https://learn.microsoft.com/en-us/sysinternals/>`_：模块、线程与文件访问观察
- ``dumpbin /imports`` 与 ``strings``：不装额外工具也能做的静态检查

判读建议
----------------------------------------
- 先看导入表：只出现 ``GetProcAddress`` 与 ``GetModuleHandle`` 的程序集，目标函数在运行时才确定
- 再看字符串：出现 ``VirtualAlloc``、``WriteProcessMemory``、``Assembly.Load`` 一类名字，直接指向注入或加载
- 最后看方法体：关注构造函数、静态初始化与事件回调，这三处常放启动逻辑
- 结论要能回答"调了什么、数据从哪来、需要什么权限"，缺一项都不算分析完成

使用建议
----------------------------------------
1. 先确认目标程序集的 .NET 版本与架构，不同版本的 API 与可用类型差异很大
2. 反编译后先看导入表与字符串，再看方法体，先定位"它在调什么"再看"它怎么调"
3. 文中出现的 ``DllImport`` 与 ``GetProcAddress`` 是判断意图最快的两个特征
4. 结论带上"框架版本 + 架构 + 是否单文件发布"，否则复现容易失败

参考链接
----------------------------------------
- `.NET 文档 <https://learn.microsoft.com/en-us/dotnet/>`_
- `OWASP Cheat Sheet Series <https://cheatsheetseries.owasp.org/>`_
