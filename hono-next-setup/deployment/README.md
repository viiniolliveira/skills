# Ambiente local e deploy standalone

Documente as variáveis em `.env.example`, sem valores de produção. Mantenha as variáveis no servidor:

| Variável | Configuração |
| --- | --- |
| `DB_URL` | URL PostgreSQL; o exemplo local usa o serviço do [guia de persistência](../persistence/README.md). |
| `BETTER_AUTH_URL` | `http://localhost:3000` local e a origem pública HTTPS em produção. |
| `BETTER_AUTH_SECRET` | Segredo aleatório, gerado com `bunx --bun auth@1.7.14 secret` ou com o gerenciador de segredos do projeto. |
| `TRUST_PROXY` | `false` por padrão. Só habilite sob as condições do [guia de middlewares](../middleware/README.md). |

Use os scripts do projeto ou incorpore os equivalentes:

```json
{
  "dev": "bun --bun next dev",
  "build": "bun --bun next build",
  "start": "bun .next/standalone/server.js",
  "typecheck": "bun --bun next typegen && bun --bun tsc --noEmit",
  "test": "bun test",
  "docker:build": "docker build -f docker/production/Dockerfile -t nextjs-boilerplate ."
}
```

Preserve as opções de Next existentes e adicione `output: 'standalone'` em `next.config.ts` para o deploy descrito aqui. O boilerplate também usa Cache Components; siga o [guia de autenticação](../auth/README.md) ao ler sessão em pages com essa opção.

Em desenvolvimento, instale com `bun install --frozen-lockfile` se já houver lockfile, configure o ambiente, aplique migrações com `bun run db:migrate` e inicie com `bun run dev`.

Para Docker, use Bun em um build multi-stage, copie `.next/standalone`, `.next/static` e `public` (se existir) e execute `bun server.js` com usuário não root. Exclua `.env*`, `node_modules` e `.next` do contexto. Injete as variáveis no runtime e aplique as migrações separadamente antes de publicar.

Para executar o standalone localmente:

```sh
bun run build
cp -R public .next/standalone/
cp -R .next/static .next/standalone/.next/
bun run start
```
