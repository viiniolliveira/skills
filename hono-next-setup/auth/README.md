# Better Auth no Hono e no Next.js

O exemplo usa cookies de sessão e e-mail/senha. O boilerplate usa este par de versões:

```sh
bun add better-auth@1.7.14 @better-auth/drizzle-adapter@1.7.14
```

Use as tabelas da [persistência](../persistence/README.md) e configure `DB_URL`, `BETTER_AUTH_URL` e `BETTER_AUTH_SECRET`. Em `lib/auth.ts`, use o adapter `@better-auth/drizzle-adapter/relations-v2` com `provider: 'pg'`, `schema` e `transaction: true`. Habilite `emailAndPassword` e coloque `nextCookies()` por último em `plugins`.

## Endpoint e autorização

O Hono monta `GET/POST /api/auth/*` com `auth.handler(c.req.raw)`. Devolva a `Response` nativa, incluindo cookies e status; não crie outro Route Handler Next para o mesmo caminho.

```ts
app.on(['GET', 'POST'], '/auth/*', async (c) => {
  const { auth } = await import('@/lib/auth')
  return auth.handler(c.req.raw)
})
```

Em `app/api/common/middlewares/auth.ts`, use `auth.api.getSession({ headers: c.req.raw.headers })`, defina `Cache-Control: private, no-store`, lance `UnauthorizedError` se a sessão faltar e preencha `c.set('user', session.user)` antes de chamar `next()`. Registre-o antes das rotas privadas e use essa identidade na autorização.

## Navegação e consumidor

- `proxy.ts`: use `getSessionCookie(request.headers)` para redirecionar `/tarefas/:path*` a `/login` se não houver cookie; defina `private, no-store` no redirecionamento. Deixe `/api` fora do matcher. A presença de cookie é uma checagem otimista; a página e a API validam a sessão.
- `lib/auth/session.ts`: em uma página protegida, valide com `auth.api.getSession({ headers: await headers() })` e chame `redirect('/login')` se faltar sessão. Com Cache Components, faça a leitura em um componente assíncrono sob `<Suspense>`, sem cache compartilhado.
- `lib/auth-client.ts`: use `createAuthClient()` de `better-auth/react` na mesma origem. Chame `signUp.email`, `signIn.email` e `signOut`, trate `result.error` e navegue no sucesso. Em logout, uma navegação completa para `/login` descarta o cache da sessão anterior.
