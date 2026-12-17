Golang
========================================

本节导学
----------------------------------------
学完这一节，你能说清 Go 的字符串为什么"按字节算长度"，能分辨 ``text/template`` 与 ``html/template`` 的转义差别，并能在本地把"用户输入当模板""拼接后进子进程""路径穿越"三类问题各复现一次。
前置知识：Go 的基本语法、``net/http`` 的处理函数签名、模板库的基本用法（见 ``intro`` 的编程语言部分）。
工作中它出现在：审计用 Go 写的网关、任务调度、报表服务；这些服务常把配置与模板都放在运行时拼装，是注入类问题的高发区。

原理
----------------------------------------
Go 的运行时把自己实现的线程叫 Goroutine（G），把内核线程叫 M；G 被调度到 M 上执行，这套调度模型即 G:M 线程模型，常被称为 M:N 模型、用户空间线程或绿色线程模型。
安全含义：一个 G 阻塞不会拖死整个进程，所以"某条请求很慢"常常不影响其它请求，反过来也让"用延迟判断注入成功"变得更难读。判断超时与竞态时，先记住这一点。

字符串是第二层基础。它的规则很硬：
- Go 源码始终按 UTF-8 解释
- 表示一个 Unicode 码点的字节序列称为 ``rune``
- 不保证字符串内容已被规范化：视觉相同的两个串，字节可以不同
- 字符串可以包含任意字节，不一定是合法 UTF-8
- 只有不含字节级转义符时，字符串才保证是合法 UTF-8 序列

因果链：长度按字节算 → 校验按字符想 → 长度限制、截断、黑名单都能被多字节字符绕过；不规范化 → 同一个"看起来一样"的串在过滤与使用两处被判成不同东西。
类比：字符串是一段字节通道，你不是在通道口收"字"，而是在收"砖块"；只数砖块的人，永远对不上按字写的规则。

分类与判断
----------------------------------------
按注入面分，判据是"外部字符串最后落到哪个解析器"。
- 模板注入：用户输入被 ``template.Parse`` 当模板源码
- 命令注入：外部字符串进 ``exec.Command`` 的 shell 分支或被拼成一个参数
- 路径穿越：外部路径进 ``filepath.Join`` 或直接拼文件系统路径
- SQL 与 NoSQL：字符串拼接进查询语句
按转义策略分，判据是"有没有用对包"。
- ``text/template``：不转义，输出即原文，用于纯文本
- ``html/template``：按 HTML 上下文自动转义，用于页面
- 手写替换：既不转义也不区分上下文，风险最高
按可控粒度分，判据是"能不能控制分隔符"。
- 可控整段语句：直接注入
- 可控单个参数：要绕开参数边界，例如空格、引号、通配符
- 只可控长度：走截断与多字节绕过

前置知识速查
----------------------------------------
- ``len(s)`` 是字节数，``utf8.RuneCountInString(s)`` 是字符数，``len([]rune(s))`` 等价于后者
- ``filepath.Join`` 会做清理，但 ``..`` 仍可跳出给定的根目录
- ``template.Must(template.New("t").Parse(src))`` 在 ``src`` 非法时 panic，服务里要用错误返回版本
- ``exec.Command("ping", "-c", "1", host)`` 不经过 shell；``exec.Command("sh", "-c", "ping "+host)`` 经过
- ``http.FileServer`` 自带一定保护，但自己实现的下载接口通常没有

环境准备
----------------------------------------
- Go 1.21 以上，任选目录执行 ``go mod init lab``
- 实验文件 ``main.go``，用 ``go run .`` 直接跑，端口统一写 PORT
- 模板与路径实验只需要标准库，不需要第三方依赖
- 对照环境：一个最小 HTTP 服务，把用户输入分别交给 ``text/template`` 与 ``html/template``

第一步：先看清字节与字符的差别
----------------------------------------
::

    // main.go
    s := "中文"
    fmt.Println(len(s), utf8.RuneCountInString(s))
    fmt.Println([]byte(s))

应看到：``6 2``，随后是六个字节的十进制值。长度校验写成 ``len(s) <= 8`` 时，两个汉字就已经占掉 6 个字节，攻击者能用多字节字符把"看着短"的输入塞进更长的内容。

第二步：两个模板包，一个转义一个不转义
----------------------------------------
::

    user := "<script>alert(1)</script>"
    data := map[string]string{"Name": user}

    var a, b bytes.Buffer
    texttemplate.Must(texttemplate.New("a").Parse("<b>{{.Name}}</b>")).Execute(&a, data)
    htmltemplate.Must(htmltemplate.New("b").Parse("<b>{{.Name}}</b>")).Execute(&b, data)
    fmt.Println("text/template:", a.String())
    fmt.Println("html/template:", b.String())

应看到：``text/template: <b><script>alert(1)</script></b>`` 与 ``html/template: <b>&lt;script&gt;alert(1)&lt;/script&gt;</b>``。
判读：用 ``text/template`` 渲染页面，等于把 XSS 直接写进响应；两者选错是本类漏洞最常见的成因。

第三步：用户输入被当成模板源码
----------------------------------------
::

    type Box struct{ Secret string }
    func (b Box) Get() string { return b.Secret }

    userTpl := `{{.Get}}`                        // 来自请求参数
    var buf bytes.Buffer
    texttemplate.Must(texttemplate.New("t").Parse(userTpl)).Execute(&buf, Box{Secret: "INTERNAL_VALUE"})
    fmt.Println(buf.String())

应看到：``INTERNAL_VALUE``。模板不是"填空文本"，它是可执行结构：只要数据对象上有方法，模板就能调用它。
判读：把用户输入交给 ``Parse`` 而不是当作 ``Execute`` 的数据，就是模板注入；能不能打到敏感方法，取决传给模板的数据对象暴露了什么。

第四步：命令注入的两种写法
----------------------------------------
::

    host := "example.com; id"                    // 外部输入

    exec.Command("sh", "-c", "ping -c 1 "+host).Run()   // 危险：经过 shell
    exec.Command("ping", "-c", "1", host).Run()         // 相对安全：参数不经过 shell

应看到：第一种写法里 ``; id`` 被 shell 解释，命令会继续执行；第二种写法里分号只是主机名的一部分，``ping`` 报解析失败。
判读：Go 本身不拼接命令，拼接是开发者写出来的。看到 ``sh -c`` 或 ``cmd /c`` 再拼字符串，直接按命令执行评估。

第五步：路径穿越只差一个 ``..``
----------------------------------------
::

    fmt.Println(filepath.Join("/srv/files", "../../etc/passwd"))

应看到：路径已经跳出 ``/srv/files``，Linux 下是 ``/etc/passwd``，Windows 下是 ``\etc\passwd``。
判读：``filepath.Join`` 只做清理不做限制。安全的写法是先 ``filepath.Clean``，再确认结果仍以固定根目录前缀开头，或用 ``os.OpenRoot`` 一类受限接口。

第六步：把实验接成一条请求
----------------------------------------
::

    http.HandleFunc("/render", func(w http.ResponseWriter, r *http.Request) {
        tpl := r.URL.Query().Get("tpl")
        texttemplate.Must(texttemplate.New("t").Parse(tpl)).Execute(w, map[string]string{"Name": "guest"})
    })
    http.ListenAndServe(":PORT", nil)

应看到：请求 ``http://TARGET:PORT/render?tpl={{.Name}}`` 时页面输出 ``guest``；换成非法模板时服务 panic 并断开连接。
判读：panic 本身就是信号——``Must`` 把解析错误变成了崩溃，一条畸形参数就能造成拒绝服务。

验证与判读
----------------------------------------
- 成功标志：模板输出里出现你指定的值或方法返回值；子进程真的跑起来；读到了根目录之外的文件。
- 失败先查三件事：用的是不是 ``html/template``（它会转义并让载荷失效）、``exec`` 是否走了 ``sh -c``、路径是否被额外做了前缀校验。
- 判读技巧：模板注入先用 ``{{.}}`` 打印整个数据对象，一次就能看出有哪些字段与方法可调。

常见坑
----------------------------------------
- 用 ``len`` 做长度校验，被多字节字符绕过。
- 以为 ``strings.Replace`` 去掉 ``../`` 就够了，``....//`` 与编码变形仍可绕过。
- 把 ``text/template`` 用在页面上，以为它会自动转义。
- 在 HTTP 处理函数里用 ``Must``，把参数错误放大成进程级拒绝服务。
- 只看 ``exec.Command`` 就放心，忽略了参数里拼了 ``sh -c``。

练习
----------------------------------------
1. 写一个只允许 8 字节以内的输入校验，用多字节字符构造一条能通过校验却更长的载荷。
2. 把第三步的模板数据对象换成含多个方法的类型，找出哪些方法可以被模板直接调用。
3. 给第五步加"结果必须以 ``/srv/files`` 开头"的校验，再设计一条绕过思路并说明前提。
4. 用 ``exec.CommandContext`` 加超时重写第四步的危险写法，说明它挡不住什么。
5. 用 ``html/template`` 渲染一段含 ``href`` 的用户输入，观察转义结果，判断需要额外处理哪些上下文。

小结
----------------------------------------
Go 的问题不在语言，而在"把外部字符串交给了解析器"：模板、shell、文件系统各是一个解析器。判据只有两条——输入进了哪个解析器，那个解析器的转义有没有被正确使用。

参考链接
----------------------------------------
- `Strings, bytes, runes and characters in Go <https://go.dev/blog/strings>`_
- `text/template 文档 <https://pkg.go.dev/text/template>`_
- `html/template 文档 <https://pkg.go.dev/html/template>`_
- `os/exec 文档 <https://pkg.go.dev/os/exec>`_
