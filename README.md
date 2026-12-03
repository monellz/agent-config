# agent-config

Claude Code 和 Codex 的个人配置：全局指令和 agent skills。

- `global/AGENTS.md`：全局指令，对所有项目生效。它不放在仓库根目录，因为根目录的 `AGENTS.md` 会被当成本仓库自己的项目指令。
- `skills/my-<名字>/`：每个技能一个目录，里面至少有一个 `SKILL.md`。技能名都以 `my-` 开头，在会话里输入 `/my-` 就能列出它们，也不会和插件的同名技能混在一起。目录名和 `SKILL.md` 里的 `name` 要一致。

## 技能列表

性能：

- `my-benchmark-checklist`：报告性能数字前逐项检查测量，覆盖 CPU 和 GPU。
- `my-perf-issue`：用基线、profile、修复、再测量解决一个性能问题。
- `my-hillclimb`：固定测量方法，一次改一处，对着目标逐步优化一个指标。

工程：

- `my-principles`：七条工作原则，涉及测量、调试、改动顺序、并发和测试。
- `my-refactor`：不改行为地重构：先固定行为，先删后改，小步验证，证明行为没变。
- `my-no-comments`：删掉复述代码、旁白和为绕过问题辩解的注释，并标出注释在掩盖的代码。
- `my-bug-fix`：先复现，再用排除法找原因，在根因处修复，用同一个复现验证。
- `my-interrogate`：几个独立的审查者设法弄坏一个改动，只保留跑出来证实的问题。
- `my-blast-radius`：改动上线前，找出它会在别处弄坏什么。
- `my-tdd`：先写会失败的回归测试，再修 bug。
- `my-how`：解释一段代码怎么工作。
- `my-why`：解释代码为什么是现在这样。
- `my-teach`：结合 `my-how` 和 `my-why` 讲清楚一个主题。
- `my-correct`：把 agent 反复犯的错误变成不可能再犯。

写作和沟通：

- `my-technical-writing`：技术文档的写作规则。
- `my-unslop`：去掉文字里的 AI 腔。
- `my-sharpen`、`my-reframe`、`my-in-your-own-words`、`my-bro`：改写提示词或回答。

会话：

- `my-recall`：从 Claude Code 和 Codex 的历史会话里恢复工作上下文。
- `my-reflect`：从当前会话里提炼经验，写回本仓库的技能。
- `my-ketchup`：总结这次会话里发生了什么，列出等你决定的事。
- `my-show-me-your-work`：长时间或无人值守的任务记一份决策日志，结束时核对日志和会话记录。

大部分技能改编自 [pstack](https://github.com/cursor/plugins/tree/main/pstack)，来源和许可证见 `NOTICE`。

## 安装

[dotfiles](https://github.com/monellz/dotfiles) 用 chezmoi 把本仓库克隆到 `~/.local/share/agent-config`，再按下面的方式让各个 agent 读到：

- `~/.codex/AGENTS.md`、`~/.codex-thu/AGENTS.md` 和 `~/.claude/CLAUDE.md` 都是指向 `global/AGENTS.md` 的符号链接。Claude Code 只读 `CLAUDE.md`，所以它的链接用这个名字。

- Claude Code 只读 `~/.claude/skills` 顶层的技能目录。dotfiles 的 `run_after_link-agent-skills.sh` 在每次 `chezmoi apply` 后把每个技能链接到这一层。
- Codex 会读子目录。`~/.codex/skills/monellz` 和 `~/.codex-thu/skills/monellz` 是指向 `skills/` 的符号链接。

## 修改

在 `~/.local/share/agent-config` 里改，提交，推送。也可以通过 `~/.claude/skills/<名字>` 改，改的是同一个文件。

新技能要建在 `~/.local/share/agent-config/skills/` 下，再运行 `chezmoi apply`。直接建在 `~/.claude/skills/` 下的目录不在仓库里。

其他机器运行 `chezmoi update -R` 拉取。

有未提交的修改，而远端也改了同一个文件时，拉取会失败，本地修改不会丢。先提交或 `git stash`，再拉取。
