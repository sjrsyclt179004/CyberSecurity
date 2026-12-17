ASP
========================================

本节导学
----------------------------------------
学完这一页，你能在一个 ``.asp`` 页面里指出输入面与能力面，并判断它最可能出哪一类问题。
前置知识：HTTP 请求与响应、IIS 的基本概念。
工作中它出现在：内网老系统审计、设备后台排查、外包项目的代码初筛。

为什么安全从业者要看这一页
----------------------------------------
ASP 是 IIS 上最早的一批动态页面技术，今天仍大量存在于内网老系统、设备管理后台与外包交付的项目里。它的安全模型很薄：代码与页面混写、字符串拼接即查询、内置对象直接暴露请求与服务器能力。
遇到 ``.asp`` 后缀或 ``Microsoft-IIS`` 指纹时，你需要马上知道该看哪几个位置：``Request`` 的数据怎么进 SQL、``Server.CreateObject`` 造了什么、上传目录能不能执行脚本。

简介
----------------------------------------
ASP（Active Server Pages）是微软推出的动态服务器页面技术，页面文件后缀为 ``.asp``，默认用 VBScript 写成，也支持 JScript。
它由 IIS 的 ASP 扩展解析：请求进来后，IIS 把页面当模板执行，遇到 ``<% %>`` 就运行里面的脚本，遇到普通 HTML 就原样输出。
安全含义：判断一个 ``.asp`` 页面能不能被利用，等于判断"哪些 ``<% %>`` 块里的变量来自请求"。这是最省时间的入口。

内置对象
----------------------------------------
- ``Request``：读请求数据，``QueryString`` 取 GET、``Form`` 取 POST、``Cookies`` 取 cookie、``ServerVariables`` 取头与服务器变量
- ``Response``：写响应，``Write`` 输出内容、``Redirect`` 跳转、``End`` 终止
- ``Server``：``CreateObject`` 造 COM 对象、``MapPath`` 把虚拟路径转物理路径、``HTMLEncode`` 做转义
- ``Session`` 与 ``Application``：会话级与进程级共享存储

安全含义：``Request`` 是输入面，``Server.CreateObject`` 与 ``Response.Write`` 是能力面。审计时沿"输入面到能力面"找连通的路径。

判断思路
----------------------------------------
按输入位置分，判据是"数据从哪个集合来"。
- ``QueryString`` 与 ``Form``：最常见，URL 与表单直接可控
- ``Cookies``：容易漏，因为看起来只是状态
- ``ServerVariables``：头注入与日志注入的入口
按能力面分，判据是"进入哪个危险调用"。
- SQL：字符串拼接后交给连接对象执行
- 文件：``MapPath`` 加用户路径，形成任意读或覆盖
- 组件：``Server.CreateObject`` 造出脚本宿主一类对象，等于命令执行
按回显分：直接输出、错误回显、无回显三种，处理方式不同。

最小实验
----------------------------------------
在允许 ASP 的 IIS 上放一个 ``t.asp``，只做两件事：回显参数、演示拼接。
::

    <%
    Dim name, sql
    name = Request.QueryString("name")
    Response.Write "hello " & name
    sql = "select * from users where name='" & name & "'"
    Response.Write "<br>sql: " & sql
    %>

应看到：访问 ``http://TARGET:PORT/t.asp?name=tom`` 时页面出现 ``hello tom`` 与拼接后的 SQL 语句。
把 ``name`` 换成 ``' or '1'='1``，页面里的 SQL 变成 ``... where name='' or '1'='1'``，这就是最典型的注入形态。
判读：能看见拼接结果，就说明输入没有经过参数化；能不能真正注入，还要看后面交给哪个执行接口。

常见形态
----------------------------------------
- 拼接式 SQL 注入：``"select ... where id=" & Request("id")``，判据是引号能否闭合
- 任意文件读取或写入：``Server.MapPath(Request("f"))`` 后直接读写
- 组件实例化：``Server.CreateObject("WScript.Shell")`` 配合 ``.Exec``，等价命令执行
- 一句话脚本：``<%eval request("x")%>`` 一类写法，判据是页面里出现对请求值的求值
- 包含文件：``<!--#include file="..."-->`` 在服务端展开，用户可控时形成包含

判读要点
----------------------------------------
- 先看后缀与 IIS 版本，再决定用哪套语法去读源码
- 找 ``Request`` 的每一次出现，逐个追到使用点
- 看到 ``Server.CreateObject`` 与 ``eval``、``Execute``，直接按最坏情况评估
- 上传目录若允许脚本执行，上传就等于命令执行；这条要在配置层确认

参考链接
----------------------------------------
- `Microsoft Learn：ASP 概述 <https://learn.microsoft.com/en-us/previous-versions/iis/6.0-sdk/ms525554(v=vs.90)>`_
- `OWASP：SQL 注入 <https://owasp.org/www-community/attacks/SQL_Injection>`_
- `Deformity ASP/ASPX Webshell 学习笔记 <https://www.cnblogs.com/LittleHann/p/5016999.html>`_
