Shell 脚本入门
========================================

这一篇是教学篇
----------------------------------------
目标是让没写过脚本的人能写、能改、能读。所以从最小的脚本讲起，每一步都给可运行的例子，最后再回到“读懂别人的脚本”和“安全视角”上。

先跑一个脚本
----------------------------------------
::

    #!/usr/bin/env bash
    # hello.sh
    echo "hello, $1"
    echo "script: $0, args: $#"

    chmod +x hello.sh
    ./hello.sh world

要点：

- 第一行是 shebang，决定用哪个解释器；``#!/bin/sh`` 与 ``#!/bin/bash`` 的语法范围不同
- ``$1`` 是第一个参数，``$0`` 是脚本名，``$#`` 是参数个数
- 不加 ``chmod +x`` 就用 ``bash hello.sh`` 执行，两者等价
- 退出码 ``$?`` 是脚本与外部命令沟通的方式，0 表示成功

变量与引号
----------------------------------------
::

    name="world"
    echo "hello $name"      # 双引号：变量会被展开
    echo 'hello $name'      # 单引号：原样输出
    echo hello $name        # 不加引号：会做单词拆分与通配符展开

三条规则记牢：

- 双引号里的变量会展开，单引号里的一切都是字面量
- 不加引号的变量会被空格切开，还会被当成通配符展开，这是绝大多数脚本 bug 的来源
- 需要拼接时用 ``"${name}_suffix"``，花括号划清变量边界

变量还有几种常用形态：

::

    ${var:-default}     # 未设置时用默认值
    ${var:=default}     # 未设置时赋值并返回
    ${#var}             # 长度
    ${var%.*}           # 去掉最后一个 . 之后的部分
    ${var//a/b}         # 把 a 全部替换成 b

参数处理
----------------------------------------
::

    echo "all: $@"          # 每个参数保持独立
    echo "all: $*"          # 所有参数拼成一个词
    while [ $# -gt 0 ]; do
      echo "arg: $1"
      shift
    done

- 遍历参数用 ``"$@"``，几乎总是比 ``$*`` 正确
- ``shift`` 每次丢掉第一个参数，适合写带子命令的脚本

条件判断
----------------------------------------
::

    if [ "$uid" -eq 0 ]; then
      echo "root"
    elif [ -z "$uid" ]; then
      echo "empty"
    else
      echo "user $uid"
    fi

    [ -f /etc/passwd ] && echo "file exists"
    [ -d /tmp ] || mkdir -p /tmp

- 数字比较用 ``-eq -ne -lt -gt``，字符串比较用 ``= != -z -n``
- 文件测试：``-f`` 文件、``-d`` 目录、``-r`` 可读、``-x`` 可执行
- ``[ ]`` 是 POSIX 写法，``[[ ]]`` 是 bash 扩展，支持 ``&&``、``||``、正则 ``=~``，且不会做单词拆分

循环
----------------------------------------
::

    for f in *.log; do
      echo "处理 $f"
    done

    for i in $(seq 1 3); do echo "$i"; done

    while read -r line; do
      echo "行: $line"
    done < input.txt

    case "$1" in
      start) echo "starting" ;;
      stop)  echo "stopping" ;;
      *)     echo "usage: $0 {start|stop}"; exit 1 ;;
    esac

逐行读文件要用 ``while read -r`` 而不是 ``for line in $(cat file)``，后者会按空格切词并吞掉空行。

函数
----------------------------------------
::

    backup() {
      local dir="$1"                    # local 限定作用域
      [ -d "$dir" ] || { echo "no dir"; return 1; }
      tar -czf "/tmp/$(basename "$dir").tar.gz" "$dir"
      return 0
    }

    backup /etc && echo "ok"

- 函数没有真正返回值，``return`` 只给退出码，要返回数据就用 ``echo`` 配合 ``$( )``
- 参数用 ``$1 $2``，不要用全局变量传参
- ``local`` 能避免污染全局作用域，写库函数时必加

管道与重定向
----------------------------------------
::

    command > out.txt          # 覆盖标准输出
    command >> out.txt         # 追加
    command 2> err.txt         # 只重定向错误
    command &> all.txt         # 输出与错误都重定向（bash）
    command < input.txt        # 标准输入
    cmd1 | cmd2                # 管道：前一个的输出作为后一个的输入

    cat <<EOF > config.ini
    [app]
    debug = false
    EOF

- ``<<EOF`` 是 heredoc，写配置、生成文件很方便
- 管道里每个命令在子 shell 中执行，里面改的变量不会影响外层

常用工具组合
----------------------------------------
::

    # 统计访问量前 10 的 IP
    awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10

    # 提取所有邮箱
    grep -Eo '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+' *.txt | sort -u

    # 批量替换文件里的字符串
    grep -rl "old.example" . | xargs sed -i 's/old\.example/new.example/g'

把它们当积木：``grep`` 过滤、``sed`` 替换、``awk`` 取列统计、``sort/uniq`` 去重计数、``xargs`` 批量执行。

错误处理
----------------------------------------
::

    set -euo pipefail
    trap 'echo "failed at line $LINENO" >&2' ERR
    trap 'rm -f "$tmpfile"' EXIT

- ``-e`` 出错即退出，``-u`` 使用未定义变量即报错，``-o pipefail`` 让管道中任一环失败都算失败
- ``trap`` 适合做清理与错误上报
- 需要容忍失败的命令用 ``cmd || true`` 显式忽略

练习
----------------------------------------
1. 写一个脚本，接收目录参数，统计其中各类文件数量并按数量排序输出
2. 读一个日志文件，输出状态码非 200 的请求及其来源 IP
3. 写一个带 ``start`` / ``stop`` / ``status`` 子命令的脚本，用 ``case`` 分派

回到读懂别人的脚本
----------------------------------------
- 先看 shebang 与 ``set`` 选项：决定它能容忍什么错误
- 再看 ``source`` 引入的文件，逻辑常在别处
- 变量是否被引号包住、是否进入 ``eval`` 或 ``sh -c``，这是注入的判据
- 看下载与执行：``curl ... | sh`` 一类写法没有校验环节

安全视角
----------------------------------------
- 变量来自外部却被拼进命令、路径或 ``eval``
- 通配符注入：目录里存在以 ``--`` 开头的文件名时，``tar``、``chown`` 的参数会被劫持
- 日志里打印了令牌或密码
- 把用户输入当文件名使用却没有做路径规范化

参考链接
----------------------------------------
- `GNU Bash 手册 <https://www.gnu.org/software/bash/manual/>`_
- `ShellCheck <https://www.shellcheck.net/>`_
- `Google Shell 风格指南 <https://google.github.io/styleguide/shellguide.html>`_