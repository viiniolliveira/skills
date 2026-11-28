---
name: nextjs-setup-bun
description: Configure projetos Next.js App Router com Bun, Tailwind CSS 4, shadcn/ui, React Hook Form, Zod, Jotai, TanStack Query, Drizzle/PostgreSQL, Better Auth, Hono, Biome e Docker standalone.
---

# Setup Next.js com Bun

Use este guia como base para projetos novos. Em projetos existentes, confira as versões, a estrutura e os scripts antes de alterar a configuração. Adicione apenas as partes da stack que o projeto precisa.

## 1. Next.js, Bun e Tailwind CSS

Base de referência: Bun 1.4.3, Next.js 16.4.6, TypeScript, App Router em `app/` e alias `@/*` para a raiz. Use Bun tanto para instalar quanto para executar o Next.js.

```bash
bunx --bun create-next-app@16.4.6 meu-app \
  --ts --app --tailwind --react-compiler --cache-components --biome \
  --no-src-dir --import-alias '@/*' --use-bun --no-agent-feedback --yes
cd meu-app
bun add -d @types/bun
```

Confirme `packageManager: "bun@1.4.3"` no `package.json` e versione `bun.lock`. Se atualizar Bun, use a mesma versão na imagem Docker. Consulte a documentação da versão instalada em `node_modules/next/dist/docs/` antes de adaptar a configuração.

O scaffold já instala `@tailwindcss/turbopack` e configura React Compiler e Cache Components. Complete `next.config.ts`:

```ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  output: 'standalone',
  poweredByHeader: false,
  reactCompiler: true,
  cacheComponents: true,
  partialPrefetching: true,
  turbopack: {
    rules: {
      '*.css': {
        loaders: ['@tailwindcss/turbopack'],
        as: '*.css',
      },
    },
  },
}

export default nextConfig
```

Mantenha `@import "tailwindcss";` em `app/globals.css`. Ao adaptar um projeto que já usa PostCSS, remova `@tailwindcss/postcss` da configuração para não processar o Tailwind duas vezes.

Com Cache Components, isole leituras dinâmicas em `Suspense` quando necessário. Use `'use cache'` apenas onde o compartilhamento é intencional; dados de sessão e permissões não devem entrar em cache compartilhado.

## 2. Interface e estado

```bash
bunx --bun shadcn@4.23.0 init --base base --preset nova
bunx --bun shadcn@4.23.0 add sonner tooltip
bun add next-themes react-hook-form@^7 zod@^4 @hookform/resolvers@^6
bun add jotai jotai-tanstack-query @tanstack/react-query@^5 @tanstack/query-core@^5
```

Essa combinação usa Base UI e grava `style: "base-nova"` em `components.json`. Deixe o CLI configurar os tokens e as variáveis CSS em `app/globals.css` e os primitivos em `components/ui/`. Confira o alias `@/*` e mantenha a convenção de tokens do shadcn/ui.

Para formulários, declare o schema Zod, use `zodResolver(schema)` com `useForm<z.input<typeof schema>, unknown, z.output<typeof schema>>()` e exiba os erros de validação junto aos campos. Valide também na entrada da API.

`components/providers.tsx`:

```tsx
'use client'

import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { Provider } from 'jotai'
import { useHydrateAtoms } from 'jotai/react/utils'
import { queryClientAtom } from 'jotai-tanstack-query'
import { ThemeProvider } from 'next-themes'
import { type ReactNode, useState } from 'react'
import { Toaster } from '@/components/ui/sonner'
import { TooltipProvider } from '@/components/ui/tooltip'

function HydrateQueryClient({ children, client }: { children: ReactNode; client: QueryClient }) {
  useHydrateAtoms(new Map([[queryClientAtom, client]]))
  return children
}

export function Providers({ children }: { children: ReactNode }) {
  const [queryClient] = useState(() => new QueryClient())

  return (
    <QueryClientProvider client={queryClient}>
      <Provider>
        <HydrateQueryClient client={queryClient}>
          <ThemeProvider attribute="class" defaultTheme="system" enableSystem>
            <TooltipProvider>{children}</TooltipProvider>
            <Toaster />
          </ThemeProvider>
        </HydrateQueryClient>
      </Provider>
    </QueryClientProvider>
  )
}
```

Em `app/layout.tsx`, preserve `globals.css`, fontes e metadados do projeto. Adicione `suppressHydrationWarning` ao `<html>` e envolva o conteúdo do `<body>` com `<Providers>`. Compartilhe o mesmo `QueryClient` entre os hooks e os atoms da árvore, sem criar um singleton no módulo para SSR. No servidor, leia dados diretamente pela camada de dados ou serviço em vez de chamar a própria API por HTTP.

## 3. Drizzle e PostgreSQL

```bash
bun add drizzle-orm@1.0.0-rc.5 postgres@^3 dotenv
bun add -d drizzle-kit@1.0.0-rc.5
```

Estas versões são a referência para Drizzle Relations v2. Ao atualizar, confira a compatibilidade entre ORM, Kit e o adaptador do Better Auth.

Crie `.env.example` para desenvolvimento local. Copie para `.env` e substitua o marcador por um segredo gerado com `bunx --bun auth@1.7.14 secret`. Versione apenas o exemplo, incluindo `!.env.example` no `.gitignore` se necessário.

```dotenv
DB_URL=postgres://app:app@127.0.0.1:5432/app
BETTER_AUTH_URL=http://localhost:3000
BETTER_AUTH_SECRET=gere-um-segredo-aleatorio
```

`db/index.ts`:

```ts
import 'dotenv/config'
import { drizzle } from 'drizzle-orm/postgres-js'
import postgres from 'postgres'

const dbUrl = process.env.DB_URL
if (!dbUrl) throw new Error('DB_URL is required')

const client = postgres(dbUrl)
export const db = drizzle({ client })
```

`drizzle.config.ts`:

```ts
import 'dotenv/config'
import { defineConfig } from 'drizzle-kit'

const dbUrl = process.env.DB_URL
if (!dbUrl) throw new Error('DB_URL is required')

export default defineConfig({
  dialect: 'postgresql',
  schema: './db/schema/index.ts',
  out: './drizzle',
  dbCredentials: { url: dbUrl },
})
```

Organize as tabelas em `db/schema/` por domínio e reexporte-as em `db/schema/index.ts`. Reutilize `db` no servidor. Gere migrações com `db:generate`, revise e versione os arquivos em `drizzle/` e aplique-os com `db:migrate` em uma etapa explícita.

## 4. Better Auth

```bash
bun add better-auth@1.7.14 @better-auth/drizzle-adapter@1.7.14
```

Para a primeira geração, crie `db/schema/auth.ts` apenas com `export {}` e reexporte esse módulo com `export * from './auth'` em `db/schema/index.ts`. Isso permite carregar a configuração antes de existirem as tabelas.

`lib/auth.ts`:

```ts
import { drizzleAdapter } from '@better-auth/drizzle-adapter/relations-v2'
import { betterAuth } from 'better-auth'
import { nextCookies } from 'better-auth/next-js'
import { db } from '@/db'
import * as schema from '@/db/schema'

export const auth = betterAuth({
  database: drizzleAdapter(db, { provider: 'pg', schema, transaction: true }),
  emailAndPassword: { enabled: true },
  plugins: [nextCookies()],
})
```

Na primeira geração, adicione temporariamente `advanced: { database: { validateSchema: false } }` às opções do Better Auth: ainda não existem tabelas para validar. Gere o schema, remova essa opção e confira o resultado com o comando `check schema` antes de gerar a migração.

```bash
bunx --bun auth@1.7.14 generate --config lib/auth.ts --output db/schema/auth.ts --yes
# Remova a opção temporária antes do próximo comando.
bunx --bun auth@1.7.14 check schema --config lib/auth.ts
```

Em projetos existentes, gere em um arquivo temporário e compare com as tabelas atuais antes de integrar mudanças de plugins ou campos.

Mantenha `nextCookies()` como último plugin. Use `createAuthClient()` de `better-auth/react` em um módulo cliente; no mesmo domínio, o client usa `/api/auth` por padrão. No servidor, consulte a sessão com `auth.api.getSession({ headers: await headers() })` e autorize a operação ali. Configure cadastro público, papéis e plugins conforme o produto.

## 5. API Hono no App Router

```bash
bun add hono @hono/vercel
```

`app/api/app.ts`:

```ts
import { Hono } from 'hono'

export function createApplication() {
  const app = new Hono().basePath('/api')

  app.get('/health', (c) => c.json({ ok: true }))
  app.on(['GET', 'POST'], '/auth/*', async (c) => {
    const { auth } = await import('@/lib/auth')
    return auth.handler(c.req.raw)
  })

  return app
}

export default createApplication()
```

`app/api/[[...route]]/route.ts`:

```ts
import { handle } from '@hono/vercel'
import app from '../app'

const handler = handle(app)

export {
  handler as GET,
  handler as POST,
  handler as PUT,
  handler as PATCH,
  handler as DELETE,
  handler as HEAD,
  handler as OPTIONS,
}
```

O App Router roda a API no mesmo processo da aplicação. Monte os routers por domínio com `app.route(...)`; deixe validação Zod, autorização e lógica nos módulos. Quando os routers precisarem de contexto compartilhado, tipifique-o em `AppEnv` e centralize a criação em `app/api/create-app.ts`. Preserve o contrato nativo (cookies e verificação de origem) do Better Auth e não monte um segundo handler em `/api/auth`. Use `/api/health` para verificar o processo sem depender do banco.

## 6. Docker

`docker/local-db/docker-compose.yml` (banco local):

```yaml
services:
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U \"$${POSTGRES_USER}\" -d \"$${POSTGRES_DB}\""]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  postgres_data:
```

`docker/production/Dockerfile` (aplicação):

```dockerfile
# syntax=docker/dockerfile:1
FROM oven/bun:1.4.3-alpine AS builder
WORKDIR /app
COPY package.json bun.lock ./
RUN bun install --frozen-lockfile
COPY . .
RUN bun run build

FROM oven/bun:1.4.3-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production PORT=3000 HOSTNAME=0.0.0.0
COPY --from=builder --chown=bun:bun /app/public ./public
COPY --from=builder --chown=bun:bun /app/.next/standalone ./
COPY --from=builder --chown=bun:bun /app/.next/static ./.next/static
USER bun
EXPOSE 3000
CMD ["bun", "server.js"]
```

Na raiz, use `.dockerignore` com pelo menos `.git`, `node_modules`, `.next` e `.env*`. Se o projeto não usa `public/`, omita a cópia dessa pasta. Passe `DB_URL`, `BETTER_AUTH_SECRET` e `BETTER_AUTH_URL` no runtime; em produção, configure a origem HTTPS do app e um banco acessível pelo container. Rode as migrações separadamente antes de subir a nova versão.

## 7. Scripts e verificação

Mescle estes scripts com os que o projeto já usa:

```json
{
  "scripts": {
    "dev": "bun --bun next dev",
    "build": "bun --bun next build",
    "start": "bun .next/standalone/server.js",
    "lint": "biome lint .",
    "format": "biome format --write .",
    "check": "biome check . && bun run typecheck",
    "typecheck": "bun --bun next typegen && bun --bun tsc --noEmit",
    "test": "bun test",
    "db:up": "docker compose --project-directory . -f docker/local-db/docker-compose.yml up -d --wait",
    "db:down": "docker compose --project-directory . -f docker/local-db/docker-compose.yml down",
    "db:generate": "bunx drizzle-kit generate",
    "db:migrate": "bunx drizzle-kit migrate",
    "db:studio": "bunx drizzle-kit studio",
    "docker:build": "docker build -f docker/production/Dockerfile -t meu-app ."
  }
}
```

Para rodar o build standalone fora do Docker, após `bun run build` copie `public/` (se existir) para `.next/standalone/public/` e `.next/static/` para `.next/standalone/.next/static/`, então execute `bun run start`.

No `biome.json`, mantenha `css.parser.tailwindDirectives: true`. Para seguir o estilo dos exemplos, configure `formatter.lineWidth: 100`, `javascript.formatter.quoteStyle: "single"` e `javascript.formatter.semicolons: "asNeeded"`. Preserve as exclusões de arquivos gerados e acrescente `!drizzle` a `files.includes`. No scaffold novo, execute `bunx biome check --write .` para formatar os arquivos e organizar imports.

Para validar o setup local, execute `bun run db:up`, `bun run db:generate` (quando houver mudanças de schema), `bun run db:migrate` e `bun run dev`. Verifique `GET /api/health` e o fluxo de sessão se a autenticação estiver configurada. Antes de concluir, rode `bun run check`, `bun run build` e `bun run test` quando houver testes. Teste routers usando `createApplication().request(...)`; se houver testes de integração com banco, use uma base dedicada.
