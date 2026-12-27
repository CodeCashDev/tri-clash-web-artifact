# こむぎの箱庭 ｜ Webプレイテスト

[ブラウザで庭をひらく](https://codecashdev.github.io/tri-clash-web-artifact/)

木箱の中のマスコットと暮らす、縦画面の育成ゲームです。庭の子をタップして、お世話してみてください。右上の「…」から遊び方を見たり、音を切り替えたりできます。

WebGL 2に対応したブラウザでご利用ください。初回はゲームデータを読み込みます。庭は遊んだブラウザに自動保存されます。TRI CLASHの記録とは別に保存します。

## 配布のしくみ

ここは検証用の共通配布先です。GitHub Pagesの公開元は **GitHub Actions** です。`main` の `playtest-build.txt` を更新すると **Publish Godot web playtest** が指定された版を検証して公開します。アプリ本体の開発プロジェクトや署名情報は含みません。

- 箱庭は `web-hakoniwa-YYYYMMDD-<ZIPのSHA-256>` というGitタグを使います。タグが指すコミットの直下には `tri-clash-web.zip` が1つだけあります。ワークフローはダイジェストを照合し、版ごとに異なるパスに展開します。
- [TRI CLASH](https://github.com/CodeCashDev/tri-clash) は従来どおりGitHub Releaseの `tri-clash-web.zip` を使います。配布用ZIPの直下に `index.html`、`index.js`、`index.wasm`、`index.pck` と音声用のJavaScriptを含めてください。

直前のTRI CLASHは [web-20261222-ed63d34](https://github.com/CodeCashDev/tri-clash-web-artifact/releases/tag/web-20261222-ed63d34) です。このリリースタグを `playtest-build.txt` に戻すと再配布できます。任意の版の一時的な再配布にはActionsでブランチ `main` と対象タグを指定します。
