# Módulos de domínio

Crie `src/modules/<dominio>/` com nomes fixos:

| Arquivo | Responsabilidade |
| --- | --- |
| `route.ts` | `createRouter()`, middlewares e registro dos controllers |
| `controller.ts` | `Context<AppEnv>`, leitura HTTP, parse Zod, chamadas ao service e resposta |
| `schema.ts` | Schemas de body, params, query, forms ou headers |
| `service.ts` | Regras de domínio, autorização por recurso e acesso a dados |
| `types.ts` | Tipos inferidos dos schemas, DTOs, aliases do banco e paginação |
| `utils.ts` | Apenas se houver helpers puros reutilizados no módulo |

Use imports relativos dentro do módulo e o alias existente (por exemplo, `@src/*`) entre áreas. Evite criar um arquivo sem responsabilidade concreta.

## Exemplo mínimo

```ts
// route.ts
const router = createRouter()
router.post('/', createResourceController)
router.get('/', getResourcesController)
router.get('/:id', getResourceByIdController)
router.patch('/:id', updateResourceController)
router.delete('/:id', deleteResourceController)
export default router
```

```ts
// controller.ts
export async function createResourceController(c: Context<AppEnv>) {
  const body = CreateResourceBodySchema.parse(await c.req.json())
  return c.json(await createResource(body), 201)
}
```

Rotas não fazem validação Zod nem consultas ao banco. Controllers deixam erros alcançarem o [handler global](../errors/README.md). Responda com `200` para leituras/edições, `201` para criação e `204` sem corpo na exclusão.

## Services e tipos

- Services recebem entradas já validadas e não dependem de `Context`, `c.req` ou schemas HTTP.
- Use nomes claros como `createResource`, `getResources`, `getResourceById`, `updateResource` e `deleteResource`.
- Passe a identidade autenticada do controller ao service; consulte recursos privados por ID e dono na mesma operação. Ausência e falta de propriedade devem evitar revelar dados de outra conta.
- Derive tipos de entradas com `z.infer` em `types.ts`; use aliases de modelos Prisma ali quando aplicável, sem espalhar imports gerados por controllers e rotas.
- Quando houver paginação, use `{ data, meta: { page, pageSize, total, totalPages } }`.

Monte o módulo com `app.route('/resources', resourceRouter)` sob o `basePath` da aplicação. Confira a posição em relação às rotas públicas e ao middleware de autenticação.

Este guia não depende de banco. Para Prisma, siga [persistência](../persistence/README.md); para schemas, siga [validação](../validation/README.md).
