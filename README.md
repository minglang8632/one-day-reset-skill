<p align="center">
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a>
</p>

# One-Day Life Reset

**An open-source Agent Skill that turns Dan Koe's reflection exercises into a short conversation about your life. When the questions finish, the agent summarizes what you worked out first, then asks whether to generate a visually polished, actionable Life Game Board and set up scheduled reminders through its built-in scheduler.**

## How the conversation works

- **Starts with what you've said.** The agent carries your details forward as the conversation develops.
- **Keeps questions short and limited.** Eight topics guide what to ask, with at most ten exploration questions. You can wrap up at any point.
- **Uses your words.** The board records what you've said and leaves unresolved entries open.

## What happens after you start

| Step | Time | What happens | What you get |
| :--- | :--- | :--- | :--- |
| 1. Conversation & advice | About 8 questions, up to 10 | Follow one real situation toward a next action, recap first, offer 2–3 candid suggestions grounded in accessible past chats/projects (or this chat), then ask whether to build the board and reminders | Summary + candid advice + confirmation |
| 2. Life Game Board | After you confirm | A polished, actionable six-part Life Game Board in your own words (interactive HTML + local Markdown when supported) | `my-life-film.html` + `life-game-board.md` + `reset-journal.md` |
| 3. Scheduled reminders | After you confirm (tomorrow by default) | Invokes the agent's scheduler for 11:00, 14:30, 18:00, and 21:00 reminders when supported; optional 30-night check-in | Scheduled tasks inside your agent app |
| 4. Ongoing | Daily & Weekly | Quick daily `check in` and weekly `steer` (compare actual actions against your 30-day project, adjust one thing) | Living log on your board |

## Inside `my-life-film.html`

Runs 100% locally in your browser with zero external dependencies:

- **Scene playback:** play, pause (`Space`), jump scenes, or replay anytime.
- **Two-Tuesdays slider:** drag left and right to compare your 5-year unchanged Tuesday against your 3-year Tuesday.
- **Hold-to-tear identity gate:** press and hold for 1.2 seconds to tear off your old self-label and shift into your new one.
- **Living game board:** check off today's actions (saved locally in `localStorage`) and flip **Privacy Mode** to blur private answers before screenshotting.

## Commands

| | English | 中文 | 日本語 | 한국어 |
| :--- | :--- | :--- | :--- | :--- |
| Start | `start a life reset` | `开始人生重启` | `人生リセットを始める` | `인생 리셋 시작` |
| Daily | `check in` | `打卡` | `チェックイン` | `체크인` |
| Weekly | `steer` | `每周纠偏` | `軌道修正` | `궤도 수정` |

## Quick start

### Option 1: Zero install — paste into any chat app (ChatGPT, Claude.ai, Gemini, Doubao, DeepSeek, Kimi)

1. Open the standalone prompt in your language: [English](prompts/universal-prompt-en.md) · [简体中文](prompts/universal-prompt-zh.md) · [日本語](prompts/universal-prompt-ja.md) · [한국어](prompts/universal-prompt-ko.md)
2. Paste the prompt block as the first message of a new chat — it starts talking right away.

### Option 2: One-line Skill install (Claude Code, Codex, Cursor, Antigravity, etc.)

```bash
npx skills add minglang8632/one-day-reset-skill
```

Then open your agent in a private folder and say `start a life reset`.

<details>
<summary>Manual install (without Node.js)</summary>

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code
mkdir -p ~/.claude/skills && cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/

# Codex CLI
mkdir -p ~/.codex/skills && cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/
```

</details>

## Repository layout

```text
.
├── README.md / README.zh-CN.md / README.ja.md / README.ko.md
├── skills/one-day-reset/
│   ├── SKILL.md                     # Natural voice rules, pacing, routing & safety
│   ├── assets/
│   │   └── film-template.html       # Zero-dependency interactive film (en/zh/ja/ko)
│   └── references/
│       ├── protocol-questions.md    # 8 topics & natural follow-up examples
│       ├── reminders.md             # Agent-scheduled daytime reminder rules
│       └── templates.md             # Journal & Life Game Board templates
└── prompts/                         # Standalone prompts: en / zh / ja / ko
```

## Notes

- **Local files.** The Skill writes the journal, board, and film in the current workspace and `.gitignore` excludes them. Standalone chats follow their platform's data settings. The film's blur switch changes the display only. Your words remain in the HTML file.
- **Not therapy:** if anything feels overwhelming, stop and talk to someone you trust or a professional. The skill pauses automatically if it detects a crisis.
- **Credit:** based on Dan Koe's protocol ([letters.thedankoe.com](https://letters.thedankoe.com/p/how-to-fix-your-entire-life-in-1)). Independent, unofficial implementation. **License:** MIT.
