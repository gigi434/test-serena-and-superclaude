# Dev Container環境設定

## 概要
このプロジェクトはDev Container環境でSuperClaudeとSerena MCPサーバーを使用しています。

## 主要コンポーネント
1. **Claude Code Feature**: Anthropic公式のAI統合機能
2. **Serena MCPサーバー**: プロジェクト管理とAI支援
3. **SuperClaude**: Python環境でのAI開発支援ツール
4. **uv**: 高速Pythonパッケージマネージャー

## Serena起動方法

### uvxを使用（推奨）
```bash
# 最新版を直接実行
uvx --from git+https://github.com/oraios/serena serena start-mcp-server

# キャッシュクリアして実行
uvx --no-cache --from git+https://github.com/oraios/serena serena start-mcp-server
```

### uvを使用
```bash
# プロジェクトディレクトリから
uv run serena start-mcp-server

# 別ディレクトリから
uv run --directory /workspaces/tutorial-superclaude/.serena serena start-mcp-server
```

## 重要な設定ファイル
- `.devcontainer/devcontainer.json`: Dev Container設定
- `.devcontainer/Dockerfile.dev`: カスタムDockerイメージ
- `.devcontainer/README.md`: 詳細な使用ガイド
- `.serena/project.yml`: Serenaプロジェクト設定

## 環境変数
- `CLAUDE_API_KEY`: Claude APIキー（必要な場合）
- `SERENA_CONFIG_PATH`: Serena設定パス
- `PATH`: uvとvenvのパスが含まれている必要あり