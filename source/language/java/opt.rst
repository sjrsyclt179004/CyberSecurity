部分运行选项与说明
========================================

本节导学：这一页解决什么问题
----------------------------------------
Java 的很多"安全边界"其实是一个启动参数。同一个 jar，加不加 ``-Dcom.sun.jndi.rmi.object.trustURLCodebase=true`` 就是两条完全不同的攻击路径。这一页把安全相关的 JVM 选项按用途分组，每条给出作用、影响与验证命令，方便你在看启动脚本、容器编排文件、Dockerfile 时快速判断这套环境松不松。
定位：速查页。改参数前先备份启动脚本，容器里改环境变量即可，不必重打镜像。

类验证
----------------------------------------
- ``-Xverify:none`` 关闭类加载时的验证措施，等价于 ``-noverify``。作用：畸形或手工构造的 class 文件不再在加载期被拦下。影响：加载更快，但字节码层面的错误会推迟到运行时才暴露
- ``-noverify`` 同上，是旧写法，新版本仍接受

验证命令：
::

    java -Xverify:none -cp . Demo
    java -XX:+PrintFlagsFinal -version | grep -i verify

    应看到：加参数后畸形 class 能加载成功；不加时抛 VerifyError。

信任边界
----------------------------------------
- ``-Dcom.sun.jndi.rmi.object.trustURLCodebase=true`` 允许 RMI 协议从远程 codebase 加载工厂类。8u113 起默认 false
- ``-Dcom.sun.jndi.cosnaming.object.trustURLCodebase=true`` 允许 CORBA 命名服务远程加载，8u113 起默认 false
- ``-Dcom.sun.jndi.ldap.object.trustURLCodebase=true`` 允许 LDAP 返回的 Reference 远程加载，8u191 起默认 false
- ``-Djava.rmi.server.useCodebaseOnly=true`` 禁止自动加载远程类文件，6u45 起默认 true
- ``-Djdk.serialFilter=...`` JEP 290 的进程级反序列化过滤器，可写黑名单、白名单、包前缀与数组长度上限

验证命令：
::

    java -Djdk.serialFilter='!com.example.*;maxdepth=5' -cp . Demo
    java -Dcom.sun.jndi.ldap.object.trustURLCodebase=true -cp . LookupDemo

    应看到：过滤器命中时抛 InvalidClassException；打开信任开关后低版本 JDK 才会去取远程 class。

调试与代理
----------------------------------------
- ``-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:PORT`` 开放远程调试端口，等于把 JVM 交给任何能连上的人
- ``-javaagent:/path/agent.jar`` 启动时插桩，可在 ``premain`` 里改字节码
- ``-XX:+DisableAttachMechanism`` 关闭 attach 机制，阻止本机进程动态挂载 agent
- ``-XX:+EnableDynamicAgentLoading`` JDK 21 起动态加载 agent 需显式开启，用于消除告警
- ``-Djdk.attach.allowAttachSelf=true`` 允许进程 attach 自己，常用于测试

验证命令：
::

    jcmd PID VM.flags
    jinfo -flags PID
    ss -lntp | grep PORT

    应看到：VM.flags 里能看到上面这些开关；调试端口在 ss 输出里处于 LISTEN。

类加载与内存观察
----------------------------------------
- ``-verbose:class`` 打印每个类的加载与卸载，定位"哪个类被初始化了"
- ``-XX:+TraceClassLoading`` 更细的类加载追踪，旧版本常用
- ``-XX:MaxMetaspaceSize=SIZE`` 限制元空间，防止恶意 defineClass 无限膨胀导致 OOM
- ``-XX:+HeapDumpOnOutOfMemoryError`` OOM 时落堆转储，事后分析 gadget 用了哪些类
- ``-XX:OnOutOfMemoryError=CMD`` OOM 时执行命令，本身也是一个执行面，审计时要留意

验证命令：
::

    java -verbose:class -cp . Demo | head -50
    java -XX:MaxMetaspaceSize=64m -cp . Demo

    应看到：前者输出类加载顺序；后者在反复 defineClass 时抛 OutOfMemoryError: Metaspace。

安全策略与沙箱
----------------------------------------
- ``-Djava.security.manager`` 启用 SecurityManager，可跟 ``allow``、``disallow`` 或类名
- ``-Djava.security.policy=/path/app.policy`` 指定策略文件，决定代码源的权限集
- ``-Djava.security.debug=access`` 打印每一次权限检查，排查 AccessControlException 最快的手段
- ``-Djava.io.tmpdir=/path`` 改临时目录，写文件类利用常受它影响

验证命令：
::

    java -Djava.security.manager=allow -Djava.security.debug=access -cp . SandboxDemo

    应看到：控制台出现成对的 access 检查记录，被拒的调用带 denied 字样。

审计时怎么用
----------------------------------------
1. 先看启动脚本、``setenv.sh``、Dockerfile 的 ``ENTRYPOINT``、K8s 的 ``JAVA_OPTS``
2. 记下四类关键项：信任边界、调试端口、agent、验证开关
3. 用 ``jcmd PID VM.flags`` 在运行态复核，防止配置被覆盖
4. 判断结论写成"该环境允许/禁止远程加载 + 调试端口是否可达"，不要只写"版本较老"

小结
----------------------------------------
原理：JVM 把信任边界、验证强度、可观测性都做成启动参数，参数就是配置面。
判据：出现 ``trustURLCodebase``、``jdwp``、``javaagent``、``-Xverify:none`` 之一，就要单独评估。
动作：脚本里先看，运行态用 ``jcmd`` 复核，结论落到"能不能远程加载 / 端口通不通"。

参考链接
----------------------------------------
- `java 命令与标准选项 <https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html>`_
- `JEP 290: Filter Incoming Serialization Data <https://openjdk.org/jeps/290>`_
- `Java Serialization Filtering 指南 <https://docs.oracle.com/en/java/javase/17/core/serialization-filtering1.html>`_
