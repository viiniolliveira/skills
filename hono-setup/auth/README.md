# Autenticação Bearer JWT

Use as funções nativas `sign` e `verify` de `hono/jwt`; nenhuma biblioteca JWT adicional é necessária. Este guia não cria cadastro, armazenamento de usuários ou refresh tokens.

## Configuração e claims

- Valide `JWT_SECRET` na inicialização, pela configuração existente; documente a variável em `.env.example`. Em Bun/Node use essa camada de config; em Workers use bindings de `c.env`.
- Centralize assinatura, verificação e extração Bearer em `src/lib/jwt.ts` se forem reutilizadas. Fixe o algoritmo (por exemplo, `HS256`) e mantenha issuer/audience consistentes quando necessários.
- Use `sub` para a identidade e `exp` para a expiração, em segundos Unix. Não inclua senhas, chaves ou tokens de terceiros.
- Estenda o `AppEnv` existente com `Variables.auth: AuthPayload`. Valide as claims recebidas em runtime antes de confiar nelas.

Exemplo mínimo de assinatura (após autenticar o usuário):

```ts
import { sign } from 'hono/jwt'

const accessToken = await sign(
  { sub: user.id, iat: Math.floor(Date.now() / 1000), exp: Math.floor(Date.now() / 1000) + 7200 },
  config.jwt.secret,
  'HS256',
)
```

## Middleware

Crie `src/common/middlewares/auth.ts` com `createMiddleware<AppEnv>()`. Extraia exatamente `Bearer <token>` de `Authorization`; recuse token ausente ou formato inválido. Verifique assinatura e expiração, valide `sub` e só então preencha `c.set('auth', payload)`.

Fluxo mínimo, considerando a extração Bearer já realizada:

```ts
let claims: Awaited<ReturnType<typeof verify>>
try {
  claims = await verify(token, config.jwt.secret, 'HS256')
} catch {
  throw new UnauthorizedError()
}
if (typeof claims.sub !== 'string' || !claims.sub) throw new UnauthorizedError()
c.set('auth', { sub: claims.sub })
await next()
```

Use os imports e tipos do projeto. Mantenha `await next()` **fora** do catch da verificação para não converter falhas de domínio ou banco em `401`. Valide também claims adicionais antes de colocá-las no contexto. `decode()` serve para inspeção, nunca para autenticação.

## Montagem e login

Monte o router público de login antes da autenticação global; monte recursos privados depois, ou aplique o middleware no router privado. Controllers leem `c.get('auth').sub` e passam a identidade ao service. Falta de token ou credenciais inválidas gera `UnauthorizedError` (`401`); permissão insuficiente após autenticação gera `ForbiddenError` (`403`).

No login, valide com `LoginSchema.parse(await c.req.json())`, busque o usuário e confira o hash da senha usando os mecanismos existentes. Retorne uma mensagem genérica para credenciais inválidas e só assine o token após a confirmação. Não adicione cookies ou refresh tokens sem necessidade explícita.

Veja [erros](../errors/README.md) e [validação](../validation/README.md) para manter o contrato da API.
