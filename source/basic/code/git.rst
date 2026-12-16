Git 与版本管理
========================================

简介
----------------------------------------

Git 在安全工作中被低估：它既是代码协作的基础，也是审计的原料。历史提交里常有被删掉的密钥、调试用后门、内网地址；分支模型与评审流程决定了代码进入生产前的检查点。本篇只讲与安全直接相关的用法：排查历史、清理泄露、签名与分支保护。

基本工作流
----------------------------------------
- 三区模型：工作区、暂存区、提交历史；``git add`` 进入暂存区，``git commit`` 生成不可变快照
- 常用组合：``git status`` 看状态、``git diff`` 看未暂存改动、``git diff --staged`` 看已暂存、``git log --oneline --graph`` 看历史
- ``.gitignore`` 只能阻止未跟踪文件被加入，已跟踪文件要先 ``git rm --cached``
- 远程操作：``git remote -v`` 看地址，``git fetch`` 取回，``git pull --rebase`` 线性化，``git push`` 推送
- 强推用 ``--force-with-lease`` 而不是 ``--force``，避免覆盖他人的新提交

分支与合并
----------------------------------------
- ``git switch -c BRANCH`` 建并切换；``git merge`` 保留合并点，``git rebase`` 重写历史，共享分支上慎用
- 冲突解决本质是三方合并；冲突标记会影响构建与审查，提交前必须清理
- ``cherry-pick`` 移植单个提交，``revert`` 生成反向提交，``reset`` 移动分支指针，三者对历史的影响完全不同
- 保护分支应禁止直推与强推，要求评审与状态检查通过，避免“绕过 CI 直接上线”

排查命令
----------------------------------------
- ``git log -p -- FILE`` 看某文件完整变更；``git log -S 'SECRET'`` 按内容出现与消失搜索，是找泄露最有效的手段
- ``git blame FILE`` 逐行定位作者与提交，``-w`` 忽略空白差异，``-C`` 追踪跨文件复制
- ``git bisect`` 二分定位引入问题的提交，配合 ``git bisect run ./test.sh`` 可自动化
- ``git show COMMIT:path/to/file`` 查看任意历史版本的文件内容
- ``git fsck --lost-found`` 找回悬空对象，已删除的提交在一段时间内仍可恢复

历史中的敏感信息
----------------------------------------
- 典型泄露：配置文件里的口令、云厂商访问密钥、私钥、内部域名与 IP、测试后门、调试开关
- 只删除当前文件不够，对象仍在历史里，``git clone`` 即可取回；必须重写历史并更换凭据
- 重写工具用 ``git filter-repo``，``--invert-paths`` 移除路径，``--replace-text`` 替换内容；``filter-branch`` 已不推荐
- 处置顺序：先吊销与轮换凭据，再清理历史；只清理不轮换等于没处理
- 重写后需通知协作者重新克隆，清理旧引用、镜像仓库与 CI 缓存，否则对象仍可被取到

::

    # 泄露排查与清理骨架，在镜像副本上操作
    git clone --mirror GIT_URL repo.git && cd repo.git
    git log -p | grep -nE 'AKIA[0-9A-Z]{16}|BEGIN [A-Z ]*PRIVATE KEY'
    git filter-repo --invert-paths --path config/prod.yml
    git push --force --mirror

提交签名
----------------------------------------
- 签名保证提交来源可信：``git commit -S`` 用 GPG 或 SSH 密钥签名，``git verify-commit`` 与 ``git log --show-signature`` 验证
- SSH 签名需要配置签名格式与签名密钥，服务端可要求所有提交必须签名
- 标签同样可以签名，发布流程应对 tag 签名，避免制品与源码不对应
- 签名不等于安全：私钥泄露后签名照旧有效，仍依赖轮换与吊销

协作中的安全要点
----------------------------------------
- 分支保护：禁止直推、要求评审、要求 CI 通过、限制合并权限
- 依赖锁定：提交锁文件并在 CI 中校验，避免构建时拉入不同版本
- 子模块与钩子：``.gitmodules`` 指向的地址可被替换，仓库内脚本与钩子可执行任意代码，克隆后不要盲目运行
- 流水线即代码：修改 CI 配置文件等同于获得构建权限，应单独评审并限制范围
- 权限最小化：只读成员不应有写权限，机器人账号单独授权并限定仓库范围

参考链接
----------------------------------------
- `Pro Git 中文版 <https://git-scm.com/book/zh/v2>`_
- `git-filter-repo <https://github.com/newren/git-filter-repo>`_
- `GitHub: 提交签名验证 <https://docs.github.com/en/authentication/managing-commit-signature-verification>`_
