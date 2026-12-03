# skills

给 Claude Code 和 Codex 用的 agent skills。

每个技能是 `skills/<名字>/` 下的一个目录，里面至少有一个 `SKILL.md`。

## 安装

[dotfiles](https://github.com/monellz/dotfiles) 用 chezmoi 把本仓库克隆到 `~/.local/share/agent-skills`，再按下面的方式让各个 agent 读到：

- Claude Code 只读 `~/.claude/skills` 顶层的技能目录。dotfiles 的 `run_after_link-agent-skills.sh` 在每次 `chezmoi apply` 后把每个技能链接到这一层。
- Codex 会读子目录。`~/.codex/skills/monellz` 和 `~/.codex-thu/skills/monellz` 是指向 `skills/` 的符号链接。

## 修改技能

在 `~/.local/share/agent-skills` 里改，提交，推送。也可以通过 `~/.claude/skills/<名字>` 改，改的是同一个文件。

新技能要建在 `~/.local/share/agent-skills/skills/` 下，再运行 `chezmoi apply`。直接建在 `~/.claude/skills/` 下的目录不在仓库里。

其他机器运行 `chezmoi update -R` 拉取。

有未提交的修改，而远端也改了同一个文件时，拉取会失败，本地修改不会丢。先提交或 `git stash`，再拉取。
