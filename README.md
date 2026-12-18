# work

[![skills.sh](https://skills.sh/b/ququyi/work)](https://skills.sh/ququyi/work)

我的工作 Skill 集合：把日常可复用的工作流沉淀成可安装的 Agent Skills，一个 skill 一个目录，持续补充。

## 安装

使用通用的 skills CLI（支持 Claude Code、Codex、Cursor、Gemini CLI 等 Agent）：

```bash
npx skills add ququyi/work --list   # 先查看仓库里有哪些 skills
npx skills add ququyi/work          # 安装全部 skills
```

也可以直接克隆，把对应目录复制到你的 agent skills 目录：

```bash
git clone https://github.com/ququyi/work.git
```

## Skills

| Skill | 做什么 | 何时用 | 位置 |
|---|---|---|---|
| [git-sync-before-change](./skills/git-sync-before-change/SKILL.md) | 修改 Git 仓库前拉取所有远程分支、对比拉取前后的差异并检查远端是否已满足需求；每完成一次修改就提交并推送到当前分支 | 改动任何 Git 仓库的文件或 Git 状态之前 | `skills/git-sync-before-change/` |

新 skill 会持续加入本表。

## 仓库结构

```text
work/
├── AGENTS.md                  # 维护本仓库的规则
├── skills/
│   └── git-sync-before-change/
│       └── SKILL.md           # 一个 skill 一个目录
├── README.md
└── LICENSE
```

## 使用方式

安装后，当任务符合某个 skill 的 `description` 触发条件时，Agent 会自动加载它；也可以直接说：

> 修改这个 Git 仓库前，先按 git-sync-before-change 流程执行。

## 新增与维护

- 每个 skill 放在 `skills/<skill-name>/SKILL.md`，目录名与 frontmatter 的 `name` 一致。
- 新增或修改 skill 遵循 [AGENTS.md](./AGENTS.md)，并同步更新上方 Skills 表。
- 本仓库自身的任何修改同样遵循 `git-sync-before-change`：改前先 fetch 对比，改后即时提交推送。

## Contributing & License

欢迎提交 PR 补充你的工作 skill；提交前请确认 skill 的格式校验通过。本项目基于 [MIT License](./LICENSE) 开源。
