# FlipTune Studio サイト

iOS アプリ「FlipTune Studio」のサポートサイトです。GitHub Pages で公開しています。

**公開サイト:** https://mazdam.github.io/fliptune-studio-site/

## ページ

| ページ | URL | 用途 |
| --- | --- | --- |
| トップ | https://mazdam.github.io/fliptune-studio-site/ | 各ページへの入口 |
| リリースノート | https://mazdam.github.io/fliptune-studio-site/release-notes.html | バージョンごとの変更内容 |
| サポート | https://mazdam.github.io/fliptune-studio-site/support.html | お問い合わせ先とよくある質問（App Store のサポート URL） |
| プライバシーポリシー | https://mazdam.github.io/fliptune-studio-site/privacy-policy.html | App Store のプライバシーポリシー URL |

どのページも日本語と英語を 1 ページに並べています。

- `images/`: アイコン、SNS 共有用の画像（`ogp.jpg`）、トップページのスクリーンショット
- `sitemap.xml`: Google Search Console に登録するサイトマップ

## 更新のしかた

- `main` ブランチに push すると、数分で公開サイトに反映されます。
- Jekyll は使っていません（`.nojekyll`）。HTML をそのまま公開します。
- アプリの新しいバージョンを出すときは、`release-notes.html` に変更内容を書き足します。中身はアプリの「設定 > 変更履歴」と同じ文にそろえます。ストアに出る前は「準備中 / Coming soon」の印を付け、公開されたら外します。
- ページを足したら `sitemap.xml` にも足し、`lastmod` を更新します。
- 検索まわり: 各ページに説明文（meta description）と SNS 共有用の OGP タグを入れています。トップページには App Store のアプリ情報（構造化データ）も入れています。App Store の ID は `6837619066` です。
