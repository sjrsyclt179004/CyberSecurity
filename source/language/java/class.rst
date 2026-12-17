类
========================================

本节导学：这一页解决什么问题
----------------------------------------
后面所有 Java 攻击最终都要回答一个问题：这段字节流是怎么变成可执行代码的。答案就在类的生命周期里。这一页把"加载—连接—初始化"三段拆开，标出攻击者真正能插手的位置：``defineClass``、``forName`` 的初始化时机、以及验证阶段被关掉之后会发生什么。
定位：速查页。读完能看懂"为什么 BCEL 或自定义 ClassLoader 能执行任意字节码"，也能解释 ``0xCAFEBABE`` 为什么是文件头。

生命周期总览
----------------------------------------
加载 (Loading) → 连接 (Linking) → 初始化 (Initialization) → 使用 (Using) → 卸载 (Unloading)。
连接又分三步：验证 (Verification) → 准备 (Preparation) → 解析 (Resolution)。

加载的三件事
----------------------------------------
- 通过全限定类名获取定义此类的二进制字节流，来源可以是文件、网络、字节数组，完全由类加载器自行决定
- 将字节流代表的静态存储结构转化为方法区的运行时数据结构
- 在内存中生成代表这个类的 ``java.lang.Class`` 对象，作为方法区数据的访问入口

第二、三步的分界就是攻击面：谁提供了字节流，谁就决定了要执行什么。

验证的四个阶段
----------------------------------------
- 判断文件格式：是否以 ``0xCAFEBABE`` 开始，主次版本号是否在当前虚拟机支持范围内
- 元数据验证：父类是否合法、是否继承了不允许继承的类
- 字节码验证：操作数栈与局部变量表的类型是否自洽
- 符号引用验证：常量池里的引用能否解析到真实存在的类与方法

准备阶段给静态变量分配内存并赋零值，解析阶段把符号引用替换为直接引用，初始化阶段才真正执行 ``<clinit>``，也就是静态代码块与静态变量赋值。命令执行 gadget 常常把动作放在静态块里，看中的就是"类一初始化就执行"。

类加载器与双亲委派
----------------------------------------
- Bootstrap ClassLoader：加载 ``java.*`` 等核心类，由 C++ 实现，取不到引用
- Extension / Platform ClassLoader：加载扩展目录
- Application ClassLoader：加载 classpath
- 自定义 ClassLoader：重写 ``findClass``，自己决定字节流来源

双亲委派的规则是"先让父加载器找，父找不到才自己找"。它的安全意义在于：核心类不会被同名类替换。但它只约束委派顺序，不约束"谁在最后调用了 ``defineClass``"——自定义加载器一旦重写 ``loadClass`` 跳过委派，这条防线就绕过去了。

最小观察实验
----------------------------------------
::

    # 1) 打印加载过程，关注 forName 触发了哪些类
    java -verbose:class -cp . Demo

    # 2) 对照：只加载不初始化，不触发静态块
    Class<?> c1 = Class.forName("Demo");      // 触发 <clinit>
    Class<?> c2 = Class.forName("Demo", false, Demo.class.getClassLoader()); // 不触发

    应看到：第一次输出静态块内容与 class 加载日志；第二次只有加载日志，没有静态块内容。

常见插手点
----------------------------------------
- ``defineClass(byte[], int, int)``：把任意字节数组定义成类，BCEL 的 ``ClassLoader.loadClass`` 与 Tomcat 的 WebappClassLoader 都有这条路
- ``ProtectionDomain`` 构造：自定义加载器可以顺手塞一个含 ``AllPermission`` 的权限集，让新类拿到全部权限
- ``forName`` 的 initialize 参数：写探测脚本时置 false，避免副作用；写利用链时常要置 true
- ``-Xverify:none`` / ``-noverify``：关掉验证阶段，畸形 class 文件不再在加载期被拦下
- 重写 ``loadClass`` 跳过委派：直接 ``findClass``，从而优先定义自己的同名类

一行示例
----------------------------------------
- 类名字符串进 ``forName`` 并走到初始化：``Class.forName(CLASS)``，CLASS 可控就是一次代码加载
- 加载器取字节流：``loader.defineClass(name, bytes, 0, bytes.length)``
- 关验证启动：``java -Xverify:none -cp . Demo``

小结
----------------------------------------
原理：类加载器负责找字节流，``defineClass`` 负责把字节流变成类，初始化阶段执行静态块。
判据：代码里出现"可控字节数组 + defineClass"或"可控类名 + forName"，就存在一次代码执行入口。
动作：先用 ``-verbose:class`` 看清加载顺序，再判断注入点能控制的是字节流还是类名。

参考链接
----------------------------------------
- `JVM 规范：类的加载、连接与初始化 <https://docs.oracle.com/javase/specs/jvms/se17/html/jvms-5.html>`_
- `ClassLoader API <https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ClassLoader.html>`_
- `The Java Virtual Machine Specification <https://docs.oracle.com/javase/specs/index.html>`_
