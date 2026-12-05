# adaptive-quiz｜课件自适应练习

一个用于 Codex 的学习技能：先读课件、梳理知识框架并分配题量，再按一题一答的方式练习。答对后逐步升级，答错后讲清原因，并针对错点补练。

## 功能

- **先规划再开练**：展示课件框架、知识点、各知识点题量和本轮主线题合计。
- **每次只出一道题**：默认中文多选题，等待作答后再判分，接受 `abd`、`a、b、d` 等清晰答案。
- **按掌握程度调整难度**：答对后适当升级；误选或漏选后先用中文详解，再用英文针对同一错点补练。
- **分别统计主线题与补练题**：补练不占主线题数；主线结束并完成必要补练后，归纳已练内容、易错点和未覆盖内容。
- **按指令收藏到 Obsidian**：说“这题收藏”或“刚刚那句话收藏”，即可把对应内容追加到指定 Markdown 笔记，保留已有内容。

完整练习规则见 [SKILL.md](SKILL.md)。

## 安装

需要一个支持本地技能、能够读取课件的 Codex 环境。本仓库是指令型技能，无需为它单独安装 Python 包或配置 API Key。

以下两种安装方式任选其一。

### 方式一：让 Codex 安装（推荐）

在 Codex 对话中发送：

```text
请使用 $skill-installer 从这个 GitHub 仓库安装 adaptive-quiz：
https://github.com/Clara-Kyp/adaptive-quiz

技能位于仓库根目录（路径为 .），安装目录名请设为 adaptive-quiz。
```

安装位置以安装器返回的实际路径为准。

### 方式二：手动安装

需要先安装 Git。macOS / Linux 在终端执行：

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Clara-Kyp/adaptive-quiz.git "$HOME/.agents/skills/adaptive-quiz"
```

Windows 在 PowerShell 执行：

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE/.agents/skills" | Out-Null
git clone https://github.com/Clara-Kyp/adaptive-quiz.git "$env:USERPROFILE/.agents/skills/adaptive-quiz"
```

安装后的目录应为：

```text
~/.agents/skills/adaptive-quiz/
├── SKILL.md
└── README.md
```

`SKILL.md` 应直接位于 `adaptive-quiz` 文件夹内。如果目标目录已经存在，先检查是否已安装，更新方法见下文。

安装完成后，在下一轮对话中使用 `$adaptive-quiz`。Codex 会自动发现技能；若仍未出现，重启 Codex 后再试。用户级技能目录及加载规则可查阅 [OpenAI 官方技能文档](https://developers.openai.com/codex/skills/)。

## 配置 Obsidian 收藏路径

如果需要收藏功能，首次使用前请打开实际安装目录中的 `SKILL.md`，找到“收藏到 Obsidian”一节，将“指定笔记路径”改成你自己的 **Markdown 文件绝对路径**。

仓库当前写的是作者本机路径：

```text
/Users/lukuan/Documents/Obsidian Vault/5001/note.md
```

例如，你可以改为：

```text
/Users/yourname/Documents/Obsidian Vault/课程复习/练习收藏.md
```

Windows 可填写类似 `C:/Users/yourname/Documents/Obsidian Vault/课程复习/练习收藏.md` 的绝对路径。请确认 Codex 对目标位置有写入权限；不使用收藏功能时，可以直接开始练习。

## 使用示例

先把课件提供给 Codex，或给出它能够读取的本地文件路径，再发送需求。

**按课件规划并开始练习：**

```text
用 $adaptive-quiz 根据这份课件帮我复习。
先梳理课件框架，再列出各知识点的题量分配，合计 8 道主线题。
每次只出一道题，等我回答后再讲解。
```

**只整理框架和出题计划：**

```text
用 $adaptive-quiz 整理这份课件的知识框架，并规划 10 道主线题，先不要出题。
```

**继续练习、查看进度或收藏：**

```text
继续上一轮，沿用原来的题量计划。
还剩几道主线题？当前这题算在里面吗？
这题收藏。
把刚刚解释的那句话收藏到 Obsidian。
```

一次典型流程是：读取课件 → 展示知识框架与题量计划 → 出一道中文题 → 等待作答并判分 → 答对则升级，答错则中文详解与英文补练 → 完成本轮后回顾。

## 更新

如果通过上述 Git 命令安装，macOS / Linux 可执行：

```bash
git -C "$HOME/.agents/skills/adaptive-quiz" pull --ff-only
```

Windows PowerShell：

```powershell
git -C "$env:USERPROFILE/.agents/skills/adaptive-quiz" pull --ff-only
```

若改过 Obsidian 收藏路径，更新前先备份自己的修改，更新后核对路径；出现冲突时先处理冲突再继续。如果由安装器下载而没有 `.git` 目录，可让 `$skill-installer` 协助更新，并明确要求保留自己的路径配置。

## 常见问题

**安装后找不到技能？**

检查实际安装目录下是否直接存在 `adaptive-quiz/SKILL.md`，避免多套了一层文件夹；尝试下一轮对话或重启 Codex。同名技能只保留一份安装，避免重复显示。

**需要先安装 Obsidian 才能练习吗？**

练习本身不依赖 Obsidian。收藏功能把内容追加到你指定的 Markdown 文件，Obsidian 可以用于查看和管理这份笔记。

**补练会占用原先约定的题量吗？**

不会。主线题与补练题分别统计；例如约定 8 道主线题，错点补练不会消耗这 8 道主线题的名额。

**能读取所有格式的课件吗？**

课件读取能力取决于当前 Codex 环境及其可用工具。提供可读取的文件或文字后，技能才会依据实际内容出题；无法读取时会说明限制。
