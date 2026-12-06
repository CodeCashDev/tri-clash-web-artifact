# TRI CLASH Webプレイテスト

[ブラウザで遊ぶ](https://codecashdev.github.io/tri-clash-web-artifact/)

[戦闘プレビューを遊ぶ](https://codecashdev.github.io/tri-clash-web-artifact/battle-preview/)

Godotで作った縦画面のカードバトルです。WebGL 2.0に対応したブラウザで遊べます。初回はゲームデータの読み込みに時間がかかります。デッキ・所持カード・設定はプレイしたブラウザに保存されます。

## Pagesの初回設定

[Settings → Pages](https://github.com/CodeCashDev/tri-clash-web-artifact/settings/pages) で **Build and deployment → Source → GitHub Actions** を選びます。公開ワークフローは `main` から実行します。

## 配布版の更新

1. [ゲーム本体](https://github.com/CodeCashDev/tri-clash)のGodotプロジェクトから、`Web` プリセットで新規フォルダに `index.html` としてリリースを書き出します。
2. 書き出されたファイル一式を `tri-clash-web.zip` にまとめます。展開先の直下に `index.html`、`index.js`、`index.wasm`、`index.pck` と音声用のJavaScriptが来るようにします。
3. このリポジトリで `web-` から始まる新しいタグのリリースを作り、ZIPを添付して公開します。
4. `playtest-build.txt` に公開するリリースタグを1行で記入し、`main` に反映します。

GitHub Actionsが指定したリリースのZIPを展開し、同じURLへ配布します。既存のリリースを再配布する場合は、Actionsの **Publish TRI CLASH web playtest** でブランチ `main` とタグを指定します。

戦闘プレビューを更新するときは、ゲーム本体の戦闘ブランチをWeb書き出しし、同じ形式でリリースを作ります。`battle-preview-build.txt` にそのタグを記入すると `/battle-preview/` に配信されます。通常版と戦闘プレビューでは、ブラウザに保存するデータを別々に扱います。

ローカルの配布用ZIPは `build/tri-clash-web.zip` に置きます。
