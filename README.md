# Script to Storyboard · 剧本或故事转视频分镜

[简体中文](#简体中文) · [English](#english)

## 简体中文

这个 Agent Skill 将剧本或故事原文转成视频分镜。默认交付设定卡、原文细节覆盖清单、九列分镜表，以及每镜两版 AI 视频提示词（结构化版和自然语言版）。

分镜表按顺序包含**场次、镜号、时长（s）、景别、镜头、场景、运镜、画面内容、台词/音效**。

### 下载与安装

复制下面这条指令，直接发给你的 Agent。

```text
帮我安装 GitHub 上的 script-to-storyboard 技能：https://github.com/7an-7/7an-script-to-storyboard
```

1. [下载 Skill ZIP](https://github.com/7an-7/7an-script-to-storyboard/archive/refs/heads/main.zip)，解压并将文件夹重命名为 `script-to-storyboard`。`SKILL.md` 包含全部规则。
2. 将这个文件夹放入你的 Agent 的项目或个人 Skills 目录。Codex、Cursor、GitHub Copilot、Gemini CLI 和 OpenCode 等可以使用项目内的 `.agents/skills/script-to-storyboard/`。Claude Code 可使用 `.claude/skills/script-to-storyboard/`。本机 Codex 若使用 `~/.codex/skills/`，也可继续用该位置。
3. 普通聊天 Agent 可直接[下载单文件 SKILL.md](https://raw.githubusercontent.com/7an-7/7an-script-to-storyboard/main/SKILL.md)，与剧本一起上传。纯文本界面可粘贴技能全文，再另起一段标记「剧本原文」，并请 Agent 按技能说明处理。

### 如何调用

在 Agent 聊天里按名称请求使用 `script-to-storyboard`，并提供原文。Codex 也可显式输入 `$script-to-storyboard`。可以同时指定体裁、画幅、目标视频模型和声音要求。

> 使用 script-to-storyboard 技能，把附件里的故事转成 9:16 短剧分镜，输出完整分镜和每镜两版提示词。

## English

This Agent Skill turns a screenplay or story into a video storyboard. By default, it produces a production settings card, a source-detail coverage checklist, a nine-column shot table, and two AI video prompts per shot in structured and natural-language formats.

The table columns are **Scene No., Shot No., Duration (s), Shot Size, Camera Setup, Setting, Camera Movement, On-Screen Action, and Dialogue/SFX**, in that order.

### Download and install

Copy and send this instruction to your agent.

```text
Install the script-to-storyboard skill from GitHub: https://github.com/7an-7/7an-script-to-storyboard
```

1. [Download the skill ZIP](https://github.com/7an-7/7an-script-to-storyboard/archive/refs/heads/main.zip), extract it, and rename the folder to `script-to-storyboard`. `SKILL.md` contains the complete instructions.
2. Put the folder in your agent's project or personal skills directory. Codex, Cursor, GitHub Copilot, Gemini CLI, and OpenCode can use `.agents/skills/script-to-storyboard/` inside a project. For Claude Code, use `.claude/skills/script-to-storyboard/`. Existing Codex setups using `~/.codex/skills/` can keep that location.
3. For a general chat agent, [download the standalone SKILL.md](https://raw.githubusercontent.com/7an-7/7an-script-to-storyboard/main/SKILL.md) and upload it with your screenplay or story. In a text-only chat, paste the entire skill, label the source text in a separate section, and ask the agent to follow the skill instructions.

### How to invoke

Ask your agent to use the `script-to-storyboard` skill and provide your source text. In Codex, you can also enter `$script-to-storyboard` to invoke it explicitly. You can also specify the genre, aspect ratio, target video model, and audio requirements.

> Use the script-to-storyboard skill to turn the attached story into a 9:16 short-drama storyboard with the full shot list and both prompt formats for each shot.

[Agent Skills specification](https://agentskills.io/specification) · [Agent installation directories](https://cli.github.com/manual/gh_skill_install)
