---
name: pino-logger
description: Use when implementing or standardizing a backend logger with pino in any Node/Bun service, including environment-based levels, pretty output in development only, structured msg + extra logging, error logging, request-scoped child loggers, and replacing console calls.
---

# Pino Backend Logger

Portable reference for adding a pino logger to any Node or Bun backend.

This skill owns:

- The logger module with environment-based level.
- Pretty output in development and JSON in production.
- A single structured log contract: `msg` + `extra`.
- Error logging with `stack` and normalized error messages.
- Request-scoped child loggers.
- Framework-agnostic HTTP log guidance.

It does not depend on a framework (Express, Fastify, Hono, Bun.serve), an ORM, or any domain-specific library. Adapt import paths only.

## Installation

```sh
bun add pino
bun add -d pino-pretty
```

Equivalents: `npm install pino` / `npm install -D pino-pretty`, `pnpm add pino` / `pnpm add -D pino-pretty`.

`pino` goes in `dependencies`. `pino-pretty` goes in `devDependencies` because production must emit raw JSON and must not depend on the pretty transport. When the production image installs only production dependencies, `pino-pretty` will be absent, which is expected.

Keep both versions pinned to the same major and record them in the lockfile.

## Logger Module

Create `src/lib/logger.ts` (adjust the path to the project convention):

```ts
import { pino } from 'pino'

const isProduction = process.env.NODE_ENV === 'production'

const transport = {
  target: 'pino-pretty',
  options: { colorize: true },
}

export const logger = pino({
  level: process.env.LOG_LEVEL ?? (isProduction ? 'info' : 'debug'),
  ...(isProduction ? {} : { transport }),
})

export default logger
```

Rules:

- Production always emits JSON without colors.
- Development defaults to `debug` and streams through `pino-pretty`.
- `LOG_LEVEL` overrides the default per environment.
- Never enable the pretty transport based on a value that can be wrong in production (missing `NODE_ENV` must fail toward JSON, so set `NODE_ENV=production` in the deployment).
- Avoid custom `serializers` that dump whole request bodies; log identified fields instead.

If the project has a typed config module, read `NODE_ENV`/`LOG_LEVEL` from it instead of `process.env`.

## Log Contract: `msg` + `extra`

Every structured call uses `msg` for the human-readable message and `extra` for diagnostic context:

```ts
import { logger } from '../lib/logger'

// Simple lifecycle event: the only accepted string-only call.
logger.info('Server listening on port 3001')

// Business event
logger.info({
  msg: 'Order created',
  extra: {
    source: 'orders-service',
    function: 'createOrder',
    orderId,
    customerId,
  },
})

// Recoverable failure
logger.warn({
  msg: 'Webhook delivery failed',
  extra: {
    source: 'webhooks',
    function: 'deliver',
    webhookId,
    status,
    error: error instanceof Error ? error.message : error,
  },
})

// Unrecoverable failure
logger.error({
  msg: 'Failed to start server',
  stack: error instanceof Error ? error.stack : undefined,
  extra: {
    source: 'server',
    function: 'start',
  },
})
```

Contract rules:

- `msg` is mandatory whenever the argument is an object.
- A bare string is allowed only for simple lifecycle messages with no diagnostic context.
- All diagnostic context belongs inside `extra`. Do not put context fields at the root of the object.
- `source` (module or file) and `function` (function or method) are mandatory in `extra` for `warn` and `error`, and recommended for `info`.
- `stack` stays at the root when logging an error.
- Inside `extra.error`, store only the normalized message (`error instanceof Error ? error.message : error`), never the raw error object.
- Keep messages stable and greppable. Put variable data in `extra`, not in the message, except for simple lifecycle strings.
- Do not log secrets, tokens, passwords, cookies, full user payloads, or personal data.

## Levels

| Level | Use |
| --- | --- |
| `trace` | Very fine-grained diagnostics, disabled by default. |
| `debug` | Internal flow, cache hits, retries, media/task steps. |
| `info` | Lifecycle and business events worth keeping in production. |
| `warn` | Recoverable failures and client errors (4xx). |
| `error` | Unrecoverable failures and server errors (5xx). |
| `fatal` | The process cannot continue and is about to exit. |

Do not log the same event twice at two levels. When in doubt, prefer `info` for state changes and `debug` for implementation detail.

## Child Loggers

Scope context once per request, job, or connection:

```ts
const log = logger.child({ requestId })

log.info({ msg: 'Processing job', extra: { source: 'jobs', function: 'run', jobId } })
```

Do not rebuild the same context object on every call. Do not keep a child logger alive after its scope ends when it was created per request.

## HTTP Integration

Framework integration is optional. The pattern is the same everywhere: log one line per request with method, path, status, and duration.

```ts
const startedAt = performance.now()

// after the response is produced
const durationMs = Math.round(performance.now() - startedAt)
const entry = {
  msg: 'Request completed',
  extra: { source: 'http', function: 'middleware', method, path, status, durationMs },
}

if (status >= 500) logger.error(entry)
else if (status >= 400) logger.warn(entry)
else logger.info(entry)
```

Adapt the middleware signature to the framework in use. Keep the level mapping: 5xx → `error`, 4xx → `warn`, otherwise `info`. Skip logging health checks and static assets.

## Error Handler Integration

Global error handlers should log through the same contract:

```ts
logger.error({
  msg: 'Unhandled request error',
  stack: error instanceof Error ? error.stack : undefined,
  extra: {
    source: 'error-handler',
    function: 'handle',
    method,
    path,
    status,
    cause: error instanceof Error && error.cause ? String(error.cause) : undefined,
  },
})
```

Do not log the error twice (once in the handler and once in the middleware); pick one place.

## Anti-patterns

Replace these:

| Anti-pattern | Correct form |
| --- | --- |
| `console.log(...)` / `console.error(...)` | `logger.info(...)` / `logger.error(...)` |
| `logger.error({ err: error, msg: '...' })` | `{ msg, stack, extra: { source, function } }` |
| `logger.info({ msg, sessionId, userId })` | `{ msg, extra: { source, function, sessionId, userId } }` |
| `logger.debug(error)` | `{ msg, stack, extra: { source, function } }` |
| `logger.info(\`User ${email} failed\`)` | `{ msg: 'User login failed', extra: { source, function, userId } }` |
| Logging inside tight loops | One aggregated log or `debug` with count |

## Migration

- Replace `console.*` in runtime code first; leave build scripts and CLI tooling alone.
- Migrate existing call sites only in files already being changed. Do not run a project-wide rewrite as part of an unrelated task.
- Keep the diff focused: change the call shape, not the surrounding logic.

## Verification

1. Run the project linter, formatter, and typecheck.
2. Start with `NODE_ENV=production` and confirm output is JSON with no colors.
3. Start with `LOG_LEVEL=error` and confirm `info`/`debug` are suppressed.
4. Search runtime code for `console.` and confirm no matches remain.
5. Inspect a `warn` and an `error` log and confirm `msg`, `extra.source`, `extra.function`, and `stack` are present.
6. Confirm no secret, token, password, cookie, or personal payload appears in any message.
