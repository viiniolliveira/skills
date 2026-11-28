# Validação Zod no controller

Use Zod 4. Defina schemas no `schema.ts` de cada módulo e mantenha a leitura HTTP em `app/api/common/http/read-json.ts`. Os controllers chamam `Schema.parse(...)` e o handler global produz o contrato de erro, sem depender de `@hono/zod-validator`.

`readJson(c)` aceita `application/json`, incluindo parâmetros como `charset=utf-8`, e lança `UnsupportedMediaTypeError` se o tipo não corresponder. `c.req.json()` faz o parse, deixando a normalização de JSON inválido para o handler global. Para query strings com schema, valide `c.req.query()` separadamente.

```ts
const { id } = TodoParamsSchema.parse(c.req.param())
const body = UpdateTodoBodySchema.parse(await readJson(c))
return c.json(await updateTodo(c.get('user').id, id, body))
```

O exemplo exige UUID na URL. Na criação, recebe somente `title`, normalizado com `trim()` e limitado a 160 caracteres. Na edição, aceita `title` ou `completed` (booleano) e exige pelo menos um deles. O schema estrito rejeita campos extras como `userId`; a identidade vem da sessão. Derive tipos de entrada com `z.infer<typeof Schema>` e sincronize os limites de domínio com o schema do banco.
