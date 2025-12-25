# Turborepoを使用したモノレポ構築 調査レポート

## 目次
1. [Turborepoとは](#turborepoとは)
2. [なぜTurborepoを選ぶのか](#なぜturborepoを選ぶのか)
3. [モノレポの基本構造](#モノレポの基本構造)
4. [X cloneアプリ向け推奨構成](#x-cloneアプリ向け推奨構成)
5. [セットアップ手順](#セットアップ手順)
6. [ベストプラクティス](#ベストプラクティス)
7. [参考リソース](#参考リソース)

---

## Turborepoとは

Turborepoは、Vercelが開発・メンテナンスしているJavaScript/TypeScriptプロジェクト向けの高性能ビルドシステムです。モノレポ（Monorepo）を効率的に管理するためのツールで、以下の特徴があります：

### 主な特徴

| 特徴 | 説明 |
|------|------|
| **インクリメンタルビルド** | 変更されたパッケージのみをビルドし、時間を節約 |
| **リモートキャッシュ** | チーム間でビルドキャッシュを共有し、CI/CDを高速化 |
| **並列実行** | 依存関係を考慮しながらタスクを最大限並列実行 |
| **パイプライン定義** | `turbo.json`でタスクの依存関係を明確に定義 |
| **Workspaces対応** | npm/yarn/pnpm workspacesとシームレスに統合 |

### 最新バージョン
- **Turbo v2.7.2** (2024年12月時点)

---

## なぜTurborepoを選ぶのか

### 他のツールとの比較

| ツール | 特徴 | 適したケース |
|--------|------|-------------|
| **Turborepo** | 高速、シンプル、Vercelエコシステム | 中〜大規模のJS/TSモノレポ |
| **Nx** | 機能豊富、プラグインシステム | エンタープライズ、多言語対応 |
| **Lerna** | 老舗、パッケージ公開向け | ライブラリ公開が主目的 |
| **Rush** | Microsoft製、大規模向け | 超大規模プロジェクト |

### Turborepoを選ぶ理由（X cloneプロジェクト向け）

1. **セットアップが簡単** - 学習コストが低く、すぐに導入可能
2. **Vercelとの親和性** - デプロイが容易
3. **React/Next.jsとの相性** - 公式テンプレートが充実
4. **軽量** - 必要最小限の機能でシンプル

---

## モノレポの基本構造

Turborepoの標準的なディレクトリ構造：

```
x-clone/
├── apps/                    # アプリケーション群
│   ├── web/                 # フロントエンド（React）
│   └── api/                 # バックエンド（Hono/oRPC）
├── packages/                # 共有パッケージ群
│   ├── ui/                  # 共有UIコンポーネント
│   ├── config/              # 共有設定（ESLint, TypeScript等）
│   ├── types/               # 共有型定義
│   └── utils/               # ユーティリティ関数
├── turbo.json               # Turborepo設定
├── package.json             # ルートパッケージ設定
├── pnpm-workspace.yaml      # ワークスペース設定（pnpm使用時）
└── .gitignore
```

---

## X cloneアプリ向け推奨構成

プロジェクトの技術スタック（React, oRPC/Hono, X API）に基づいた構成案：

### ディレクトリ構成

```
x-clone/
├── apps/
│   ├── web/                      # Reactフロントエンド
│   │   ├── src/
│   │   │   ├── components/       # UIコンポーネント
│   │   │   ├── features/         # 機能別モジュール
│   │   │   │   ├── timeline/     # タイムライン機能
│   │   │   │   ├── subscription/ # サブスクリプション機能
│   │   │   │   └── search/       # ユーザー検索機能
│   │   │   ├── hooks/            # カスタムフック
│   │   │   ├── lib/              # ユーティリティ
│   │   │   └── pages/            # ページコンポーネント
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── vite.config.ts
│   │
│   └── api/                      # バックエンドAPI
│       ├── src/
│       │   ├── routes/           # APIルート
│       │   ├── services/         # ビジネスロジック
│       │   ├── x-api/            # X API連携
│       │   └── db/               # データベース関連
│       ├── package.json
│       └── tsconfig.json
│
├── packages/
│   ├── ui/                       # 共有UIコンポーネント
│   │   ├── src/
│   │   │   ├── Button/
│   │   │   ├── Card/
│   │   │   └── Tweet/            # ツイート表示コンポーネント
│   │   └── package.json
│   │
│   ├── typescript-config/        # TypeScript共通設定
│   │   ├── base.json
│   │   ├── react.json
│   │   └── package.json
│   │
│   ├── eslint-config/            # ESLint共通設定
│   │   ├── base.js
│   │   ├── react.js
│   │   └── package.json
│   │
│   ├── types/                    # 共有型定義
│   │   ├── src/
│   │   │   ├── user.ts           # ユーザー関連の型
│   │   │   ├── tweet.ts          # ツイート関連の型
│   │   │   └── subscription.ts   # サブスクリプション関連の型
│   │   └── package.json
│   │
│   └── x-api-client/             # X API クライアント
│       ├── src/
│       │   ├── client.ts
│       │   ├── auth.ts
│       │   └── endpoints/
│       └── package.json
│
├── turbo.json
├── package.json
├── pnpm-workspace.yaml
└── .env.example
```

### 技術スタック詳細

| レイヤー | 技術 | 理由 |
|---------|------|------|
| **フロントエンド** | React + Vite | 高速な開発体験、軽量 |
| **バックエンド** | Hono | 軽量、Edge対応、TypeScript親和性 |
| **API通信** | oRPC | 型安全なRPC、End-to-end型共有 |
| **パッケージマネージャー** | pnpm | 高速、ディスク効率、厳格な依存管理 |
| **ビルド** | Turborepo | キャッシュ、並列ビルド |

---

## セットアップ手順

### 1. プロジェクトの初期化

```bash
# Turborepo公式テンプレートから作成
npx create-turbo@latest x-clone

# または手動で初期化
mkdir x-clone && cd x-clone
pnpm init
```

### 2. pnpm-workspace.yaml の設定

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

### 3. turbo.json の設定

```json
{
  "$schema": "https://turbo.build/schema.json",
  "ui": "tui",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "inputs": ["$TURBO_DEFAULT$", ".env*"],
      "outputs": ["dist/**", ".next/**", "!.next/cache/**"]
    },
    "lint": {
      "dependsOn": ["^lint"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "test": {
      "dependsOn": ["build"]
    },
    "typecheck": {
      "dependsOn": ["^typecheck"]
    }
  }
}
```

### 4. ルート package.json

```json
{
  "name": "x-clone",
  "private": true,
  "scripts": {
    "build": "turbo run build",
    "dev": "turbo run dev",
    "lint": "turbo run lint",
    "test": "turbo run test",
    "typecheck": "turbo run typecheck",
    "format": "prettier --write \"**/*.{ts,tsx,md}\""
  },
  "devDependencies": {
    "turbo": "^2.7.2",
    "prettier": "^3.2.0"
  },
  "packageManager": "pnpm@9.0.0",
  "engines": {
    "node": ">=20"
  }
}
```

### 5. 各アプリ/パッケージの作成

```bash
# フロントエンド
cd apps
pnpm create vite web --template react-ts

# バックエンド（Hono）
mkdir api && cd api
pnpm init
pnpm add hono
pnpm add -D typescript @types/node
```

---

## ベストプラクティス

### 1. パッケージ命名規則

```json
// packages/ui/package.json
{
  "name": "@x-clone/ui",
  "version": "0.0.0",
  "private": true
}
```

スコープ付きパッケージ名（`@x-clone/`）を使用し、インポートを明確にする：

```typescript
import { Button } from "@x-clone/ui";
import { User } from "@x-clone/types";
```

### 2. 依存関係の管理

- **内部パッケージ**: `"@x-clone/ui": "workspace:*"` を使用
- **外部パッケージ**: バージョンを固定し、ルートまたは各パッケージで管理

### 3. TypeScript設定の共有

```json
// apps/web/tsconfig.json
{
  "extends": "@x-clone/typescript-config/react.json",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

### 4. リモートキャッシュの活用

```bash
# Vercel Remote Cacheを有効化
npx turbo login
npx turbo link
```

これによりCI/CDでのビルド時間を大幅に短縮できます。

### 5. 環境変数の管理

```
x-clone/
├── .env                 # 共通環境変数（gitignore）
├── .env.example         # 環境変数テンプレート
├── apps/
│   ├── web/.env.local   # フロントエンド固有
│   └── api/.env.local   # バックエンド固有
```

### 6. CI/CD設定（GitHub Actions例）

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
        with:
          version: 9
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      
      - run: pnpm install
      - run: pnpm turbo run lint typecheck build test
```

---

## 参考リソース

### 公式ドキュメント

- [Turborepo公式ドキュメント](https://turbo.build/repo/docs)
- [Turborepo GitHub](https://github.com/vercel/turbo)
- [Turborepo Examples](https://github.com/vercel/turbo/tree/main/examples)

### 推奨テンプレート

- [with-vite](https://github.com/vercel/turbo/tree/main/examples/with-vite) - Vite + React
- [kitchen-sink](https://github.com/vercel/turbo/tree/main/examples/kitchen-sink) - 包括的な例
- [with-tailwind](https://github.com/vercel/turbo/tree/main/examples/with-tailwind) - Tailwind CSS統合

### 関連ツール

| ツール | 用途 | リンク |
|--------|------|--------|
| **pnpm** | パッケージマネージャー | https://pnpm.io/ |
| **Hono** | 軽量Webフレームワーク | https://hono.dev/ |
| **oRPC** | 型安全RPC | https://orpc.unnoq.com/ |
| **Vite** | ビルドツール | https://vitejs.dev/ |
| **Biome** | Linter/Formatter | https://biomejs.dev/ |

### 学習リソース

- [Turborepo公式ハンドブック](https://turbo.build/repo/docs/crafting-your-repository)
- [モノレポのベストプラクティス](https://turbo.build/repo/docs/crafting-your-repository/structuring-a-repository)
- [Vercel YouTube - Turborepo解説](https://www.youtube.com/watch?v=9iU_IE6vnJ8)

---

## 次のステップ

1. **環境構築**: このドキュメントの「セットアップ手順」に従ってプロジェクトを初期化
2. **基本構造作成**: apps/webとapps/apiを作成し、基本的なスキャフォールディングを完了
3. **共有パッケージ設定**: @x-clone/types, @x-clone/uiなどの共有パッケージを設定
4. **開発フロー確立**: lint、test、buildのパイプラインを設定
5. **X API連携**: X APIクライアントパッケージを実装

---

*最終更新: 2024年12月*
*調査担当: Cursor Agent*
