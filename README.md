# interaction-design

**交互设计与实现**是一个遵循 [Agent Skills 规范](https://agentskills.io/specification) 的中文技能，用来设计、实现和评审 Web 与应用交互。它收录 133 个交互概念，按任务查阅相关的设计取舍、实现注意点和验收步骤。

## 一句话安装

复制下面这句话，发给你正在使用的 Agent。

```text
请从 https://github.com/aEboli/interaction-design 安装 interaction-design 技能，优先安装到当前项目，保留完整技能目录并告诉我安装路径，若需要手动导入请给我 ZIP 链接和入口，若只支持聊天请在本对话中参考技能文件。
```

自动安装需要客户端支持自定义技能、联网和写入技能目录。只支持界面导入的客户端需要手动上传，只支持聊天的客户端可以在当前对话中参考技能文件。

### 终端安装

在项目根目录运行。需要 Node.js 22.20.0 或更高版本，下载公开仓库无需登录 GitHub。

```sh
npx --yes skills add https://codeload.github.com/aEboli/interaction-design/zip/refs/heads/main --skill interaction-design --yes --copy
```

安装器会尝试识别 Agent。需要指定客户端时，在命令结尾加 `--agent` 和对应标识，例如 `--agent cursor`。可以一次指定多个标识。要安装到个人技能目录，另加 `--global`。Windows PowerShell 若阻止 `npx.ps1`，可改用 `npx.cmd`。

| 客户端 | `--agent` 标识 |
| --- | --- |
| Codex、Claude Code、Cursor | `codex`、`claude-code`、`cursor` |
| GitHub Copilot、Gemini CLI、OpenCode | `github-copilot`、`gemini-cli`、`opencode` |
| Antigravity、Cline、Windsurf | `antigravity`、`cline`、`windsurf` |
| OpenClaw、Qwen Code、TRAE 国内版 | `openclaw`、`qwen-code`、`trae-cn` |

其他客户端的标识和目录见 [Skills CLI 支持列表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。Codex 也可直接发送「用 $skill-installer 从 https://github.com/aEboli/interaction-design/tree/main/skills/interaction-design 安装 interaction-design」。

### ZIP 导入与手动安装

[下载技能 ZIP](https://github.com/aEboli/interaction-design/releases/latest/download/interaction-design.zip)。

- **Claude 网页版、桌面版和 Cowork**。在侧栏选择 `Plugins → Add → Upload plugin`，上传技能 ZIP。仍显示 `Customize` 的界面，从 `Customize → Skills` 进入上传。参见 [Claude 技能帮助](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。
- **ChatGPT**。具备自定义技能上传权限时，在 `Skills` 页面选择 `Add → Upload from your computer`，按界面提示选择文件。参见 [ChatGPT 技能帮助](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)。
- **支持本地技能目录的客户端**。解压 ZIP，把 `interaction-design/` 整个目录放进客户端指定的技能目录。确认最终路径为 `<技能目录>/interaction-design/SKILL.md`，并保留同级的 `references/`。

## 使用示例

在技能列表中搜索 `interaction-design`，或在对话中直接点名使用。Codex 可用 `$interaction-design`，Claude Code 可用 `/interaction-design`。

```text
用 interaction-design 技能评审这个弹窗，检查键盘焦点、触屏误触和保存失败后的恢复。
用 interaction-design 技能修复返回列表时的滚动跳动，并复现筛选和异步加载场景。
用 interaction-design 技能设计 AI 改动预览，支持逐块采纳和取消。
```

## 更新与卸载

- **更新**。先备份自定义改动，再重新安装或在客户端的技能管理页导入新版。手动安装时替换整个技能目录。
- **卸载**。通过 Skills CLI 安装时，运行 `npx skills remove interaction-design`。安装时用了 `--global`，卸载也加上该选项。其他安装方式可在客户端的技能管理页移除，或移走手动安装的目录。
- **排错**。安装器没有选中你的客户端时，用 `--agent` 指定。终端下载失败时，可通过浏览器获取 ZIP。安装后找不到技能时，核对技能路径和压缩包层级，再开启新的项目会话。

## 内容索引

[SKILL.md](skills/interaction-design/SKILL.md) 是技能入口，按具体任务指引读取以下资料。

| 参考资料 | 适用问题 |
| --- | --- |
| [输入与人体工学](skills/interaction-design/references/input.md) | 点击、拖拽、手势消歧、热区与触控尺寸 |
| [响应与动效](skills/interaction-design/references/motion.md) | 首次反馈、加载等待、帧稳定性、FLIP 与转场 |
| [状态与可靠性](skills/interaction-design/references/state.md) | 焦点、滚动恢复、竞态、幂等和离线 |
| [认知与导航](skills/interaction-design/references/information.md) | 功能发现、搜索、筛选和导航定位 |
| [视觉与无障碍](skills/interaction-design/references/visual.md) | 视觉层级、排版、对比、字号缩放与 RTL |
| [AI 交互与容错](skills/interaction-design/references/ai-feedback.md) | AI 操作确认与取消、差异审阅、表单反馈和撤销 |
| [设计系统与行为伦理](skills/interaction-design/references/design-system.md) | 设计令牌、容器查询、无头组件与诱导性界面 |

[agents/openai.yaml](skills/interaction-design/agents/openai.yaml) 定义技能在 Codex 中的中文显示名与简介。
