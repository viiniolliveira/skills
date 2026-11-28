---
name: hono-next-setup
description: Configure ou mantenha uma API Hono dentro do Next.js App Router com Bun, seguindo o nextjs-boilerplate. Cobre Route Handlers, erros tipados, rate limiting, validação Zod, Better Auth e proxy.ts, módulos CRUD, Drizzle/PostgreSQL, Axios, Jotai/TanStack Query, testes e deploy standalone.
---

# Hono dentro do Next.js

Use esta skill quando o Next.js hospeda a API e o frontend na mesma origem. A referência é o `nextjs-boilerplate`: Next 16.4.6, Bun 1.4.3 e App Router. O próprio Next serve `/api`; não crie outro listener com `Bun.serve`.

## Aplicação

1. Leia os `AGENTS.md` aplicáveis e a documentação de Route Handlers, Proxy e Cache Components da versão instalada em `node_modules/next/dist/docs/`, quando disponível.
2. Identifique o que já existe (router catch-all, autenticação, schema, providers e deploy). Em projeto existente, aproveite essas integrações e aplique apenas as partes solicitadas.
3. Para o setup completo, siga os guias nesta ordem. Abra somente os guias pertinentes para alterações pontuais.
4. Use os exemplos mínimos de cada guia para orientar a implementação. Adapte os caminhos e nomes ao projeto e reaproveite os arquivos e configurações existentes.
5. Verifique o fluxo HTTP e o build conforme o último guia antes de concluir.

| Ordem | Guia | Responsabilidade |
| --- | --- | --- |
| 1 | [Fundação](foundation/README.md) | Dependências, `AppEnv`, adaptação para o App Router e montagem em `/api` |
| 2 | [Erros](errors/README.md) | `AppError`, todas as subclasses e contrato HTTP global |
| 3 | [Middlewares](middleware/README.md) | Rate limiter, origem e limite de corpo |
| 4 | [Validação](validation/README.md) | JSON, parâmetros e schemas Zod |
| 5 | [Persistência](persistence/README.md) | PostgreSQL, Drizzle, schema, migração e isolamento por conta |
| 6 | [Autenticação](auth/README.md) | Better Auth, cookie, API privada e `proxy.ts` |
| 7 | [Módulos](modules/README.md) | Rota, controller, service, tipos e CRUD de referência |
| 8 | [Cliente](client/README.md) | Axios, providers, atoms, tratamento de erros e cache |
| 9 | [Ambiente e deploy](deployment/README.md) | Variáveis, Bun, Docker e standalone |
| 10 | [Verificação](verification/README.md) | Testes Hono, isolamento, HTTP real e build |

Em uma API mínima, use a fundação, os handlers de erro e `GET /api/health`; retire da montagem os imports de funcionalidades ainda não escolhidas. Para o fluxo de referência completo, aplique todos os guias antes de rodar o projeto: os exemplos de autenticação e CRUD compartilham schema e tipos.
