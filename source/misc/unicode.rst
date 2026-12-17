Unicode
========================================

本节导学
----------------------------------------
学完这一页，你能判断一段转义到底是几个字符、能解释同形字为什么能骗过肉眼与过滤器，并能用 Python 现场验证正规化前后的差异。
需要的前置知识：字符编码的基本概念与 Python 的 ``unicodedata`` 模块（见 ``language/python``）。

什么时候查这一页
----------------------------------------
- 看到一串``\uXXXX`` 式转义，需要判断它到底是一个字符还是两个
- 做 WAF 绕过、同形字钓鱼、IDN 域名判定，需要一份码位清单
- 处理"看起来一样但长度不同"的字符串比较与去重问题
- 编码转换后出现截断、乱码或长度校验失败

基本概念
----------------------------------------
- BMP：Basic Multilingual Plane，基本多文种平面，是 Unicode 中的一个编码区块
- 码平面：编码点分为 17 个平面，每个平面 2^16（65536）个码位，可表示为 U+xx0000 到 U+xxFFFF，xx 取 0016 到 1016
- Code Point：也称 Code Position，码位或编码位置，指组成代码空间的数值
- Code Unit：某种编码方式里编码一个 Code Point 所需的最少字节数。UTF-8 最少 1 字节，UTF-16 最少 2 字节，UCS-2 为 2 字节，UCS-4 与 UTF-32 为 4 字节
- Surrogate Pair：为在 UTF-16 里向后兼容 UCS-2，取 UCS-2 范围里的 0xD800~0xDBFF（high surrogates）与 0xDC00~0xDFFF（low surrogates），一个 high 接一个 low 拼成四个字节表示超出 BMP 的字符；两个区间各 1024 个码位，合起来可表达 1024 × 1024 = 1048576 = 0x100000 个字符
- Combining Character：如 ``He̊llö`` 这类带重音符号的字符，组合实现会用多个码位
- BOM：字节顺序标记，码点 U+FEFF，用 UTF-16 或 UTF-32 编码时标示字节序，常被用来判断是否为 UTF 编码

编码方式
----------------------------------------
- UCS-2：定长编码，用一个 16 位码元表示码位，覆盖 0 到 0xFFFF
- UTF-8：变长编码，也是前缀码，用 1~4 字节覆盖所有有效编码点，各段规则如下
    - 7 位：U+0000~U+007F，1 字节，``0xxxxxxx``
    - 11 位：U+0080~U+07FF，2 字节，``110xxxxx`` 后接 1 个 ``10xxxxxx``
    - 16 位：U+0800~U+FFFF，3 字节，``1110xxxx`` 后接 2 个 ``10xxxxxx``
    - 21 位：U+10000~U+1FFFFF，4 字节，``11110xxx`` 后接 3 个 ``10xxxxxx``
    - 26 位：U+200000~U+3FFFFFF，5 字节，``111110xx`` 后接 4 个 ``10xxxxxx``
    - 31 位：U+4000000~U+7FFFFFFF，6 字节，``1111110x`` 后接 5 个 ``10xxxxxx``
- UTF-16：UCS-2 的拓展，用 1 或 2 个 16 位码元表示码位，覆盖 0 到 0x10FFFF

等价性问题
----------------------------------------
为兼容既有标准，Unicode 定义了等价性：有些字符在功能上与其它字符或序列等价，于是把一些码位序列定义成相等。两种概念：标准等价与兼容等价，后者范围更广，前者是后者的子集。例如字符 n 后接组合字符 ``~`` 与字符 ñ 既标准等价也兼容等价；合字ﬀ只兼容等价于两个 f。
正规化是把等价序列转成同一列序，序列在标准中称作正规形式。每种等价概念有两种形式（完全合成、完全分解），共四种：
- NFD：以标准等价方式分解
- NFC：以标准等价方式分解后重组
- NFKD：以兼容等价方式分解
- NFKC：以兼容等价方式分解后重组
兼容形式会改变内容：ﬃ（U+FB03）分解为 f、f、i；Ⅸ（U+2168）里的 I 可被搜到；上标 ⁵（U+2075）变 5。所以用 NFC 搜 f 会失败，用 NFKC 才会命中。字符数据库用兼容格式标签说明这类差异，如合字是 ``<compat>``、上标是 ``<super>``。

Tricks 与安全问题
----------------------------------------
- 长度陷阱：部分语言的字符串长度不是字符数，一个 UTF-16 字符可能算两位；翻转多字节编码时也常处理出错
- Visual Spoofing：bаidu.com（a 为 U+0430）与 baidu.com（a 为 U+0061）视觉相同但指向不同域名；bａidu.com（a 为 U+FF41）与后者视觉略有差异却指向同一域名
- Best Fit：两个字符编码不同、后者没有对应字符时，程序会找"最佳字符"自动转换，宽字符转单字节字符时语义会变
- Syntax Spoofing：用 U+2044（⁄）冒充分隔符，``http://macchiato.com⁄x.bad.com`` 在浏览器里显示的域名与真实跳转不一致
- Punycode Spoofs：``http://䕮䕵䕶䕱.com`` 对应 ``http://xn--google.com``；``http://䁾.com`` 对应 ``http://xn--cnn.com``；``http://岍岊岊岅岉岎.com`` 对应 ``http://xn--citibank.com``。部分浏览器直接显示 punycode，但仍可据此做 UI 欺骗
- Buffer Overflows：编码转换时有的字符会变成多个字符，如 Fluß → FLUSS → fluss，长度变化可能导致溢出

常见载荷
----------------------------------------
- URL：``‥`` (U+2025)、``︰`` (U+FE30)、``。`` (U+3002)、``⓪`` (U+24EA)、``／`` (U+FF0F)、``ｐ`` (U+FF50)、``ʰ`` (U+02B0)、``ª`` (U+00AA)
- SQL 注入：``＇`` (U+FF07)、``＂`` (U+FF02)、``﹣`` (U+FE63)
- XSS：``＜`` (U+FF1C)、``＂`` (U+FF02)
- 命令注入：``＆`` (U+FF06)、``｜`` (U+FF5C)
- 模板注入：``﹛`` (U+FE5B)、``［`` (U+FF3B)

可执行的判读
----------------------------------------
::

    # 一个字符还是两个？长度、码位、正规化一起看
    python3 -c "
    import unicodedata as u
    s='ñ'
    print(len(s), [hex(ord(c)) for c in s], u.normalize('NFD', s), len(u.normalize('NFD', s)))
    print(u.normalize('NFKC','ﬃ'), u.normalize('NFKC','⁵'))"

应看到：``len(s)`` 为 1、码位是 0xf1，NFD 之后长度变成 2（n 加 U+0303）；NFKC 把 ﬃ 变成 ffi、把 ⁵ 变成 5。长度校验与去重若不先正规化，同形字符串会被当成不同值。

::

    # 从请求里找出全角与同形字符，定位绕过的载荷
    python3 -c "
    import unicodedata as u
    s=open('req.txt',encoding='utf-8').read()
    print([ (c,hex(ord(c)),u.name(c,'?')) for c in s if ord(c)>127 ][:10])"

应看到：被替换成全角的 ``＇``、``＜`` 等字符会原样列出，名字里带 FULLWIDTH 的就是绕过点。

参考链接
----------------------------------------
- `Unicode equivalence <https://en.wikipedia.org/wiki/Unicode_equivalence>`_
- `Unicode Normalization Forms <http://unicode.org/reports/tr15/>`_
- `Unicode Security Considerations <http://unicode.org/reports/tr36/>`_
- `RFC 3629 UTF-8 <https://tools.ietf.org/html/rfc3629>`_
- `IDN homograph attack <https://en.wikipedia.org/wiki/IDN_homograph_attack>`_
