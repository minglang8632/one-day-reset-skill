<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a>
</p>

# One-Day Life Reset — オープンソース Agent Skill

**Dan Koe の話題のエッセイ [「How to fix your entire life in 1 day」](https://letters.thedankoe.com/) のメソッドを、忠実かつ対話的に実行できる Agent Skill です。**

多くの人は記事をブックマークして納得しただけで、翌朝には元のオートパイロットに戻ってしまいます。このスキルは、**朝の心理的掘り下げ（14問）**、**日中のオートパイロット割り込み（定時6回＋内省3問）**、**夜の統合（7問＋制約）**、**人生をビデオゲーム化する6要素ボード**、そして**サイバネティクスによる継続的な軌道修正**までを、ローカルの AI エージェント上で状態保存しながら実行できるワークフローにします。

---

## 設計の中核原則：AI に思考を外注しない

原文で Dan はこう明確に警告しています。

> *"Do not attempt to outsource this contemplation to AI. I want you to break past the limiter that is on your mind."*（この内省を AI に外注しないでください。あなた自身の頭にあるリミッターを突破してほしいのです。）

多くの「AI ライフコーチ」プロンプトはこの原則を破り、ありきたりなビジョンを代わりに書いてしまいます。**本スキルでは、AI があなたの代わりに答えを書くことを厳禁しています。** エージェントは次の4つの役割に徹します。

1. **ソクラテス式の鏡**：**1ターン1問のみ**（簡潔な返答）で問いかけ、長文アンケートに圧倒されずに深く内省できる状態を保ちます。
2. **アドラー心理学ベースの言い訳フィルター**：原文のレンズ（アイデンティティ優先・アドラーの目的論・アイデンティティ防衛）を使い、「規律が足りないだけ」のような表面的な言い訳を1回だけ鋭く問い返します。
3. **状態保持スクライブ（`reset-journal.md`）**：回答ごとに**あなた自身の生の言葉**をローカル Markdown に保存。朝・昼・夜でターミナルを閉じても、途中からそのまま再開できます。
4. **システムビルダー（`autopilot-interrupts.ics` + `life-game-board.md`）**：朝のワーク完了後に、6つの定時割り込み＋Q9の旧アイデンティティを組み込んだ3つの内省プロンプトを `.ics` カレンダーファイルとして出力。夜には**人生ゲーム化6要素ボード**を生成します。

---

## プロトコル全体構成

| フェーズ | 呼び出しコマンド | 生成物 |
| :--- | :--- | :--- |
| **Part 1：朝の心理的掘り下げ** | `1日リセットを開始` / `start one day reset` | 原文の全14問（停滞の痛み → アドラー的隠れた動機 → アンチビジョン → アイデンティティ反転 → ビジョン MVP）を `reset-journal.md` に記録 |
| **Part 2：日中の割り込み** | *（Q14後に自動生成）* / `interrupt` | `autopilot-interrupts.ics`（11:00 / 13:30 / 15:15 / 17:00 / 19:30 / 21:00 ＋ 移動中の3問）を出力。Apple / Google / Outlook カレンダー対応 |
| **Part 3：夜の統合とゲーム化** | `夜の振り返り` / `evening` | 7問＋制約（Constraints）から `life-game-board.md`（アンチビジョン、ビジョン、1年ミッション、1ヶ月ボス戦、日々のレバー、制約ルール）を生成 |
| **継続：デイリーチェックイン** | `チェックイン` / `check in` | 日々のレバーの実行確認（「言葉ではなく行動だけを信じる」）＋新アイデンティティか防衛反応かの確認 |
| **継続：週次サイバネティクス軌道修正** | `軌道修正` / `steer` | 週次フィードバックループ（目標 → 行動 → 感知 → 比較 → 反復） |

---

## 対応ツール一覧

| ツール | 対応形式 | 使い方 |
| :--- | :--- | :--- |
| **Claude Code** | ネイティブ Skill（`SKILL.md`） | `skills/one-day-reset` を `~/.claude/skills/one-day-reset` にコピー |
| **Codex CLI** | ネイティブ Skill（`SKILL.md`） | `skills/one-day-reset` を `~/.codex/skills/one-day-reset` にコピー |
| **OpenClaw / Antigravity / Cursor** | ネイティブ Skill（`SKILL.md`） | 各エージェントの skills ディレクトリに `skills/one-day-reset` をコピー |
| **ChatGPT / Claude.ai / Gemini** | コピペ用プロンプト | [`prompts/universal-prompt-ja.md`](prompts/universal-prompt-ja.md) を新規チャットに貼り付け |

*注：Web チャット型 AI はローカルファイルや `.ics` を自動保存できないため、コピペ版ではコードブロックとして出力します。*

---

## クイックスタート

### 方法 A：Claude Code / Codex CLI（ネイティブ Skill）

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code の場合
mkdir -p ~/.claude/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/one-day-reset

# Codex CLI の場合
mkdir -p ~/.codex/skills
cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/one-day-reset
```

ログを保存したいフォルダでエージェントを開き、次のように伝えてください。

```text
1日ライフリセットを始めて
```

### 方法 B：ChatGPT / Claude.ai / Gemini（セットアップ不要）

1. 使用したい言語のプロンプトを開きます：
   - [日本語](prompts/universal-prompt-ja.md) · [English](prompts/universal-prompt-en.md) · [简体中文](prompts/universal-prompt-zh.md) · [한국어](prompts/universal-prompt-ko.md)
2. 新しい専用チャットに全文を貼り付けます。
3. 案内に沿って進め、出力された `.ics` コードを `autopilot-interrupts.ics` として保存し、ダブルクリックでカレンダーにインポートします。

---

## リポジトリ構成

```text
.
├── README.md                                 # English
├── README.zh-CN.md                           # 简体中文
├── README.ja.md                              # 日本語
├── README.ko.md                              # 한국어
├── LICENSE
├── skills/
│   └── one-day-reset/
│       ├── SKILL.md                          # コア状態機械・ソクラテス式ルール・安全ガイドライン
│       └── references/
│           ├── protocol-questions.md         # 朝14問 + 日中6+3問 + 夜7+1問の完全バンク
│           ├── templates.md                  # reset-journal.md / life-game-board.md / 匿名共有カード
│           └── calendar-ics.md               # RFC 5545 準拠 .ics 生成仕様
└── prompts/
    ├── universal-prompt-en.md                # コピペ用プロンプト (English)
    ├── universal-prompt-zh.md                # コピペ用プロンプト (简体中文)
    ├── universal-prompt-ja.md                # コピペ用プロンプト (日本語)
    └── universal-prompt-ko.md                # コピペ用プロンプト (한국어)
```

---

## クレジット & ライセンス

- メソッド出典：**Dan Koe**（[letters.thedankoe.com](https://letters.thedankoe.com/)）。本プロジェクトは、公開されたプロトコルを対話型エージェントワークフローへ変換した非公式のオープンソース実装です。
- ライセンス：**MIT**
