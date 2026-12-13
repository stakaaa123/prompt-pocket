PixAI Manager v1.0
PC: index.html を Edge で開き、設定から Extractor の data/catalog.json を選択。
カバー画像: 設定から data/images フォルダを接続（ブラウザを閉じると再接続が必要）。
スマホ: 新規 GitHub Pages リポジトリに index.html, app.js, manifest.json, sw.js のみ配置。
個人の catalog.json や画像は絶対に公開リポジトリに入れない。スマホで JSON を取り込む。
生成画像は PixAI URL を利用。カバーURL補完は別途 Extractor 更新が必要。
生成画面リンクは通常の公式画面のみ。設定自動転送は未実装。
端末内 IndexedDB 保存。ブラウザデータ消去時は再取り込み。PC/スマホ自動同期なし。

 v1.1: 404/410取得不可データを非表示、設定に件数表示。元JSON保持。
