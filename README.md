<p align="center">
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a>
</p>

# One-Day Life Reset — Open-Source Agent Skill

**A faithful, interactive Agent Skill implementation of Dan Koe's viral [1-Day Life Reset Protocol](https://letters.thedankoe.com/) (*"How to fix your entire life in 1 day"*).**

Most people bookmark the essay, nod along, and do nothing the next morning. This skill turns the entire methodology — **Morning Psychological Excavation (14 questions)**, **Daytime Autopilot Interrupts (6 timed prompts + 3 contemplation prompts)**, **Evening Synthesis (7 questions + Constraints)**, the **6-Component Life Video Game Board**, and **Cybernetic Steering** — into a stateful local workflow inside your AI agent.

---

## Core Design Principle: AI Never Thinks For You

Dan explicitly warns in the original protocol:

> *"Do not attempt to outsource this contemplation to AI. I want you to break past the limiter that is on your mind."*

Most "AI life coach" prompts break this rule by generating generic visions for you. **This skill strictly forbids the AI from writing your answers.** Instead, your agent acts as:

1. **Socratic Mirror**: Asks **one question at a time** (under 120 words), keeping you in deep contemplation instead of overwhelming you with a wall of text.
2. **Adlerian Bullshit Filter**: Uses the essay's core lenses (*Identity First*, *Adlerian Teleology*, *Identity Protection*) to push back once whenever you give a vague or socially acceptable excuse (like *"I just lack discipline"*).
3. **Stateful Scribe (`reset-journal.md`)**: Saves **your own exact words** after every single answer so you can close the terminal between Morning, Daytime, and Evening and resume right where you left off.
4. **System Builder (`autopilot-interrupts.ics` + `life-game-board.md`)**: Generates a cross-platform `.ics` calendar file with all 6 exact daytime interrupts + 3 walk/commute prompts (with your real Q9 Old Identity plugged in), then compiles your Evening synthesis into the **6-Component Video Game Forcefield**.

---

## What's Inside the Protocol

| Phase | Trigger Command | Output |
| :--- | :--- | :--- |
| **Part 1: Morning Excavation** | `start one day reset` | 14 exact questions (Pain → Adlerian Hidden Motives → Anti-Vision → Identity Flip → Vision MVP), saved to `reset-journal.md` |
| **Part 2: Daytime Interrupts** | *(auto after Q14)* / `interrupt` | `autopilot-interrupts.ics` (11:00, 13:30, 15:15, 17:00, 19:30, 21:00 + 3 downtime prompts) for Apple / Google / Outlook Calendar |
| **Part 3: Evening Synthesis** | `evening` | 7 synthesis questions + Constraints → compiles `life-game-board.md` (Anti-Vision, Vision MVP, 1-Year Mission, 1-Month Boss Fight, Daily Levers, Constraints) |
| **Ongoing: Daily Check-In** | `check in` | Tracks Daily Levers (*"Trust only movement"*) + New Identity vs. Identity Protection |
| **Ongoing: Cybernetic Steering** | `steer` / `weekly review` | Weekly feedback loop (Goal → Act → Sense → Compare → Iterate) |

---

## Compatibility (Honest Breakdown)

| Tool | Support Type | How to Use |
| :--- | :--- | :--- |
| **Claude Code** | Native Skill (`SKILL.md`) | Copy `skills/one-day-reset` to `~/.claude/skills/one-day-reset` |
| **Codex CLI** | Native Skill (`SKILL.md`) | Copy `skills/one-day-reset` to `~/.codex/skills/one-day-reset` |
| **OpenClaw / Antigravity / Cursor** | Native Skill (`SKILL.md`) | Copy `skills/one-day-reset` into your agent's skills directory |
| **ChatGPT / Claude.ai / Gemini** | Copy-Paste Prompt | Paste [`prompts/universal-prompt-en.md`](prompts/universal-prompt-en.md) into a new chat |
| **豆包 / DeepSeek / Kimi** | Copy-Paste Prompt | Paste [`prompts/universal-prompt-zh.md`](prompts/universal-prompt-zh.md) into a new chat |

*Note: Chat web apps cannot write local Markdown or `.ics` files automatically — the standalone prompts output `life-game-board.md` and `autopilot-interrupts.ics` as copyable code blocks instead.*

---

## Quick Start

### Option A: Claude Code / Codex CLI (Native Skill)

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# For Claude Code
mkdir -p ~/.claude/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/one-day-reset

# For Codex CLI
mkdir -p ~/.codex/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/one-day-reset
```

Open your agent in any personal folder (where you want `reset-journal.md` and `life-game-board.md` stored) and say:

```text
Start the one-day life reset
```

### Option B: ChatGPT / Claude.ai / Gemini / Doubao (Zero Setup)

1. Open the standalone prompt in your language:
   - [English](prompts/universal-prompt-en.md) · [简体中文](prompts/universal-prompt-zh.md) · [日本語](prompts/universal-prompt-ja.md) · [한국어](prompts/universal-prompt-ko.md)
2. Paste it into a new dedicated chat thread.
3. Follow the 1-day flow, save the `.ics` code block as `autopilot-interrupts.ics`, and double-click to import into your calendar.

---

## Repo Structure

```text
.
├── README.md                                 # English
├── README.zh-CN.md                           # 简体中文
├── README.ja.md                              # 日本語
├── README.ko.md                              # 한국어
├── LICENSE
├── skills/
│   └── one-day-reset/
│       ├── SKILL.md                          # Core state machine, Socratic rules, safety & commands
│       └── references/
│           ├── protocol-questions.md         # All 14 Morning + 6+3 Daytime + 7+1 Evening questions
│           ├── templates.md                  # reset-journal.md, life-game-board.md & redacted card
│           └── calendar-ics.md               # RFC 5545 .ics specs for interrupts & daily levers
└── prompts/
    ├── universal-prompt-en.md                # Copy-paste prompt (English)
    ├── universal-prompt-zh.md                # Copy-paste prompt (简体中文)
    ├── universal-prompt-ja.md                # Copy-paste prompt (日本語)
    └── universal-prompt-ko.md                # Copy-paste prompt (한국어)
```

---

## Credits & License

- Methodology credit: **Dan Koe** ([letters.thedankoe.com](https://letters.thedankoe.com/)). This is an independent, unofficial open-source skill translating the protocol into an interactive agent workflow.
- Skill & templates licensed under **MIT**.
