---
name: hono-error-contract
description: Use when standardizing Hono API errors with AppError classes, consistent JSON error responses, app.onError, app.notFound, unauthorized/forbidden errors, and validation error handling.
---

# Hono Error Contract

Use this skill to add a shared error contract to a Hono API.

This skill owns:

- A stable API error response shape.
- Generic typed application errors.
- Global `app.onError(errorHandler)`.
- Global `app.notFound(notFoundHandler)`.
- Invalid JSON handling.
- Zod validation error responses when validation errors reach the global handler.
- Unauthorized and forbidden errors used by auth/authorization middleware.

Persistence-specific error mapping, such as Prisma `P2025` or `P2002`, belongs in a persistence bridge. In Prisma-backed APIs it is acceptable for the global `errorHandler` to call a small `mapPrismaError()` helper before falling back to `INTERNAL_SERVER_ERROR`.

## Target Structure

```txt
src/common/errors/
  app-error.ts
  error-codes.ts
  not-found-error.ts
  validation-error.ts
  unauthorized-error.ts
  forbidden-error.ts
  conflict-error.ts

src/common/http/
  error-handler.ts
  not-found-handler.ts
```

## Response Shape

All handled errors should return this JSON shape:

```json
{
  "ok": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message"
  }
}
```

Validation errors may add structured details while keeping the same outer shape:

```json
{
  "ok": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request data",
    "issues": [
      {
        "path": "email",
        "message": "Invalid email address",
        "code": "invalid_string"
      }
    ]
  }
}
```

## `src/common/errors/error-codes.ts`

```ts
export const ERROR_CODES = {
  INTERNAL_SERVER_ERROR: 'INTERNAL_SERVER_ERROR',
  VALIDATION_ERROR: 'VALIDATION_ERROR',
  NOT_FOUND: 'NOT_FOUND',
  UNAUTHORIZED: 'UNAUTHORIZED',
  FORBIDDEN: 'FORBIDDEN',
  CONFLICT: 'CONFLICT',
} as const;

export type ErrorCode = (typeof ERROR_CODES)[keyof typeof ERROR_CODES];
```

## `src/common/errors/app-error.ts`

```ts
import { HTTPException } from 'hono/http-exception';
import type { ContentfulStatusCode } from 'hono/utils/http-status';
import type { ErrorCode } from './error-codes';

type AppErrorOptions = {
  code: ErrorCode;
  message: string;
  status: ContentfulStatusCode;
  cause?: unknown;
};

export class AppError extends HTTPException {
  code: ErrorCode;

  constructor({ code, message, status, cause }: AppErrorOptions) {
    super(status, { message, cause });
    this.code = code;
  }
}
```

## Common Error Classes

```ts
// src/common/errors/validation-error.ts
import { AppError } from './app-error';
import { ERROR_CODES } from './error-codes';

export class ValidationError extends AppError {
  constructor(message = 'Invalid data', cause?: unknown) {
    super({
      code: ERROR_CODES.VALIDATION_ERROR,
      message,
      status: 400,
      cause,
    });
  }
}
```

```ts
// src/common/errors/not-found-error.ts
import { AppError } from './app-error';
import { ERROR_CODES } from './error-codes';

export class NotFoundError extends AppError {
  constructor(message = 'Resource not found') {
    super({
      code: ERROR_CODES.NOT_FOUND,
      message,
      status: 404,
    });
  }
}
```

```ts
// src/common/errors/unauthorized-error.ts
import { AppError } from './app-error';
import { ERROR_CODES } from './error-codes';

export class UnauthorizedError extends AppError {
  constructor(message = 'Unauthorized') {
    super({
      code: ERROR_CODES.UNAUTHORIZED,
      message,
      status: 401,
    });
  }
}
```

```ts
// src/common/errors/forbidden-error.ts
import { AppError } from './app-error';
import { ERROR_CODES } from './error-codes';

export class ForbiddenError extends AppError {
  constructor(message = 'Forbidden') {
    super({
      code: ERROR_CODES.FORBIDDEN,
      message,
      status: 403,
    });
  }
}
```

```ts
// src/common/errors/conflict-error.ts
import { AppError } from './app-error';
import { ERROR_CODES } from './error-codes';

export class ConflictError extends AppError {
  constructor(message = 'Conflict', cause?: unknown) {
    super({
      code: ERROR_CODES.CONFLICT,
      message,
      status: 409,
      cause,
    });
  }
}
```

## `src/common/http/error-handler.ts`

```ts
import type { Context } from 'hono';
import { HTTPException } from 'hono/http-exception';
import { ZodError } from 'zod';
import { AppError } from '../errors/app-error';
import { ConflictError } from '../errors/conflict-error';
import { ERROR_CODES } from '../errors/error-codes';
import { NotFoundError } from '../errors/not-found-error';
import { ValidationError } from '../errors/validation-error';

function mapPrismaError(error: unknown): AppError | null {
  if (typeof error !== 'object' || error === null || !('code' in error)) {
    return null;
  }

  const { code } = error as { code: string };

  if (code === 'P2025') {
    return new NotFoundError('Resource not found');
  }

  if (code === 'P2002') {
    return new ConflictError(
      'A resource with the same unique fields already exists',
      error,
    );
  }

  return null;
}

export function appErrorResponse(error: AppError, c: Context) {
  return c.json(
    {
      ok: false,
      error: {
        code: error.code,
        message: error.message,
      },
    },
    error.status,
  );
}

export function errorHandler(err: Error, c: Context) {
  if (err instanceof AppError) {
    return appErrorResponse(err, c);
  }

  if (err instanceof SyntaxError) {
    return appErrorResponse(
      new ValidationError('Invalid JSON in request body', err),
      c,
    );
  }

  if (err instanceof ZodError) {
    return c.json(
      {
        ok: false,
        error: {
          code: ERROR_CODES.VALIDATION_ERROR,
          message: 'Invalid request data',
          issues: err.issues.map((issue) => ({
            path: issue.path.join('.'),
            message: issue.message,
            code: issue.code,
          })),
        },
      },
      400,
    );
  }

  const prismaError = mapPrismaError(err);
  if (prismaError) {
    return appErrorResponse(prismaError, c);
  }

  if (err instanceof HTTPException) {
    return c.json(
      {
        ok: false,
        error: {
          code: ERROR_CODES.INTERNAL_SERVER_ERROR,
          message: err.message,
        },
      },
      err.status,
    );
  }

  console.error(err);

  return c.json(
    {
      ok: false,
      error: {
        code: ERROR_CODES.INTERNAL_SERVER_ERROR,
        message: 'Internal server error',
      },
    },
    500,
  );
}
```

If the target project does not use Prisma, omit `mapPrismaError()` and its `ConflictError`/`NotFoundError` imports. If it does use Prisma globally, keep the mapper in the error handler or import it from the Prisma persistence layer.

## `src/common/http/not-found-handler.ts`

```ts
import type { Context } from 'hono';

export function notFoundHandler(c: Context) {
  return c.json(
    {
      ok: false,
      error: {
        code: 'ROUTE_NOT_FOUND',
        message: 'Route not found',
      },
    },
    404,
  );
}
```

`ROUTE_NOT_FOUND` may remain a string literal for route misses. If the project requires every error code to be typed, add `ROUTE_NOT_FOUND` to `ERROR_CODES` and use it here.

## Hono Integration

Register handlers in the application entrypoint:

```ts
import { errorHandler } from './common/http/error-handler';
import { notFoundHandler } from './common/http/not-found-handler';

app.onError(errorHandler);
app.notFound(notFoundHandler);
```

Register `app.onError(errorHandler)` immediately after creating the Hono app, before middlewares and routes. Register `app.notFound(notFoundHandler)` after all routes and final fallbacks. If the project uses a base app mounted under `/api`, register the handlers on the root app that receives requests.

## Usage

Throw typed errors from controllers, services, and middleware:

```ts
import { NotFoundError } from '@src/common/errors/not-found-error';
import { ValidationError } from '@src/common/errors/validation-error';

if (!entity) {
  throw new NotFoundError('Business not found');
}

if (!input.name) {
  throw new ValidationError('Name is required');
}
```

## Adaptation Notes

- Match import aliases to the target project. Use relative imports if no alias exists.
- Keep messages in the target project language. Prefer English for reusable templates.
- Keep the response shape stable across the API.
- Do not expose raw unknown errors to clients. Log unknown errors server-side and return a generic `INTERNAL_SERVER_ERROR` response.
- Add persistence-specific error mapping only through a small bridge such as `mapPrismaError()`. Do not spread Prisma error-code branches through controllers or services.

## Verification

After adding this structure:

1. Run the project formatter or linter.
2. Run TypeScript verification if available.
3. Test an unknown route and confirm it returns `ROUTE_NOT_FOUND` with status `404`.
4. Test malformed JSON and confirm it returns `VALIDATION_ERROR` with status `400`.
5. Test a thrown `NotFoundError` and confirm it returns `NOT_FOUND` with status `404`.
