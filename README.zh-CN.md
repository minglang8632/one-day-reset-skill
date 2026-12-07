<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a>
</p>

# 1 天人生重启协议 — 开源 Agent Skill

**忠实还原 Dan Koe 爆火长文 [《How to fix your entire life in 1 day》](https://letters.thedankoe.com/) 的交互式 Agent Skill。**

绝大多数人看完文章会点赞收藏，第二天照旧自动驾驶。这个 Skill 把整套方法论——**早间深度心理挖掘（14 题）**、**白天打断自动驾驶（6 个定时打断 + 3 个思考题）**、**晚间综合（7 题 + 底线约束）**、**人生游戏化六要素面板**，以及**控制论持续纠偏**——变成可以直接在你本地 AI Agent 里断点续跑的工作流。

---

## 核心设计原则：AI 绝不替你思考

Dan 在原文里明确警告过：

> *"Do not attempt to outsource this contemplation to AI. I want you to break past the limiter that is on your mind."*（不要试图把这场思考外包给 AI，我要你自己打破头脑里的限制器。）

市面上很多“AI 人生教练”直接违背了这一点，替用户编造千篇一律的愿景。**本 Skill 严禁 AI 代写你的答案**，你的 Agent 只承担四个角色：

1. **苏格拉底镜子**：严格**每次只问 1 个问题**（回复简短克制），让你真正沉下来思考，而不是被一长串问卷吓退。
2. **阿德勒反敷衍过滤器**：运用原文核心框架（身份优先、阿德勒目的论、身份防御机制），当你给出“我就是缺乏自律”这类体面借口时，温和而犀利地追问一次，帮你挖深一层。
3. **断点续跑记录员（`reset-journal.md`）**：每答完一题实时把**你的原话**写入本地 Markdown 文件。早、中、晚随时关闭终端，回来接着聊不丢上下文。
4. **系统生成器（`autopilot-interrupts.ics` + `life-game-board.md`）**：早间结束立刻生成跨平台 `.ics` 日历提醒文件（内置原文 6 个定时打断 + 自动填入你 Q9 旧身份的 3 个散步思考题），晚间把你的原话编译成**人生游戏化六要素作战面板**。

---

## 协议完整结构

| 阶段 | 触发口令 | 产出物 |
| :--- | :--- | :--- |
| **第一部分：早间深度挖掘** | `开始1天人生重启` / `start one day reset` | 原文 14 题（隐痛 → 阿德勒潜意识动机 → 反愿景 → 身份翻转 → 最小可行愿景），实时写入 `reset-journal.md` |
| **第二部分：白天打断自动驾驶** | *（Q14 后自动触发）* / `interrupt` | 生成 `autopilot-interrupts.ics`（11:00 / 13:30 / 15:15 / 17:00 / 19:30 / 21:00 + 3 个通勤思考题），支持苹果/谷歌/Outlook 日历 |
| **第三部分：晚间综合与游戏化** | `晚间复盘` / `evening` | 原文 7 题 + 底线约束 → 生成 `life-game-board.md`（反愿景、愿景、1 年主线、1 个月 Boss 战、每日杠杆、底线规则） |
| **日常运行：每日杠杆打卡** | `打卡` / `check in` | 核对今日杠杆是否真的动了（“只相信行动”）+ 今天活在新身份还是旧身份防御里 |
| **持续迭代：每周控制论纠偏** | `纠偏` / `steer` | 每周 Cybernetics 反馈循环（目标 → 行动 → 感知 → 对比 → 迭代） |

---

## 工具兼容说明（实话实说）

| 工具 | 支持方式 | 使用方法 |
| :--- | :--- | :--- |
| **Claude Code** | 原生 Skill（`SKILL.md`） | 复制 `skills/one-day-reset` 到 `~/.claude/skills/one-day-reset` |
| **Codex CLI** | 原生 Skill（`SKILL.md`） | 复制 `skills/one-day-reset` 到 `~/.codex/skills/one-day-reset` |
| **OpenClaw / Antigravity / Cursor** | 原生 Skill（`SKILL.md`） | 复制 `skills/one-day-reset` 到对应工具的 skills 目录 |
| **豆包 / DeepSeek / Kimi** | 复制粘贴 Prompt | 新建对话，粘贴 [`prompts/universal-prompt-zh.md`](prompts/universal-prompt-zh.md) |
| **ChatGPT / Claude.ai / Gemini** | 复制粘贴 Prompt | 新建对话，粘贴 [`prompts/universal-prompt-en.md`](prompts/universal-prompt-en.md) |

*注：网页聊天类 AI 无法直接读写本地文件和 `.ics`，因此复制粘贴版会以代码块形式输出 `life-game-board.md` 和 `autopilot-interrupts.ics`，手动保存双击即可导入日历。*

---

## 快速开始

### 方式 A：Claude Code / Codex CLI（原生 Skill）

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code
mkdir -p ~/.claude/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/one-day-reset

# Codex CLI
mkdir -p ~/.codex/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/one-day-reset
```

在你想保存个人复盘文件的目录打开 Agent，直接说：

```text
开始 1 天人生重启
```

### 方式 B：豆包 / DeepSeek / ChatGPT（零配置）

1. 打开对应语言的独立 Prompt：
   - [简体中文](prompts/universal-prompt-zh.md) · [English](prompts/universal-prompt-en.md) · [日本語](prompts/universal-prompt-ja.md) · [한국어](prompts/universal-prompt-ko.md)
2. 完整复制到新建的专属对话中作为第一条消息。
3. 按早/中/晚流程走完，把输出的 `.ics` 代码块保存为 `autopilot-interrupts.ics`，双击即可导入手机或电脑日历。

---

## 仓库结构

```text
.
├── README.md                                 # English
├── README.zh-CN.md                           # 简体中文
├── README.ja.md                              # 日本語
├── README.ko.md                              # 한국어
├── LICENSE
├── skills/
│   └── one-day-reset/
│       ├── SKILL.md                          # 核心状态机、苏格拉底规则、安全兜底与命令路由
│       └── references/
│           ├── protocol-questions.md         # 完整 14 早间 + 6+3 白天 + 7+1 晚间题库
│           ├── templates.md                  # reset-journal.md、life-game-board.md 与脱敏分享卡
│           └── calendar-ics.md               # RFC 5545 标准 .ics 日历提醒规范
└── prompts/
    ├── universal-prompt-en.md                # 独立粘贴版（English）
    ├── universal-prompt-zh.md                # 独立粘贴版（简体中文）
    ├── universal-prompt-ja.md                # 独立粘贴版（日本語）
    └── universal-prompt-ko.md                # 独立粘贴版（한국어）
```

---

## 致谢与协议

- 方法论归属：**Dan Koe**（[letters.thedankoe.com](https://letters.thedankoe.com/)）。本项目为社区非官方开源实现，仅将公开方法论转化为可执行的 Agent Skill 工作流。
- 本仓库代码与模板采用 **MIT** 开源协议。
