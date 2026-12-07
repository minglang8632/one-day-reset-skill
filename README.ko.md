<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong>
</p>

# One-Day Life Reset — 오픈소스 Agent Skill

**Dan Koe의 화제의 에세이 [「How to fix your entire life in 1 day」](https://letters.thedankoe.com/) 방법론을 충실하게 구현한 인터랙티브 Agent Skill입니다.**

대부분의 사람들은 글을 북마크하고 고개를 끄덕인 뒤, 다음 날 아침이면 다시 자동 조종(Autopilot) 상태로 돌아갑니다. 이 스킬은 **아침 심리 발굴(14개 질문)**, **낮 자동 조종 중단 알림(정시 6회 + 성찰 3문항)**, **저녁 종합(7개 질문 + 제약 조건)**, **인생 비디오 게임 6요소 보드**, 그리고 **사이버네틱스 주간 궤도 수정**까지 전체 프로토콜을 로컬 AI 에이전트 워크플로우로 전환합니다.

---

## 핵심 설계 원칙: AI가 대신 생각하지 않는다

원문에서 Dan은 분명히 경고합니다.

> *"Do not attempt to outsource this contemplation to AI. I want you to break past the limiter that is on your mind."* (이 성찰을 AI에게 외주 주지 마세요. 당신 머릿속의 한계를 스스로 깨야 합니다.)

대부분의 "AI 라이프 코치" 프롬프트는 이 원칙을 어기고 뻔한 비전을 대신 써줍니다. **이 스킬은 AI가 사용자의 답을 대신 작성하는 것을 엄격히 금지합니다.** 대신 에이전트는 다음 4가지 역할만 수행합니다.

1. **소크라테스식 거울**: **한 턴에 딱 한 질문만** 짧고 명료하게 던져, 질문 폭탄에 지치지 않고 깊은 사유를 이어가게 합니다.
2. **아들러식 핑계 필터**: 원문의 핵심 렌즈(정체성 우선, 아들러 목적론, 정체성 방어 기제)를 적용해 "나는 그냥 의지력이 부족해" 같은 그럴듯한 변명이 나오면 딱 한 번 날카롭게 되묻습니다.
3. **상태 저장 기록자 (`reset-journal.md`)**: 답변할 때마다 **사용자 본인의 실제 문장**을 로컬 Markdown 파일에 저장합니다. 아침·낮·저녁 사이에 터미널을 닫아도 끊긴 지점에서 바로 이어갈 수 있습니다.
4. **시스템 빌더 (`autopilot-interrupts.ics` + `life-game-board.md`)**: 아침 질문이 끝나면 정시 6개 중단 알림 + Q9 구 정체성이 자동 반영된 3개 산책 질문이 담긴 `.ics` 캘린더 파일을 생성하고, 저녁 종합 후 **인생 게임 6요소 보드**를 완성합니다.

---

## 프로토콜 구성

| 단계 | 실행 명령 | 결과물 |
| :--- | :--- | :--- |
| **Part 1: 아침 심리 발굴** | `원데이 리셋 시작` / `start one day reset` | 원문 14개 질문(만성 불만 → 아들러 숨은 동기 → 안티 비전 → 정체성 전환 → 최소 실행 비전), `reset-journal.md` 실시간 저장 |
| **Part 2: 낮 자동 조종 중단** | *(Q14 후 자동 실행)* / `interrupt` | `autopilot-interrupts.ics` 생성 (11:00 / 13:30 / 15:15 / 17:00 / 19:30 / 21:00 + 산책 성찰 3문항), Apple / Google / Outlook 캘린더 지원 |
| **Part 3: 저녁 종합 & 게임화** | `저녁 정리` / `evening` | 7개 질문 + 제약 조건(Constraints) → `life-game-board.md` 완성 (안티 비전, 비전 MVP, 1년 미션, 1개월 보스전, 일일 레버, 제약 규칙) |
| **지속 실행: 일일 체크인** | `체크인` / `check in` | 일일 레버 실행 점검("말이 아닌 움직임만 믿어라") + 새 정체성 vs 정체성 방어 점검 |
| **지속 실행: 주간 사이버네틱스 조향** | `궤도 수정` / `steer` | 주간 피드백 루프 (목표 → 행동 → 감지 → 비교 → 반복 수정) |

---

## 호환성 안내

| 도구 | 지원 방식 | 사용 방법 |
| :--- | :--- | :--- |
| **Claude Code** | 네이티브 Skill (`SKILL.md`) | `skills/one-day-reset`을 `~/.claude/skills/one-day-reset`으로 복사 |
| **Codex CLI** | 네이티브 Skill (`SKILL.md`) | `skills/one-day-reset`을 `~/.codex/skills/one-day-reset`으로 복사 |
| **OpenClaw / Antigravity / Cursor** | 네이티브 Skill (`SKILL.md`) | 각 에이전트의 skills 폴더에 `skills/one-day-reset` 복사 |
| **ChatGPT / Claude.ai / Gemini** | 복사·붙여넣기 프롬프트 | 새 채팅에 [`prompts/universal-prompt-ko.md`](prompts/universal-prompt-ko.md) 붙여넣기 |

*참고: 웹 채팅형 AI는 로컬 파일이나 `.ics`를 자동 저장할 수 없으므로, 복붙 버전에서는 복사 가능한 코드 블록으로 출력합니다.*

---

## 빠른 시작

### 방법 A: Claude Code / Codex CLI (네이티브 Skill)

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code
mkdir -p ~/.claude/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/one-day-reset

# Codex CLI
mkdir -p ~/.codex/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/one-day-reset
```

기록을 저장할 폴더에서 에이전트를 열고 아래처럼 입력하세요.

```text
원데이 라이프 리셋 시작해 줘
```

### 방법 B: ChatGPT / Claude.ai / Gemini (설치 불필요)

1. 원하는 언어의 독립 프롬프트를 엽니다:
   - [한국어](prompts/universal-prompt-ko.md) · [English](prompts/universal-prompt-en.md) · [简体中文](prompts/universal-prompt-zh.md) · [日本語](prompts/universal-prompt-ja.md)
2. 새 전용 채팅창에 전체 내용을 붙여넣습니다.
3. 하루 프로토콜을 따라 진행하고, 출력된 `.ics` 코드를 `autopilot-interrupts.ics`로 저장해 더블클릭으로 캘린더에 등록합니다.

---

## 저장소 구조

```text
.
├── README.md                                 # English
├── README.zh-CN.md                           # 简体中文
├── README.ja.md                              # 日本語
├── README.ko.md                              # 한국어
├── LICENSE
├── skills/
│   └── one-day-reset/
│       ├── SKILL.md                          # 핵심 상태 머신, 소크라테스 규칙, 안전 가드레일
│       └── references/
│           ├── protocol-questions.md         # 아침 14문항 + 낮 6+3문항 + 저녁 7+1문항 전체
│           ├── templates.md                  # reset-journal.md, life-game-board.md & 익명 공유 카드
│           └── calendar-ics.md               # RFC 5545 표준 .ics 생성 명세
└── prompts/
    ├── universal-prompt-en.md                # 복붙 프롬프트 (English)
    ├── universal-prompt-zh.md                # 복붙 프롬프트 (简体中文)
    ├── universal-prompt-ja.md                # 복붙 프롬프트 (日本語)
    └── universal-prompt-ko.md                # 복붙 프롬프트 (한국어)
```

---

## 출처 및 라이선스

- 방법론 원저작자: **Dan Koe** ([letters.thedankoe.com](https://letters.thedankoe.com/)). 이 프로젝트는 공개된 프로토콜을 대화형 에이전트 워크플로우로 구현한 비공식 오픈소스 스킬입니다.
- 라이선스: **MIT**
