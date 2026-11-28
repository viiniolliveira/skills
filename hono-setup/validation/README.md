# Validação com Zod

Instale `zod` com Bun. Schemas ficam em `src/modules/<dominio>/schema.ts`, junto de rota, controller, service e tipos. A validação padrão acontece no controller com `Schema.parse(...)`; não use `@hono/zod-validator`, `zValidator()` ou `c.req.valid()` em novos módulos desse padrão.

## Exemplo mínimo

```ts
// schema.ts
import { z } from 'zod'

export const CreateResourceBodySchema = z.strictObject({
  name: z.string().trim().min(1),
})

export const GetResourcesQuerySchema = z.object({
  page: z.coerce.number().int().positive().default(1),
  pageSize: z.coerce.number().int().positive().max(100).default(20),
})
```

```ts
// controller.ts, dentro de um handler tipado com Context<AppEnv>
const body = CreateResourceBodySchema.parse(await c.req.json())
return c.json(await createResource(body), 201)
```

Use `.parse(c.req.param())` para parâmetros e `.parse(c.req.query())` para query strings. Para forms e headers, valide a saída de `c.req.parseBody()` e `c.req.header()` com o schema correspondente.

## Tipos e limites

- Derive tipos de entrada validados com `z.infer<typeof Schema>` em `types.ts`. Não mantenha interfaces duplicadas e schemas alinhados por `satisfies z.ZodType<...>`.
- Use tipos explícitos para DTOs, entidades e estruturas internas que não representam um schema de entrada.
- Valide UUID explicitamente quando esse for o formato do ID.
- Para query boolean, transforme um enum `'true' | 'false'`; evite `z.coerce.boolean()` que considera a string `'false'` verdadeira.
- Para PATCH, exija ao menos um campo com `.partial().refine(...)`. Se defaults da criação não devem entrar na edição, defina um schema de update próprio.
- Verifique o `Content-Type` e limite o corpo antes de ler JSON quando a rota exigir essa proteção.

Deixe erros Zod e de JSON chegarem ao [handler global](../errors/README.md); não formate respostas de erro em cada controller. As rotas só registram handlers e middlewares de infraestrutura. Ao manter um projeto que já usa `zValidator`, preserve o contrato existente e não migre o estilo sem solicitação.
