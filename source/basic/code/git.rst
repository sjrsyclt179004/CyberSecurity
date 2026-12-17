Git 入门
========================================

这一篇是教学篇
----------------------------------------
从“三个区域”讲起，先能日常提交与回退，再学分支协作，最后学查历史与找回误删。每一步都给命令与结果，读完应当能独立管理一个小仓库，也能读懂别人的提交历史。

三个区域
----------------------------------------
::

    工作区(working tree) --git add--> 暂存区(index/stage) --git commit--> 仓库(.git)

- ``git status`` 看当前状态，几乎所有问题都能从它的输出里找到下一步
- ``git diff`` 看工作区与暂存区的差异，``git diff --staged`` 看已暂存的差异
- 提交是快照，不是差异；差异是两次快照比较出来的结果

最小工作流
----------------------------------------
::

    git init                       # 新建仓库
    git clone URL                  # 克隆已有仓库
    git status
    git add file.txt               # 加入暂存区
    git add -A                     # 全部加入
    git commit -m "feat: add parser"
    git log --oneline -5
    git push origin main

第一次使用需要配置身份：

::

    git config --global user.name "NAME"
    git config --global user.email "mail@example.com"

分支
----------------------------------------
::

    git branch                     # 列出分支
    git switch -c feature/login    # 新建并切换（旧写法：checkout -b）
    git switch main                # 切回
    git merge feature/login        # 把该分支合并进当前分支
    git branch -d feature/login    # 删除已合并分支

冲突处理：合并时冲突文件会被标记，手工改完再 ``git add`` 并 ``git commit``。冲突本质是“同一处被两个分支改过”，先看清两边意图再决定保留哪边。

rebase 与 merge 的区别：``merge`` 保留分叉历史，``rebase`` 把提交“搬”到新基点，历史更线性。团队仓库通常约定不要 rebase 已推送的公共分支。

远程协作
----------------------------------------
::

    git remote -v                  # 查看远程地址
    git fetch origin               # 只拉取，不改工作区
    git pull --rebase              # 拉取并变基（团队常用）
    git push -u origin feature/x   # 首次推送并建立跟踪

- ``fetch`` 之后可以先用 ``git log origin/main..main`` 看差异再决定合并
- 推送被拒绝通常是远端有新提交，先 ``pull --rebase`` 再推

撤销与找回
----------------------------------------
::

    git restore file.txt            # 丢弃工作区修改（危险：不可恢复）
    git restore --staged file.txt   # 从暂存区撤回，保留工作区
    git reset --soft HEAD~1         # 撤销最近一次提交，改动回到暂存区
    git reset --mixed HEAD~1        # 撤销提交，改动回到工作区（默认）
    git reset --hard HEAD~1         # 撤销提交并丢弃改动（最危险）
    git revert COMMIT               # 生成一个反向提交，适合已推送的历史

误删抢救：

::

    git reflog                      # 所有 HEAD 移动记录，包括已“消失”的提交
    git checkout COMMIT -- path     # 从某次提交取回单个文件

``reflog`` 是本地救命的最后一招：只要提交过，即使分支被删、reset 过，通常还能找回。

查历史
----------------------------------------
::

    git log --oneline --graph --all      # 图形化看分支
    git log -p -- path/to/file           # 某文件的完整变更
    git show COMMIT                      # 单个提交的 diff
    git blame -L 10,30 file              # 逐行最后一次修改
    git log -S "keyword" --oneline       # 搜索字符串出现或消失的提交
    git bisect start                     # 二分定位“从哪次提交开始坏掉”

读提交时看三样：改了哪些文件、关键 hunk 是什么、有没有配套测试。

标签
----------------------------------------
::

    git tag v1.0.0
    git tag -a v1.0.0 -m "release"
    git push origin v1.0.0

标签是版本的锚点。排查漏洞影响范围时，``git diff v1.0.0..v1.1.0`` 能直接给出两个版本之间的全部改动。

协作规范
----------------------------------------
- 提交信息写清“做了什么、为什么”，而不是“update”
- 一个提交只做一件事，方便回滚与定位
- 主分支保护：禁止直接推送，必须走评审
- 提交前跑格式化与测试，避免把调试代码带进去

练习
----------------------------------------
1. 建一个仓库，提交三次，然后用 ``reset --soft`` 与 ``revert`` 各撤销一次，比较差异
2. 制造一次冲突并解决，记录冲突标记的含义
3. 用 ``reflog`` 找回被 ``reset --hard`` 丢弃的提交
4. 用 ``git log -S`` 找出某个字符串是在哪次提交被删除的
5. 用 ``git bisect`` 在一个有若干提交的仓库里定位“引入 bug”的提交

安全视角
----------------------------------------
- 历史里可能存在被删掉的密钥、内部地址、调试后门，删除文件不等于删除记录
- 从修复提交反推漏洞：只看 diff 里的条件判断与转义改动，就能推出触发条件
- 处置顺序是“先轮换凭据，再清理历史”，否则清理完仍是泄露状态

参考链接
----------------------------------------
- `Git 官方文档 <https://git-scm.com/docs>`_
- `Pro Git（中文） <https://git-scm.com/book/zh/v2>`_
- `git-filter-repo <https://github.com/newren/git-filter-repo>`_