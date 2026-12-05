# Handoff Skill

把当前对话整理成一份 Markdown 交接文件，让新会话里的 Agent 接着做。交接文件会保存到系统临时目录，写完后 Agent 会打开所在的文件夹，并在聊天里给出文件路径。远程或无桌面环境下，仍可从回复里取得路径。

本仓库改编自 Matt Pocock 的 [mattpocock/skills 原始仓库](https://github.com/mattpocock/skills)中的 [Handoff 技能](https://github.com/mattpocock/skills/blob/0f5e033ebc47b142f5ffa56a582ede6d9d9bada3/skills/productivity/handoff/SKILL.md)。单独拆出来是为了方便安装和维护，也加上了交接完成后自动打开文件夹的步骤。沿用原项目的 [MIT 许可证](LICENSE)。

## 安装

在项目目录里运行这条命令，可直接为 Codex 安装。

```sh
npx skills add chujianyun/handoff --skill handoff --agent codex --yes
```

手动安装也可以直接克隆仓库，无需登录 GitHub。

```sh
git clone https://github.com/chujianyun/handoff.git
```

将 [SKILL.md](SKILL.md) 和 [agents](agents/) 放进 Agent 的技能目录下的 `handoff` 文件夹。Codex 可使用 `~/.agents/skills/handoff/`，Claude Code 可使用 `~/.claude/skills/handoff/`。已有旧版时，更新对应目录中的同名文件即可。

## 使用

- Codex 输入 `$handoff 下一轮继续验证部署结果`。
- Claude Code 输入 `/handoff 下一轮继续验证部署结果`。

后面的文字可以省略，也可以用来指定新会话要接手的工作。打开文件夹需要 Agent 能访问本机桌面，支持 macOS Finder、Windows 文件资源管理器和带 `xdg-open` 的 Linux 桌面。
