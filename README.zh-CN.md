<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a>
</p>

# 一天重启人生

**一个开源 Agent Skill：按照 Dan Koe 在 [《How to fix your entire life in 1 day》](https://letters.thedankoe.com/) 里提出的方法，一次一问，带你用自己的话完成一整天的人生重启。**

大多数人读完那篇文章，点个收藏，第二天醒来照旧按惯性过日子。这个 Skill 把整套方法变成你真的会去做的事：早上回答一组扎心的问题，白天被日历提醒打断几次惯性，晚上把一天的收获整理成型，之后每天对照一张“人生游戏面板”继续推进。

## AI 不替你回答

原文说得很清楚：

> *“不要试图把这场思考外包给 AI。我要你自己突破脑子里的那道限制。”*

市面上很多“AI 人生教练”恰恰反着来，直接替你写一份漂亮的愿景。这个 Skill 明确禁止这样做。你的 Agent 只做四件事：

- **一次只问一个问题**，并点出你上一句回答里藏着的东西；
- 当你搬出“我就是自律性差”这类体面借口时，**追问一次**；
- 把**你的原话**存进 `reset-journal.md`，一天中任何时候都可以中断，回来接着做；
- **围绕你的答案搭好系统**：白天的日历提醒文件，晚上的六要素“人生游戏面板”。

## 这一天怎么过

| 环节 | 时间 | 内容 | 产出 |
| :--- | :--- | :--- | :--- |
| 一、早间挖掘 | 早上，30–60 分钟 | 14 个问题：你一直在忍的不满、你的行为暴露了你真正想要什么、反愿景、必须放下的旧身份、最小可行愿景 | `reset-journal.md` |
| 二、打断惯性 | 白天 | 6 个定时问题（11:00、13:30、15:15、17:00、19:30、21:00），外加 3 个散步、通勤时想的问题 | `autopilot-interrupts.ics`，可导入苹果、谷歌、Outlook 日历 |
| 三、晚间复盘 | 晚上 | 7 个问题，再加上你的底线 | `life-game-board.md`：反愿景、愿景、一年主线任务、一个月 Boss 战、每日行动、游戏规则 |
| 每日打卡 | 每天 | 今天的关键行动推进了吗？是以新身份行动，还是在维护旧身份？ | 面板上的每日记录 |
| 每周纠偏 | 每周日 | 看现状、找偏差、调一处：下周只改一件事 | 更新后的计划 |

## 常用口令

用任何语言说都可以，下面只是示例。

| | 中文 | English | 日本語 | 한국어 |
| :--- | :--- | :--- | :--- | :--- |
| 开始 | `开始人生重启` | `start a life reset` | `人生リセットを始める` | `인생 리셋 시작` |
| 晚间 | `晚间复盘` | `evening` | `夜の振り返り` | `저녁 정리` |
| 每日 | `打卡` | `check in` | `チェックイン` | `체크인` |
| 每周 | `每周纠偏` | `steer` | `軌道修正` | `궤도 수정` |

## 安装

### Claude Code 或 Codex CLI

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code
mkdir -p ~/.claude/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/

# Codex CLI
mkdir -p ~/.codex/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/
```

在一个专门存放个人记录的文件夹里打开 Agent，说一句 `开始人生重启` 即可。

### 豆包、DeepSeek、Kimi、ChatGPT 等聊天应用

聊天应用无法加载 Skill 文件，请改用独立提示词：

1. 打开对应语言的提示词：[简体中文](prompts/universal-prompt-zh.md) · [English](prompts/universal-prompt-en.md) · [日本語](prompts/universal-prompt-ja.md) · [한국어](prompts/universal-prompt-ko.md)
2. 新建一个专用对话，把提示词作为第一条消息发出去，这一整天都在这个对话里进行。
3. 面板和日历会以代码块形式给出。把日历代码块保存为 `autopilot-interrupts.ics`，双击即可导入。

## 兼容性

| 工具 | 运行方式 |
| :--- | :--- |
| Claude Code | 原生 Skill（`~/.claude/skills/`） |
| Codex CLI | 原生 Skill（`~/.codex/skills/`） |
| 其他支持 `SKILL.md` 的 Agent | 把 `skills/one-day-reset` 复制到对应的 skills 目录 |
| 豆包、DeepSeek、Kimi、ChatGPT、Claude.ai、Gemini | 复制粘贴提示词，文件以代码块形式返回 |

## 仓库结构

```text
.
├── README.md / README.zh-CN.md / README.ja.md / README.ko.md
├── skills/one-day-reset/
│   ├── SKILL.md                     # 对话规则、流程路由、安全机制
│   └── references/
│       ├── protocol-questions.md    # 全部问题及追问提示
│       ├── templates.md             # 日记、面板、分享卡片模板
│       └── calendar-ics.md          # .ics 日历文件规范
└── prompts/                         # 独立提示词：en / zh / ja / ko
```

## 说明

- **数据只存在本地。** 日记和面板都是你选定文件夹里的普通 Markdown 文件，`.gitignore` 已将它们排除，不会被误提交。
- **这不是心理治疗。** 如果这些问题勾起的情绪超出你的承受范围，请停下来，找信任的人或专业人士聊聊。检测到危机信号时，Skill 会自动暂停。
- **方法归属。** 方法论出自 Dan Koe（[letters.thedankoe.com](https://letters.thedankoe.com/)），本项目是独立的非官方实现。
- **许可证：** MIT。
