# Habit × N（旧 Dragon Habit / UNCHAINED FARM）

習慣トラッカー × ファーミングRPG の Web アプリ（PWA）。タスクをこなして XP・アイテムを集め、仲間を育てて農場を発展させる。

- **公開URL:** https://unchained-farm.github.io/habit-farming/
- **リポジトリ:** https://github.com/unchained-farm/habit-farming（公開）

> **詳細・機能一覧・販売メモ・決定事項は `../my-knowledge/apps/habit-x-n.md` を参照。**
> 作業前に読み、決定事項・進捗が出たらそちらに日付つきで追記する。

## ファイル構成

```
habit-farming/
├── index.html            # アプリ本体（HTML/CSS/JS すべて1ファイル）
├── manifest.json         # PWA マニフェスト
├── service-worker.js     # PWA キャッシュ（Cache First）
├── icon-192.png / icon-512.png  # アプリアイコン
├── bg_{meadow,village,forest,waterfall}.jpg        # 背景（通常）
├── bg_{meadow,village,forest,waterfall}_decay.jpg  # 背景（荒廃モード）
├── cloud_01〜03.png      # 天候演出: 雲
├── rain_overlay.png / snow_overlay.png  # 天候演出: 雨・雪
├── fish_splash.png       # 滝ステージの魚跳ね
├── bgm1.mp3 〜 bgm5.mp3  # BGM
├── serve.ps1 / serve.bat # ローカル開発用静的サーバー
└── .claude/launch.json   # Claude Code プレビューサーバー設定
```

## 開発ルール

1. **修正完了後は毎回自動で以下を実行すること（確認不要）:**
   ```
   git add .
   git commit -m "..."
   git push origin main
   ```
2. **モバイル表示を必ず確認すること。**
   - ブレークポイント: `max-width: 860px`
   - シーン高さ: デスクトップ300px / モバイル160px
   - フォント・ボタンサイズ・吹き出し位置などがスマホで見切れたり崩れたりしないか確認する
3. **このリポジトリは公開。** 価格・売上・販売戦略・秘密キー（APIキー等）は書かない／コミットしない。
   ライセンス関連でコードに入れてよいのは Gumroad の商品IDだけ。

## キャッシュ更新運用

「キャッシュをあげて」と言われたら、`service-worker.js` の `CACHE_NAME` を
日付+連番で更新して push する。例: `uf-cache-2026040401`
