# AGENTS.md

work：我的工作 skill 集合。所有 skill 放在根目录 `skills/` 下，每个 kebab-case 目录是一个独立 skill，核心文件为 `SKILL.md`。

## 仓库结构

- `skills/` — 所有 skill 的存放目录
- `skills/git-sync-before-change/` — Git 仓库修改规范：改前拉取所有远程分支并对比差异，改后逐次提交推送
- `README.md` — 仓库简介与 Skills 目录（随 skill 变更同步更新）
- `LICENSE` — MIT 许可

## 必守规则：修改 Git 仓库前先同步

任何 Git 仓库（包括本仓库）的文件或 Git 状态变更，都遵循 `skills/git-sync-before-change/SKILL.md`：

1. 修改前用 `git for-each-ref` 记录所有远程分支 SHA，执行 `git fetch --all --prune`，逐分支对比拉取前后的差异（忽略 `origin/HEAD` 这类符号引用）。
2. 对照用户需求检查远端提交/diff 是否已经实现；已实现则停止并汇报，不要重复修改。
3. 本地分支落后且工作区干净时用 `git merge --ff-only` 快进；有未提交改动或本地与远端分叉时停下向用户说明。
4. 每完成一次独立修改，只暂存本次涉及的文件，`git commit` 后立即 `git push` 到当前分支；推送被拒绝不要 force push。
5. 任务结束汇报：拉取前后各远程分支变化、是否快进、远端是否已满足需求、每个提交 hash 与推送结果。

## 提交身份与约定

- 使用全局配置的 GitHub noreply 邮箱 `Qu Yi <366850602+ququyi@users.noreply.github.com>`，不要提交真实邮箱或其他隐私信息。
- 提交信息用 Conventional Commits 风格：`feat:` / `fix:` / `docs:` / `chore:`。

## 新增或修改 skill

- 每个 skill 放在根目录 `skills/<skill-name>/SKILL.md`，目录名与 frontmatter `name` 一致（kebab-case，小写字母/数字/连字符，字母开头）。
- 修改或新增 skill 后，同步更新根目录 `README.md`：`Skills` 表格里的名称、做什么、何时用、链接必须与 skill 一致；新增 skill 加一行，重命名或删除 skill 时同步改表格、安装说明和仓库结构。
- `description` 写清 What + When + Near misses，并包含触发短语（如 `Use this skill when ...`）。
- 正文只写执行规则：Procedure、Output contract、Failure handling 和 1-2 个真实例子；控制在 500 行内，大块背景放 `references/`。
- 不建 README.md、CHANGELOG.md、install 脚本等多余文件；脚本用 Node.js（无第三方依赖），只用于确定性本地计算。
- 创建新 skill 走 skill-creator 流程：查重 → 确定范围 → 采集流程 → 编写 SKILL.md → lint → eval 对比。
- Lint 命令：`node <skill-creator>/scripts/lint-skill.js <skill目录>`。本机 PATH 没有 `node` 时可用 `C:\Users\Administrator\.workbuddy\binaries\node\versions\22.23.4-6\node.exe`。
- 含 shell 命令的 skill 需有 `## Windows (win32) platform notes`：PowerShell 5.1 不支持 `&&`、用 `$LASTEXITCODE` 判断退出码、文件用 UTF-8 无 BOM 读写。

## 注意事项

- 中间产物和临时文件放系统临时目录，不要留在仓库里。
- 不要 force push，不要擅自新增或修改 remote。

## 常用命令

- 查看远程分支：`git for-each-ref --format="%(refname:short) %(objectname) %(symref)" refs/remotes`
- 拉取所有远程分支：`git fetch --all --prune`
- 查看状态：`git status -sb`
