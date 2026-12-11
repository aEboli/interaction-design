# interaction-design

**交互设计与实现**是一个中文 Codex 技能，用来设计、实现和评审 Web 与应用交互。它收录 133 个交互概念，按任务查阅相关的设计取舍、实现注意点和验收步骤。

## 安装

### 在 Codex 中安装

使用能读取此仓库的 GitHub 账号，并确保运行 Codex 的环境能通过 Git 访问仓库。若需要配置 HTTPS 凭据，可通过 GitHub CLI 登录。

```sh
gh auth login --hostname github.com --git-protocol https
gh auth setup-git --hostname github.com
```

然后在 Codex 对话中发送这句话。

> 用 $skill-installer 从 https://github.com/aEboli/interaction-design/tree/main/skills/interaction-design 安装 interaction-design。请使用 Git 方法和当前 GitHub 凭据。

也可以直接运行 Codex 随附的安装器。以下为 Windows PowerShell 示例，需要能运行 `python` 和 `git`。

```powershell
$codexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$installer = Join-Path $codexRoot 'skills/.system/skill-installer/scripts/install-skill-from-github.py'
python $installer --repo aEboli/interaction-design --path skills/interaction-design --ref main --method git
```

### 手动安装

1. 在 GitHub 打开此仓库，通过 `Code → Download ZIP` 下载并解压。也可以用 Git 克隆仓库。
2. 将解压内容中的 `skills/interaction-design` 整个目录复制到个人技能目录。安装器默认使用 `$CODEX_HOME/skills`，未设置 `CODEX_HOME` 时使用 `~/.codex/skills`。
3. 核对最终路径为 `<个人技能目录>/interaction-design/SKILL.md`，同级保留 `agents/` 和 `references/`。

如果 Git HTTPS 连接超时，但已登录的 `gh api` 仍可用，可以在一个空目录中用 PowerShell 7.4 或更新版本下载和解压。解压后按上面的第 2、3 步完成安装。

```powershell
gh api repos/aEboli/interaction-design/zipball/main > interaction-design.zip
if ($LASTEXITCODE -ne 0) { throw 'GitHub archive download failed.' }
Expand-Archive -LiteralPath interaction-design.zip -DestinationPath interaction-design-source
```

安装后，在下一次对话请求中输入 `$interaction-design`。在技能列表中可按中文名 **交互设计与实现** 查找。如果仍找不到，重启 Codex 后再次检查。

## 使用示例

```text
用 $interaction-design 评审这个弹窗，检查键盘焦点、触屏误触和保存失败后的恢复。
用 $interaction-design 修复返回列表时的滚动跳动，并复现筛选和异步加载场景。
用 $interaction-design 设计 AI 改动预览，支持逐块采纳和取消。
```

## 更新与卸载

- **更新**。安装器遇到同名目录会停止。先把个人技能目录中的 `interaction-design` 移到技能搜索路径以外备份，再按安装步骤获取 `main`。更新失败时，把备份移回原来的位置。
- **卸载**。在 Codex 技能详情中点「卸载」，或手动移走个人技能目录下的 `interaction-design`。
- **排错**。遇到 `Repository not found` 或鉴权错误时，确认 Codex 和终端所在环境能访问此私有仓库。找不到技能时，检查是否解压出了多一层同名目录，以及 Codex 实际使用的 `CODEX_HOME`。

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
