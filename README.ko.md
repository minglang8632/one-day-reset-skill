<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong>
</p>

# 하루 만에 인생 리셋하기

**Dan Koe의 성찰 연습을 내 일상에서 시작하는 짧은 대화로 바꾼 오픈소스 Agent Skill입니다. 질문을 마치면 먼저 핵심을 요약한 뒤, 보기 좋고 실행에 도움이 되는 인생 게임 보드 생성과 예약 알림 설정 여부를 묻습니다. 확인 후 보드를 만들고 지원 환경에서는 에이전트의 예약 기능으로 알림을 생성합니다.**

## 대화 방식

- **이미 말한 이야기에서 시작합니다.** 앞에서 나온 구체적인 내용을 대화에 이어서 씁니다.
- **질문 수에 상한이 있습니다.** 여덟 가지 주제에서 다음에 물을 것을 고르며, 탐색 질문은 최대 10개입니다. 언제든 마무리할 수 있습니다.
- **내 말로 남깁니다.** 보드에는 실제로 한 말을 적고, 아직 정하지 못한 항목은 미정으로 둡니다.

## 대화를 시작한 뒤

| 단계 | 시간 | 내용 | 결과물 |
| :--- | :--- | :--- | :--- |
| 1. 대화 및 조언 | 8개쯤, 최대 10개 | 실제 장면에서 다음 행동까지 이야기한 뒤 먼저 요약하고, 접근 가능한 이전 기록(또는 이번 대화)을 바탕으로 솔직한 제안 2~3가지를 덧붙인 다음 보드·알림 생성 여부를 확인 | 요약 + 실용 조언 + 확인 |
| 2. 인생 게임 보드 | 확인 후 생성 | 내 말로 만든 보기 좋고 실행에 도움이 되는 6항목 보드 (지원 시 인터랙티브 HTML + 로컬 Markdown) | `my-life-film.html` + `life-game-board.md` + `reset-journal.md` |
| 3. 예약 알림 | 확인 후 생성 (기본 다음 날) | 예약 기능이 지원되면 11:00, 14:30, 18:00, 21:00 알림을 생성하고, 요청 시 30일 밤 체크인도 추가 | 앱의 예약 작업 |
| 4. 지속 실행 | 매일·매주 | 짧은 일일 `체크인`과 일요일 `궤도 수정` (실제 행동만 보고 다음 주 바꿀 한 가지 결정) | 보드에 쌓이는 기록 |

## 인터랙티브 HTML 보드 (`my-life-film.html`)

외부 의존성 없이 브라우저에서 100% 로컬 실행:

- 자동 재생 / 스페이스바 일시정지 / 장면 이동 / 다시 보기
- **두 화요일 비교 슬라이더** (변화 없는 5년 뒤 vs 원하는 3년 뒤)
- **1.2초 길게 눌러 옛 정체성 찢기**
- **살아 있는 게임 보드** (`localStorage` 체크리스트, 캡처용 **프라이버시 블러 토글**)

## 명령어

| | 한국어 | English | 中文 | 日本語 |
| :--- | :--- | :--- | :--- | :--- |
| 시작 | `인생 리셋 시작` | `start a life reset` | `开始人生重启` | `人生リセットを始める` |
| 매일 | `체크인` | `check in` | `打卡` | `체크인` |
| 매주 | `궤도 수정` | `steer` | `每周纠偏` | `궤도 수정` |

## 빠른 시작

### 방법 1: 설치 없이 채팅 앱에서 바로 시작 (ChatGPT, Claude.ai, Gemini, Doubao 등)

1. 원하는 언어의 단독 프롬프트를 엽니다: [한국어](prompts/universal-prompt-ko.md) · [English](prompts/universal-prompt-en.md) · [简体中文](prompts/universal-prompt-zh.md) · [日本語](prompts/universal-prompt-ja.md)
2. 새 채팅의 첫 메시지로 프롬프트 블록을 붙여 넣으면 바로 대화가 시작됩니다.

### 방법 2: 한 줄로 Skill 설치 (Claude Code, Codex, Cursor, Antigravity 등)

```bash
npx skills add minglang8632/one-day-reset-skill
```

설치 후 개인 폴더에서 에이전트를 열고 `인생 리셋 시작`이라고 말하세요.

<details>
<summary>수동 설치 (Node.js 없이 설치)</summary>

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code
mkdir -p ~/.claude/skills && cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/

# Codex CLI
mkdir -p ~/.codex/skills && cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/
```

</details>

## 참고

- **로컬 파일.** 스킬에서 만든 저널, 보드, HTML은 현재 작업 폴더에 저장하고 `.gitignore`로 제외합니다. 독립 프롬프트의 대화 기록은 사용 플랫폼의 설정을 따릅니다. 가리기 기능은 화면에만 적용되며 HTML에는 원문이 남습니다.
- **심리 치료가 아닙니다:** 감당하기 힘든 감정이 올라오면 멈추고 믿을 수 있는 사람이나 전문가와 이야기하세요. 위기 신호가 감지되면 자동으로 중단합니다.
- **출처:** Dan Koe([letters.thedankoe.com](https://letters.thedankoe.com/p/how-to-fix-your-entire-life-in-1))의 방법론에 기반한 비공식 구현. **라이선스:** MIT.
