# Verificação do setup

Execute o linter, a verificação de tipos, os testes e o build (`bun run check`, `bun run test` e `bun run build` no boilerplate). O build deve listar o catch-all `/api/[[...route]]`. Em Next.js com TypeScript, rode `next typegen` antes de `tsc --noEmit`, como no script de referência.

## Contrato HTTP com Bun

Use `createApplication().request(...)` e instâncias novas por teste. A factory permite exercitar as rotas Hono sem abrir uma porta; health, rota inexistente e erros de uma rota de teste não precisam de banco. No boilerplate, `test/api/error-contract.test.ts` cobre o catálogo de subclasses e a normalização; `test/api/rate-limit.test.ts` cobre cotas, headers e o tratamento de `X-Real-IP`. Ao reproduzir a suíte, verifique:

- `/api/health`: `200` com `{ ok: true }` sem banco. Rota desconhecida: `404 ROUTE_NOT_FOUND`.
- Cada classe retorna o status e código do catálogo. O envelope não inclui causa, stack ou texto de falhas internas.
- Zod retorna `400 VALIDATION_ERROR` com `issues`; JSON malformado retorna `400 VALIDATION_ERROR`; `Content-Type` incorreto retorna `415 UNSUPPORTED_MEDIA_TYPE`.
- Rate limiter com cota injetada: primeiro acesso passa, excedente retorna `429 RATE_LIMITED` com `Retry-After`; `X-Real-IP` só separa cotas quando confiável e válido.

## Fluxo no Next.js

Inicie o Next com ambiente de teste/local e banco migrado. Faça as verificações pelo endereço real do Next para também cobrir a adaptação `handle(app)` e as regras do Proxy:

| Caso | Resultado |
| --- | --- |
| `GET /api/health` e `GET /api/rota-inexistente` | `200` e `404` em JSON Hono |
| Navegar para `/tarefas` sem cookie; abrir `/api/todos` sem sessão | Redirecionamento para `/login`; `401 UNAUTHORIZED` em JSON com `Cache-Control: private, no-store` |
| Cadastro, login e logout via Better Auth | Respostas e cookies nativos; sessão expirada ou inválida não autoriza mesmo com cookie presente |
| Criar, listar, editar, concluir e excluir uma tarefa | `201`, `200`, `200`, `200` e `204`; a interface reflete as mutações e os filtros |
| Sessão de outra conta consulta ou tenta alterar/excluir tarefa alheia | Lista sem a tarefa; `404 NOT_FOUND` na edição/exclusão |
| Mutação autenticada de outra origem, JSON acima de 4.096 bytes | `403 FORBIDDEN`, `413 PAYLOAD_TOO_LARGE` respectivamente |

Use banco e contas de teste separados. Confira o contrato Hono e o comportamento da interface depois de trocar de conta, incluindo a separação das query keys e a limpeza de cache na navegação.
