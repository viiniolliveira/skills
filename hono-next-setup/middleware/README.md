# Limite de requisições e proteção de escrita

Coloque o rate limiter e a proteção de escrita em `app/api/common/middlewares/`. Veja a sessão no [guia de autenticação](../auth/README.md).

## Rate limiter

- `createRateLimitMiddleware()` usa `hono-rate-limiter` com 300 requisições em 60 segundos, em memória por processo. As opções `limit`, `windowMs` e `trustProxy` permitem testes com cotas determinísticas.
- Por padrão, o header `X-Real-IP` é ignorado. Com `TRUST_PROXY=true`, aceite somente um IP válido, após `trim()` e `isIP()` de `node:net`. IP inválido ou ausente usa a chave compartilhada `unidentified`.
- Ative `TRUST_PROXY` somente se o proxy sobrescrever `X-Real-IP` e não houver acesso direto à aplicação. A cota em memória não é compartilhada entre réplicas.
- Ao exceder o limite, lance `RateLimitedError` no handler do limiter e defina `Cache-Control: no-store`. Preserve os headers da biblioteca, incluindo `Retry-After` na resposta bloqueada.
- Registre o limiter depois de health e Better Auth, antes dos routers de domínio.

## Escrita autenticada

No router do recurso, registre autenticação antes das rotas. Para `POST` e `PATCH`, aplique `writeProtectionMiddleware` e depois `jsonBodyLimitMiddleware` antes do controller; para `DELETE` sem corpo, aplique só a proteção de origem depois da autenticação.

```ts
router.use('*', authMiddleware)
router.post('/', writeProtectionMiddleware, jsonBodyLimitMiddleware, createController)
```

`writeProtectionMiddleware` rejeita `Sec-Fetch-Site: cross-site` ou `Origin` diferente da origem pública (`BETTER_AUTH_URL`, ou origem da URL recebida quando a variável não foi definida). Use a URL pública explícita em produção. Requisições sem `Origin` continuam aceitas se não forem marcadas como cross-site e tiverem sessão válida. A proteção responde com `403 FORBIDDEN`.

`jsonBodyLimitMiddleware` usa `bodyLimit` do Hono com 4.096 bytes; exceder a capacidade responde `413 PAYLOAD_TOO_LARGE`. A leitura e validação do JSON acontecem depois desse limite. As rotas nativas do Better Auth mantêm suas próprias proteções.
