# claude-code-dev

セキュリティ重視の Claude Code 開発環境。Dev Container (VS Code) + Docker Compose で構成されており、ネットワーク通信とシェル操作の両面を多層的に制限する。

## 構成

```
.devcontainer/
├── devcontainer.json       # Dev Container 設定
├── docker-compose.yml      # サービス定義
├── code/
│   ├── Dockerfile          # Claude Code 実行コンテナ
│   ├── entrypoint.sh       # エントリポイント
│   ├── managed-settings.json  # Claude Code 組織レベル設定
│   └── statusline.sh       # ステータスライン表示スクリプト
├── proxy/
│   ├── Dockerfile          # Squid プロキシコンテナ
│   ├── squid.conf          # Squid 設定
│   ├── whitelist.txt       # 許可ドメインリスト
│   ├── entrypoint.sh       # エントリポイント
│   └── logs/               # アクセスログ出力先
└── workspace/              # ホストとコンテナ間の共有ワークスペース
```

## アーキテクチャ

2 つのコンテナで構成される。

```
┌─────────────────────────────────┐
│  code コンテナ (claude-code-dev) │  ← Claude Code CLI が動作
│  Node.js 22 / Debian Bookworm   │
│  ユーザー: ccode (非 root)       │
└──────────┬──────────────────────┘
           │ http_proxy=proxy:3128
┌──────────▼──────────────────────┐
│  proxy コンテナ (squid-proxy)    │  ← 外部通信フィルタ
│  Squid HTTP Proxy               │
└──────────┬──────────────────────┘
           │ ホワイトリスト許可ドメインのみ通過
           ▼ external ネットワーク
        インターネット
```

`code` コンテナは `internal` ネットワークにのみ接続されており、プロキシを経由しない限り外部へ通信できない。

## セキュリティ設計

| 層 | 制限内容 |
|---|---|
| ネットワーク分離 | `code` コンテナを `internal` ネットワークに閉じ込め、直接の外部通信を遮断 |
| Squid プロキシ | `github.com`, `anthropic.com`, `claude.ai`, `npmjs.org` のみ通信を許可 |
| Claude Code 設定 | `rm -rf*`, `sudo*`, `curl \| bash*`, `wget \| sh*`, `dd if=*`, `git push --force*` を拒否 |
| ファイル読み取り制限 | `.env`, `secrets/`, `*.pem`, `*.key` などの機密ファイルを読み取り禁止 |
| コンテナ権限 | `no-new-privileges:true`、非 root ユーザー `ccode` (UID/GID: 1001) で動作 |
| プロキシ設定 | バージョン文字列の秘匿、クライアント IP の削除 (`forwarded_for delete`) |
| テレメトリ | `DISABLE_TELEMETRY=1`、`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` で外部送信を抑制 |
| bypass 無効化 | `disableBypassPermissionsMode: "disable"` でパーミッション迂回を禁止 |

## 機能

### ステータスライン

Claude Code のステータスバーに 5 秒ごとに情報を2行で表示する。認証モード（claude.ai / API / Bedrock / Vertex / Foundry）によって表示内容が切り替わる。

**claude.ai 認証時**
```
[🅿 Claude Sonnet 4.6] 🐳 ctx ▓▓░░░░░░░░ 12% │ 5h ░░░░░░░░░░ 0% │ 7d ░░░░░░░░░░ 0%
⎇ main*  📁 myproject
```

**API 認証時**
```
[☁API Claude Sonnet 4.6] 🐳 ctx ▓▓░░░░░░░░ 12% │ in 24.3k │ out 1.2k │ $0.042
⎇ main  📁 myproject
```

| 要素 | 内容 |
|---|---|
| バッジ | 認証モード (`🅿` = claude.ai, `☁API` / `☁AWS` / `☁GCP` / `☁AZR`) |
| `🐳` | Docker コンテナ内で動作中の場合に表示 |
| `ctx` | コンテキストウィンドウ使用率（バーグラフ + %） |
| `5h` / `7d` | claude.ai のレート制限使用率 |
| `in` / `out` / `$` | API 使用時のトークン数とコスト |
| `⎇` | Git ブランチ名（未コミット変更がある場合は `*` 付き） |
| `📁` | カレントディレクトリ名 |

### プリインストールツール

`code` コンテナには以下が含まれる。

| ツール | 用途 |
|---|---|
| `git`, `gh` | バージョン管理・GitHub CLI |
| `curl`, `wget` | HTTP クライアント |
| `ripgrep`, `fd` | 高速検索 |
| `jq` | JSON 処理 |
| `uv`, `uvx` | Python パッケージマネージャー (Astral uv) |
| `vim`, `nano` | テキストエディタ |

### 永続化

以下を Docker Volume で保持するため、コンテナを再起動しても設定やセッションが失われない。

- `ccode-claude`: `~/.claude`（Claude Code の設定・会話履歴）
- `ccode-config`: `~/.config`（その他ツール設定）

## 使い方

### 前提条件

#### macOS / Linux

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) または Docker Engine + Docker Compose
- [VS Code](https://code.visualstudio.com/) + [Dev Containers 拡張機能](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

#### Windows

Windows では **WSL2 (Windows Subsystem for Linux 2)** が必須。以下をすべて準備する。

1. **WSL2 を有効化する**
   ```powershell
   # PowerShell (管理者) で実行
   wsl --install
   ```
   インストール後、PC を再起動する。

2. **Docker Desktop をインストールし、WSL2 バックエンドを有効化する**
   - [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/) をインストール
   - 設定 → General → `Use the WSL 2 based engine` にチェック
   - 設定 → Resources → WSL Integration → 使用する WSL ディストリビューションを有効化

3. **VS Code をインストールし、拡張機能を追加する**
   - [VS Code](https://code.visualstudio.com/) をインストール
   - [Dev Containers 拡張機能](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) をインストール

> **注意**: リポジトリは Windows のファイルシステム (`C:\...`) ではなく、WSL2 の Linux ファイルシステム (`~/...`) 内に置くこと。Windows 側のファイルをマウントするとパフォーマンスが大幅に低下する。

### セットアップ手順

**1. リポジトリをクローンする**

macOS / Linux:
```bash
git clone https://github.com/mitonattou919/claude-code-dev.git
cd claude-code-dev
```

Windows (WSL2 ターミナル内で実行):
```bash
# WSL2 のホームディレクトリ以下に置く
cd ~
git clone https://github.com/mitonattou919/claude-code-dev.git
cd claude-code-dev
```

**2. VS Code でリポジトリを開く**

```bash
code .
```

**3. Dev Container で開き直す**

VS Code 右下に「Reopen in Container」の通知が出たらクリック。
出ない場合はコマンドパレット（`Ctrl+Shift+P` / `Cmd+Shift+P`）から:

```
Dev Containers: Reopen in Container
```

を実行する。初回はイメージのビルドが走るため数分かかる。

**4. Claude Code にログインする**

コンテナ内のターミナルで Claude Code が起動したら、初回は認証が必要。

- **claude.ai アカウントを使う場合**: ブラウザが開くので claude.ai でログインする
- **API キーを使う場合**: `ANTHROPIC_API_KEY` 環境変数をコンテナ起動前に設定するか、対話的に入力する

### ワークスペース

`.devcontainer/workspace/` 以下にファイルを置くと、コンテナ内の `/workspace` からアクセスできる。ここがホストとコンテナ間の共有ディレクトリ。

```
ホスト側                          コンテナ内
.devcontainer/workspace/  ←→  /workspace
```

### Docker Compose を直接使う場合（VS Code なし）

```bash
docker compose -f .devcontainer/docker-compose.yml up -d
docker exec -it claude-code-dev bash
```

## 許可ドメイン一覧

`proxy/whitelist.txt` で管理している。

```
.github.com
.anthropic.com
.claude.com
.claude.ai
.npmjs.org
```
