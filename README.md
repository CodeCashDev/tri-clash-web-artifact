# こむぎの箱庭 ｜ Webプレイテスト

[ブラウザで庭をひらく](https://codecashdev.github.io/tri-clash-web-artifact/?v=d7810b615557)　1.2.0

木箱の中のマスコットと暮らす、縦画面の育成ゲームです。庭のこむぎを指やマウスでつかんで、ブランコやベンチに降ろしてみてください。右上の封筒を開くと、最初の贈りものが届いています。

- 庭の子やお客さまは緑のチェックが出た場所で離してください。短くタップすると、お世話やあいさつができます。
- 移動を取り消すには、庭の外で離すか、2本目の指を添えます。PCではEscキーでも取り消せます。
- 家具や植物もつかんで動かせます。拡大中は少し長押ししてください。直後は「元に戻す」、後からは「模様替え」で取り消せます。
- 「あそぶ」で白い輪の付いたボールをタップすると、キャッチボールができます。
- 図鑑のシルエットを開くと、会いたい子の好きな家具をそのまま庭に置けます。
- 家族が3匹になったら、おたよりで受け取ったピクニックセットを庭に置いて、ふたりでおやつを分けてみてください。
- 右上の「…」で昼・夕方・夜・自動の光を選べます。庭だけを眺めたいときは、空き地を長押しします。

WebGL 2に対応したブラウザでご利用ください。初回はゲームデータを読み込みます。庭は遊んだブラウザに自動保存されます。TRI CLASHの記録とは別に保存します。

## 配布のしくみ

ここは検証用の共通配布先です。GitHub Pagesの公開元は **GitHub Actions** です。`main` の `playtest-build.txt` を更新すると **Publish Godot web playtest** が指定された版を検証して公開します。アプリ本体の開発プロジェクトや署名情報は含みません。

- 箱庭は `web-hakoniwa-YYYYMMDD-<ZIPのSHA-256>` というGitタグを使います。タグが指すコミットの直下には `tri-clash-web.zip` が1つだけあります。ワークフローはダイジェストを照合し、版ごとに異なるパスに展開します。
- [TRI CLASH](https://github.com/CodeCashDev/tri-clash) は従来どおりGitHub Releaseの `tri-clash-web.zip` を使います。配布用ZIPの直下に `index.html`、`index.js`、`index.wasm`、`index.pck` と音声用のJavaScriptを含めてください。

箱庭の前回の配布物は [1.1.0](https://github.com/CodeCashDev/tri-clash-web-artifact/tree/web-hakoniwa-20261228-92dec5c0a7b2dd74aea7ab2988e48c50f8248497844739e40d8f3619401998fa) です。1.2.0も同じ保存形式を使います。

直前のTRI CLASHは [web-20261222-ed63d34](https://github.com/CodeCashDev/tri-clash-web-artifact/releases/tag/web-20261222-ed63d34) です。このリリースタグを `playtest-build.txt` に戻すと再配布できます。任意の版の一時的な再配布にはActionsでブランチ `main` と対象タグを指定します。
