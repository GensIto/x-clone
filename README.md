# x-clone

X（Twitter）クローンアプリのバックエンド技術選定

## HonoとoRPCの比較調査

### 概要

| 項目 | Hono | oRPC |
|------|------|------|
| カテゴリ | Webフレームワーク | 型安全RPC フレームワーク |
| GitHubスター | ~22k+ | ~5k+ |
| 初回リリース | 2022年 | 2024年 |
| 作者 | Yusuke Wada (日本人) | unnoq |

---

## 1. Hono

### 特徴
- **超軽量**: Cloudflare Workers向けに最適化された軽量フレームワーク
- **マルチランタイム対応**: Cloudflare Workers, Deno, Bun, Node.js, AWS Lambda など
- **Express-like API**: 馴染みやすいルーティングAPI
- **TypeScriptファースト**: 完全なTypeScript対応
- **ミドルウェアエコシステム**: 認証、CORS、ロギングなど豊富なミドルウェア

### 型推論

```typescript
import { Hono } from 'hono'
import { hc } from 'hono/client'

const app = new Hono()
  .get('/users/:id', (c) => {
    const id = c.req.param('id')
    return c.json({ id, name: 'John' })
  })
  .post('/users', async (c) => {
    const body = await c.req.json()
    return c.json({ success: true })
  })

// クライアント側で型推論が効く
type AppType = typeof app
const client = hc<AppType>('http://localhost:8787')

// ✅ レスポンスの型が推論される
const res = await client.users[':id'].$get({ param: { id: '1' } })
const data = await res.json() // { id: string, name: string }
```

### Cloudflare対応
- **ネイティブサポート**: Cloudflare Workersのために作られた
- **Wranglerとの統合**: 公式テンプレートあり
- **D1, KV, R2対応**: Cloudflareのサービスとシームレスに連携

```bash
npm create hono@latest my-app
# テンプレート: cloudflare-workers を選択
```

### メリット
- ✅ 日本発のフレームワークで日本語ドキュメントが充実
- ✅ Cloudflare Workersに最適化されている
- ✅ 学習コストが低い（Express経験者なら即戦力）
- ✅ 活発なコミュニティ、企業採用実績多数
- ✅ REST API, GraphQL, RPCなど柔軟に選択可能

### デメリット
- ⚠️ RPC機能（hono/client）はtRPCほど機能が豊富ではない
- ⚠️ バリデーションは別途Zodなどを組み合わせる必要がある

---

## 2. oRPC

### 特徴
- **型安全RPC**: エンドツーエンドの型安全を実現
- **tRPCの代替**: tRPCより軽量でシンプルな設計
- **フレームワーク非依存**: 様々なHTTPサーバーと統合可能
- **Zodネイティブ**: 入出力のバリデーションが組み込み

### 型推論

```typescript
import { os, oc } from '@orpc/server'
import { oz } from '@orpc/zod'
import { z } from 'zod'

// ルーター定義
const appRouter = os.router({
  user: {
    get: os
      .input(z.object({ id: z.string() }))
      .output(z.object({ id: z.string(), name: z.string() }))
      .handler(async ({ input }) => {
        return { id: input.id, name: 'John' }
      }),
    create: os
      .input(z.object({ name: z.string() }))
      .handler(async ({ input }) => {
        return { success: true }
      }),
  },
})

// クライアント側
import { createORPCClient } from '@orpc/client'
import type { appRouter } from './server'

const client = createORPCClient<typeof appRouter>({
  baseURL: 'http://localhost:3000/api',
})

// ✅ 完全な型推論
const user = await client.user.get({ id: '1' })
// user: { id: string, name: string }
```

### Cloudflare対応
- **アダプタ経由で対応**: `@orpc/server/fetch` を使用
- **Honoとの統合も可能**: Honoのルートにマウントできる

```typescript
import { createFetchHandler } from '@orpc/server/fetch'

const handler = createFetchHandler({ router: appRouter })

export default {
  fetch: handler,
}
```

### メリット
- ✅ tRPCより軽量で高速
- ✅ Zodによる入出力バリデーションが組み込み
- ✅ エンドツーエンドの完全な型安全
- ✅ サブスクリプション（WebSocket）対応
- ✅ OpenAPI出力が可能

### デメリット
- ⚠️ 比較的新しいため、エコシステムが発展途上
- ⚠️ 日本語ドキュメントが少ない
- ⚠️ 企業での採用実績がまだ少ない
- ⚠️ RPCに特化しているため、REST API設計には向かない

---

## 3. 比較表

| 観点 | Hono | oRPC | 判定 |
|------|------|------|------|
| **型推論の強力さ** | ◎ hono/clientで型安全 | ◎ 完全なE2E型安全 | 引き分け |
| **Cloudflare対応** | ◎ ネイティブ対応 | ○ アダプタ経由 | Hono優勢 |
| **学習コスト** | ◎ Express経験があれば低い | ○ tRPC経験があれば低い | Hono優勢 |
| **ドキュメント** | ◎ 日本語充実 | △ 英語のみ | Hono優勢 |
| **実務導入実績** | ◎ 多数の企業採用 | △ まだ少ない | Hono優勢 |
| **バリデーション** | ○ Zod等を別途使用 | ◎ Zod組み込み | oRPC優勢 |
| **柔軟性** | ◎ REST/GraphQL/RPC対応 | ○ RPCに特化 | Hono優勢 |
| **エコシステム** | ◎ 豊富なミドルウェア | △ 発展途上 | Hono優勢 |

---

## 4. X Cloneアプリへの推奨

### 推奨: **Hono** + Zodによるバリデーション

#### 理由

1. **Cloudflareネイティブ**
   - Cloudflare Workersのために設計されており、デプロイが容易
   - D1（データベース）、KV、R2との連携がスムーズ

2. **実務導入のしやすさ**
   - 日本語ドキュメントが充実している
   - Expressライクな設計で学習コストが低い
   - 企業採用実績が多く、トラブルシューティング情報が豊富

3. **型推論の十分な強力さ**
   - hono/clientを使用することで、フロントエンドでの型推論が可能
   - Zodと組み合わせることで入出力のバリデーションも実現

4. **X APIとの連携**
   - REST APIベースのX APIと相性が良い
   - ミドルウェアで認証処理を一元管理できる

### 推奨構成

```
x-clone/
├── apps/
│   ├── web/                 # React + Vite
│   │   └── src/
│   │       └── lib/
│   │           └── client.ts  # hono/client
│   └── api/                 # Hono (Cloudflare Workers)
│       ├── src/
│       │   ├── index.ts
│       │   ├── routes/
│       │   ├── middleware/
│       │   └── lib/
│       └── wrangler.toml
├── packages/
│   └── shared/              # 共有型定義
└── package.json             # pnpm workspaces
```

### サンプルコード

```typescript
// apps/api/src/index.ts
import { Hono } from 'hono'
import { cors } from 'hono/cors'
import { zValidator } from '@hono/zod-validator'
import { z } from 'zod'

type Bindings = {
  DB: D1Database
  X_API_KEY: string
}

const app = new Hono<{ Bindings: Bindings }>()

app.use('/*', cors())

const userSchema = z.object({
  username: z.string().min(1),
})

const routes = app
  .get('/health', (c) => c.json({ status: 'ok' }))
  .post('/subscribe', zValidator('json', userSchema), async (c) => {
    const { username } = c.req.valid('json')
    // X APIからユーザー情報を取得
    // D1にサブスクリプションを保存
    return c.json({ success: true, username })
  })
  .get('/timeline/:userId', async (c) => {
    const userId = c.req.param('userId')
    // サブスクライブしたユーザーのツイートを取得
    return c.json({ tweets: [] })
  })

export type AppType = typeof routes
export default app
```

```typescript
// apps/web/src/lib/client.ts
import { hc } from 'hono/client'
import type { AppType } from '@x-clone/api'

export const client = hc<AppType>(import.meta.env.VITE_API_URL)

// 使用例
const res = await client.subscribe.$post({
  json: { username: 'example_user' }
})
const data = await res.json()
// data: { success: boolean, username: string }
```

---

## 5. 代替案: Hono + oRPC の組み合わせ

将来的により強力な型安全が必要になった場合、HonoとoRPCを組み合わせることも可能です：

```typescript
import { Hono } from 'hono'
import { createFetchHandler } from '@orpc/server/fetch'
import { appRouter } from './router'

const app = new Hono()

// 通常のRESTエンドポイント
app.get('/health', (c) => c.json({ status: 'ok' }))

// oRPCをマウント
app.all('/rpc/*', (c) => {
  const handler = createFetchHandler({ router: appRouter })
  return handler(c.req.raw)
})

export default app
```

---

## 結論

**Hono を推奨します**

- Cloudflareへのデプロイが最優先要件であり、Honoはこの点で最適
- 実務導入のしやすさ、日本語ドキュメントの充実度で優位
- hono/client + Zodで十分な型安全を確保可能
- 将来的にoRPCへの移行や併用も可能な柔軟性がある
