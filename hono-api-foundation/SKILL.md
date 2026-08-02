---
name: hono-api-foundation
description: Use when creating the base Bun/Hono API foundation with createApp/createRouter, typed AppEnv, config, CORS, logger, rate limiting, health routes, and Bun.serve startup.
---

# Hono API Foundation

Use this skill to create the base HTTP application shape for a Bun/Hono TypeScript API.

This skill owns only the foundation:

- `createRouter()` and `createApp()` helpers.
- Shared typed Hono environment shape.
- Centralized config for base runtime values.
- CORS middleware.
- Rate limit middleware.
- Hono logger.
- Health route.
- Route mounting order.
- `Bun.serve()` startup.

Do not add JWT, Prisma, domain modules, or detailed error classes from this skill. Use focused skills for those responsibilities.

## Dependencies

```bash
bun add hono hono-rate-limiter
bun add -d @types/bun typescript
```

## Target Structure

```txt
src/
  common/
    middlewares/
      cors.ts
      rate-limit.ts
  config.ts
  create-app.ts
  index.ts
```

If `hono-error-contract` is also used, add `src/common/errors/*` and `src/common/http/*` from that skill.

If `hono-jwt-setup` is also used, add auth variables and middleware from that skill.

## `src/config.ts`

Keep base config small. Add auth or database values only when those responsibilities are implemented.

```ts
interface Config {
  port: number;
  publicUrl: string;
}

export const config: Config = {
  port: Number(process.env.PORT) || 3001,
  publicUrl: process.env.PUBLIC_URL || '',
};
```

## `src/create-app.ts`

Start with a Hono-only environment type. Extend it later when auth, bindings, or request variables are added.

```ts
import { Hono } from 'hono';

export type AppEnv = {
  Bindings: Record<string, never>;
  Variables: Record<string, never>;
};

export function createRouter() {
  return new Hono<AppEnv>({
    strict: false,
  });
}

export default function createApp() {
  return createRouter();
}
```

When another skill adds variables, extend the same `AppEnv` instead of creating a parallel env type.

## `src/common/middlewares/cors.ts`

```ts
import { cors } from 'hono/cors';

export const corsMiddleware = cors({
  origin: [
    'http://localhost:3000',
    'http://localhost:3001',
    'http://localhost:4111',
    'http://localhost:5173',
  ],
  allowHeaders: ['Content-Type', 'Authorization'],
  allowMethods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  exposeHeaders: ['Content-Length'],
  maxAge: 600,
  credentials: true,
});
```

Adapt `origin` to the target project. Add public tunnel URLs only when the project actually uses them.

If the project needs custom client headers, extend `allowHeaders`.

## `src/common/middlewares/rate-limit.ts`

```ts
import type { Context } from 'hono';
import { rateLimiter } from 'hono-rate-limiter';

export const rateLimitMiddleware = rateLimiter({
  windowMs: 10 * 1000,
  limit: 60,
  keyGenerator: (ctx: Context) => ctx.req.header('x-forwarded-for') ?? '',
  handler: (ctx: Context) => {
    return ctx.json(
      { message: 'Too many requests, please try again later.' },
      429,
    );
  },
});
```

If `hono-error-contract` is used, match the rate-limit response shape to the shared API error contract.

## `src/index.ts`

```ts
import { logger } from 'hono/logger';
import { errorHandler, notFoundHandler } from './common';
import { corsMiddleware } from './common/middlewares/cors';
import { rateLimitMiddleware } from './common/middlewares/rate-limit';
import { config } from './config';
import createApp from './create-app';

const app = createApp().basePath('/api');

app.onError(errorHandler);

app.use('*', logger());
app.use('*', corsMiddleware);
app.use('*', rateLimitMiddleware);

app.get('/health', (c) => {
  return c.json({ ok: true });
});

// Mount public routes here before auth when auth is added.
// Mount protected routes after auth when auth is added.

app.notFound(notFoundHandler);

Bun.serve({
  fetch: app.fetch,
  port: config.port,
});

console.log(`http://localhost:${config.port}`);
```

If `hono-error-contract` is not used, omit the `errorHandler`/`notFoundHandler` imports and calls. If the project does not have a barrel export at `./common`, import from `./common/http/error-handler` and `./common/http/not-found-handler` instead.

## Middleware Order

Use this order by default:

1. `createApp()`.
2. `app.onError(errorHandler)` from `hono-error-contract`, if used.
3. `logger()`.
4. `corsMiddleware`.
5. Global `rateLimitMiddleware`, unless a route must bypass global rate limiting.
6. Public routes that do not need auth.
7. Global `authMiddleware`, if the API is protected by default.
8. Protected module routes.
9. Final static/frontend fallbacks, if the backend serves a frontend build.
10. `app.notFound(notFoundHandler)` from `hono-error-contract`, if used.
11. `Bun.serve()`.

Reasoning:

- CORS should run before auth so browsers receive proper CORS responses.
- Rate limiting should usually protect both public and protected routes.
- Webhooks or provider callbacks can bypass global rate limits only when they have route-specific validation or limits.
- Public routes should be mounted before global auth when they must stay public.
- `app.onError()` should be registered before request handling begins so errors thrown by middleware and routes share the same contract.
- `app.notFound()` should be registered after routes and final fallbacks so it only handles true misses.

## Adding Other Responsibilities

- Add `hono-error-contract` before routes start throwing typed errors.
- Add `hono-jwt-setup` before mounting protected routes.
- Add `hono-modules-pattern` when the app needs domain route modules.
- Add `hono-zod-validation` when modules validate request input.
- Add Prisma skills only when persistence is required.

## Verification

Run the development server:

```bash
bun run dev
```

Verify the server starts and prints the local URL.

Test health:

```bash
curl -i http://localhost:3001/api/health
```

Test CORS preflight if needed:

```bash
curl -i -X OPTIONS http://localhost:3001/api/health \
  -H 'Origin: http://localhost:5173' \
  -H 'Access-Control-Request-Method: GET'
```

Expected result: CORS headers are present.
