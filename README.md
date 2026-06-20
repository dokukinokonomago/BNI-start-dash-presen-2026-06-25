# BNI Start Dash Presen

新規プロジェクトの作業ベースです。現時点では repo の初期化と運用ルールのみを整備しています。

## Repository

- Remote: `https://github.com/dokukinokonomago/BNI-start-dash-presen-2026-06-25.git`
- Default branch: `main`
- Working branch: `codex/...`

## Git Rules

- `main` では作業しない
- 必ず `main` から作業ブランチを切る
- 変更は小さく区切って都度コミットする

## Local Ports

ローカルでサーバーやフロントエンドを立ち上げる場合は、他作業との衝突を避けるため 5 桁ポートを使います。

推奨例:

- App: `38080`
- Vite / Frontend dev server: `38173`
- Mock / Preview: `38999`

詳細は `docs/development.md` を参照してください。

## Local Preview

静的プレビューは `python3 -m http.server 38080` で確認できます。
