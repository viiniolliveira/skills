# Fundação: App Router → Hono

Instale as dependências HTTP com `bun add hono @hono/vercel hono-rate-limiter 'zod@^4'`. Use as versões compatíveis com o lockfile do projeto. Os templates foram extraídos de Hono `^4.13.23`, `@hono/vercel` `^1.0.1` e `hono-rate-limiter` `^0.5.4`. O nome `@hono/vercel` identifica o adaptador de Web Request/Response usado no boilerplate; funciona também no standalone local.

| Arquivo no projeto | Responsabilidade |
| --- | --- |
| `app/api/create-app.ts` | Fábricas `createApp()` e `createRouter()` com `Hono<AppEnv>({ strict: false })`. |
| `app/api/app.ts` | Fábrica testável `createApplication()` e instância padrão usada pelo Next. |
| `app/api/[[...route]]/route.ts` | `handle(app)` de `@hono/vercel`, exportado como `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD` e `OPTIONS`. |

Exemplo mínimo em `app/api/app.ts`, após definir `createApp()` e os handlers:

```ts
export function createApplication() {
  const app = createApp().basePath('/api')
  app.onError(errorHandler)
  app.get('/health', (c) => c.json({ ok: true }))
  app.notFound(notFoundHandler)
  return app
}

export default createApplication()
```

No adaptador, crie `const handler = handle(app)` e reexporte-o para cada método aceito. Exemplo mínimo para `GET`:

```ts
import { handle } from '@hono/vercel'
import app from '../app'

export const GET = handle(app)
```

Configure o alias `@/*` para apontar para a raiz que contém `app`, `db` e `lib` (ou adapte os imports ao seu `src/`). `AppEnv.Variables.user` é inferido de `typeof auth.$Infer.Session.user` via import de tipo; só acesse esse valor após o middleware de sessão. Se a API não usa autenticação, remova a referência ao tipo do Better Auth.

Use `basePath('/api')` apenas na raiz Hono. Rotas e subrouters registram caminhos relativos, por exemplo `app.route('/todos', todosRouter)` e `todosRouter.get('/', ...)`. Use o segmento catch-all **opcional** `[[...route]]` para que `/api` também chegue ao Hono. Mantenha módulos em `_modules/` e o adaptador sem lógica de domínio. O projeto usa runtime Node.js do Next executado com Bun, compatível com `node:net` e PostgreSQL.

Ordem de montagem em `createApplication()`:

1. `app.onError(errorHandler)`.
2. `GET /health` retorna `{ ok: true }` sem acessar banco ou sessão.
3. `GET/POST /auth/*` delega `c.req.raw` ao Better Auth.
4. `app.use('*', createRateLimitMiddleware())`.
5. Monte os routers de domínio.
6. `app.notFound(notFoundHandler)`.

Health e Better Auth encerram a requisição antes do rate limiter. Mantenha a mesma origem entre interface e API; o boilerplate não instala CORS. Use import dinâmico para inicializar Better Auth e a conexão com o banco somente nos fluxos que precisam deles. A factory pode ser importada em testes sem iniciar um servidor.
