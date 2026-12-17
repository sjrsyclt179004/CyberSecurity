沙箱
========================================

本节导学
----------------------------------------
学完这一节，你能说清 Java 沙箱的三道门（类加载隔离、字节码验证、权限检查）分别拦什么，能在本地用策略文件跑出一个受限环境并观察拦截，也能解释历史上那批"沙箱逃逸"为什么能成功。
前置知识：类加载与验证阶段（见 ``language/java/class``）、进程与外网隔离的基本概念。
工作中它出现在：评估"插件机制 / 表达式引擎 / 上传后执行"这类场景的真实风险，以及回应"我们有沙箱，所以安全"这种说法。

原理
----------------------------------------
Java 设计沙箱的初衷是：远程来的不可信代码（早年的 Applet、后来的插件）只能在受限环境里执行。类比机场安检：不是不让进，而是进来的人只能待在候机区，能去哪些登机口由登机牌（策略）决定。

门禁由三部分组成。
- ``CodeSource``：这段代码从哪来（地址、签名证书）
- ``ProtectionDomain``：把 CodeSource 与一组权限绑在一起
- ``AccessController``：每次敏感操作前问一句"当前调用栈有没有这个权限"

因果链：敏感 API 内部调用 ``SecurityManager.checkXxx`` → 检查沿调用栈回溯，每一层都要有权限 → 只要栈里任意一帧缺少权限就抛 ``AccessControlException`` → 想通过就要让某一帧显式声明 ``doPrivileged``，把检查截断在那一帧。

``doPrivileged`` 是整套设计的关键，也是误用最多的地方：它表示"我信任调用我的人，别往下查了"。一旦把用户可控的参数带进 ``doPrivileged`` 块里，沙箱就被自己打开了。

分类与判断
----------------------------------------
按拦截机制分，判据是看代码走哪条检查。
- 权限检查：``SecurityManager`` + ``AccessController``，拦文件、网络、反射、线程、类加载器创建
- 类加载隔离：不同 ``ClassLoader`` 之间的可见性，拦"直接引用对方类"
- 字节码验证：加载期检查类型自洽，拦手工构造的畸形 class
- 进程级隔离：容器、命名空间、独立用户，Java 层被绕过后的最后一道

按逃逸面分，判据是哪里把检查截断了。
- 反射提权：``setAccessible(true)`` 需要 ``suppressAccessChecks`` 权限，没有就抛异常
- ``doPrivileged`` 误用：块内执行了不可信逻辑，等于把权限借给了它
- 类型混淆：利用 JVM 自身的实现缺陷绕过验证，对应历史上的反序列化与数组类漏洞
- 本地方法：JNI 层不受 Java 权限模型约束，能调就基本等于拿到进程

前置知识速查
----------------------------------------
- 启用：``-Djava.security.manager``\ （JDK 17 起标记为废弃，JDK 24 起移除）
- 策略文件：``grant codeBase "file:/path/-" { permission java.io.FilePermission "/tmp/-", "read"; };``
- 打印检查：``-Djava.security.debug=access``，能看到每一次 allowed / denied
- 查询当前策略：``Policy.getPolicy().getPermissions(cs)``
- 默认策略位置：``$JAVA_HOME/conf/security/java.policy`` 与用户目录下的 ``.java.policy``

环境准备
----------------------------------------
- JDK 8：沙箱机制完整可用，``-Djava.security.manager`` 直接生效，作为主实验环境
- JDK 17：仍可启用但会告警，用来对照"废弃后的行为"
- 一个策略文件 ``app.policy``，只给读 ``/tmp`` 的权限，其余全拒
- 一个 demo 类，做三件事：读白名单文件、读 ``/etc/passwd``、调 ``Runtime.exec``

第一步：启用沙箱并观察第一次拦截
----------------------------------------
::

    java -Djava.security.manager -Djava.security.policy=app.policy -cp . SandboxDemo

    # 打开检查日志
    java -Djava.security.manager -Djava.security.policy=app.policy \
         -Djava.security.debug=access -cp . SandboxDemo

应看到：读 ``/tmp`` 下的文件成功；读 ``/etc/passwd`` 抛 ``AccessControlException: access denied ("java.io.FilePermission" "/etc/passwd" "read")``；``exec`` 抛同类异常。日志里每一对被检查的权限都有 allowed 或 denied 标记。

第二步：把检查截断，看它为什么危险
----------------------------------------
::

    AccessController.doPrivileged((PrivilegedAction<Void>) () -> {
        Runtime.getRuntime().exec(userInput);   // 这一行不再受调用栈约束
        return null;
    });

应看到：同样的调用在 ``doPrivileged`` 里不再抛异常（前提是这一段所在代码自己有 ``RuntimePermission("execute")``）。这一步只用来说明机制：谁写了 ``doPrivileged``，谁就要对块内的每一行负责。

第三步：反射提权的边界
----------------------------------------
::

    Field f = SomeClass.class.getDeclaredField("secret");
    f.setAccessible(true);          // 需要 suppressAccessChecks

应看到：策略里没给 ``ReflectPermission("suppressAccessChecks")`` 时，这一行直接抛 ``AccessControlException``。给了就成功——所以"反射能绕过一切"是错的，前提是权限已经在那儿。

第四步：类加载隔离的实际效果
----------------------------------------
把可疑代码放进独立的 ``URLClassLoader``，父加载器设为平台加载器，再用策略只给该 codeBase 最小权限。
::

    URLClassLoader loader = new URLClassLoader(new URL[]{new File("plugins/").toURI().toURL()},
                                               ClassLoader.getPlatformClassLoader());
    Class<?> c = loader.loadClass("plugin.Entry");

应看到：插件类能调到 JDK 类，但看不到应用自己的类；插件抛出的权限异常只影响它自己。若发现插件能拿到应用类，说明父加载器给错了。

第五步：历史逃逸手法回顾
----------------------------------------
- CVE-2012-0507：``AtomicReferenceArray`` 的类型混淆，绕过数组类型检查
- CVE-2012-4681：``Expression`` / ``Statement`` 配合反射链，绕开权限检查调用任意方法
- CVE-2017-3272、CVE-2017-3289：序列化与反射组合，在受限环境里拿到执行

这三类共同点：不是策略配错，而是 JVM 自身在校验或权限检查上留了缺口。判读时要把"配置问题"和"实现缺陷"分开——前者改策略，后者只能升级版本。

验证与判读
----------------------------------------
- 成功拦截：``AccessControlException`` 且日志里有对应 denied 记录，说明策略生效
- 毫无反应：先确认 ``-Djava.security.manager`` 真的生效，用 ``-Djava.security.debug=access`` 看有没有检查记录
- 部分 API 不拦：JDK 内部有若干方法被标注为不做检查，属于设计行为，要按 API 逐个核对
- 失败时先查三件事：策略文件的 codeBase 是否匹配、权限名是否写对、JDK 版本是否已废弃该机制

常见坑
----------------------------------------
- 现象：加了参数没效果。原因：JDK 版本里 SecurityManager 已废弃或移除，参数被忽略。
- 现象：策略写了却全拒。原因：codeBase 的结尾斜杠写法不对，``/path/-`` 与 ``/path`` 语义不同。
- 现象：本地拦截、线上不拦。原因：线上启动脚本没带参数，或容器里被镜像覆盖。
- 现象：某个库报权限异常。原因：库在静态初始化里读配置文件，需要补 read 权限。
- 现象：以为沙箱能挡 RCE。原因：沙箱只管"能不能做"，管不了"代码是否已被加载"。

练习
----------------------------------------
1. 写一份策略，只允许 demo 读 ``/tmp`` 与写标准输出，验证三条越权操作都被拒
2. 用 ``-Djava.security.debug=access`` 找出 demo 启动时被检查的全部权限，按频率排序
3. 把 ``doPrivileged`` 加在错误的位置，观察权限被意外放大的现象
4. 在 JDK 8 与 17 上各跑一次同一份 demo，记录行为差异并解释
5. 组合题：一个插件系统宣称"用自定义 ClassLoader 做了隔离"，写出三条能证伪它的实验

小结
----------------------------------------
原理：沙箱靠 CodeSource + ProtectionDomain + 权限检查三层，``doPrivileged`` 可截断检查链。
判据：能启用、策略匹配、检查日志出现 denied，三条齐了才算沙箱真的在工作。
动作：先看启动参数，再看策略文件的 codeBase，最后用 debug 日志确认哪一次检查被放行。

参考链接
----------------------------------------
- `Java SE Security Guide <https://docs.oracle.com/en/java/javase/17/security/index.html>`_
- `SecurityManager API <https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/SecurityManager.html>`_
- `Escaping the Java Sandbox (Phrack) <http://phrack.org/issues/69/9.html>`_
- `JEP 411: Deprecate the Security Manager for Removal <https://openjdk.org/jeps/411>`_
