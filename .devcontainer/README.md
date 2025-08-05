# SuperClaude Development Container 設定ガイド

## 概要
このプロジェクトは、SuperClaudeとSerena MCPサーバーを統合した開発環境をDev Containerで提供しています。

## 含まれる機能

### 1. Claude Code Feature
```json
"ghcr.io/anthropics/devcontainer-features/claude-code:1.0": {}
```
- Anthropic公式のClaude Code統合機能
- AIアシスタントによるコード支援

### 2. 開発ツール
- **Node.js**: JavaScript/TypeScript開発環境
- **Git**: バージョン管理
- **GitHub CLI**: GitHubとの連携
- **Python**: SuperClaude実行環境
- **uv**: 高速Pythonパッケージマネージャー

### 3. SuperClaude
- Python環境で動作するAI開発支援ツール
- uvパッケージマネージャーで管理
- 仮想環境内にインストール済み

## 起動方法

### VS Codeでの起動
1. VS Codeで「Dev Containers」拡張機能をインストール
2. プロジェクトフォルダを開く
3. コマンドパレット（Ctrl/Cmd + Shift + P）を開く
4. 「Dev Containers: Reopen in Container」を選択

### コマンドラインでの起動
```bash
# Dev Containerのビルドと起動
devcontainer up --workspace-folder .

# コンテナ内でシェルを開く
devcontainer exec --workspace-folder . bash
```

## Serena MCPサーバーの使用

### uvxを使用した起動（推奨）
uvxを使用すると、ローカルインストールなしで最新版のSerenaを実行できます：

```bash
# 最新版のSerenaを直接実行
uvx --from git+https://github.com/oraios/serena serena start-mcp-server
```

### uvを使用したローカル実行
```bash
# Serenaプロジェクトのディレクトリから実行
uv run serena start-mcp-server

# 別のディレクトリから実行する場合
uv run --directory /workspaces/tutorial-superclaude/.serena serena start-mcp-server
```

### Serena設定の編集
```bash
# 設定エディタを開く
uv run serena config edit

# または、設定ファイルを直接編集
nano /workspaces/tutorial-superclaude/.serena/project.yml
```

### プロジェクトの初期化とアクティベート
```bash
# 新しいプロジェクトの作成
uv run serena init

# プロジェクトのアクティベート
uv run serena activate tutorial-superclaude
```

## SuperClaudeの使用

### 基本コマンド
```bash
# SuperClaudeの起動
python -m SuperClaude

# または仮想環境から直接
/home/vscode/.venv/bin/python -m SuperClaude
```

### SuperClaude CLIオプション
```bash
# ヘルプの表示
python -m SuperClaude --help

# 特定のコマンドを実行
python -m SuperClaude install
```

## 環境変数設定

### 必須の環境変数
```bash
# Claude APIキー（必要な場合）
export CLAUDE_API_KEY="your-api-key"

# Serena設定パス
export SERENA_CONFIG_PATH="/workspaces/tutorial-superclaude/.serena"
```

### オプションの環境変数
```bash
# Serenaプロジェクト名
export SERENA_PROJECT="tutorial-superclaude"

# デバッグモード
export SERENA_DEBUG="true"
```

## ディレクトリ構造
```
.devcontainer/
├── devcontainer.json    # Dev Container設定
├── Dockerfile.dev       # カスタムDockerイメージ定義
└── README.md           # このファイル

.serena/
├── project.yml         # Serenaプロジェクト設定
└── memories/           # プロジェクトメモリ
```

## トラブルシューティング

### コンテナが起動しない場合
1. Dockerが正しくインストールされているか確認
2. Docker Desktopが起動しているか確認
3. ログを確認: `devcontainer logs`

### uvコマンドが見つからない場合
```bash
# uvの再インストール
curl -LsSf https://astral.sh/uv/install.sh | sh

# PATHの確認
echo $PATH
# /home/vscode/.local/bin が含まれているか確認
```

### Serenaが動作しない場合
```bash
# 最新版のSerenaを強制的に取得
uvx --from git+https://github.com/oraios/serena@main serena --version

# キャッシュをクリアして再実行
uvx --no-cache --from git+https://github.com/oraios/serena serena start-mcp-server
```

### SuperClaudeが動作しない場合
```bash
# 仮想環境の確認
which python
# 出力: /home/vscode/.venv/bin/python

# SuperClaudeの再インストール
uv pip install --python /home/vscode/.venv/bin/python --upgrade SuperClaude
```

## 開発のヒント

### 1. AIアシスタントの効率的な活用
- コード補完やリファクタリングにClaude Codeを活用
- Serenaでプロジェクト全体の理解と管理
- メモリ機能を使用してプロジェクト固有の情報を保存

### 2. 効率的な開発フロー
- Dev Container内で全ての開発作業を完結
- SSHキーは自動的にマウント（Git操作用）
- VS Code拡張機能は自動インストール

### 3. パフォーマンス最適化
- uvxを使用して最新版を常に利用
- 仮想環境を使用してPythonパッケージを分離
- キャッシュを活用した高速ビルド

## 更新とメンテナンス

### Dev Container設定の更新
```bash
# 設定変更後の再ビルド
devcontainer rebuild --workspace-folder .

# キャッシュを無視して完全再ビルド
devcontainer rebuild --no-cache --workspace-folder .
```

### Serenaの更新
```bash
# 最新版を確認
uvx --from git+https://github.com/oraios/serena serena --version

# キャッシュをクリアして最新版を取得
uvx --no-cache --from git+https://github.com/oraios/serena serena start-mcp-server
```

### SuperClaudeの更新
```bash
# 最新版へのアップグレード
uv pip install --upgrade SuperClaude
```

## 注意事項
- Serenaは活発に開発中のため、更新時は[Changelog](https://github.com/oraios/serena/blob/main/CHANGELOG.md)を確認してください
- 設定形式が変更される可能性があります
- 問題が発生した場合は、キャッシュをクリアして再実行してください

## 関連リンク
- [VS Code Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers)
- [SuperClaude Documentation](https://github.com/anthropics/superclaude)
- [Serena MCP Server](https://github.com/oraios/serena)
- [uv Documentation](https://docs.astral.sh/uv/)