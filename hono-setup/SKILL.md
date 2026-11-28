---
name: hono-setup
description: Configure ou mantenha APIs standalone Bun/Hono com createApp/createRouter, CORS, rate limiting, erros tipados, validação Zod em controllers, autenticação JWT, módulos de domínio, persistência Prisma e Socket.IO. Guias internos por responsabilidade, com exemplos mínimos.
---

# Hono Setup

Use esta skill para APIs Bun/Hono standalone. Para Hono hospedado no Next.js App Router, use `hono-next-setup` em vez de criar outro servidor.

## Fluxo

1. Leia as instruções do projeto, confira as versões instaladas e reutilize a arquitetura existente.
2. Escolha os guias abaixo conforme o pedido. Em um setup completo, siga a ordem da tabela; em alterações pontuais, leia apenas as partes pertinentes.
3. Os guias são documentação com exemplos mínimos, não arquivos de aplicação para copiar. Adapte caminhos, aliases, contratos e nomes ao projeto.
4. Adicione autenticação, banco e realtime somente quando necessários.
5. Execute as verificações do último guia e relate apenas os resultados obtidos.

| Ordem | Guia | Quando usar |
| --- | --- | --- |
| 1 | [Fundação](foundation/README.md) | `AppEnv`, fábricas, config, CORS, logger, limite de requisições e `Bun.serve` |
| 2 | [Erros](errors/README.md) | `AppError`, classes específicas, envelope HTTP e handlers globais |
| 3 | [Validação](validation/README.md) | Schemas Zod e `Schema.parse(...)` em controllers |
| 4 | [JWT](auth/README.md) | Bearer tokens, assinatura, verificação e autorização |
| 5 | [Módulos](modules/README.md) | Rota, controller, schema, service e tipos por domínio |
| 6 | [Prisma](persistence/README.md) | Services Prisma, paginação, relações e mapeamento de erros |
| 7 | [Socket.IO](realtime/README.md) | Engine.IO no Bun, handlers, publishers e Redis opcional |
| 8 | [Verificação](verification/README.md) | Tipos, testes e validação HTTP/realtime |

## Composição

- Um starter simples precisa apenas da fundação. Defina erros compartilhados antes de lançar subclasses em middlewares ou services.
- Para SQLite com Prisma ainda não configurado, aplique `prisma-sqlite` antes do guia de persistência. Não instale Prisma em uma API que não precisa dele.
- Use um único `AppEnv`, uma camada de configuração e um contrato de erros para toda a API.
- Schemas validam entradas HTTP; services recebem valores já validados e não dependem de `Context`.
- Monte rotas públicas antes da autenticação global e rotas privadas depois, ou aplique autenticação no router correspondente.
- Integre Socket.IO ao mesmo `Bun.serve`, fora dos módulos HTTP, apenas quando solicitado.
