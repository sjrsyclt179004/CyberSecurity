基本概念
========================================

本节导学：这一页解决什么问题
----------------------------------------
后面每一节都会出现 JVM、JCL、OGNL、反射这些词。这一页把它们压成一张词汇表，并给出每个词对应的"最小可观察现象"——你能用一行代码或一条命令验证它确实存在。读完之后，看到 payload 里的 ``Class.forName``、``getRuntime``、``__class__`` 你不必再回头查。
定位：速查页。不追求完整，只保证"用得上、能验证、不写错"。

运行时词汇
----------------------------------------
- JVM：Java 平台的执行核心，用机器码实现，包含字节码解释器、JIT 编译器与垃圾收集器。它本体是二进制程序，因此同样受内存破坏类攻击的影响。观察方式：``java -version`` 与 ``-XX:+PrintFlagsFinal``
- JCL：JVM 自带的标准类库，含数百个系统类。默认全部可信且拥有全部特权，这是"只要加载进来就能干活"的前提。观察方式：``java -XshowSettings:properties -version``
- JDK：开发工具包，分 Java SE 与 Java EE 等版本线。2006 年 11 月 17 日 Sun 以 GPL 发布源码后，出现了 OpenJDK 分支
- JMX：管理扩展，为应用植入管理能力，可远程读值、调用方法。危险点在"未配置认证"或"低版本反序列化"，两者都能走到远程代码执行。观察方式：``jconsole`` 连本地进程
- JNI：Java 与其它语言交互的接口，允许 Java 调用本地库
- JNA：建立在 JNI 之上的框架，自动完成 Java 接口到 native function 的映射，不需要另写 JNI 代码
- OGNL：对象导航语言，一行表达式即可存取任意属性、调用任意方法、遍历对象图、做类型转换。Struts2 用它做参数解析，于是参数名变成可执行表达式

OGNL 与 ValueStack 的关系
----------------------------------------
Struts2 的 ``ValueStack`` 分 root 与 context 两部分：root 里是当前 action 对象，context 里是 ``ActionContext`` 的全部内容。表达式从栈顶开始找名字，找不到再往 context 找——所以 ``#`` 前缀表示"从 context 取"，裸名字表示"从 root 取"。判断一个 Struts2 注入点时，先看参数是进了 root 还是 context。
::

    # 最小验证：OGNL 表达式能否被求值
    %{1+1}
    %{#context['xwork.MethodAccessor.denyMethodExecution']}

    应看到：前者返回 2，后者返回 false 或报错，说明表达式被解析了。

IO 模型
----------------------------------------
- BIO：同步阻塞，读写必须阻塞在一个线程内等待完成，一个连接一个线程
- NIO：同步非阻塞，Java 1.4 引入，对应 ``java.nio`` 包，提供 Channel、Selector、Buffer
- AIO：异步非阻塞，Java 7 引入，基于事件与回调

这三种模型对攻击判断的意义：BIO 容器在慢连接下更容易被占满线程，NIO 容器则常出现"请求体没读完就路由"的解析差异，反序列化入口往往落在这一层。

反射
----------------------------------------
反射是指在运行状态中，对任意一个类都能知道它的全部属性与方法；对任意一个对象都能调用它的任意方法与属性。这一能力是 Java 攻击的公共底座：gadget 链的每一跳几乎都是"拿到 Class → 拿到 Method → invoke"。

四个核心类：

- ``Class``：类的实体，一切反射的入口
- ``Field``：成员变量
- ``Method``：方法
- ``Constructor``：构造方法

最小可运行示例（本地实验，只做打印）：
::

    Class<?> c = Class.forName("java.lang.Runtime");
    Method m = c.getMethod("getRuntime");
    Object rt = m.invoke(null);
    c.getMethod("exec", String.class).invoke(rt, "id");

    // 应看到：当前进程用户与 uid，说明"字符串到方法调用"这条路是通的

``Class`` 常用方法
----------------------------------------
- ``forName(String className)`` 按全限定名加载类并返回 Class 对象，会触发静态初始化块
- ``newInstance()`` 创建实例，等价于调用无参构造
- ``getClassLoader()`` 取得加载该类的类加载器
- ``getName()`` / ``getSimpleName()`` 全限定名 / 短名
- ``getPackage()`` 所在包
- ``getSuperclass()`` 父类
- ``getInterfaces()`` 实现的接口数组
- ``getClasses()`` 所有 public 的内部类与接口
- ``getDeclaredClasses()`` 所有内部类与接口，含非 public
- ``getField(String name)`` / ``getFields()`` public 属性，含继承来的
- ``getDeclaredField(String name)`` / ``getDeclaredFields()`` 本类声明的属性，含 private
- ``getMethod(String name, Class... types)`` / ``getMethods()`` public 方法
- ``getDeclaredMethod(String name, Class... types)`` / ``getDeclaredMethods()`` 本类声明的方法
- ``getConstructor(Class... types)`` / ``getConstructors()`` public 构造方法
- ``getDeclaredConstructor(Class... types)`` / ``getDeclaredConstructors()`` 全部构造方法
- ``getAnnotation(Class)`` / ``getAnnotations()`` 公有注解
- ``getDeclaredAnnotation(Class)`` / ``getDeclaredAnnotations()`` 全部注解
- ``asSubclass(Class)`` 转成代表其子类的对象
- ``cast(Object)`` 把对象转成该类或接口的实例
- ``isInstance(Object)`` 判断对象是否该类的实例
- ``isInterface()`` / ``isArray()`` / ``isEnum()`` / ``isAnnotation()`` 类型判断
- ``isAnonymousClass()`` / ``isLocalClass()`` / ``isMemberClass()`` 内部类形态判断
- ``isAnnotationPresent(Class)`` 是否带指定注解

``Field`` 与 ``Method``
----------------------------------------
- ``Field.get(Object obj)`` 取 obj 上该属性的值
- ``Field.set(Object obj, Object value)`` 给 obj 的该属性赋值，改 ``static final`` 字段时常配合 ``setAccessible(true)``
- ``Field.equals(Object)`` 比较两个 Field 是否同一属性
- ``Method.invoke(Object obj, Object... args)`` 调用方法，静态方法第一位传 ``null``
- ``Constructor.newInstance(Object... initargs)`` 按参数创建实例

三个必须记住的细节
----------------------------------------
- ``getMethod`` 只找 public，``getDeclaredMethod`` 才找 private；后者通常要配 ``setAccessible(true)``
- ``Class.forName(name)`` 默认执行静态初始化；``Class.forName(name, false, loader)`` 只加载不初始化，写探测脚本时用它避免副作用
- 反射调用会把受检异常包成 ``InvocationTargetException``，看根因要取 ``getCause()``

小结
----------------------------------------
词汇：JVM 执行字节码，JCL 提供可信类库，反射把字符串变成方法调用，OGNL 把表达式变成属性与方法访问。
判据：只要代码里出现"外部字符串 → forName / getMethod / invoke / OGNL 求值"，就存在一次代码执行的机会。
动作：先用一行反射示例在本机验证链路，再去目标上找同一结构的入口。

参考链接
----------------------------------------
- `Java SE API 与工具文档 <https://docs.oracle.com/en/java/javase/17/docs/api/>`_
- `Java SE Security Guide <https://docs.oracle.com/en/java/javase/17/security/index.html>`_
- `Apache Commons OGNL <https://commons.apache.org/proper/commons-ognl/>`_
