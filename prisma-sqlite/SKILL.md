---
name: prisma-sqlite
description: Use when setting up, configuring, or working with Prisma ORM and SQLite in a Bun/TypeScript project. Covers initialization, schema, migrations, client instantiation, and common queries.
---

# Prisma + SQLite

Guia completo para configurar e usar Prisma ORM com SQLite em projetos TypeScript/Bun.

## Responsabilidade

Use esta skill apenas para configurar Prisma + SQLite: dependencias, schema, migrations, cliente gerado, `src/lib/prisma.ts`, scripts e queries basicas.

Ela nao deve criar rotas Hono, controllers ou modulos HTTP. Quando um projeto Hono ja tiver Prisma configurado e precisar conectar modulos a services Prisma, use o [guia de persistencia de hono-setup](../hono-setup/persistence/README.md) depois desta skill.

Para a fundacao e organizacao de modulos Hono, use a skill `hono-setup`, com os guias de [fundacao](../hono-setup/foundation/README.md) e [modulos](../hono-setup/modules/README.md).

## Instalacao

### 1. Dependencias (dev)

```bash
bun add -d prisma @types/better-sqlite3 @types/node
```

### 2. Dependencias (runtime)

```bash
bun add @prisma/client @prisma/adapter-libsql @libsql/client dotenv
```

> **Por que `@prisma/adapter-libsql`?**
> Bun nao suporta nativamente o driver SQLite do `better-sqlite3`. O adapter `libsql` e a alternativa correta para Bun. Para Node.js puro, use `@prisma/adapter-better-sqlite3`.

## Inicializar Prisma

```bash
bunx --bun prisma init --datasource-provider sqlite --output ../generated/prisma
```

Isso cria:
- `prisma/schema.prisma`
- `prisma.config.ts`
- `.env` com `DATABASE_URL`

## Arquivos de Configuracao

### `prisma/schema.prisma`

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}

datasource db {
  provider = "sqlite"
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

> **Nota:** SQLite so suporta tipos `String`, `Int`, `Float`, `Boolean`, `DateTime` e `Json`.

### `prisma.config.ts`

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: {
    path: "prisma/migrations",
  },
  datasource: {
    url: env("DATABASE_URL"),
  },
});
```

### `.env`

```env
DATABASE_URL="file:./dev.db"
```

### `src/lib/prisma.ts`

```ts
import "dotenv/config";
import { PrismaLibSql } from "@prisma/adapter-libsql";
import { PrismaClient } from "../../generated/prisma/client";

const adapter = new PrismaLibSql({
  url: process.env.DATABASE_URL ?? "",
});

const prisma = new PrismaClient({ adapter });

export { prisma };
```

> **Alternativa para Node.js (nao Bun):**
> ```ts
> import { PrismaBetterSqlite3 } from "@prisma/adapter-better-sqlite3";
> 
> const adapter = new PrismaBetterSqlite3({ url: process.env.DATABASE_URL ?? "" });
> const prisma = new PrismaClient({ adapter });
> ```

## Scripts do package.json

```json
{
  "scripts": {
    "db:generate": "bunx --bun prisma generate",
    "db:migrate": "bunx --bun prisma migrate dev",
    "db:push": "bunx --bun prisma db push",
    "db:studio": "bunx --bun prisma studio",
    "db:seed": "bunx --bun prisma db seed",
    "db:reset": "bunx --bun prisma migrate reset"
  }
}
```

## Migrations

### Criar migration (desenvolvimento)

```bash
bunx --bun prisma migrate dev --name nome_da_migration
```

### Aplicar migrations (producao)

```bash
bunx --bun prisma migrate deploy
```

### Push schema (sem migration, para prototipagem)

```bash
bunx --bun prisma db push
```

### Resetar banco

```bash
bunx --bun prisma migrate reset
```

### Gerar cliente apos mudancas no schema

```bash
bunx --bun prisma generate
```

## Exemplos de Queries

### Criar registro

```ts
import { prisma } from "./lib/prisma";

const user = await prisma.user.create({
  data: {
    email: "user@example.com",
    name: "Joao",
  },
});
```

### Criar com relacao

```ts
const userWithPosts = await prisma.user.create({
  data: {
    email: "user@example.com",
    name: "Joao",
    posts: {
      create: [{ title: "Post 1" }, { title: "Post 2" }],
    },
  },
  include: { posts: true },
});
```

### Buscar registros

```ts
// Todos
const users = await prisma.user.findMany();

// Com filtro
const user = await prisma.user.findUnique({
  where: { email: "user@example.com" },
});

// Com where complexo
const users = await prisma.user.findMany({
  where: {
    OR: [{ name: { contains: "Joao" } }, { email: { contains: "example" } }],
  },
  orderBy: { createdAt: "desc" },
  take: 10,
});
```

### Atualizar

```ts
const updated = await prisma.user.update({
  where: { id: 1 },
  data: { name: "Novo Nome" },
});
```

### Deletar

```ts
await prisma.user.delete({
  where: { id: 1 },
});
```

### Transacao

```ts
const result = await prisma.$transaction([
  prisma.user.create({ data: { email: "a@a.com" } }),
  prisma.post.create({ data: { title: "Post", authorId: 1 } }),
]);
```

### Raw SQL (quando necessario)

```ts
const users = await prisma.$queryRaw`SELECT * FROM User WHERE email = ${email}`;
```

## Prisma Studio

Para visualizar o banco no navegador:

```bash
bunx --bun prisma studio
```

> **Nota para Bun:** O Studio pode nao funcionar perfeitamente com SQLite via libsql. Se houver problemas, rode:
> ```bash
> bunx --bun -p better-sqlite3 -p prisma prisma studio --url file:./dev.db
> ```

## Dicas Importantes

1. **Nao commitar `dev.db`** - Adicione ao `.gitignore`
2. **`generated/`** - Adicione ao `.gitignore` (gerado por `prisma generate`)
3. **Tipos SQLite** - SQLite nao suporta enums nativamente; use strings com validacao no codigo
4. **`@updatedAt`** - Funciona automaticamente com SQLite
5. **Relacoes** - Use `onDelete: Cascade` para delecao em cascata quando necessario
6. **Seed** - Crie `prisma/seed.ts` e configure no `package.json`:
   ```json
   "prisma": {
     "seed": "bunx --bun tsx prisma/seed.ts"
   }
   ```

## Erros Comuns

| Erro | Solucao |
|------|---------|
| `Cannot find module '@prisma/client'` | Rode `bunx --bun prisma generate` |
| `SQLite database is locked` | Feche o Prisma Studio ou outra conexao ao banco |
| `Invalid `this` reference` | Verifique se o adapter esta configurado corretamente |
| `prepared statement` errors | Evite multiplos `PrismaClient` instanciados |

## Referencia de Tipos SQLite

| Prisma Type | SQLite Affinity | Notas |
|-------------|-----------------|-------|
| `String` | TEXT | |
| `Int` | INTEGER | Use `@default(autoincrement())` para IDs |
| `Float` | REAL | |
| `Boolean` | INTEGER | 0 ou 1 |
| `DateTime` | TEXT | ISO 8601 string |
| `Json` | TEXT | Serializado como JSON string |
| `BigInt` | INTEGER | |
| `Decimal` | TEXT | Armazenado como string |
