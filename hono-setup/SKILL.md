---
name: hono-setup
description: Use when planning or initializing a Bun/Hono API setup and deciding which focused Hono skills to apply for foundation, errors, JWT auth, validation, modules, or Prisma persistence.
---

# Hono Setup

Use this as the orchestration skill for Bun/Hono API projects. It should decide which responsibility-specific Hono skills are needed, then apply only those skills.

Do not put full implementation details here. This skill owns the sequence and boundaries between setup responsibilities.

## Responsibility Map

- `hono-api-foundation`: base Bun/Hono HTTP app, `createApp()`, `createRouter()`, config, CORS, logger, rate limiting, health route, server startup, and route mounting order.
- `hono-error-contract`: shared API error response shape, typed app errors, global `app.onError()`, and global `app.notFound()`.
- `hono-jwt-setup`: JWT helper, Bearer token extraction, auth middleware, `AuthPayload`, route protection, and token signing.
- `hono-zod-validation`: Zod schemas, `@hono/zod-validator`, `c.req.valid()`, and validation conventions.
- `hono-modules-pattern`: domain module shape with routes, controllers, services, schemas, types, and module-local helpers.
- `prisma-sqlite`: Prisma + SQLite setup for Bun/TypeScript projects.
- `hono-prisma-persistence`: bridge between Hono modules and Prisma services, generated Prisma type aliases, Prisma pagination, and Prisma error mapping.

## Default Setup Sequence

For a new API, apply skills in this order:

1. `hono-api-foundation` for the base HTTP application.
2. `hono-error-contract` if the API should return consistent JSON errors.
3. `hono-zod-validation` if routes validate params, query, or body input.
4. `hono-jwt-setup` if the API needs Bearer JWT authentication.
5. `hono-modules-pattern` when adding the first domain module.
6. `prisma-sqlite` only if the project needs SQLite persistence.
7. `hono-prisma-persistence` only if Hono modules should use Prisma-backed services.

## Decision Rules

- If the user asks for a plain Hono starter, use `hono-api-foundation` only.
- If the user asks for standardized errors, API error shape, not-found handling, or exception classes, use `hono-error-contract`.
- If the user mentions JWT, Bearer tokens, login, protected routes, or auth middleware, use `hono-jwt-setup`.
- If the user mentions Zod, `zValidator`, request validation, params, query, or body schemas, use `hono-zod-validation`.
- If the user asks for CRUD endpoints, REST modules, controllers, services, or route organization, use `hono-modules-pattern`.
- If the user asks for Prisma + SQLite setup, migrations, generated Prisma client, or database configuration, use `prisma-sqlite`.
- If the user asks to connect Hono modules to Prisma models, pagination, generated Prisma types, or Prisma error mapping, use `hono-prisma-persistence`.

## Composition Guidance

Keep responsibilities separate when editing a project:

- Base app setup should not import JWT helpers unless auth is being added.
- Base config should not include `JWT_SECRET` or `DATABASE_URL` unless auth or persistence is being added.
- Error handling should define generic HTTP/application errors first; persistence-specific mappings belong in persistence bridge guidance.
- Modules should describe routing and domain boundaries without assuming Prisma.
- Prisma setup should not create Hono routes by itself.

## Minimal Plain Hono Target

A project that only needs a plain API should end near this structure:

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

Add other folders only when the selected responsibility skills require them.

## Verification

After applying the selected skills:

1. Run the project's formatter or linter.
2. Run TypeScript verification if available.
3. Start the dev server.
4. Exercise at least one route, one unknown route, and one protected route if auth was added.
