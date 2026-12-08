<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a>
</p>

# 1日で人生をリセットする

**Dan Koe の内省のワークを、日々の暮らしについての短い会話にしたオープンソースの Agent Skill です。質問を終えたらまず要点を振り返り、そのうえで実践的な人生ゲームボードの作成と観察用リマインダーの設定を行うか尋ねます。同意後にボードを生成し、対応環境ではエージェントの予約機能で通知を作成します。**

## 会話の進め方

- **話してくれたことから始めます。** すでに出た具体的な出来事を、次の会話につなぎます。
- **質問数に上限があります。** 8つの話題から聞くことを選び、掘り下げは最大10問。途中でも終えられます。
- **あなたの言葉を残します。** ボードには実際の言葉を記録し、まだ決まっていないことは未定にします。

## 会話を始めたあとの流れ

| ステップ | 目安 | 内容 | 成果物 |
| :--- | :--- | :--- | :--- |
| 1. 会話と提案 | 8問ほど、最大10問 | 身近な場面から次の一歩まで話し、要約のあとに参照できる履歴やこの会話をもとに率直な提案を2〜3点添え、ボードと通知の要否を確認 | 要約＋率直な提案＋確認 |
| 2. 人生ゲームボード | 同意後に生成 | あなたの言葉で整えた、日々の指針になる6項目ボード（対応環境では対話型 HTML とローカル Markdown） | `my-life-film.html` + `life-game-board.md` + `reset-journal.md` |
| 3. 観察用リマインダー | 同意後に設定（基本は翌日） | 予約機能が使える場合は11:00、14:30、18:00、21:00に通知。希望により30晩のチェックインも追加 | アプリの予約タスク |
| 4. 継続 | 毎日・毎週 | 毎日の短い `チェックイン` と日曜の `軌道修正`（実際の行動だけを見て来週1つ調整） | ボード上の記録 |

## 対話型 HTML ボード（`my-life-film.html`）

外部依存ゼロ、ブラウザだけで完全ローカル動作：

- 再生／一時停止（スペースキー）／シーン移動／リプレイ
- **2つの火曜日スライダー**（何も変えない5年後 vs 望む3年後）
- **1.2秒長押しで古いラベルを破る演出**
- **生きたゲームボード**（`localStorage` 保存のチェックリスト、スクショ用の**プライバシーぼかし切替**）

## コマンド

| | 日本語 | English | 中文 | 한국어 |
| :--- | :--- | :--- | :--- | :--- |
| 開始 | `人生リセットを始める` | `start a life reset` | `开始人生重启` | `인생 리셋 시작` |
| 毎日 | `チェックイン` | `check in` | `打卡` | `체크인` |
| 毎週 | `軌道修正` | `steer` | `每周纠偏` | `궤도 수정` |

## クイックスタート

### 方法1：インストール不要 — チャットアプリに貼り付けてすぐ始める（ChatGPT・Claude.ai・Gemini・豆包など）

1. 言語別の単体プロンプトを開きます：[日本語](prompts/universal-prompt-ja.md) · [English](prompts/universal-prompt-en.md) · [简体中文](prompts/universal-prompt-zh.md) · [한국어](prompts/universal-prompt-ko.md)
2. 新しいチャットの最初のメッセージとしてプロンプトを貼り付けて送れば、すぐに会話が始まります。

### 方法2：1行で Skill をインストール（Claude Code・Codex・Cursor・Antigravity など）

```bash
npx skills add minglang8632/one-day-reset-skill
```

インストール後、個人フォルダでエージェントを開き、`人生リセットを始める` と伝えてください。

<details>
<summary>手動インストール（Node.js を使わない場合）</summary>

```bash
git clone https://github.com/minglang8632/one-day-reset-skill.git

# Claude Code
mkdir -p ~/.claude/skills && cp -r one-day-reset-skill/skills/one-day-reset ~/.claude/skills/

# Codex CLI
mkdir -p ~/.codex/skills && cp -r one-day-reset-skill/skills/one-day-reset ~/.codex/skills/
```

</details>

## 補足

- **ローカルファイル。** Skill が作るログ・ボード・HTML は現在の作業フォルダーに保存し、`.gitignore` で除外します。単体プロンプトの会話履歴は利用先の設定に従います。ぼかしは表示だけにかかり、元の言葉は HTML に残ります。
- **セラピーではありません：** つらくなったら中断し、信頼できる人や専門家に相談してください。危機的な兆候があれば自動的に止まります。
- **クレジット：** Dan Koe（[letters.thedankoe.com](https://letters.thedankoe.com/p/how-to-fix-your-entire-life-in-1)）のメソッドに基づく非公式実装。**ライセンス：** MIT。
