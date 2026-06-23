# CLAUDE.md

このファイルは Claude Code がこのプロジェクトで作業する際の指針です。

## プロジェクト概要

Claude Code のセッションログ（`.jsonl`）をブラウザで表示する、**単一ファイル**のビューア。ビルド・依存ライブラリ・テストツールは無く、`index.html` をブラウザで直接開いて使う。**UI は日本語**。

## アーキテクチャ

すべて `index.html` の 1 ファイルに収まっている：
- `<style>` … 全 CSS（配色は `:root` の CSS 変数）
- `<body>` … ヘッダー、アップロード領域、`使い方` モーダル（`#guide-overlay`）
- `<script>` … パース・描画ロジック

### 主要な関数
- `parseAndRender(text, filename)` — JSONL を行ごとに `JSON.parse`、メタ情報抽出 → `renderSessionInfo` と `renderConversation` を呼ぶ
- `entryKind(entry)` — エントリの種別を判定（下記「データ仕様」が肝）
- `renderConversation(entries)` — **2 パス構成**。Pass 1 で同一 `message.id` のアシスタント分割行を結合し描画リストを構築、Pass 2 で種別ごとに描画
- 描画系：`renderAssistantMsg` / `renderUserMsg` / `renderToolResultRow` / `renderMetaRow` / `renderCommandRow` / `renderCommandOutput` / `renderCompactSummary` / `renderSystemRow`
- `renderContentBlock(block, container)` — text / thinking / tool_use / tool_result の各ブロックを描画
- `renderMarkdown(text)` — 軽量 Markdown → HTML（`escHtml` でエスケープ後に変換）
- `renderSessionInfo(...)` — 上部バー。トークン合計とコストを算出
- コスト系：`PRICING` / `modelFamily(model)` / `messageCost(usage, model)`
- `doSearch(query)` / `toggleTools` / `toggleSystem` / `openGuide` / `closeGuide`

## 重要なデータ仕様（落とし穴）

実データ（`1cce8bd9-…jsonl`）で確認済み。これらを壊さないこと：

1. **アシスタントのエントリには最上位 `type` が無い** — `message.role === "assistant"` で判定する。`entry.type === "assistant"` で判定すると一切マッチしない。
2. **1 応答が複数行に分割される** — 同じ `message.id` を持つ複数行に、思考／本文／ツール使用が**それぞれ別行**で記録される。`renderConversation` の Pass 1 で内容を**結合**しないと、本文（text）が欠落する。
3. **使用量（usage）は重複排除が必須** — 分割された各行が**同一の `usage` を繰り返す**。コスト・トークン集計は `message.id` 単位で 1 回だけ数える（`renderSessionInfo` 内の `byMsgId` Map）。
4. **`type:"user"` のエントリは実体が異なる場合がある** — `entryKind` で次を判別：`isCompactSummary`（自動継続要約）／ツール結果（content に `tool_result`）／`isMeta`（コマンド補足ノイズ）／スラッシュコマンド（`<command-name>` / `<local-command-stdout>`）／通常のユーザー発言。
5. スラッシュコマンドの出力には ANSI エスケープ（`[..m`）が含まれる → `stripAnsi` で除去する。

## コスト計算ルール

- 価格は **100 万トークンあたり**（`PRICING`：opus 5/25、sonnet 3/15、haiku 1/5、fable・mythos 10/50）。
- キャッシュ係数：**読込 ×0.1、作成 ×1.25**（標準の Anthropic 課金準拠）。
- モデル名 → ファミリは `modelFamily` が部分一致で判定（例：`claude-sonnet-4-6` → `sonnet`）。

## 作業時の注意

- **テスト／ビルドの仕組みは無い。** 動作確認は `index.html` をブラウザで開き、サンプル `.jsonl` を読み込んで目視する。
- **この環境には Node も本物の Python も無い**（いずれも Microsoft Store のスタブのみ）。データ仕様の検証は `awk` / `grep`（Bash ツール）で行う。
- UI 文言は**日本語**を維持する。会話ログの中身（データ）は翻訳しない。
- 描画・コスト周りを編集する際は、上記「分割行の結合」と「`message.id` 単位の重複排除」を必ず保つこと。
- 変更後はサンプルセッションの合計コスト（約 **$1.4757**：opus $0.4834 / sonnet $0.9923）が変わらないことを確認するとリグレッション検知に有効。
