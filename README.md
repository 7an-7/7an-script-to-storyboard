# Script to Storyboard · 剧本或故事转视频分镜

[简体中文](#简体中文) · [English](#english)

## 简体中文

这个 Codex Skill 将剧本或故事原文转成视频分镜。默认交付设定卡、原文细节覆盖清单、九列分镜表，以及每镜两版 AI 视频提示词（结构化版和自然语言版）。

### 下载与安装

1. [下载 Skill ZIP](https://github.com/7an-7/7an-script-to-storyboard/archive/refs/heads/main.zip) 并解压。
2. 将解压后的文件夹重命名为 `script-to-storyboard`，整个文件夹放进 Codex 的个人 Skill 目录。使用 `~/.codex/skills/` 的环境中，入口文件应位于 `~/.codex/skills/script-to-storyboard/SKILL.md`。Windows 对应路径为 `%USERPROFILE%\.codex\skills\script-to-storyboard\SKILL.md`。
3. 保留 `SKILL.md` 旁边的 `references/` 文件夹，其中包含体裁规则和输出格式。

### 如何调用

在 Codex 聊天中输入 `$script-to-storyboard`，并粘贴原文或添加包含原文的附件。可以同时指定体裁、画幅、目标视频模型和声音要求。

> 用 $script-to-storyboard 把附件里的故事转成 9:16 短剧分镜，输出完整分镜和每镜两版提示词。

## English

This Codex skill turns a screenplay or story into a video storyboard. By default, it produces a production settings card, a source-detail coverage checklist, a nine-column shot table, and two AI video prompts per shot in structured and natural-language formats.

### Download and install

1. [Download the skill ZIP](https://github.com/7an-7/7an-script-to-storyboard/archive/refs/heads/main.zip) and extract it.
2. Rename the extracted folder to `script-to-storyboard` and move the whole folder into your personal Codex skills directory. If your setup uses `~/.codex/skills/`, the entry file should be at `~/.codex/skills/script-to-storyboard/SKILL.md`. On Windows, the equivalent path is `%USERPROFILE%\.codex\skills\script-to-storyboard\SKILL.md`.
3. Keep the `references/` folder beside `SKILL.md`. It contains the genre guidance and output format.

### How to invoke

Enter `$script-to-storyboard` in a Codex chat and paste your source text or attach a file containing it. You can also specify the genre, aspect ratio, target video model, and audio requirements.

> Use $script-to-storyboard to turn the attached story into a 9:16 short-drama storyboard with the full shot list and both prompt formats for each shot.
