# AI開発マップ（2026-12-18 / ラウンド game-maintenance-20261218-01）

> 中央受付 gusk2020/ai-work-bridge の Issue #11 による読み取り点検の結果。**このファイルだけが追加物**で、ゲームコード・設定・セーブ・公開版は変更していない。
> 事実＝実際に確認した内容、疑い／提案＝未検証の推測として区別する。トークン削減などの効果は**実測していないため断定しない**。

## 次のAIが最初に読む最小情報
- 既定ブランチ `main` @ `b0f47f2` は **README と .gitignore のみ**（「main holds only this initial structure」）。実体は開発ブランチと Draft PR にある。
- **最新の開発は PR #18**（dev/stage6.1, head `c7b0ce6`, Draft, Stage 6.1 コード整理・挙動変更なし）。積み上げ構造: #1(dev/stage1.5) → … → #13(dev/stage4.0) → #14(audit4.0) → #15(dev/stage5.0, Stage 5.1+5.2+6) → #18。#8 は小修正（fix/temp-axis-left-hot）。#19 は中央受付の試験PR。
- 遊べる公開ビルドは別repo omega-codon-play の main（Stage 6.1）。

## 所在と参照優先順
1. `README.md`（main）→ 最新ブランチ `dev/stage6.1` の README・REPORT 類（PR #1 に「REPORT・事前登録・独立監査用」とある）
2. 検証用テストは `test-stage3/3_1/4/4_1/5` の各ワークフロー（開発ブランチ側）。
3. ブランチ名の `dev/*` は削除・force-push 禁止（Draft PR 連鎖が壊れる）。

## 保護すべきもの
- 全 dev/* ブランチと Draft PR #1〜#18（未マージの研究記録）。mainにマージされていないことを前提に、AIは**mainだけを見て「空」と誤認しない**。

## リスク・推奨
- 事実: 未マージのDraftが17件、積み上げ式。提案: ユーザー判断で「どこまでをmainへ取り込むか」を決める別ラウンド。マージは本ラウンドでは未実施。
- ワークフローがdev側のみで、main への push に自動処理は無い。

## 計測の可否
- 実験結果は各ブランチのREPORT等に依存。本点検では**開いていない**（未確認）。

## 中央受付への参照
- 受付: https://github.com/gusk2020/ai-work-bridge （`docs/ROUTING-AND-SAFETY.md`、`docs/EXECUTION-METRICS.md`）
- 作業は ChatGPT での明示GO → 受付Issue → `ai-bridge-go` ラベル1回 → Claude 1回実行 → 最終コメント1件、の一往復。マージ・公開・削除・課金は個別承認が必要。

## 計測
- 本点検での使用量・トークン・費用は取得手段がなく**不明**（0ではない）。所要時間は受付Issueの最終コメントを参照。
