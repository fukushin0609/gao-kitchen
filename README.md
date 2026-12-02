# ガオちゃんキッチン

GitHub Pages に公開して Android/iOS で使える PWA 版です。

1. ZIPを解凍する。
2. https://github.com/new で Public リポジトリ `gao-kitchen` を作成する。
3. 解凍した中身（index.html, app.css, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, ライセンス2個、README.md、.nojekyll）をリポジトリ直下へアップロードし Commit changes。
4. Settings → Pages → Source: Deploy from a branch → main / (root) → Save。
5. Pagesに表示される公開URLをChromeで開く。アプリ内のインストールボタン、またはChromeメニューからインストールする。

初回アクセス後はサービスワーカーが主要ファイルを保存します。Google Fonts はネット接続がなければ端末フォントに置き換わります。データは端末のブラウザ保存領域に保存されます。ブラウザデータ削除・端末変更では消えることがあります。写真は容量節約のため圧縮します。MKTはアプリ内ポイントであり、暗号資産ではありません。基本レシピ以外は元のHTMLの自動生成テンプレートで、食材や手順の正確性は保証されません。

更新時は sw.js の CACHE 名のバージョンを上げてください。
