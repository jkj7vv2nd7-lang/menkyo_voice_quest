# メンキョ・ボイスクエスト (Menkyo Voice Quest)

普通・二種・原付（計56問）＋ 2025〜2026年最新道路交通法改正対応 ＋ 多言語音声対話（日/英/越）＋ 教習所向け指導員ダッシュボードを搭載した運転免許学科試験対策Webアプリです。

## 📖 公式マニュアル（教本）
画面スクリーンショット・図解入りの詳しい使い方は **[MANUAL.md](./MANUAL.md)** をご覧ください。

## 🚀 GitHub Pages へのデプロイ手順
1. GitHub で新しいリポジトリ（例：`menkyo-voice-quest`）を作成します。
2. このフォルダ内のファイル一式（`index.html`, `MANUAL.md`, `README.md`, `.nojekyll`, `.github/`, `docs/`）を `main` ブランチへプッシュします。
3. リポジトリの **Settings > Pages > Build and deployment** で Source を **GitHub Actions** に設定します。
4. 公開URL（`https://<ユーザー名>.github.io/menkyo-voice-quest/`）へアクセスすると、HTTPS環境で音声認識・音声解説を含む全機能が動作します。
