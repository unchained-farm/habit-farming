# Habit × N（旧 Dragon Habit）

アプリの詳細・機能・販売メモ・決定事項は `../my-knowledge/apps/habit-x-n.md` を参照。

## ルール

- 修正が終わったら確認なしで commit → `git push origin main` まで行う。`git add .` は使わず、今回の作業で変更したファイルだけを `git add <ファイル>` する。
- モバイル表示を必ず確認する（ブレークポイント `max-width: 860px`）。見切れや崩れがないこと。
- 「キャッシュをあげて」と言われたら、`service-worker.js` の `CACHE_NAME` を日付+連番（例: `uf-cache-2026040401`）に更新して push する。
- commit メッセージの先頭に作業したAIの名前を付ける（`[ClaudeCode]` / `[Muse]` など）。
- 公開リポジトリなので、価格・販売戦略・秘密キーは書かない。
