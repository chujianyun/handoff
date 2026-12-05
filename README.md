# Handoff Skill

把当前对话整理成一份 Markdown 交接文件，让新会话里的 Agent 接着做。交接文件会保存到系统临时目录，写完后 Agent 会打开所在的文件夹，并在聊天里给出文件路径。远程或无桌面环境下，仍可从回复里取得路径。

本仓库改编自 Matt Pocock 的 [mattpocock/skills 原始仓库](https://github.com/mattpocock/skills)中的 [Handoff 技能](https://github.com/mattpocock/skills/blob/0f5e033ebc47b142f5ffa56a582ede6d9d9bada3/skills/productivity/handoff/SKILL.md)。单独拆出来是为了方便安装和维护，也加上了交接完成后自动打开文件夹的步骤。沿用原项目的 [MIT 许可证](LICENSE)。

## 安装

在项目终端运行下面的命令，按提示选择要安装到的 Agent。

```sh
npx skills add chujianyun/handoff --skill handoff
```

也可以用 `--agent` 指定目标，直接完成安装。

```sh
# Codex
npx skills add chujianyun/handoff --skill handoff --agent codex --yes

# Claude Code
npx skills add chujianyun/handoff --skill handoff --agent claude-code --yes
```

Cursor、Gemini CLI、OpenCode 等也可通过同一工具安装。各 Agent 对应的参数值见 [skills CLI 官方支持列表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。

也可以把下面的提示词复制给 Agent，让它直接完成安装。

```text
请从 https://github.com/chujianyun/handoff 安装 handoff 技能到当前项目，并直接执行安装。
如果当前 Agent 受 skills CLI 支持，请在项目终端运行
npx skills add chujianyun/handoff --skill handoff --agent AGENT_ID --yes
把 AGENT_ID 换成当前 Agent 的标识，例如 Codex 用 codex，Claude Code 用 claude-code。
如果当前环境无法使用这个工具，请将仓库克隆到临时目录，把 SKILL.md 和 agents/ 放入当前 Agent 能识别的 handoff 技能目录。
安装后请核对 SKILL.md 已就位，并告诉我安装位置和调用方式。
```

## 使用

- Codex 输入 `$handoff 下一轮继续验证部署结果`。
- Claude Code 输入 `/handoff 下一轮继续验证部署结果`。

后面的文字可以省略，也可以用来指定新会话要接手的工作。打开文件夹需要 Agent 能访问本机桌面，支持 macOS Finder、Windows 文件资源管理器和带 `xdg-open` 的 Linux 桌面。
