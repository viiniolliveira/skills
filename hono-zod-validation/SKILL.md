---
name: hono-zod-validation
description: Use when adding Zod request validation to Hono controllers with module-local schema.ts, Schema.parse(...), query/body/params schemas, and the shared hono-error-contract validation response.
---

# Hono Zod Validation

Use this skill when Hono domain modules need request validation for params, query strings, JSON bodies, forms, or headers.

This skill follows the user's `hono-modules-pattern`: validation happens inside controllers with Zod `Schema.parse(...)`. Routes only register handlers. Do not use `zValidator()` or `c.req.valid()` in the default pattern.

This skill owns:

- Installing `zod`.
- Module-local request schema conventions.
- Controller-level request parsing and validation.
- Validation error flow into the shared `hono-error-contract` global handler.
- Type alignment between `schema.ts` and `types.ts`.

## Dependencies

```bash
bun add zod
```

Do not add `@hono/zod-validator` for new modules that follow this pattern. Use it only when maintaining an existing project that already validates in route middleware, or when the user explicitly requests route-level validator middleware.

## Module Schema File

Keep request schemas in the module that consumes them:

```txt
src/modules/<module-name>/schema.ts
```

In the full module pattern, this file sits next to the route, controller, service, and types files:

```txt
src/modules/<module-name>/
├── route.ts
├── controller.ts
├── schema.ts
├── service.ts
├── types.ts
└── utils.ts
```

Use `schema.ts` for request input validation only: body, query, params, forms, and headers. Keep persistence models, DTOs, service inputs, options, and pagination shapes in `types.ts`.

## Schema Pattern

Use clear exported schema names that identify the route input they validate:

```ts
import { z } from 'zod';
import type {
  GetResourcesOptions,
  ResourceCreateInput,
  ResourceUpdateInput,
} from './types';

const BooleanQuerySchema = z
  .enum(['true', 'false'])
  .optional()
  .transform((value) => value === 'true');

export const ResourceParamsSchema = z.object({
  id: z.string().min(1),
});

export const GetResourcesQuerySchema = z.object({
  page: z.coerce.number().int().positive().default(1),
  pageSize: z.coerce.number().int().positive().max(100).default(20),
  includeRelated: BooleanQuerySchema,
}) satisfies z.ZodType<GetResourcesOptions>;

export const CreateResourceBodySchema = z.object({
  name: z.string().min(1, 'Name is required'),
  description: z.string().optional(),
  active: z.boolean().default(false),
}) satisfies z.ZodType<ResourceCreateInput>;

export const UpdateResourceBodySchema = CreateResourceBodySchema.partial().refine(
  (data) => Object.keys(data).length > 0,
  'At least one field is required',
) satisfies z.ZodType<ResourceUpdateInput>;
```

When `satisfies z.ZodType<...>` becomes awkward because of transforms or defaults, prefer schema clarity and keep the canonical service type in `types.ts`.

## Route Pattern

Routes only register handlers. Do not validate request data in `route.ts`.

```ts
import { createRouter } from '@src/create-app';
import {
  createResourceController,
  getResourceByIdController,
  getResourcesController,
  updateResourceController,
} from './controller';

const resourceRouter = createRouter();

resourceRouter.post('/', createResourceController);
resourceRouter.get('/', getResourcesController);
resourceRouter.get('/:id', getResourceByIdController);
resourceRouter.patch('/:id', updateResourceController);

export default resourceRouter;
```

Route files should not import schemas unless a module-specific middleware genuinely needs them. In this pattern, normal request validation belongs in controllers.

## Controller Validation Pattern

Controllers read raw request data, parse it with the module schemas, call services with parsed data, and return HTTP responses.

```ts
import type { Context } from 'hono';
import {
  CreateResourceBodySchema,
  GetResourcesQuerySchema,
  ResourceParamsSchema,
  UpdateResourceBodySchema,
} from './schema';
import {
  createResource,
  getResourceById,
  getResources,
  updateResource,
} from './service';

export async function createResourceController(c: Context) {
  const parsedBody = CreateResourceBodySchema.parse(await c.req.json());
  const resource = await createResource(parsedBody);

  return c.json(resource, 201);
}

export async function getResourcesController(c: Context) {
  const parsedQuery = GetResourcesQuerySchema.parse(c.req.query());
  const resources = await getResources(parsedQuery);

  return c.json(resources);
}

export async function getResourceByIdController(c: Context) {
  const parsedParams = ResourceParamsSchema.parse(c.req.param());
  const resource = await getResourceById(parsedParams.id);

  return c.json(resource);
}

export async function updateResourceController(c: Context) {
  const parsedParams = ResourceParamsSchema.parse(c.req.param());
  const parsedBody = UpdateResourceBodySchema.parse(await c.req.json());
  const resource = await updateResource(parsedParams.id, parsedBody);

  return c.json(resource);
}
```

Use these request helpers before parsing:

```ts
const parsedBody = CreateResourceBodySchema.parse(await c.req.json());
const parsedQuery = GetResourcesQuerySchema.parse(c.req.query());
const parsedParams = ResourceParamsSchema.parse(c.req.param());
```

For forms and headers, keep the same pattern:

```ts
const parsedForm = UploadFormSchema.parse(await c.req.parseBody());
const parsedHeaders = AuthHeadersSchema.parse(c.req.header());
```

## Error Contract Integration

When `hono-error-contract` is installed, let `ZodError` bubble to the global `errorHandler`. Do not catch Zod validation errors in controllers just to format responses.

The global handler should return this shape for validation failures:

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

Only catch a `ZodError` locally when the route intentionally needs a special response that cannot be represented by the shared error contract. Prefer avoiding route-specific validation response formats.

## Types Guidance

Keep canonical module types in `types.ts`:

```ts
export interface ResourceCreateInput {
  name: string;
  description?: string;
  active: boolean;
}

export interface ResourceUpdateInput {
  name?: string;
  description?: string;
  active?: boolean;
}

export interface GetResourcesOptions {
  page: number;
  pageSize: number;
  includeRelated?: boolean;
}
```

Prefer aligning schemas to these types with `satisfies z.ZodType<...>` when practical. Do not make `z.infer` the primary service input type when the module already has clear types in `types.ts`.

`z.infer` is acceptable for small local helper shapes or modules that do not yet have a useful domain type:

```ts
export type ResourceParams = z.infer<typeof ResourceParamsSchema>;
```

## Query And Params Notes

Use coercion for query string values because Hono query params arrive as strings:

```ts
export const GetResourcesQuerySchema = z.object({
  page: z.coerce.number().int().positive().default(1),
  pageSize: z.coerce.number().int().positive().max(100).default(20),
});
```

For booleans, avoid `z.coerce.boolean()` unless the project explicitly accepts JavaScript truthiness semantics. Prefer an explicit enum transform:

```ts
const BooleanQuerySchema = z
  .enum(['true', 'false'])
  .optional()
  .transform((value) => value === 'true');
```

Params should usually be strict and small:

```ts
export const ResourceParamsSchema = z.object({
  id: z.string().min(1),
});
```

If ids are UUIDs, validate that explicitly:

```ts
export const ResourceParamsSchema = z.object({
  id: z.string().uuid(),
});
```

## Update Payloads

For PATCH endpoints, require at least one field when an empty update should be invalid:

```ts
export const UpdateResourceBodySchema = CreateResourceBodySchema.partial().refine(
  (data) => Object.keys(data).length > 0,
  'At least one field is required',
);
```

If create schemas have defaults that should not apply to updates, define the update schema explicitly instead of deriving it from the create schema.

## Legacy `zValidator()` Exception

This user's default pattern does not use `@hono/zod-validator`. Keep this section only for maintenance of projects that already use route-level validation.

If a project already uses `zValidator()`, do not migrate it automatically unless requested. Keep existing route validation in place and preserve the shared error response shape.

```ts
import { zValidator } from '@hono/zod-validator';

resourceRouter.post(
  '/',
  zValidator('json', CreateResourceBodySchema, (result, c) => {
    if (!result.success) {
      return c.json(
        {
          ok: false,
          error: {
            code: 'VALIDATION_ERROR',
            message: 'Invalid request data',
            issues: result.error.issues.map((issue) => ({
              path: issue.path.join('.'),
              message: issue.message,
              code: issue.code,
            })),
          },
        },
        400,
      );
    }
  }),
  createResourceController,
);
```

When working in this legacy style, controllers may read validated values with `c.req.valid()`. Do not introduce `c.req.valid()` into modules that follow the controller-parse pattern.

## Quality Rules

- Keep schemas focused on request input, not database persistence types.
- Keep service and domain types in `types.ts`.
- Use `schema.ts`, not `schemas.ts`, for this module pattern.
- Use `Schema.parse(...)` in controllers.
- Let `ZodError` reach the shared global error handler.
- Use coercion for numeric query strings.
- Use explicit boolean query transforms instead of broad truthiness coercion.
- Keep pagination defaults in query schemas when possible.
- Use `.partial().refine()` for update payloads that require at least one field.
- Avoid route-specific validation response formats unless explicitly required.

## Verification

After adding validation:

1. Run the project formatter or linter.
2. Run TypeScript verification if available.
3. Confirm `route.ts` only registers controller handlers.
4. Confirm `route.ts` does not use `zValidator()` or `c.req.valid()` in new modules.
5. Send invalid body, query, and params and confirm each returns status `400`.
6. Confirm invalid requests return `VALIDATION_ERROR` using the shared error shape.
7. Send valid input and confirm controllers pass parsed values to services.
