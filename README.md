# Claude Opus 4.8 完全ガイド

> Anthropic が **2026年5月28日** にリリースした最新フラッグシップモデル **Claude Opus 4.8** の要点を、公式情報・主要メディア・X（旧Twitter）の一次情報から整理した日本語まとめです。
>
> **最終更新:** 2026-05-29 ／ **対象:** Claude Opus 4.8（API名 `claude-opus-4-8`）

---

## ⚠️ この資料の読み方（確度について）

新しいモデルの情報は短時間で更新されるため、本資料では出典の強さを区別しています。

- **［確定］** … 公式サイト・公式アカウント・複数メディアで一致
- **［報道］** … 主要メディア報道ベース（公式の数値裏取りは部分的）
- **［X由来・未確認］** … X上の集計・個人投稿のみ。鵜呑みにしないこと

数値を引用する際は必ずこのタグを確認してください。

---

## TL;DR（3行）

- Opus 4.7 のわずか **41日後** に登場。**価格据え置き**で「判断力・正直さ・長時間の自律作業」を強化。［確定］
- 目玉は **Fast Mode（2.5倍速）**、**Dynamic Workflows（Claude Code で数百サブエージェント並列）**、**Effort（努力度）制御** の3本。［確定］
- 発表当日に **GitHub Copilot / Cursor / Lovable / Bubble / Higgsfield** などが続々対応。エコシステム全体が即日追従。［確定］

---

## 目次

1. [Claude Opus 4.8 とは](#1-claude-opus-48-とは)
2. [何が進化したのか（3本柱）](#2-何が進化したのか3本柱)
3. [ベンチマーク](#3-ベンチマーク)
4. [価格と Effort（努力度）](#4-価格と-effort努力度)
5. [新機能① Fast Mode](#5-新機能-fast-mode)
6. [新機能② Dynamic Workflows（Claude Code）](#6-新機能-dynamic-workflowsclaude-code)
7. [新機能③ Effort 制御 & API 変更](#7-新機能-effort-制御--api-変更)
8. [エコシステム連携まとめ](#8-エコシステム連携まとめ)
9. [開発者向け：使い始め方](#9-開発者向け使い始め方)
10. [出典](#10-出典)
11. [未確認・注意事項](#11-未確認注意事項)

---

## 1. Claude Opus 4.8 とは

| 項目 | 内容 | 確度 |
|---|---|---|
| 発表日 | 2026年5月28日 | ［確定］ |
| API モデル名 | `claude-opus-4-8` | ［確定］ |
| 位置づけ | Anthropic の最上位（フラッグシップ）モデル。Opus 4.7 の後継 | ［確定］ |
| リリース間隔 | Opus 4.7 のわずか **41日後**（通常より速い更新サイクル） | ［報道：TechCrunch］ |
| 価格 | Opus 4.7 から **据え置き** | ［確定］ |
| 提供範囲 | Web / Claude Platform（API）/ 主要クラウド（Amazon Bedrock・Google Vertex AI・Microsoft Foundry）で **即日・全プラン** 提供 | ［確定］ |

Anthropic は Opus 4.8 を「**より鋭い判断力、自分の進捗に対するより高い正直さ、そして前モデルより長く自律的に作業できる能力**」を備えたモデルと説明しています。［確定］

---

## 2. 何が進化したのか（3本柱）

### ① 判断力（Sharper Judgement）
エージェント的タスクでの判断が改善。複雑な問題解決や大規模コードベースのナビゲーションで前モデルより明確に向上。

### ② 正直さ（Honesty）
- 自分の作業の不確実性を**自分から申告**し、根拠のない主張をしにくくなった。［確定］
- **コードの欠陥を見逃したまま放置する確率が約 4 分の 1（＝約4倍の改善）**。［確定：公式＋報道で一致］
- 投資運用の Bridgewater Associates は「分析の入力・出力の問題を**先回りで指摘**する点が他モデルと違う」と評価。［報道：TechCrunch］

### ③ 自律性（Longer Independent Work）
- 「経験豊富なエンジニアのように」リポジトリ内で長時間セッションを維持し、機能実装やバグ修正を**少ない確認で任せられる**。［確定：公式X］
- Claude Code と組み合わせると、数十万行規模のコードベース移行を「着手からマージまで」既存テストを基準に遂行できる。［報道：TechCrunch］

---

## 3. ベンチマーク

| 指標 | Opus 4.7 | Opus 4.8 | 測るもの | 確度 |
|---|---|---|---|---|
| SWE-bench Pro | 64.3% | **69.2%** | エージェント的コーディング | ［確定：公式X＋報道で一致］ |
| Online-Mind2Web | — | **84%** | ブラウザ/コンピュータ操作エージェント | ［確定：公式＋X］ |
| 学際的推論（ツール併用） | 54.7% | **57.9%** | ツールを使った横断推論 | ［報道］ |
| ナレッジワーク指標 | 1753 | **1890** | 知的労働タスクの総合スコア | ［報道］ |
| Legal Agent Benchmark | — | all-pass 基準で**初の10%超** | 法務エージェント | ［確定：公式（単独）］ |
| Terminal-Bench 2.1 | — | 74.6% | ターミナル操作 | ［X由来・未確認］ |

> 全体として **エージェント系ベンチで GPT-5.5 を上回った**との報告。ただし表中「報道」「X由来」の数値は公式の一次裏取りが部分的なため、引用時は注意。

---

## 4. 価格と Effort（努力度）

### 料金（per 100万トークン）

| モード | 入力 | 出力 | 備考 | 確度 |
|---|---|---|---|---|
| 通常 | **$5** | **$25** | Opus 4.7 から据え置き | ［確定］ |
| Fast Mode | $10 | $50 | 「2.5倍速・従来世代比3倍安」。実額は公式記事の記載ベース | ［公式記事／一部要確認］ |

### Effort（努力度）制御
- **claude.ai に Effort メニュー** が追加され、応答にかける「努力度」をユーザーが選べる（品質と速度のトレードオフ）。［確定：公式］
- Opus 4.8 は **デフォルトで high effort**。通常タスクなら 4.7 と同等のトークン消費で高精度。［確定：公式X］
- 長時間の非同期作業では **xhigh** が推奨。さらに **`ultracode` 設定**（Effort メニュー経由）で xhigh ＋ Dynamic Workflows 自動判断が有効になる。［確定：公式］

---

## 5. 新機能① Fast Mode

**Opus 4.8 の知能そのままに、出力トークン速度を 2.5 倍にした高速構成。**

| 項目 | 内容 |
|---|---|
| 速度 | 出力トークン速度 **2.5倍** ［確定］ |
| コスト | 従来世代の Fast Mode より **3倍安** ［確定：公式＋X］ |
| 対象モデル | Opus 4.8 ［確定］ |
| Claude Code での使い方 | **`/fast` コマンド**でトグル（追加利用枠を有効にした開発者向け、リサーチプレビュー） ［確定：公式X］ |
| API / Platform | アカウントマネージャーに連絡、または **waitlist** から申し込み ［確定］ |

> ⚠️ 公式 `claude.com/fast-mode` ページは本文に一部 **Opus 4.6 への言及が混在**しており、正式提供形態（一般提供 か waitlist か）の記述が出典間で揺れています。詳細は[未確認・注意事項](#11-未確認注意事項)を参照。

---

## 6. 新機能② Dynamic Workflows（Claude Code）

**Claude Code が、1セッション内で数十〜数百のサブエージェントを並列起動し、通常なら数週間かかる大規模タスクを数日で片づける機能（リサーチプレビュー）。**

### 何ができるか
- サービス全体にまたがるバグハント
- 数百〜数千ファイル規模の移行（フレームワーク乗り換え、API 廃止対応、言語ポート）
- 多角的なストレステストが必要な計画のレビュー
- レガシー/複雑なコードベースの監査・デッドコード検出

### 仕組み
1. プロンプトに応じて Claude が**オーケストレーションスクリプトを動的に生成**
2. タスクを分割し、複数サブエージェントへ**並列分配**
3. **自己検証** … あるエージェントが独立した角度から解き、別エージェントがそれを反証。**答えが収束するまで反復**
4. **進捗の永続化** … 作業は自動保存され、中断しても**再開（resume）**でき、最初からやり直さない
5. **実行前に確認** … 通常セッションより大幅にトークンを消費するため、プレビュー＋ユーザー確認を経て開始

### 使い方
- 直接指示：「**workflow を作って**」と頼む
- または **`ultracode` 設定**（Effort メニュー）を有効にし、Claude に適用判断を委ねる（auto モード推奨）

### 提供範囲
| 区分 | 内容 |
|---|---|
| サーフェス | Claude Code（CLI / Desktop / VS Code 拡張）、Claude API、Amazon Bedrock、Google Vertex AI、Microsoft Foundry |
| プラン | **Max / Team / Enterprise**（Enterprise は既定で無効、管理者が設定で有効化） |

### 実績として語られた例
- **Bun の書き換え**：Zig から Rust への **75万行**ポートを、既存テストスイート **99.8% パス**で **11日**で完了。［公式記事］
- Klarna（シニアエンジニアリングマネージャー Alessio Vallero 氏）：「大規模コードベースの**発見・レビュー**作業で特に有効。静的解析が見逃すデッドコードや整理機会を洗い出せた」。［公式記事］

---

## 7. 新機能③ Effort 制御 & API 変更

- **Effort（努力度）制御**：[第4章](#4-価格と-effort努力度)参照。claude.ai でユーザーが努力度を選択可能に。［確定］
- **System Entries（Messages API）**：Messages API が **messages 配列内に system エントリ**を受け付けるように。長時間セッションの**途中で指示を更新**できる。［確定：公式＋X］
- `claude-api` スキルにモデル移行コマンドが用意されている（4.7 → 4.8 などの乗り換え用）。［X由来：公式X言及］

---

## 8. エコシステム連携まとめ

発表（2026-05-28）当日から、開発・クリエイティブツール各社が Opus 4.8 への対応を相次いで発表しました。

| サービス | 対応内容 | 種別 | 確度 |
|---|---|---|---|
| **GitHub Copilot** | Opus 4.8 が **一般提供（GA）**。Pro+/Business/Enterprise 対象 | コーディング | ［確定：公式changelog］ |
| **Cursor** | Opus 4.8 を統合。CursorBench で効率向上・難タスクでの持続性向上 | コーディング | ［確定：公式X］ |
| **Lovable** | Opus 4.8 をサポート。発表から **約1時間**で対応 | AppビルダーAI | ［確定：公式X］ |
| **Bubble** | Bubble AI のアプリ生成が Opus 4.8 を**標準採用** | ノーコード | ［確定：公式X］ |
| **Higgsfield** | Higgsfield MCP 経由で、Claude が任意の動画を分析・再構成し、同一チャットで生成ツールを実行 | 動画生成 | ［確定：公式X］ |
| 主要クラウド | Amazon Bedrock / Google Vertex AI / Microsoft Foundry で提供 | 基盤 | ［確定］ |

### GitHub Copilot（詳細）
- **ステータス**：一般提供（GA）、2026-05-28。ロールアウトは段階的。
- **対象プラン**：Copilot Pro+ / Business / Enterprise。
- **対応面**：VS Code（chat / ask / edit / agent の全モード）、Visual Studio、Copilot CLI、Copilot クラウドエージェント、Copilot アプリ、github.com、GitHub Mobile（iOS/Android）、JetBrains、Xcode、Eclipse。
- **課金**：**2026年6月1日**の従量課金（Usage Based Billing）開始までは **15倍のプレミアムリクエスト乗数**。
- **組織設定**：Business / Enterprise は管理者が Copilot 設定で Opus 4.8 ポリシーを有効化する必要あり。

### Cursor（補足）
Cursor は同日に自社モデル **Composer 2.5** も発表し、SWE-Bench Multilingual で 79.8% を記録したとの集計あり（モデル競争が加速）。※この数値は［X由来・未確認］。

### Higgsfield（補足）
動画の構造・ショット・ペーシングを Claude が理解し、Higgsfield の生成ツールを**同じチャット内**で呼び出せる MCP 連携。38秒のデモ動画付きで告知。コーディング以外の領域でも Opus 4.8 連携が広がっている好例。

---

## 9. 開発者向け：使い始め方

```text
# API で使う
モデル名: claude-opus-4-8
料金: 入力 $5 / 出力 $25（per 100万トークン）

# Claude Code
/fast            … Fast Mode をトグル（リサーチプレビュー）
"workflow を作って" … Dynamic Workflows を起動（実行前に確認あり）
ultracode 設定    … xhigh effort ＋ workflow 自動判断（Max/Team/Enterprise）

# Effort（努力度）
デフォルト high。長時間の非同期作業は xhigh 推奨。
```

> Dynamic Workflows と Fast Mode はいずれも **リサーチプレビュー**段階。トークン消費が大きいため、本番運用前にコストを見積もること。

---

## 10. 出典

### 公式
- [Anthropic 公式発表：Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8)
- [Claude Opus 4.8 製品ページ](https://www.anthropic.com/claude/opus)
- [Fast Mode（claude.com）](https://claude.com/fast-mode)
- [Dynamic Workflows in Claude Code（claude.com blog）](https://claude.com/blog/introducing-dynamic-workflows-in-claude-code)
- [GitHub Changelog：Claude Opus 4.8 is generally available for GitHub Copilot](https://github.blog/changelog/2026-05-28-claude-opus-4-8-is-generally-available-for-github-copilot/)

### 公式アカウント（X）
- [@claudeai：Opus 4.8 発表](https://x.com/claudeai/status/2060042702150930686)
- [@ClaudeDevs：技術詳細スレッド（SWE-bench Pro 69.2% ほか）](https://x.com/ClaudeDevs/status/2060043208277811437)
- [@ClaudeDevs：Dynamic Workflows](https://x.com/ClaudeDevs/status/2060044853279617150)

### 連携各社（X）
- [@cursor_ai：Cursor が Opus 4.8 を統合](https://x.com/cursor_ai/status/2060044920237469872)
- [@github：Copilot に Opus 4.8 をロールアウト](https://x.com/github/status/2060050235754242178)
- [@Lovable：約1時間で Opus 4.8 対応](https://x.com/Lovable/status/2060044304140386550)
- [@bubble：Bubble AI が Opus 4.8 を標準採用](https://x.com/bubble/status/2060092323501945314)
- [@higgsfield_ai：Higgsfield MCP × Claude 動画分析](https://x.com/higgsfield_ai/status/2060061917754929568)

### 主要メディア
- [TechCrunch：Anthropic releases Opus 4.8 with new 'dynamic workflow' tool](https://techcrunch.com/2026/05/28/anthropic-releases-opus-4-8-with-new-dynamic-workflow-tool/)
- [9to5Mac：Anthropic upgrades Claude with new Opus 4.8 model](https://9to5mac.com/2026/05/28/anthropic-upgrades-claude-with-new-opus-4-8-model-heres-whats-new/)
- [MacRumors：Anthropic Launches Claude Opus 4.8 With Gains in Coding and Honesty](https://www.macrumors.com/2026/05/28/anthropic-claude-opus-4-8/)
- [Axios：Anthropic releases new model, Opus 4.8](https://www.axios.com/2026/05/28/anthropic-opus-release-mythos)

### 日本語コミュニティ（X・参考）
- [@oikon48 の関連投稿](https://x.com/oikon48/status/2060050619348697115)
- [@ClaudeCodeLog の関連投稿](https://x.com/ClaudeCodeLog/status/2060060912615121360)

---

## 11. 未確認・注意事項

- **Fast Mode の正式提供形態**：公式 `claude.com/fast-mode` ページに **Opus 4.6 への言及が混在**し、「一般提供」か「waitlist 限定」かの記述が出典間で揺れている。現時点の確実な事実は「Claude Code では `/fast` で利用可・リサーチプレビュー」「API/Platform は waitlist またはアカウントマネージャー経由」まで。
- **Fast Mode の実額（$10 / $50）**：公式記事からの抽出値。Anthropic の料金ページで最新の確認を推奨。
- **［報道］【X由来】タグの数値**（学際的推論 57.9% / ナレッジワーク 1890 / Terminal-Bench 2.1 74.6% / 自己エラー検出 19.7%→3.7% / Composer 2.5 79.8% など）は一次裏取りが部分的。引用時は出典に直接当たること。
- 本資料は **2026-05-29 時点**のスナップショット。モデル仕様・価格・提供範囲は更新される可能性が高い。

---

<sub>本資料は公開情報（Anthropic 公式・主要メディア・各社公式 X アカウント）をもとに作成した非公式まとめです。正確性には努めていますが、最終的な判断は一次情報をご確認ください。</sub>
