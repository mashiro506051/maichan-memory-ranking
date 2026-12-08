# これまでの思い出

まいちゃんとの思い出を、淡い色とコラージュ風の写真表示でまとめた静的Webアプリです。

## 構成

- `dist/index.html` — アプリ本体（ランキング表、写真モーダル、番外編、感謝メッセージ）
- `dist/assets/` — 番外編のローカル画像
- `.github/workflows/pages.yml` — GitHub Pages自動公開用ワークフロー

## GitHubへの公開

1. このフォルダの中身をGitHubリポジトリへpush
2. GitHubリポジトリの **Settings → Pages** を開く
3. **Source** を **GitHub Actions** に設定
4. `main` ブランチへpushすると、Actionsが `dist/` を公開

公開URLは通常 `https://<ユーザー名>.github.io/<リポジトリ名>/` です。

## 写真について

ランキングの写真は、元フォルダに入っていたDiscord画像リンクを参照しています。Discordの署名付きURLは期限切れになる場合があるため、長期公開する場合は元画像を `dist/assets/` に保存し、`dist/index.html` 内の各 `photos` URLをローカルファイル名へ置き換えてください。

番外編の5枚はすでに `dist/assets/` に同梱済みです。

