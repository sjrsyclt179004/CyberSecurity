Ruby
========================================

本节导学
----------------------------------------
学完这一页，你能识别 Ruby 的四类危险调用（反序列化、动态派发、求值、命令执行），并给出判断顺序。
前置知识：面向对象的基本概念、序列化与反序列化的含义（见 ``language/php/unserialize`` 的通用部分）。
工作中它出现在：审计 Rails 项目、排查依赖型反序列化、读 Gem 的安全公告。

为什么安全从业者要看这一页
----------------------------------------
Ruby 有两个特性直接决定漏洞形态：一是"一切皆对象"，方法可以被动态派发；二是序列化格式 ``Marshal`` 能还原成任意对象结构，还原过程会触发对象自己的方法。
前者让"用户可控的方法名"变成任意方法调用，后者让"反序列化"从数据问题升级成代码问题。Rails 生态里的多数高危漏洞都能追到这两条。

语言特征
----------------------------------------
- 一切皆对象：字符串、数字、类本身都是对象，都能接收方法
- 动态派发：``send`` 与 ``public_send`` 可以按字符串调方法
- 求值家族：``eval``、``instance_eval``、``class_eval`` 把字符串当代码
- 字符串插值：``"#{expr}"`` 会在双引号内求值，单引号不会

安全含义：审计时看到 ``send(params[:m])`` 这种写法，等于看到"任意方法调用"；看到 ``eval`` 加上拼接，等于看到代码执行。

序列化与反序列化
----------------------------------------
``Marshal.dump`` 与 ``Marshal.load`` 是 Ruby 原生的对象序列化，它能保存完整的对象图，包括类名与实例变量。
::

    require "json"
    data = { "user" => "tom", "admin" => false }
    raw  = Marshal.dump(data)
    puts raw.bytesize
    back = Marshal.load(raw)
    puts back.inspect

应看到：先打印字节数，再打印 ``{"user"=>"tom", "admin"=>false}``。数据本身没变，但注意 ``Marshal.load`` 接受的结构远不止哈希。
安全含义：``Marshal.load`` 面对不可信数据时，构造者可以让"还原"这一步就调用到任意的既有类方法，这就是 Ruby 侧反序列化链的起点。判断方法：找到任何一处外部数据进 ``Marshal.load`` 的位置。
另一条常见路径是 YAML：``YAML.load`` 在旧版本中会按标签实例化对象，``Psych`` 的安全加载接口推出后行为才收紧。看到 ``YAML.load(params...)`` 一律按高危处理。

模板与求值
----------------------------------------
ERB 把 ``<%= %>`` 里的内容求值后拼进输出。用户能控制模板源码时，等于能执行任意 Ruby 代码；用户只能控制数据时，风险取决于有没有用对转义。
::

    require "erb"
    puts ERB.new("<%= 1 + 1 %>").result   # 2

应看到：``2``。模板是被"执行"的，不是被"填空"的；这条性质与 Go、PHP 的模板注入完全一致。

命令执行与文件
----------------------------------------
- 反引号、``%x{}``、``system``、``exec`` 都会起子进程；``system("cmd " + arg)`` 在只有单个参数时经过 shell
- ``open`` 与 ``IO.readlines`` 在参数以 ``|`` 开头时会按管道处理，形成"文件名即命令"的经典问题

安全含义：``open(params[:f])`` 是最经典的 Ruby 陷阱，判断时看参数是否以管道符或 ``|`` 前缀可控。

判读要点
----------------------------------------
- 看到 ``Marshal.load``、``YAML.load``、``eval``、``send``，先确认输入是否可控，再看目标类有没有危险方法
- 看到 ``system`` 与字符串拼接，判断是否走了 shell
- 看到 ``open``、``IO.read``，判断参数能否以管道符开头
- 看到 Gem 版本号，先查该版本的安全公告，Ruby 生态的修复节奏很快
- 看到 ``params`` 一路流到上述任一调用，直接按最坏情况写结论，再用最小请求验证

判断清单
----------------------------------------
审计一个 Ruby 项目时，按这个顺序过一遍，二十分钟能给出初步结论：
- 反序列化：搜索 ``Marshal.load``、``YAML.load``、``YAML.unsafe_load``、``JSON.load``，看输入来源
- 动态调用：搜索 ``send(``、``public_send(``、``eval(``、``instance_eval``、``constantize``，看参数是否含请求值
- 命令执行：搜索 ``system(``、``%x{``、反引号、``Open3``、``IO.popen``，看是否单参数拼接
- 模板：搜索 ``ERB.new``、``render inline:``，看模板源码是否可控
- 依赖：看 ``Gemfile.lock`` 里有没有长期未升级的组件，再对照公告
每一步都记录"可控 / 不可控 / 待验证"，不要在没有证据时写成结论。

参考链接
----------------------------------------
- `ruby deserialization <https://www.elttam.com.au/blog/ruby-deserialization/>`_
- `Ruby 安全漫谈 <https://mp.weixin.qq.com/s/ECLwMbbrf9lWXkhbUergXg>`_
- `Ruby 官方文档：Marshal <https://docs.ruby-lang.org/en/master/Marshal.html>`_
- `Ruby 官方文档：Kernel#open <https://docs.ruby-lang.org/en/master/Kernel.html>`_
