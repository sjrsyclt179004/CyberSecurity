Java 反序列化
========================================

本节导学
----------------------------------------
学完这一节，你能读出 ``readObject`` 的调用时机，能在图上指出一条 gadget 链的三段结构，并会用 ysoserial 在本机验证某条链是否可用。
前置知识：Java 反射与类加载（见 ``language/java/ref``、``language/java/class``）、``Serializable`` 接口与对象流的基本读写。
工作中它出现在两处：审计那些接收序列化数据的接口（RMI、JMX、会话、缓存、消息队列）；判断一份公开载荷在目标 JDK 上还剩多少成功率。

原理
----------------------------------------
``ObjectOutputStream.writeObject()`` 把对象图写成二进制流，``ObjectInputStream.readObject()`` 再按流里的类描述重建对象。与 PHP 的差别有两点：Java 的流带完整类描述（类名、SUID、字段签名），重建时还会调用目标类自己写的 ``readObject``。
类比：这套机制像"按对方提供的图纸装配设备"，图纸里连"装配完成后先跑哪段自检程序"都写明。攻击者要做的就是挑一段有副作用的自检程序，再把图纸上的零件换成能一路触发到命令执行的类。
因果链：流里的类名与字段由发送方决定 → 接收方按类名加载本地类 → 类若自定义了 ``readObject``，它一定被调用 → 该方法里每一次方法调用都是可替换的跳板 → 最终落到 ``Runtime.exec`` 一类 sink。

流的三层结构
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    # 用 xxd 观察一条序列化流的前几行
    xxd payload.bin | head -4

    aced 0005      # STREAM_MAGIC 与 STREAM_VERSION，固定开头
    73             # TC_OBJECT，后面是一个对象
    72             # TC_CLASSDESC，类描述开始
    ...            # 类名、serialVersionUID、字段签名、父类描述

反序列化时序
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- 校验头部 ``aced 0005``，不匹配抛 ``StreamCorruptedException``
- 读对象标识，遇到 ``0x73`` 进入 ``readOrdinaryObject``
- 读类描述，``resolveClass`` 按类名加载本地类；同名但 SUID 不同抛 ``InvalidClassException``
- 用最近的非 Serializable 父类的无参构造创建实例，构造函数里的逻辑可能被完全跳过
- 字段逐个回填后，调用该类的 ``readObject``；没有自定义就只回填字段
- 对象图读完后若类有 ``readResolve``，用它的返回值替换对象

判读要点：``readObject`` 在字段回填之后才执行，因此它读到的每个属性都是攻击者写入的值；``readResolve`` 原本用于维持单例，若其中有反射或类型转换，同样是可用的 sink。

分类与判断
----------------------------------------
按入口位置分四类。
- 原生流：``ObjectInputStream`` 直接读取请求体、Cookie、上传文件
- 封装入口：JSON 库开启默认类型、Hessian、XStream、部分组件对 ``@type`` 的解析
- 协议入口：RMI、JMX、JNDI 返回的对象、中间件的集群同步通道
- 持久化入口：session 文件、缓存里的序列化对象、消息队列中的消息体

按链的形态分三类。
- 有专门入口类的链：依赖 ``AnnotationInvocationHandler`` 一类在 ``readObject`` 中遍历容器的类
- 组件自带危险 ``readObject``：某些库自己的 ``readObject`` 就完成调用
- 仅用于探测的链：URLDNS 只发一次 DNS 查询，不执行代码，用来确认"这里真的会反序列化"

判据只有三条：入口能反序列化、classpath 里有可用 gadget、JDK 版本没把路堵死。三条同时成立才谈得上利用。

前置知识速查
----------------------------------------
- 序列化条件：类实现 ``Serializable``，未被 ``transient`` 修饰的字段都会进流
- SUID 校验：``serialVersionUID`` 不一致时目标直接拒绝，跨版本利用常卡在这一步
- ``readObject`` 写法：``private void readObject(ObjectInputStream in)``，内部先 ``defaultReadObject()`` 再写业务
- 反射三件套：``Class.forName``、``getMethod``、``invoke``，链里几乎所有动态调用都靠它
- ``Transformer`` 接口：CommonsCollections 的链都建在"把对象 A 转换成对象 B"这个抽象之上

环境准备
----------------------------------------
- 老 JDK：8u65 一类版本，配 ``commons-collections:3.1``，用来看经典链为何成立
- 新 JDK：11 或 17，用来看 JEP290 与模块化带来的变化
- ysoserial：``java -jar ysoserial.jar`` 不带参数会列出全部链名
- 靶场：vulhub 中任一 Java 反序列化环境，接口统一写作 TARGET:PORT

第一步：把对象写成流再读回来
----------------------------------------
::

    # 最小可序列化类，观察 readObject 被调用时字段是否已赋值
    public class Probe implements Serializable {
        private static final long serialVersionUID = 1L;
        public String cmd = "id";
        private void readObject(ObjectInputStream in) throws Exception {
            in.defaultReadObject();
            System.out.println("[readObject] cmd=" + cmd);
        }
    }

    # 写出去以后看开头
    xxd probe.bin | head -3

应看到：文件开头是 ``aced 0005``，紧跟 ``73 72``，再往后能直接看到明文类名。控制台打印的 cmd 是流里的值，证明 ``readObject`` 执行时字段已由发送方决定。

第二步：拆一条链的三段结构
----------------------------------------
以 CommonsCollections 这一类链为例，抽象后只有三层，每层只做一件事。
- 入口层：一个在反序列化时被自动调用的类，它把读到的 Map 当成"带回调的 Map"来遍历。典型是 ``AnnotationInvocationHandler`` 的 ``readObject``
- 中转层：``LazyMap`` 在键不存在时调用 ``factory.transform(key)``，``ChainedTransformer`` 把多个 ``Transformer`` 依次执行
- 执行层：``InvokerTransformer`` 用反射调用任意方法，最后一步落到 ``Runtime.getRuntime().exec(...)``

串起来的效果是：反序列化 → 入口遍历容器 → 触发 ``get`` → 触发 ``transform`` → 反射执行命令。
这一步只要求你在图上逐层指出来，不必手写载荷：链的每一环都是库里的正常代码，危险来自这些正常代码被拼成了一条通路。

第三步：用 ysoserial 生成并本地验证
----------------------------------------
::

    # 列链名，确认目标 JDK 与依赖匹配哪一条
    java -jar ysoserial.jar

    # 生成载荷，本地实验用无副作用命令
    java -jar ysoserial.jar CommonsCollections5 'id' > payload.bin

    # 本地服务端：读文件后反序列化
    java -cp .:ysoserial.jar Deserialize payload.bin

应看到：版本匹配时命令输出出现在标准输出；不匹配时通常抛 ``ClassNotFoundException``\ （缺 gadget）或 ``InvalidClassException``\ （SUID 不符）。
判读顺序：先看异常类型区分"缺类"还是"被拦"，再看有没有回显。没有回显不代表失败，改用 DNS 或 HTTP 外连探针确认执行。

第四步：对照两个 JDK 版本
----------------------------------------
- 在 8u65 上跑 LazyMap 版 CC1，通常直接成功
- 8u71 之后 ``AnnotationInvocationHandler.readObject`` 改为用 ``LinkedHashMap`` 拷贝，该入口失效，需要改走 CC5、CC6 一类避开它的链
- 8u121 与 8u191 之后 JNDI 远程类加载默认关闭，依赖远程 codebase 的链失效
- JDK 11 及以上 RMI 默认启用 JEP290 过滤器，多数原生流入口被拦，只能找未过滤的入口

应看到：同一条链在不同小版本上结论不同，这就是"版本决定可行性"的具体含义。

第五步：记录检测侧特征
----------------------------------------
- 流量：请求体以 ``aced 0005`` 开头，或 base64 后以 ``rO0AB`` 开头
- 类名：``TemplatesImpl``、``InvokerTransformer``、``BadAttributeValueExpException``、``PriorityQueue`` 出现在业务报文里
- 行为：Java 进程向陌生 LDAP 或 RMI 端口发起连接，或短期内加载从未出现过的类
- 日志：JEP290 过滤器输出 rejected 记录，或大量 ``InvalidClassException``
- 加固：``ObjectInputFilter`` 白名单、关闭 JSON 库的默认类型、不对外暴露 RMI 与 JMX 端口

验证与判读
----------------------------------------
- 成功标志是命令输出或外连记录，不是"没有报错"
- 抛 ``ClassNotFoundException``：目标 classpath 缺该类，链不成立，换链或换入口
- 抛 ``InvalidClassException``：类名对了但版本不同，需要与目标依赖版本对齐
- 命令执行了却没有回显：属于正常现象，用 DNS 或 HTTP 出网验证，或改用回显技巧
- 失败时先查三件事：入口是否真的读流、依赖版本、JDK 是否已启用过滤器

常见坑
----------------------------------------
- 现象：本地成功、目标失败。原因：目标依赖版本与本地不一致，gadget 类不存在。
- 现象：反序列化报 SUID 错。原因：载荷按另一版本编译，``serialVersionUID`` 对不上。
- 现象：构造函数里的逻辑没执行。原因：反序列化不走构造函数，依赖构造初始化的状态为空。
- 现象：命令执行无感知。原因：容器里没有回显通道，需要外连或写文件确认。
- 现象：高版本 JDK 上传奇失败。原因：JEP290 与模块化把原生流入口堵了，需要换协议入口。

练习
----------------------------------------
1. 用 xxd 标注一条流里类名、SUID、字段签名的位置
2. 写一个带 ``readObject`` 的类，让它在反序列化时打印字段值，并解释为什么构造函数没被调用
3. 用 URLDNS 链验证一个接口是否反序列化，并说明它为什么不能执行命令
4. 在同一份载荷上分别用 JDK 8u65 与 JDK 17 运行，记录异常差异并解释原因
5. 组合题：目标只收 JSON，设计一条"默认类型开启 + 可控字段"的验证路径，并给出对应的加固建议

小结
----------------------------------------
原理：流里带类名与字段，重建对象时会调用类自己的 ``readObject``。
判据：入口能读流、classpath 有 gadget、JDK 未拦截，三条齐了才有戏。
动作：找入口类 → 找中转的 ``transform`` 链 → 找 sink，再用 ysoserial 做版本对照验证。

参考链接
----------------------------------------
- `ysoserial <https://github.com/frohoff/ysoserial>`_
- `JEP 290: Filter Incoming Serialization Data <https://openjdk.org/jeps/290>`_
- `marshalsec <https://github.com/mbechler/marshalsec>`_
- `OWASP Deserialization Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html>`_
