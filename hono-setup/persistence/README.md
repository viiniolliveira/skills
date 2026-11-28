# Services com Prisma

Este guia pressupõe um cliente Prisma configurado. Se precisar configurar Prisma com SQLite, use a skill `prisma-sqlite` primeiro. Não adicione Prisma a módulos que não precisam de persistência.

## Contratos e acesso a dados

Importe a instância compartilhada do projeto, por exemplo `@src/lib/prisma`. Mantenha consultas no `service.ts` e aliases dos modelos gerados no `types.ts`, usando o caminho real do client gerado.

Tipos de entrada HTTP vêm de `z.infer` dos schemas, não de `Prisma.*CreateInput` sem validação. Tipos de persistência podem existir como aliases internos quando necessários. Receba a identidade da sessão/token separadamente do body.

Exemplo mínimo de consulta privada:

```ts
export async function getResourceById(userId: string, id: string) {
  const resource = await prisma.resource.findFirst({ where: { id, userId } })
  if (!resource) throw new NotFoundError('Resource not found')
  return resource
}
```

Nas mutações, use filtros que incluam a propriedade do recurso; não confie em `userId` vindo do cliente. Devolva o DTO necessário, não colunas sensíveis. Services podem tratar ausência retornada pelo client com erro tipado; não mova essas decisões ao controller.

## Paginação e relações

Use `skip = (page - 1) * pageSize`, `take: pageSize` e ordenação determinística. Faça listagem e contagem com os mesmos filtros:

```ts
const [data, total] = await prisma.$transaction([
  prisma.resource.findMany({ where, skip, take: pageSize, orderBy: { id: 'desc' } }),
  prisma.resource.count({ where }),
])
```

Retorne `{ data, meta: { page, pageSize, total, totalPages: Math.ceil(total / pageSize) } }`. Construa `include` e transformações de persistência no service, não no controller. Só ofereça relações opcionais quando o endpoint precisar delas.

## Bridge de erros

Quando usar o [contrato compartilhado](../errors/README.md), adicione um pequeno mapper chamado pelo handler global antes do fallback genérico:

- `P2025` → `NotFoundError`.
- `P2002` → `ConflictError` com mensagem pública, preservando a causa apenas no servidor.
- Erros não reconhecidos continuam para o fluxo genérico.

Identifique erros pelo mecanismo tipado do client Prisma instalado. Não espalhe branches de códigos Prisma pelos controllers nem exponha metadata interna.

Gere o client após mudanças relevantes e verifique CRUD, ausência de registro, conflitos únicos, paginação e isolamento entre contas em banco de teste separado.
