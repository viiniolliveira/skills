# Fundação Bun/Hono

Este guia cobre apenas a aplicação HTTP. Use [erros](../errors/README.md), [JWT](../auth/README.md) e [módulos](../modules/README.md) conforme necessário.

```sh
bun add hono hono-rate-limiter
bun add -d @types/bun typescript
```

Estrutura mínima: `src/create-app.ts`, `src/config.ts`, `src/index.ts` e `src/common/middlewares/{cors,rate-limit}.ts`.

## Fábricas e configuração

Em `create-app.ts`, exponha `createRouter()` e `createApp()` usando o mesmo `AppEnv`:

```ts
import { Hono } from 'hono'

export type AppEnv = {
  Bindings: Record<string, never>
  Variables: Record<string, never>
}

export function createRouter() {
  return new Hono<AppEnv>({ strict: false })
}

export default function createApp() {
  return createRouter()
}
```

Estenda esse tipo quando houver variáveis autenticadas. Em `config.ts`, centralize porta e origens permitidas, validando valores de ambiente na inicialização. Não adicione `JWT_SECRET` ou `DATABASE_URL` sem a funcionalidade correspondente.

## Middlewares

- Use `logger()` de `hono/logger` ou o logger já adotado pelo projeto.
- Use `cors()` de `hono/cors` com a lista explícita de origens do frontend. Permita métodos e headers necessários, incluindo `Authorization` se houver Bearer auth. Habilite credenciais apenas quando necessárias. CORS deve rodar antes da autenticação, inclusive em preflight.
- Use `rateLimiter<AppEnv>()` de `hono-rate-limiter`. Como referência inicial, 60 requisições em 10 segundos; ajuste conforme o produto. Configure uma chave confiável por cliente e o handler `429` no contrato de [erros](../errors/README.md), quando adotado.
- Não confie diretamente em `X-Forwarded-For`/`X-Real-IP`. Só use o header de um proxy conhecido que o sobrescreva e bloqueie acesso direto. Sem identidade confiável, documente a cota compartilhada. O armazenamento padrão em memória limita por processo, não entre réplicas.

## Montagem e servidor

Monte a aplicação com `createApp().basePath('/api')`. Os routers usam caminhos relativos.

Ordem padrão:

1. `app.onError(errorHandler)`, quando houver contrato compartilhado.
2. Logger, CORS e rate limiter global.
3. Health (`GET /health` → `{ ok: true }`) e demais rotas públicas.
4. Autenticação global, se a API for privada por padrão.
5. Routers privados e eventuais fallbacks estáticos.
6. `app.notFound(notFoundHandler)`.
7. Inicialização do servidor.

Health ou callbacks que precisem ficar fora da cota devem ser montados antes do limiter com proteções específicas quando necessárias.

```ts
Bun.serve({ port: config.port, fetch: app.fetch })
```

Separe a criação da aplicação da inicialização do listener para testar com `app.request(...)`. Verifique health e CORS com uma requisição real e um preflight.
