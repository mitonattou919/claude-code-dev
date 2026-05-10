# このリポジトリについて

プロジェクトの内容・構成・目的は @README.md を参照すること。

# Claude Code への指示

このリポジトリは Claude Code 用のセキュアな Docker 開発環境であり、コードを実行する場所ではない。
設定ファイルの編集・追加が主な作業となる。

## 作業ルール

- `workspace/` 配下にのみ成果物を置く
- `.devcontainer/` 配下のセキュリティ設定（`managed-settings.json`, `squid.conf`, `whitelist.txt`）を変更する場合は、意図と影響範囲をユーザーに確認してから変更する
- 許可ドメインを `whitelist.txt` へ追加するときは、最小権限の原則に従い必要なドメインのみ追記する
