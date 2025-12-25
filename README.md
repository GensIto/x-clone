# X Clone

Xでテック系の情報を効率的に収集するためのアプリケーション。

## 概要

Xで見つけたユーザーを検索・サブスクライブし、おすすめ機能のノイズなく純粋にその人が発信した内容のみを閲覧できるアプリです。

## 技術スタック

- **フロントエンド**: React + Vite
- **バックエンド**: Hono / oRPC
- **ビルドシステム**: Turborepo
- **外部API**: X API

## ドキュメント

- [Turborepoモノレポ構築調査](./docs/turborepo-monorepo-research.md)

## プロジェクト構成（予定）

```
x-clone/
├── apps/
│   ├── web/          # Reactフロントエンド
│   └── api/          # Hono バックエンドAPI
├── packages/
│   ├── ui/           # 共有UIコンポーネント
│   ├── types/        # 共有型定義
│   └── x-api-client/ # X APIクライアント
└── ...
```

## セットアップ

```bash
# 依存関係のインストール
pnpm install

# 開発サーバー起動
pnpm dev

# ビルド
pnpm build
```