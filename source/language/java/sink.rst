常见Sink
========================================

本节导学：这一页解决什么问题
----------------------------------------
审计 Java 源码时，你不需要记住所有类库，只需要认得"危险函数的形状"。这一页按漏洞类型把常见 sink 列全，每类开头给一条判据和一行示例，清单可直接当作审计 checklist 的检索词表用。用法是倒着查：先在代码里找到 sink，再往回追参数来源，最后判断有没有过滤。

命令执行/注入
----------------------------------------
判据：参数里出现用户可以控制的字符串，且没有被拆成固定参数数组。
- ``java.lang.Runtime.getRuntime().exec()``
- ``java.lang.ProcessBuilder``

一行示例：
::

    Runtime.getRuntime().exec(new String[]{"/bin/sh", "-c", cmd}); // 数组形式同样能被注入
    new ProcessBuilder("/bin/sh", "-c", cmd).start();

    应看到：cmd 可控时返回命令输出，exec 的单字符串版本在 Linux 上还会按空格拆分。

XXE
----------------------------------------
判据：解析器没有关闭外部实体，且 XML 内容来自外部。
- ``java.net.bull.javamelody.PayloadNameRequestWrapper``
- ``javax.xml.bind.Unmarshaller``
- ``javax.xml.parsers.DocumentBuilderFactory``
- ``javax.xml.parsers.SAXParser``
- ``javax.xml.stream.XMLStreamReader``
- ``javax.xml.transform.sax.SAXSource``
- ``javax.xml.transform.sax.SAXTransformerFactory``
- ``javax.xml.transform.TransformerFactory``
- ``javax.xml.validation.SchemaFactory``
- ``javax.xml.validation.Validator``
- ``javax.xml.xpath.XpathExpression``
- ``org.apache.commons.digester3.Digester``
- ``org.apache.ofbiz.base.util.UtilXml``
- ``org.dom4j.io.SAXReader``
- ``org.jdom.input.SAXBuilder``
- ``org.jdom2.input.SAXBuilder``
- ``org.xml.sax.helpers.XMLReaderFactory``
- ``org.xml.sax.XMLReader``

一行示例：
::

    <!-- 最小验证：实体是否被展开 -->
    <!DOCTYPE r [<!ENTITY x SYSTEM "file:///etc/passwd">]><r>&x;</r>

    应看到：响应里出现文件内容说明外部实体被解析；关闭 DTD 后应只返回解析错误。

SSRF
----------------------------------------
判据：请求地址由外部参数拼接，且没有做协议与目标白名单。
- ``HttpClient.execute``
- ``HttpClients.execute``
- ``HttpURLConnection.getInputStream``
- ``ImageIO.read``
- ``OkHttpClient.newCall.execute``
- ``Request.Get.execute``
- ``Request.Post.execute``
- ``URL.openStream``
- ``URLConnection.getInputStream``

一行示例：
::

    new URL(param).openStream();       // param 可控就是一次 SSRF
    ImageIO.read(new URL(param));      // 图片加载同样会发请求

    应看到：目标侧访问日志出现来自应用服务器的请求；把 param 换成内网地址可验证边界。

反序列化
----------------------------------------
判据：字节流进入反序列化函数，且反序列化器没有启用过滤器（JEP 290 或自定义白名单）。
相关 Sink 函数：
- ``JSON.parseObject``
- ``ObjectInputStream.readObject``
- ``ObjectInputStream.readUnshared``
- ``ObjectMapper.readValue``
- ``XMLDecoder.readObject``
- ``XStream.fromXML``
- ``Yaml.load``

以下方法在反序列化过程中会被自动调用，是 gadget 链的天然跳板：
- ``readObject``
- ``readExternal``
- ``readResolve``
- ``readObjectNoData``
- ``validateObject``
- ``finalize``

主流 JSON 库有 Gson、Jackson、Fastjson，JSON 常出现在反序列化入口，因此影响面很大：
- Gson 默认只反序列化基本类型，复杂类型需自己实现机制，相对安全；Jackson 未指明 ``@JsonAutoDetect`` 时不反序列化非 public 属性，防御时不要用 ``enableDefaultTyping``，相关 CVE 有 CVE-2017-7525、CVE-2017-15095
- Fastjson 支持 Bean 与 JSON 互转，开启 autoType 后可实例化任意类，相关 CVE 有 CVE-2017-18349 等

Fastjson 常见 sink 点：
- ``JSON.toJSONString``
- ``JSON.parseObject``
- ``JSON.parse``

一行示例：
::

    JSON.parseObject(input);                    // autoType 开启时 input 里的 @type 会被实例化
    JSON.parseObject(input, Feature.SupportAutoType);

    应看到：带 ``@type`` 的输入在开启 autoType 后能加载指定类；关闭后抛 autoType is not support。

小结
----------------------------------------
原理：sink 是"外部数据变成动作"的那一行，类型由它调用的库决定。
判据：先看参数来源是否可控，再看库的默认配置是否关闭了危险特性。
动作：用本页清单做检索词，先定位 sink，再回溯调用链，最后给出关闭特性或加白名单的修复建议。

参考链接
----------------------------------------
- `OWASP Deserialization Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html>`_
- `OWASP XXE Prevention Cheat Sheet <https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html>`_
