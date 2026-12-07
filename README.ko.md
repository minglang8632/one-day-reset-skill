<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong>
</p>

# 하루 만에 인생 리셋하기

**Dan Koe의 에세이 [「How to fix your entire life in 1 day」](https://letters.thedankoe.com/)에 나오는 프로토콜을 한 번에 한 질문씩, 당신 자신의 말로 진행하도록 돕는 오픈소스 Agent Skill입니다.**

대부분은 글을 읽고 북마크해 두지만, 다음 날 아침이면 다시 늘 하던 대로 살아갑니다. 이 Skill은 프로토콜 전체를 실제로 해내는 일로 바꿔 줍니다. 아침에는 정곡을 찌르는 질문에 답하고, 낮에는 캘린더 알림으로 관성을 끊고, 저녁에는 하루의 깨달음을 정리한 뒤, 이후에는 ‘인생 게임 보드’를 보며 계속 나아갑니다.

## AI가 대신 답하지 않습니다

에세이에는 이렇게 적혀 있습니다.

> *“이 성찰을 AI에게 맡기려 하지 마세요. 당신 머릿속에 걸린 한계를 스스로 깨야 합니다.”*

많은 ‘AI 라이프 코치’ 프롬프트는 이를 무시하고 그럴듯한 비전을 대신 써 줍니다. 이 Skill은 그것을 금지합니다. 에이전트가 하는 일은 다음뿐입니다.

- **한 번에 한 질문만** 던지고, 직전 답변에서 드러난 것을 짧게 짚어 줍니다.
- “저는 그냥 의지가 약해요” 같은 무난한 핑계에는 **한 번만 되묻습니다.**
- **당신이 한 말 그대로** `reset-journal.md`에 저장합니다. 하루 중 언제 멈추든 이어서 진행할 수 있습니다.
- **답변을 바탕으로 시스템을 만듭니다.** 낮 알림용 캘린더 파일과, 저녁에 완성되는 6요소 인생 게임 보드입니다.

## 하루의 흐름

| 단계 | 시간 | 내용 | 결과물 |
| :--- | :--- | :--- | :--- |
| 1. 아침 파고들기 | 아침, 30~60분 | 14개 질문: 참고 살아온 불만, 행동이 말해 주는 진짜 욕구, 안티 비전, 내려놓아야 할 옛 정체성, 최소한의 비전 | `reset-journal.md` |
| 2. 관성 끊기 | 낮 | 정해진 시각의 질문 6개(11:00, 13:30, 15:15, 17:00, 19:30, 21:00)와 산책·출퇴근 때 생각할 질문 3개 | Apple·Google·Outlook 캘린더에 넣을 수 있는 `autopilot-interrupts.ics` |
| 3. 저녁 정리 | 저녁 | 질문 7개와 양보할 수 없는 원칙 | `life-game-board.md`: 안티 비전, 비전, 1년 미션, 1개월 보스전, 매일의 레버, 규칙 |
| 매일 체크인 | 매일 | 레버를 움직였는가? 새 정체성으로 움직였는가, 옛 정체성을 지키고 있었는가? | 보드에 쌓이는 매일의 기록 |
| 주간 궤도 수정 | 매주 일요일 | 현재 위치를 확인하고, 차이를 비교하고, 다음 주에 바꿀 한 가지를 정함 | 업데이트된 계획 |

## 명령어

어떤 언어로 말해도 됩니다. 아래는 예시입니다.

| | 한국어 | English | 中文 | 日本語 |
| :--- | :--- | :--- | :--- | :--- |
| 시작 | `인생 리셋 시작` | `start a life reset` | `开始人生重启` | `人生リセットを始める` |
| 저녁 | `저녁 정리` | `evening` | `晚间复盘` | `夜の振り返り` |
| 매일 | `체크인` | `check in` | `打卡` | `チェックイン` |
| 매주 | `궤도 수정` | `steer` | `每周纠偏` | `軌道修正` |

## 설치

### Claude Code / Codex CLI

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code
mkdir -p ~/.claude/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/

# Codex CLI
mkdir -p ~/.codex/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/
```

기록을 보관할 개인 폴더에서 에이전트를 열고 `인생 리셋 시작`이라고 말하면 됩니다.

### ChatGPT, Claude.ai, Gemini 등 채팅 앱

채팅 앱은 Skill 파일을 불러올 수 없으므로 단독 프롬프트를 사용하세요.

1. 원하는 언어의 프롬프트를 엽니다: [한국어](prompts/universal-prompt-ko.md) · [English](prompts/universal-prompt-en.md) · [简体中文](prompts/universal-prompt-zh.md) · [日本語](prompts/universal-prompt-ja.md)
2. 새 전용 채팅의 첫 메시지로 붙여 넣고, 그날은 계속 같은 채팅에서 진행합니다.
3. 보드와 캘린더는 코드 블록으로 출력됩니다. 캘린더 부분을 `autopilot-interrupts.ics`로 저장한 뒤 더블클릭하면 가져올 수 있습니다.

## 호환성

| 도구 | 실행 방식 |
| :--- | :--- |
| Claude Code | 네이티브 Skill (`~/.claude/skills/`) |
| Codex CLI | 네이티브 Skill (`~/.codex/skills/`) |
| `SKILL.md`를 지원하는 기타 에이전트 | `skills/one-day-reset`을 해당 skills 폴더에 복사 |
| ChatGPT, Claude.ai, Gemini 등 | 프롬프트를 붙여 넣어 사용, 파일은 코드 블록으로 출력 |

## 저장소 구조

```text
.
├── README.md / README.zh-CN.md / README.ja.md / README.ko.md
├── skills/one-day-reset/
│   ├── SKILL.md                     # 대화 규칙, 흐름 분기, 안전 장치
│   └── references/
│       ├── protocol-questions.md    # 전체 질문과 되묻기 가이드
│       ├── templates.md             # 저널·보드·공유 카드 템플릿
│       └── calendar-ics.md          # .ics 캘린더 사양
└── prompts/                         # 단독 프롬프트: en / zh / ja / ko
```

## 참고

- **데이터는 내 컴퓨터에만 남습니다.** 저널과 보드는 직접 고른 폴더 안의 평범한 Markdown 파일이며, 실수로 커밋되지 않도록 `.gitignore`에서 제외했습니다.
- **이것은 심리 치료가 아닙니다.** 질문이 감당하기 힘든 감정을 건드린다면 잠시 멈추고 믿을 수 있는 사람이나 전문가와 이야기하세요. 위기 신호가 감지되면 Skill은 스스로 진행을 멈춥니다.
- **출처.** 방법론은 Dan Koe([letters.thedankoe.com](https://letters.thedankoe.com/))의 것이며, 이 프로젝트는 비공식 독립 구현입니다.
- **라이선스:** MIT
