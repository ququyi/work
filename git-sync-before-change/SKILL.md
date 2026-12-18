---
name: git-sync-before-change
description: |
  Use this skill when modifying any Git repository: before the change, fetch all remote branches of the repo, compare the before/after fetch differences, and check whether the remote changes already satisfy the user's request; during the change, commit and push each completed modification to the current branch. 当用户要求修改、新增、删除或格式化任何 Git 仓库里的文件，或说“改一下”“提交并推送”“更新仓库内容”等涉及 Git 仓库内容变更的任务时触发本 skill。仅阅读代码、查看 git 历史/状态、解释仓库内容而不做任何修改的请求不要使用本 skill；创建/合并 PR 这类 GitHub 远端操作也不属于本 skill。
---

# Git Sync Before Change

## Procedure

1. **确认仓库与初始状态**
   - 用 `git rev-parse --show-toplevel` 定位仓库根目录；目标目录不是 Git 仓库时告诉用户并停下，不要擅自 `git init`。
   - 记录当前分支 `git branch --show-current`、工作区状态 `git status --short`、远端列表 `git remote -v`。
   - 记录拉取前所有远程跟踪分支的 SHA，供第 3 步对比：
     `git for-each-ref --format="%(refname:short) %(objectname) %(symref)" refs/remotes`
     输出中 `%(symref)` 非空的是符号引用（如 `origin/HEAD -> origin/main`），对比时忽略，不要当成独立分支。
   - 原因：后面需要精确说明“拉取前后”新增了哪些提交，提前知道工作区已有改动也能避免把它混进本次提交。

2. **拉取所有远程分支**
   - 执行 `git fetch --all --prune`。
   - 如果某个远端的 `remote.<name>.fetch` 只配置了部分分支（单分支克隆常见），改用 `git fetch <remote> "+refs/heads/*:refs/remotes/<remote>/*"` 拉取该远端全部分支。
   - 原因：更新全部远程跟踪分支但不改动工作区；用显式 refspec 保证“所有分支”都真的被拉取。
   - 仓库没有任何 remote 时，记录“无远程可拉取”，继续下一步（差异为空），修改后再提示无法推送；不要擅自添加 remote。

3. **对比拉取前后的差异**
   - 再次执行第 1 步的 `for-each-ref` 命令，与拉取前的列表逐分支比较 SHA：
     - SHA 变化的远程分支：`git log --oneline <before>..<after>` 和 `git diff --stat <before> <after>` 列出新增提交与改动文件。
     - 拉取前不存在的新分支：`git log --oneline -5 <ref>` 查看最新提交。
     - 被 prune 的分支：标注“远端已删除”。
   - 原因：只有对比拉取前后的快照，才能把远端真正的新变化与本地已有内容区分开。

4. **检查远端改动是否已满足用户需求**
   - 阅读第 3 步得到的提交信息与 diff，对照用户本次修改要求判断：
     - 远端改动已实现需求（或有等价实现）：停止修改，向用户列出对应提交和文件，说明无需重复修改。
     - 远端改动与需求部分相关或可能冲突：向用户说明并确认如何处理后再继续。
     - 没有相关改动：继续下一步。
   - 原因：避免重复劳动，也避免基于过期内容做无效修改。

5. **让本地当前分支与远端对齐**
   - 当前分支有 upstream 且落后于远端、工作区干净且没有进行中的 merge/rebase 时，执行 `git merge --ff-only <upstream>`。
   - 工作区有未提交改动或无法 fast-forward（本地与远端分叉）时，不要自动 merge/rebase/丢弃改动；把分叉情况报告给用户，等用户决定后再继续。
   - 原因：在最新代码上修改能减少冲突；`--ff-only` 保证未经用户确认不会产生额外合并提交。

6. **执行修改**
   - 按用户要求改动文件，只动与需求相关的文件。

7. **每完成一次修改就提交并推送到当前分支**
   - 每完成一个独立的修改单元，立即执行：
     ```
     git add <本次修改涉及的文件>
     git commit -m "<简述本次修改>"
     git push
     ```
   - 当前分支没有 upstream 时用 `git push -u <remote> <当前分支>`（默认 remote 为 origin）。
   - 只暂存自己本次改动的文件，不用 `git add -A` / `git add .` 把工作区里无关的既有改动带进提交。
   - 推送被拒绝（如 non-fast-forward）时不要 force push；回到第 2-3 步 fetch、对比并把原因和远端变化报告给用户。
   - 原因：用户要求每次修改内容都推送到远程分支，让远端始终保留最新进度。

## Output contract

每次执行完成后向用户汇报：
- 仓库、当前分支、远端；
- 拉取前后所有远程分支的变化摘要（更新/新增/删除的分支、新提交、改动文件）；
- 是否执行了 fast-forward，本地与远端是否存在分叉；
- 远端是否已经满足需求（是则只汇报、不修改）；
- 每个提交的 hash、message 以及推送结果（成功/失败与原因）。

## Failure handling

- 目标目录不是 Git 仓库：告知用户并停下，不要 `git init`。
- 仓库没有 remote：拉取与对比按空差异处理，修改后告知无法推送。
- 工作区有未提交改动且与本次修改无关：不要提交它们；无法对齐时停下让用户处理。
- 本地与远端分叉或 fast-forward 失败：停下，展示 `git status -sb` 和分叉提交，等待用户决定。
- 推送被拒绝：不 force push，fetch、对比并汇报原因。
- 拉取因网络/认证失败：说明失败原因，不要假装已同步；询问用户是否继续修改。

## Examples

Input: "把 <repo> 的 README 标题改成 xxx"
Behavior: 记录 SHA 后 fetch，对比发现 `origin/main` 新增提交 `abc123`，内容正是把 README 标题改成 xxx；判断远端已满足需求，未修改。
Output: "拉取后 origin/main 新增 abc123（README：标题改为 xxx），已符合你的要求，未做修改。"

Input: "在 <repo> 的 README 增加一行使用说明"
Behavior: fetch 后无新变化，当前分支无需快进；修改 README；提交并 push 成功。
Output: "拉取前后无差异；已提交 <sha>「docs: 添加使用说明」并推送到 origin/main。"

## Windows (win32) platform notes

- 上述 `git` 命令在 PowerShell 与 bash 下相同；PowerShell 里路径含空格时加引号。
- PowerShell 5.1 不支持 `&&`，多条命令分开执行或用 `; if ($LASTEXITCODE -eq 0) { ... }` 串联。
- 需要把多行输出存为变量时用 `$refs = git for-each-ref ... | Out-String`。
- PowerShell 5.1 下 git 把进度写到 stderr，使用 `2>&1` 时可能显示为 NativeCommandError 红字；应以 `$LASTEXITCODE` 判断成功与否，不要据此误判失败。
- 控制台中文可能因代码页显示乱码，读写文件用 UTF-8 无 BOM（如 `[System.IO.File]::ReadAllText/WriteAllText` 搭配 `New-Object System.Text.UTF8Encoding($false)`），再用 `git diff` 或字节检查确认内容。
