# SuperClaudeチュートリアルプロジェクト概要

## プロジェクトの目的
これはcreate-next-appで作成されたNext.jsプロジェクトで、SuperClaude統合のチュートリアル用に設計されています。ReactとNext.jsを使用したモダンなWebアプリケーション構築のスターターテンプレートとして機能します。

## 技術スタック
- **フレームワーク**: Next.js 15.4.5（開発時はTurbopack使用）
- **言語**: TypeScript 5.x
- **UIライブラリ**: React 19.1.0、React DOM 19.1.0
- **スタイリング**: Tailwind CSS v4（PostCSS使用）
- **リンティング**: ESLint 9.x（Next.js設定付き）
- **フォント**: Geistフォントファミリー（Next.jsによる自動最適化）

## プロジェクト構造
```
tutorial-superclaude/
├── src/
│   └── app/
│       ├── globals.css     # グローバルスタイル
│       ├── page.tsx        # メインページコンポーネント
│       ├── layout.tsx      # ルートレイアウト（フォント設定含む）
│       └── favicon.ico     # アプリアイコン
├── public/                 # 静的アセット
├── .devcontainer/         # 開発コンテナ設定
├── .serena/               # Serenaプロジェクト設定
├── package.json           # 依存関係とスクリプト
├── tsconfig.json          # TypeScript設定
├── eslint.config.mjs      # ESLint設定
├── postcss.config.mjs     # PostCSS設定
├── next.config.ts         # Next.js設定
└── README.md              # プロジェクトドキュメント
```

## 主な機能
- App Router（Next.js 13以降のappディレクトリ）
- TypeScriptのstrictモード有効
- スタイリングにTailwind CSS v4
- Next.js Core Web VitalsルールでのESLint
- Turbopackによるホットモジュールリプレースメント
- パスエイリアス設定（@/* → ./src/*）