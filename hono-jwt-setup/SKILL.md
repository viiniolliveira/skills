---
name: hono-jwt-setup
description: Use when setting up JWT auth in Hono projects, adding jwt.ts helpers, Bearer token middleware, protected routes, login token signing, AuthPayload, or Hono JWT verification.
---

# Hono JWT Setup

Use this skill when the user wants JWT authentication in a Hono app, especially when they mention `jwt.ts`, `hono/jwt`, Bearer tokens, protected routes, login auth, access tokens, or auth middleware.

This skill owns:

- JWT helper functions around `hono/jwt`.
- Bearer token extraction.
- Typed `AuthPayload` and Hono `Variables.auth`.
- Auth middleware that sets `c.set('auth', payload)`.
- Protected route mounting.
- Access-token signing examples.

It does not own the base Hono app, generic error classes, or database-backed user lookup. Use `hono-api-foundation`, `hono-error-contract`, and persistence skills for those.

## Goal

Set up a small, typed JWT helper and middleware pattern that can be reused in Hono projects without introducing a heavy auth framework.

Default approach:

- Use Hono's built-in `hono/jwt` functions.
- Put the reusable helper in `src/lib/jwt.ts`.
- Keep auth middleware in `src/common/middlewares/auth.ts` or the closest existing auth module.
- Read secrets from the project's config/env layer.
- Store only safe claims in JWT payloads, such as `sub`, `role`, `email`, or tenant/account ids.
- Do not put passwords, tokens, API keys, or sensitive profile data inside JWTs.

## Dependencies

No extra JWT dependency is needed. Hono provides `hono/jwt`.

If the project does not have Hono installed yet, apply `hono-api-foundation` first.

## `src/lib/jwt.ts`

Create this file when the project does not already have an equivalent helper. If a helper exists, adapt it instead of replacing unrelated user code.

```ts
import { decode, sign, verify } from 'hono/jwt';

export type JwtPayload = Parameters<typeof sign>[0];
export type JwtSecret = Parameters<typeof sign>[1];
export type JwtAlgorithm = NonNullable<Parameters<typeof sign>[2]>;
export type JwtHeader = ReturnType<typeof decode>['header'];

export type DecodedJwt<TPayload extends JwtPayload = JwtPayload> = {
  header: JwtHeader;
  payload: TPayload;
};

export type SignJwtOptions = {
  secret: JwtSecret;
  alg?: JwtAlgorithm;
  expiresIn?: number;
  issuer?: string;
  audience?: string | string[];
  subject?: string;
  notBefore?: number;
  issuedAt?: number | false;
};

export type VerifyJwtOptions = {
  secret: JwtSecret;
  alg?: JwtAlgorithm;
  issuer?: string | RegExp;
  audience?: string | string[] | RegExp;
};

export const DEFAULT_JWT_ALGORITHM = 'HS256' satisfies JwtAlgorithm;

const nowInSeconds = () => Math.floor(Date.now() / 1000);
const seconds = (value: number) => Math.floor(value);
const minutes = (value: number) => seconds(value * 60);
const hours = (value: number) => minutes(value * 60);
const days = (value: number) => hours(value * 24);

const fromNow = (duration: number, now = nowInSeconds()) => {
  return now + duration;
};

const signJwt = <TPayload extends JwtPayload>(
  payload: TPayload,
  options: SignJwtOptions,
) => {
  const now = nowInSeconds();
  const claims: JwtPayload = { ...payload };

  if (options.subject !== undefined) {
    claims.sub = options.subject;
  }

  if (options.issuer !== undefined) {
    claims.iss = options.issuer;
  }

  if (options.audience !== undefined) {
    claims.aud = options.audience;
  }

  if (options.issuedAt !== false) {
    claims.iat = options.issuedAt ?? now;
  }

  if (options.notBefore !== undefined) {
    claims.nbf = fromNow(options.notBefore, now);
  }

  if (options.expiresIn !== undefined) {
    claims.exp = fromNow(options.expiresIn, now);
  }

  return sign(claims, options.secret, options.alg ?? DEFAULT_JWT_ALGORITHM);
};

const verifyJwt = async <TPayload extends JwtPayload = JwtPayload>(
  token: string,
  options: VerifyJwtOptions,
) => {
  const payload = await verify(token, options.secret, {
    alg: options.alg ?? DEFAULT_JWT_ALGORITHM,
    iss: options.issuer,
    aud: options.audience,
  });

  return payload as TPayload;
};

const decodeJwt = <TPayload extends JwtPayload = JwtPayload>(
  token: string,
): DecodedJwt<TPayload> => {
  const decoded = decode(token);

  return {
    header: decoded.header,
    payload: decoded.payload as TPayload,
  };
};

const extractBearerToken = (authorization?: string | null) => {
  if (!authorization) {
    return null;
  }

  const [scheme, token, ...rest] = authorization.trim().split(/\s+/);

  if (scheme?.toLowerCase() !== 'bearer' || !token || rest.length > 0) {
    return null;
  }

  return token;
};

export const jwt = {
  sign: signJwt,
  verify: verifyJwt,
  decode: decodeJwt,
  extractBearerToken,
  exp: {
    seconds,
    minutes,
    hours,
    days,
  },
};
```

## Extend Hono Environment Types

Extend the existing `AppEnv` from `src/create-app.ts`. Do not create a parallel env type if the project already has one.

```ts
import type { JwtPayload } from './lib/jwt';

export type AuthPayload = JwtPayload & {
  sub: string;
  role?: 'user' | 'admin';
};

export type AppEnv = {
  Bindings: Record<string, never>;
  Variables: {
    auth: AuthPayload;
  };
};
```

For Bun or Node projects, prefer the project's config module over `c.env`. For Cloudflare Workers, use `c.env.JWT_SECRET`.

## Config

Add JWT config only when auth is implemented:

```ts
interface Config {
  port: number;
  jwt: {
    secret: string;
  };
}

export const config: Config = {
  port: Number(process.env.PORT) || 3001,
  jwt: {
    secret: process.env.JWT_SECRET || '',
  },
};
```

Validate that the secret exists at startup for production apps.

Also add `JWT_SECRET` to `.env.example` or the project's documented env sample if one exists.

## Auth Middleware

If `hono-error-contract` is used, throw `UnauthorizedError` so auth failures match the shared API error shape.

```ts
import { UnauthorizedError } from '@src/common/errors/unauthorized-error';
import { config } from '@src/config';
import { createMiddleware } from 'hono/factory';
import { jwt } from '@src/lib/jwt';
import type { AppEnv, AuthPayload } from '@src/create-app';

export const authMiddleware = createMiddleware<AppEnv>(async (c, next) => {
  const token = jwt.extractBearerToken(c.req.header('Authorization'));

  if (!token) {
    throw new UnauthorizedError();
  }

  try {
    const payload = await jwt.verify<AuthPayload>(token, {
      secret: config.jwt.secret,
    });

    if (!payload.sub) {
      throw new UnauthorizedError();
    }

    c.set('auth', payload);
    await next();
  } catch (error) {
    if (error instanceof UnauthorizedError) {
      throw error;
    }

    throw new UnauthorizedError();
  }
});
```

If the project does not use `hono-error-contract`, return the project's existing unauthorized response shape consistently.

## Protected Routes

Mount public routes before auth and protected routes after auth when the API is protected by default:

```ts
import { authMiddleware } from './common/middlewares/auth';

app.route('/auth', authRouter);

app.use('*', authMiddleware);

app.route('/users', usersRouter);
app.route('/posts', postsRouter);
```

If only one route group is protected, apply middleware to that route group instead of globally.

## Reading Auth In Handlers

```ts
const auth = c.get('auth');
const userId = auth.sub;
```

## Signing Tokens

Use `subject` for the user id and keep custom claims minimal.

```ts
const token = await jwt.sign(
  { role: user.role },
  {
    secret: config.jwt.secret,
    subject: user.id,
    expiresIn: jwt.exp.days(7),
  },
);
```

If issuer or audience matter for the product, add them consistently to both sign and verify:

```ts
const issuer = 'my-api';
const audience = 'my-app';

const token = await jwt.sign(
  {},
  {
    secret: config.jwt.secret,
    subject: user.id,
    issuer,
    audience,
    expiresIn: jwt.exp.hours(2),
  },
);

const payload = await jwt.verify(token, {
  secret: config.jwt.secret,
  issuer,
  audience,
});
```

## Login Route Pattern

Use the project's existing validation, database, and password hashing patterns. Do not invent a new stack if one already exists.

```ts
app.post('/auth/login', async (c) => {
  const body = await c.req.json();
  const user = await findUserByEmail(body.email);

  if (!user) {
    throw new UnauthorizedError('Invalid credentials');
  }

  const validPassword = await verifyPassword(body.password, user.passwordHash);

  if (!validPassword) {
    throw new UnauthorizedError('Invalid credentials');
  }

  const accessToken = await jwt.sign(
    { role: user.role },
    {
      secret: config.jwt.secret,
      subject: user.id,
      expiresIn: jwt.exp.hours(2),
    },
  );

  return c.json({ accessToken });
});
```

If `hono-zod-validation` is used, validate the login body with a schema and read it with `c.req.valid('json')`.

## Implementation Checklist

When applying this skill in a project:

1. Inspect the project structure first.
2. Check whether `hono-api-foundation` or an equivalent app factory already exists.
3. Check existing env handling before adding `process.env` or `c.env` usage.
4. Add or adapt `src/lib/jwt.ts`.
5. Extend the existing `AppEnv` with `Variables.auth`.
6. Add `JWT_SECRET` to config and `.env.example`.
7. Add auth middleware in the closest existing auth/server module.
8. Prefer shared errors from `hono-error-contract` when available.
9. Add login/token-signing only where the project has users/auth flow.
10. Protect routes with global or route-level middleware.
11. Run the project's typecheck and tests when available.

## Quality Rules

- Keep edits minimal and match the project's module layout.
- Prefer the project's existing error response shape.
- Return or throw `401` for missing or invalid tokens.
- Return or throw `403` for authenticated users without required permissions.
- Do not decode tokens for authentication; only `verify` authenticates.
- `decode` is only for non-trusting inspection/debug use.
- Do not add refresh tokens unless the user asks or the existing app already has that flow.
- Do not add cookies unless the user asks for cookie auth. Default to `Authorization: Bearer <token>`.
- Avoid adding new dependencies; Hono already provides `hono/jwt`.
