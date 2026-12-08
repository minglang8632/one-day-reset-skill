<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a>
</p>

# 一天重启人生

**一个开源 Agent Skill，把 Dan Koe 原文里的反思练习变成一场从真实生活聊起的短对话。聊完后先为你做一次简短总结，再询问是否生成美观、具有指导意义的人生游戏面板和定时任务提醒；你确认后，由智能体生成面板并调用自身的定时任务能力创建提醒。**

## 对话怎么进行

- **从你已经说过的事聊起。** 回答里已经有的细节，智能体会直接沿用。
- **问题有上限。** 八个话题用来挑下一句，探索最多问 10 个问题。你可以随时收尾。
- **答案由你来写。** 面板保留你的原话，没想清楚的地方先写待定。

## 聊完后会发生什么

| 阶段 | 节奏 | 内容 | 产出物 |
| :--- | :--- | :--- | :--- |
| 1. 对话与建议 | 约 8 个问题，最多 10 个 | 从你在意的一件事聊到明天能试的行动；最后先总结，并结合可访问的过往对话/项目记录给出 2–3 条坦诚建议，再询问是否生成面板与提醒 | 总结 + 实用建议 + 确认选项 |
| 2. 人生游戏面板 | 你确认后生成 | 用你的原话生成美观、可指导行动的六项人生游戏面板（支持 HTML 交互面板与本地 Markdown） | `my-life-film.html` + `life-game-board.md` + `reset-journal.md` |
| 3. 定时任务提醒 | 你确认后创建（默认次日） | 平台支持时，调用智能体定时任务能力创建 11:00、14:30、18:00、21:00 四条观察提醒，按需加 30 晚打卡 | 智能体内的定时任务 |
| 4. 持续跟进 | 每日 / 每周 | 每天两三句话 `打卡`，每周日 `每周纠偏`（只看实际行动，下周只改一件事） | 持续更新的面板记录 |

## 交互 HTML 面板（`my-life-film.html`）里有什么

100% 本地浏览器运行，零外部依赖：

- **分镜播放：** 自动播放、空格暂停、自由切幕或重播；
- **双时间线滑块：** 左右拖动滑块，对比「5 年后什么都不改的周二」与「3 年后你想要的周二」；
- **长按 1.2 秒撕掉旧标签：** 亲手撕掉旧的自我标签，画面从冷暗切入暖光；
- **片尾即活面板：** 每日行动可直接勾选（保存在本地 `localStorage`），并带一键文字遮挡。

## 常用口令

| | 中文 | English | 日本語 | 한국어 |
| :--- | :--- | :--- | :--- | :--- |
| 开始 | `开始人生重启` | `start a life reset` | `人生リセットを始める` | `인생 리셋 시작` |
| 每日 | `打卡` | `check in` | `チェックイン` | `체크인` |
| 每周 | `每周纠偏` | `steer` | `軌道修正` | `궤도 수정` |

## 快速开始

### 方式一：零安装，直接在聊天应用开聊（豆包、DeepSeek、Kimi、ChatGPT、Claude.ai、Gemini）

1. 打开对应语言的独立提示词：[简体中文](prompts/universal-prompt-zh.md) · [English](prompts/universal-prompt-en.md) · [日本語](prompts/universal-prompt-ja.md) · [한국어](prompts/universal-prompt-ko.md)
2. 新建一个对话，复制代码块作为第一条消息发出去，不用选模式，直接开聊。

### 方式二：一行安装 Skill（Claude Code、Codex、Cursor、Antigravity 等）

```bash
npx skills add minglang8632/one-day-reset-skill
```

安装完成后，在一个私密文件夹里打开 Agent，说一句 `开始人生重启` 即可。

<details>
<summary>手动安装（无需 Node.js）</summary>

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code
mkdir -p ~/.claude/skills && cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/

# Codex CLI
mkdir -p ~/.codex/skills && cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/
```

</details>

## 仓库结构

```text
.
├── README.md / README.zh-CN.md / README.ja.md / README.ko.md
├── skills/one-day-reset/
│   ├── SKILL.md                     # 口语对话规则、节奏控制、路由与安全兜底
│   ├── assets/
│   │   └── film-template.html       # 零依赖交互短片模板（中/英/日/韩）
│   └── references/
│       ├── protocol-questions.md    # 8 个核心话题与自然追问示例
│       ├── reminders.md             # 智能体定时提醒创建规则
│       └── templates.md             # 日记与人生游戏面板模板
└── prompts/                         # 独立提示词：en / zh / ja / ko
```

## 说明

- **本地文件。** Skill 生成的日记、面板和短片默认写到当前目录，并由 `.gitignore` 排除。独立提示词的聊天记录由相应平台处理。短片的遮挡开关只影响显示，文件中仍保留原话。
- **这不是心理治疗。** 如果聊的过程中情绪超负荷，请随时停下并找信任的人或专业人士聊聊；检测到危机信号时 Skill 会自动停下。
- **方法归属。** 底层方法论源自 Dan Koe（[letters.thedankoe.com](https://letters.thedankoe.com/p/how-to-fix-your-entire-life-in-1)），本项目为独立非官方实现。**许可证：** MIT。
