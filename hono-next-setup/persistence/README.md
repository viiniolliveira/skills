# Persistência: Drizzle e PostgreSQL

O boilerplate usa `drizzle-orm@1.0.0-rc.5`, `drizzle-kit@1.0.0-rc.5`, `postgres@^3` e `dotenv`. Para reproduzir o par que usa Relations v2:

```sh
bun add drizzle-orm@1.0.0-rc.5 'postgres@^3' dotenv
bun add -d drizzle-kit@1.0.0-rc.5
```

Valide `DB_URL` em `db/index.ts` e crie a conexão com `drizzle({ client: postgres(dbUrl), relations: authRelations })`. Em `db/schema/auth.ts`, defina `user`, `session`, `account` e `verification`; `db/schema/index.ts` exporta as tabelas e relações usadas pelo adapter e pelo Drizzle Kit. Aponte `drizzle.config.ts` para `db/schema/index.ts`, com `dialect: 'postgresql'` e `out: './drizzle'`. Para desenvolvimento, configure PostgreSQL no `docker/local-db/docker-compose.yml` ou use um banco local existente.

`todos` usa UUID, título de até 160 caracteres, `completed` com padrão `false`, `createdAt` e `userId` obrigatório com FK para `user` e remoção em cascata. O índice `(userId, createdAt, id)` sustenta a consulta por conta e a ordenação estável. A API projeta somente `id`, `title` e `completed`.

Com o ambiente do [guia de deploy](../deployment/README.md), configure os scripts de banco:

```json
{
  "db:up": "docker compose --project-directory . -f docker/local-db/docker-compose.yml up -d --wait",
  "db:down": "docker compose --project-directory . -f docker/local-db/docker-compose.yml down",
  "db:generate": "bunx --bun drizzle-kit generate",
  "db:migrate": "bunx --bun drizzle-kit migrate",
  "db:studio": "bunx --bun drizzle-kit studio"
}
```

Em projeto novo, finalize os schemas de autenticação e domínio antes de rodar `bun run db:generate --name=init`. Versione a migração inicial única (SQL e snapshot). Rode `bun run db:up` e `bun run db:migrate` para verificar a instalação em banco vazio. Em projeto com histórico já aplicado, mantenha o histórico e gere apenas a próxima migração. Revise o SQL antes de aplicar.

No service, filtre todas as consultas privadas pelo `userId` da sessão. Em updates e deletes combine `id` e `userId` na própria operação e use `returning()` para detectar ausência de registro. Retorne o mesmo `404 NOT_FOUND` para recurso inexistente ou de outra conta. Use banco separado ao testar persistência.
