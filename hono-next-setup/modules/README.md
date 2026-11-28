# Módulos de domínio: CRUD privado

Use `app/api/_modules/todos/` como estrutura de referência. Monte o router com `app.route('/todos', todosRouter)` na aplicação que já tem `basePath('/api')`.

| Arquivo | Conteúdo |
| --- | --- |
| `route.ts` | `createRouter()`, middleware de sessão, rotas, proteção de origem e limite de corpo. |
| `controller.ts` | `Context<AppEnv>`, parse Zod, `c.get('user').id`, chamada ao service e status HTTP. |
| `schema.ts` | Contrato de parâmetros e payload (veja [validação](../validation/README.md)). |
| `service.ts` | Operações Drizzle e escopo por conta, sem dependência de `Context` ou montagem HTTP. |
| `types.ts` | DTO `Todo` derivado dos campos selecionados e tipos de entrada inferidos dos schemas Zod. |

| Método | Caminho | Body | Resposta |
| --- | --- | --- | --- |
| `GET` | `/api/todos` | — | `200` com `Todo[]`, mais recentes primeiro |
| `POST` | `/api/todos` | `{ title }` | `201` com `Todo` |
| `PATCH` | `/api/todos/:id` | `{ title?, completed? }`, ao menos um campo | `200` com `Todo` |
| `DELETE` | `/api/todos/:id` | — | `204` sem corpo |

Use `completed` para marcar e desmarcar. O exemplo carrega a lista do usuário e filtra localmente entre todas, pendentes e concluídas; não há parâmetro de filtro no endpoint. Cada DTO tem `id`, `title` e `completed`.

O router aplica autenticação a todas as operações. O controller valida os dados de entrada e repassa somente tipos validados e o ID da sessão. O service usa `returning()` para devolver a projeção criada ou editada e detectar exclusão sem correspondência. Erros esperados usam as subclasses do [contrato de erros](../errors/README.md).
