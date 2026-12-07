<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a>
</p>

# 1日で人生をリセットする

**Dan Koe のエッセイ [『How to fix your entire life in 1 day』](https://letters.thedankoe.com/) のプロトコルを、1問ずつ、あなた自身の言葉で進めていくためのオープンソース Agent Skill です。**

エッセイを読んでブックマークしても、翌朝にはいつもの惰性に戻ってしまう。そんな人がほとんどです。この Skill は、プロトコル全体を「実際にやること」に変えます。朝は核心を突く問いに向き合い、日中はカレンダーの通知で惰性を断ち切り、夜に1日の気づきをまとめ、その後は「人生ゲームボード」を見ながら前に進みます。

## AI はあなたの代わりに答えない

エッセイにはこう書かれています。

> *「この内省を AI に任せようとしないでください。自分の頭にかかっているリミッターを、自分で外してほしいのです。」*

多くの「AI ライフコーチ」はこれを無視して、整ったビジョンを代わりに書いてしまいます。この Skill ではそれを禁止しています。エージェントがするのは次のことだけです。

- **質問は1回に1つ。** 直前の答えから見えてくることを短く映し返します。
- 「自分は意志が弱いだけ」のような無難な言い訳には、**一度だけ問い返します。**
- **あなたの言葉をそのまま** `reset-journal.md` に保存します。1日のどこで中断しても、続きから再開できます。
- **答えをもとに仕組みを組み立てます。** 日中の通知用カレンダーファイルと、夜に完成する6要素の人生ゲームボードです。

## 1日の流れ

| パート | タイミング | 内容 | できあがるもの |
| :--- | :--- | :--- | :--- |
| 1. 朝の掘り下げ | 朝、30〜60分 | 14の問い：我慢し続けている不満、行動が示す本当の望み、アンチビジョン、手放すべき古いアイデンティティ、最小限のビジョン | `reset-journal.md` |
| 2. 惰性を断ち切る | 日中 | 決まった時刻の6つの問い（11:00、13:30、15:15、17:00、19:30、21:00）と、散歩や通勤中に考える3つの問い | Apple・Google・Outlook カレンダーに取り込める `autopilot-interrupts.ics` |
| 3. 夜のまとめ | 夜 | 7つの問いと、譲れない制約 | `life-game-board.md`：アンチビジョン、ビジョン、1年のミッション、1か月のボス戦、日々のレバー、ルール |
| デイリーチェックイン | 毎日 | レバーは動いたか。新しい自分として動いたか、古い自分を守っていたか | ボード上の毎日の記録 |
| 週次の軌道修正 | 毎週日曜 | 現状を把握し、ずれを比べ、来週の変更を1つ決める | 更新された計画 |

## コマンド

どの言語でも構いません。以下は一例です。

| | 日本語 | English | 中文 | 한국어 |
| :--- | :--- | :--- | :--- | :--- |
| 開始 | `人生リセットを始める` | `start a life reset` | `开始人生重启` | `인생 리셋 시작` |
| 夜 | `夜の振り返り` | `evening` | `晚间复盘` | `저녁 정리` |
| 毎日 | `チェックイン` | `check in` | `打卡` | `체크인` |
| 毎週 | `軌道修正` | `steer` | `每周纠偏` | `궤도 수정` |

## インストール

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

記録を保存したい個人用フォルダでエージェントを開き、`人生リセットを始める` と伝えてください。

### ChatGPT・Claude.ai・Gemini などのチャットアプリ

チャットアプリでは Skill ファイルを読み込めないため、単体プロンプトを使います。

1. 使いたい言語のプロンプトを開きます：[日本語](prompts/universal-prompt-ja.md) · [English](prompts/universal-prompt-en.md) · [简体中文](prompts/universal-prompt-zh.md) · [한국어](prompts/universal-prompt-ko.md)
2. 新しい専用チャットの最初のメッセージとして貼り付け、その日はずっと同じチャットで進めます。
3. ボードとカレンダーはコードブロックで出力されます。カレンダー部分を `autopilot-interrupts.ics` として保存し、ダブルクリックで取り込んでください。

## 対応ツール

| ツール | 動作方法 |
| :--- | :--- |
| Claude Code | ネイティブ Skill（`~/.claude/skills/`） |
| Codex CLI | ネイティブ Skill（`~/.codex/skills/`） |
| `SKILL.md` を読めるその他のエージェント | `skills/one-day-reset` を各ツールの skills フォルダにコピー |
| ChatGPT、Claude.ai、Gemini など | プロンプトを貼り付けて使用。ファイルはコードブロックで出力 |

## リポジトリ構成

```text
.
├── README.md / README.zh-CN.md / README.ja.md / README.ko.md
├── skills/one-day-reset/
│   ├── SKILL.md                     # 対話ルール、ルーティング、安全対策
│   └── references/
│       ├── protocol-questions.md    # すべての問いと掘り下げのヒント
│       ├── templates.md             # ジャーナル・ボード・共有カードのテンプレート
│       └── calendar-ics.md          # .ics カレンダーの仕様
└── prompts/                         # 単体プロンプト：en / zh / ja / ko
```

## 補足

- **データは手元にだけ残ります。** ジャーナルとボードは、あなたが選んだフォルダ内の普通の Markdown ファイルです。誤ってコミットしないよう `.gitignore` で除外しています。
- **これはセラピーではありません。** 問いに向き合うのがつらくなったら、いったん止めて、信頼できる人や専門家に相談してください。危機的な兆候を感じ取った場合、Skill は自動的に中断します。
- **クレジット。** メソッドは Dan Koe（[letters.thedankoe.com](https://letters.thedankoe.com/)）によるものです。本プロジェクトは非公式の独立した実装です。
- **ライセンス：** MIT
