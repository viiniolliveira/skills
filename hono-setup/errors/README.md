# Contrato de erros

Centralize códigos e subclasses em `src/common/errors.ts`; mantenha os handlers em `src/common/http/{error-handler,not-found-handler}.ts`. Cada código deve ter sua classe específica, usada por controllers, services ou middlewares. Não substitua as classes por chamadas genéricas com strings.

O envelope é `{ ok: false, error: { code, message } }`. Falhas Zod podem incluir `error.issues`, com `{ path, code, message }`; serialize `path` como string separada por ponto.

## Classes

`AppError` estende `HTTPException` e recebe `{ code, message, status, cause }`. Exemplo mínimo dentro do arquivo único de erros:

```ts
import { HTTPException } from 'hono/http-exception'
import type { ContentfulStatusCode } from 'hono/utils/http-status'

export const ERROR_CODES = { VALIDATION_ERROR: 'VALIDATION_ERROR' } as const
export type ErrorCode = (typeof ERROR_CODES)[keyof typeof ERROR_CODES]

export class AppError extends HTTPException {
  readonly code: ErrorCode

  constructor(options: {
    code: ErrorCode
    message: string
    status: ContentfulStatusCode
    cause?: unknown
  }) {
    super(options.status, { message: options.message, cause: options.cause })
    this.code = options.code
  }
}

export class ValidationError extends AppError {
  constructor(message = 'Invalid data', cause?: unknown) {
    super({ code: ERROR_CODES.VALIDATION_ERROR, message, status: 400, cause })
  }
}
```

Expanda o catálogo e as classes conforme os erros presentes na API:

| Código | Classe | Status |
| --- | --- | --- |
| `VALIDATION_ERROR` | `ValidationError` | 400 |
| `UNAUTHORIZED` | `UnauthorizedError` | 401 |
| `FORBIDDEN` | `ForbiddenError` | 403 |
| `NOT_FOUND` | `NotFoundError` | 404 |
| `ROUTE_NOT_FOUND` | `RouteNotFoundError` | 404 |
| `CONFLICT` | `ConflictError` | 409 |
| `PAYLOAD_TOO_LARGE` | `PayloadTooLargeError` | 413 |
| `UNSUPPORTED_MEDIA_TYPE` | `UnsupportedMediaTypeError` | 415 |
| `RATE_LIMITED` | `RateLimitedError` | 429 |
| `HTTP_ERROR` | `HttpError` | Status da exceção HTTP 4xx |
| `INTERNAL_SERVER_ERROR` | `InternalServerError` | 500 ou status original 5xx |

## Handler global

Registre `app.onError(errorHandler)` ao criar a aplicação. Normalize nesta ordem:

1. `AppError`: preserve código, mensagem e status.
2. JSON inválido: converta o erro de parsing em `ValidationError`; o padrão usa o ramo global de `SyntaxError`.
3. `ZodError`: retorne `400 VALIDATION_ERROR` com os detalhes de validação.
4. [Bridge Prisma](../persistence/README.md), somente se a API usa Prisma.
5. `HTTPException` 4xx: preserve status com código `HTTP_ERROR`.
6. Exceções 5xx e desconhecidas: registre no servidor e devolva mensagem genérica, sem stack ou causa.

Use `c.json(...)` para preservar headers de middlewares, inclusive limites de requisição. Não exponha a mensagem interna de exceções HTTP 5xx.

Registre `app.notFound(notFoundHandler)` depois das rotas e fallbacks. Use `RouteNotFoundError` para rota ausente e `NotFoundError` para um recurso ausente. Mantenha mensagens no idioma do projeto e mapeamentos de banco fora dos controllers.
