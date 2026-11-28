# Contrato de erros HTTP

Mantenha todas as classes em `app/api/common/errors.ts`, junto de `ERROR_CODES`, `ErrorCode` e `ApiErrorResponse`. Cada erro herda de `AppError`, que estende `HTTPException` e recebe `{ code, message, status, cause }`. Use a classe específica em cada chamada.

```ts
export class ValidationError extends AppError {
  constructor(message = 'Confira os dados informados.', cause?: unknown) {
    super({ code: ERROR_CODES.VALIDATION_ERROR, message, status: 400, cause })
  }
}
```

| Código | Classe | Status padrão |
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
| `HTTP_ERROR` | `HttpError` | 400; usa o status HTTP original na normalização |
| `INTERNAL_SERVER_ERROR` | `InternalServerError` | 500; preserva o status original de exceções HTTP 5xx |

O envelope é `{ ok: false, error: { code, message } }`. Para Zod, `error.issues` contém `{ path, code, message }`; o handler serializa `path` como string com segmentos separados por ponto. O JSON malformado vira `VALIDATION_ERROR`, com a mensagem `JSON inválido.`. No boilerplate, essa conversão é feita pelo ramo global de `SyntaxError`, acionado por `c.req.json()`. Exceções HTTP 4xx comuns usam `HttpError`; falhas inesperadas são registradas no servidor e respondem com mensagem genérica, sem stack nem `cause`.

Registre `app.onError(errorHandler)` e `app.notFound(notFoundHandler)`; mantenha os handlers em `common/http/`. Rota inexistente usa `RouteNotFoundError`; recurso ausente usa `NotFoundError`. Better Auth mantém sua resposta nativa. Preserve os headers dos middlewares ao serializar via `c.json()`.
