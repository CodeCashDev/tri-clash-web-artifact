# こむぎの箱庭 ｜ Webプレイテスト

[ブラウザで庭をひらく](https://codecashdev.github.io/tri-clash-web-artifact/?v=92dec5c0a7b2)　1.1.0

木箱の中のマスコットと暮らす、縦画面の育成ゲームです。庭のこむぎをタップして、指でなでてみてください。右上の封筒を開くと、最初の贈りものが届いています。

- 「あそぶ」で白い輪の付いたボールをタップすると、キャッチボールができます。
- 図鑑のシルエットを開くと、会いたい子の好きな家具をそのまま庭に置けます。
- 家族が3匹になったら、おたよりで受け取ったピクニックセットを庭に置いて、ふたりでおやつを分けてみてください。
- 右上の「…」で昼・夕方・夜・自動の光を選べます。庭だけを眺めたいときは、庭を長押しします。

WebGL 2に対応したブラウザでご利用ください。初回はゲームデータを読み込みます。庭は遊んだブラウザに自動保存されます。TRI CLASHの記録とは別に保存します。

## 配布のしくみ

ここは検証用の共通配布先です。GitHub Pagesの公開元は **GitHub Actions** です。`main` の `playtest-build.txt` を更新すると **Publish Godot web playtest** が指定された版を検証して公開します。アプリ本体の開発プロジェクトや署名情報は含みません。

- 箱庭は `web-hakoniwa-YYYYMMDD-<ZIPのSHA-256>` というGitタグを使います。タグが指すコミットの直下には `tri-clash-web.zip` が1つだけあります。ワークフローはダイジェストを照合し、版ごとに異なるパスに展開します。
- [TRI CLASH](https://github.com/CodeCashDev/tri-clash) は従来どおりGitHub Releaseの `tri-clash-web.zip` を使います。配布用ZIPの直下に `index.html`、`index.js`、`index.wasm`、`index.pck` と音声用のJavaScriptを含めてください。

箱庭の前回の配布物は [1.0.0](https://github.com/CodeCashDev/tri-clash-web-artifact/tree/web-hakoniwa-20261228-4800e5e20e1bd17772487fa6b5e30f85315e4c9619410cb51489c1a150b3c4f5) です。1.1.0で保存した庭は1.0.0では読み込めません。

直前のTRI CLASHは [web-20261222-ed63d34](https://github.com/CodeCashDev/tri-clash-web-artifact/releases/tag/web-20261222-ed63d34) です。このリリースタグを `playtest-build.txt` に戻すと再配布できます。任意の版の一時的な再配布にはActionsでブランチ `main` と対象タグを指定します。
