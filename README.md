<p align="center">
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a>
</p>

# One-Day Life Reset

**An open-source agent skill that walks you through Dan Koe's protocol from [*How to fix your entire life in 1 day*](https://letters.thedankoe.com/), one question at a time, in your own words.**

Most people read the essay, bookmark it, and wake up the next morning on autopilot. This skill turns the whole protocol into something you actually do: a morning of hard questions, calendar interrupts during the day, an evening that pulls it together, and a game board you keep playing afterwards.

## The AI does not answer for you

The essay is explicit:

> *"Do not attempt to outsource this contemplation to AI. I want you to break past the limiter that is on your mind."*

Most "AI life coach" prompts ignore this and write a polished vision for you. This skill forbids it. Your agent only:

- **asks one question at a time** and reflects back what your last answer reveals;
- **pushes back once** when you reach for a comfortable excuse like "I just lack discipline";
- **saves your exact words** to `reset-journal.md`, so you can stop and pick up again at any point in the day;
- **builds the system around your answers**: a calendar file for the daytime interrupts and a six-part Life Game Board in the evening.

## How the day works

| Part | When | What happens | You get |
| :--- | :--- | :--- | :--- |
| 1. Morning excavation | Morning, 30–60 min | 14 questions: tolerated pain, what your behavior says you want, anti-vision, the identity you'd have to drop, a minimum viable vision | `reset-journal.md` |
| 2. Autopilot interrupts | During the day | Six timed questions (11:00, 13:30, 15:15, 17:00, 19:30, 21:00) plus three for walks and commutes | `autopilot-interrupts.ics` for Apple, Google or Outlook Calendar |
| 3. Evening synthesis | Evening | 7 questions plus your constraints | `life-game-board.md`: anti-vision, vision, one-year mission, one-month boss fight, daily levers, rules |
| Daily check-in | Every day | Did you move your levers? New identity or old defenses? | A running log on your board |
| Weekly steering | Sundays | Sense, compare, adjust: one change for next week | An updated plan |

## Commands

Write in any language; these are just examples.

| | English | 中文 | 日本語 | 한국어 |
| :--- | :--- | :--- | :--- | :--- |
| Start | `start a life reset` | `开始人生重启` | `人生リセットを始める` | `인생 리셋 시작` |
| Evening | `evening` | `晚间复盘` | `夜の振り返り` | `저녁 정리` |
| Daily | `check in` | `打卡` | `チェックイン` | `체크인` |
| Weekly | `steer` | `每周纠偏` | `軌道修正` | `궤도 수정` |

## Install

### Claude Code or Codex CLI

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code
mkdir -p ~/.claude/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/

# Codex CLI
mkdir -p ~/.codex/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/
```

Open your agent in a private folder where you want your journal kept, and say `start a life reset`.

### ChatGPT, Claude.ai, Gemini, Doubao and other chat apps

Chat apps can't load skill files, so use the standalone prompt instead:

1. Open the prompt in your language: [English](prompts/universal-prompt-en.md) · [简体中文](prompts/universal-prompt-zh.md) · [日本語](prompts/universal-prompt-ja.md) · [한국어](prompts/universal-prompt-ko.md)
2. Paste it as the first message of a new, dedicated chat and keep using that chat all day.
3. The board and calendar arrive as code blocks. Save the calendar block as `autopilot-interrupts.ics` and double-click it to import.

## Compatibility

| Tool | How it runs |
| :--- | :--- |
| Claude Code | Native skill (`~/.claude/skills/`) |
| Codex CLI | Native skill (`~/.codex/skills/`) |
| Other agents that read `SKILL.md` | Copy `skills/one-day-reset` into their skills folder |
| ChatGPT, Claude.ai, Gemini, Doubao, DeepSeek, Kimi | Copy-paste prompt; files come back as code blocks |

## Repository layout

```text
.
├── README.md / README.zh-CN.md / README.ja.md / README.ko.md
├── skills/one-day-reset/
│   ├── SKILL.md                     # Conversation rules, routing, safety
│   └── references/
│       ├── protocol-questions.md    # All questions with probing cues
│       ├── templates.md             # Journal, board and share-card templates
│       └── calendar-ics.md          # .ics calendar specification
└── prompts/                         # Standalone prompts: en / zh / ja / ko
```

## Notes

- **Your data stays local.** The journal and board are plain Markdown files in the folder you choose. `.gitignore` excludes them so they don't get committed by accident.
- **This is not therapy.** If the questions bring up more than you can handle, stop and talk to someone you trust or a professional. The skill pauses itself if it detects a crisis.
- **Credit.** The method is Dan Koe's ([letters.thedankoe.com](https://letters.thedankoe.com/)). This is an independent, unofficial implementation.
- **License:** MIT.
