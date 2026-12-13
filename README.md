# holofan5 Games 公式サイト

公開URL：https://holofan5.github.io/holofan5-Games/

holofan5 Games の公式サイトです。9作品（イオンモール特定診断／イオンガチャ／アニメ制作人生スロット／流行語ガチャ2026／映画制作人生スロット／漫才人生スロット／声優人生スロット／雀役ガチャ 雀牌録／声優ガチャ）へのリンク、ニュース、作品詳細、よくある質問をまとめています。スマホ・タブレット・PC に対応しています。

## ファイル（すべて同じ階層に置きます。フォルダは使いません）

- `index.html` … サイト本体（作品データ・ニュースはファイル末尾の `G` と `N` の配列で管理）
- `favicon.svg`・`apple-touch-icon.png` … アイコン
- `kv-*.jpg` … 各作品のキービジュアル（1200×630 の比率）
- `sp-*.jpg`・`pc-*.jpg` … 作品詳細に出すスマホ画面・PC画面
- `site-ogp.jpg` … X などでリンクを貼ったときのカード画像（ゲーム側の `ogp.jpg` と名前がぶつからないよう、別の名前にしています）
  - 画像を差し替えたら、`index.html` の `og:image` と `twitter:image` の末尾 `?v=日付` も新しい値に変えてください（同じ日に2回変えるときは `-2` などを付けます）（X などが古い画像を使い続けないようにするため）。

## 更新のしかた

- サイトを直したら、GitHub のリポジトリで「Add file → Upload files」から `index.html` をアップロードして Commit すれば上書きされます。
- ニュースを足す：`index.html` の `const N=[` の先頭に1行追加（新しい順）
- 新作を足す：`const G=[` の先頭に作品を追加し、`kv-ID.jpg`・`sp-ID.jpg`・`pc-ID.jpg` を index.html と同じ場所にアップロード
- 作品データに `kv:'画像のURL'` を書くと、`kv-ID.jpg` の代わりにその画像を使います（流行語ガチャ2026・イオンガチャ・イオンモール特定診断 はゲーム側の `ogp.jpg` を直接表示。ゲームの更新に自動で追従し、読めないときは `kv-ID.jpg` を使います）
- 公開URLを変えたら、`index.html` 冒頭の canonical・og:url・og:image・twitter:image の4か所を書き換えてください。
