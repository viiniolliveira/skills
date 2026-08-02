---
name: hono-modules-pattern
description: Use when creating or refactoring Hono domain modules with routes, controllers, services, schemas, types, utils, createRouter(), and clear HTTP/domain boundaries.
---

# Hono Modules Pattern

Use this skill when creating or refactoring HTTP/domain modules in Bun + Hono TypeScript projects.

The pattern is based on domain folders under `src/modules/<module-name>/`, with clear separation between route registration, request handling, validation, domain operations, and module-local types.

This is a personal standard and should be applied consistently across projects. Controllers are part of the default module shape. Routes only register handlers; validation happens inside controllers with Zod `Schema.parse(...)`, not route middleware.

This skill is persistence-agnostic. If the module uses Prisma, apply `hono-prisma-persistence` after this skill. If the module validates requests with Zod, keep schemas in the module and parse them in controllers.

## When To Use

Use this skill when the user asks to:

- Create a new Hono module.
- Add REST endpoints to an existing Hono app.
- Refactor route logic into controller/service/schema files.
- Standardize module boundaries.
- Add pagination, request validation, or persistence-backed services.

For this user's projects, apply this module shape consistently instead of introducing one-off route files.

## Module Shape

Create one folder per domain. The folder name already identifies the module, so use fixed file names inside it:

```txt
src/modules/<module-name>/
├── route.ts
├── controller.ts
├── schema.ts
├── service.ts
├── types.ts
└── utils.ts
```

Use each file for one responsibility:

- `route.ts`: Hono router, route declarations, and handler registration only.
- `controller.ts`: Hono handlers, request parsing, Zod validation, service calls, and HTTP responses.
- `service.ts`: domain operations, persistence calls, ownership checks, and business rules.
- `schema.ts`: request schemas for body, query, and params.
- `types.ts`: module-local types, Prisma aliases, DTOs, options, inputs, and pagination shapes.
- `utils.ts`: small pure helpers reused inside the module.

For HTTP modules, keep `route`, `controller`, `schema`, `service`, and `types` as the standard shape. Create `utils` only when the module has reusable pure helpers.

## Import Rules

Use `@src/*` for source imports outside the current module when the project has that alias.

Use relative imports for local module files:

```ts
import { createResource } from './service';
import type { ResourceCreateInput } from './types';
```

If the module uses generated Prisma types, alias them in `types.ts`. Do not import generated persistence types across controllers and routes directly.

## Router Pattern

Create routers with the project's `createRouter()` helper, usually from `@src/create-app`. This keeps Hono bindings and request variables typed consistently across modules.

Routes should only register handlers. Do not validate request data in `route.ts`, do not use `zValidator()`, and do not call `c.req.valid()` in this pattern.

```ts
import { createRouter } from '@src/create-app';
import {
  createResourceController,
  deleteResourceController,
  getResourceByIdController,
  getResourcesController,
  updateResourceController,
} from './controller';

const resourceRouter = createRouter();

resourceRouter.post('/', createResourceController);
resourceRouter.get('/', getResourcesController);
resourceRouter.get('/:id', getResourceByIdController);
resourceRouter.patch('/:id', updateResourceController);
resourceRouter.delete('/:id', deleteResourceController);

export default resourceRouter;
```

When using Zod validation, keep validation in the controller with `Schema.parse(...)`.

Apply module-specific middleware in `route.ts` when it belongs to the whole router:

```ts
resourceRouter.use(authAdminMiddleware);
```

Protected routes should usually be mounted after global auth in `src/index.ts` unless intentionally public.

## Controller Pattern

Controllers should focus on HTTP concerns only:

- Read params, query, or body from Hono request helpers.
- Validate request data directly with Zod `Schema.parse(...)`.
- Call services.
- Let Zod errors reach the global `errorHandler` from `hono-error-contract`.
- Return `c.json()`.

Keep persistence transforms and business rules out of controllers; put them in services or pure helpers.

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
  deleteResource,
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

export async function deleteResourceController(c: Context) {
  const parsedParams = ResourceParamsSchema.parse(c.req.param());
  await deleteResource(parsedParams.id);

  return c.body(null, 204);
}
```

Validation examples:

```ts
const parsedBody = CreateResourceBodySchema.parse(await c.req.json());
const parsedQuery = GetResourcesQuerySchema.parse(c.req.query());
const parsedParams = ResourceParamsSchema.parse(c.req.param());
```

## Schema Pattern

Schemas validate request data consumed by controllers. Keep request parsing concerns in `schema.ts`, and derive validated input types from them in `types.ts` using `z.infer`.

Schemas are the source of truth for validated inputs. Do not define input types manually in `types.ts` and then align schemas with `satisfies z.ZodType<...>` — this causes duplication and drift.

```ts
import { z } from 'zod';

export const CreateResourceBodySchema = z.object({
  name: z.string().min(1, 'Name is required'),
  description: z.string().optional(),
});

export const UpdateResourceBodySchema = z.object({
  name: z.string().optional(),
  description: z.string().optional(),
});

export const GetResourcesQuerySchema = z.object({
  page: z.coerce.number().int().positive().default(1),
  pageSize: z.coerce.number().int().positive().max(100).default(20),
});

export const ResourceParamsSchema = z.object({
  id: z.string().min(1),
});
```

For query schemas that transform strings into booleans or other domain values, keep the schema focused on producing the controller/service input shape. The corresponding type in `types.ts` should be derived with `z.infer` so it always reflects the schema output.

## Types Pattern

Keep module-specific types in `types.ts`. Use `z.infer` for types that represent validated request data (inputs, queries, params). Use explicit types/interfaces for domain entities, pagination shapes, and internal structures that have no Zod schema.

```ts
import type { z } from 'zod';
import type { Resource as PrismaResource } from '@prisma/client';
import type {
  CreateResourceBodySchema,
  GetResourcesQuerySchema,
  UpdateResourceBodySchema,
} from './schema';

export type Resource = PrismaResource;

export type ResourceCreateInput = z.infer<typeof CreateResourceBodySchema>;
export type ResourceUpdateInput = z.infer<typeof UpdateResourceBodySchema>;
export type GetResourcesOptions = z.infer<typeof GetResourcesQuerySchema>;

export interface PaginatedResources<TResource> {
  data: TResource[];
  meta: {
    page: number;
    pageSize: number;
    total: number;
    totalPages: number;
  };
}
```

Use Prisma aliases for persisted models when the module is Prisma-backed. Use explicit interfaces for pagination, DTOs, and any type that does not come from a Zod schema.

Schema as source of truth for validated inputs; explicit types for domain entities and internal structures.

## Services Pattern

Services own domain operations and persistence calls. They should be easy to call from controllers and tests.

Services receive data already parsed by controllers. They should not read from `Context`, call `c.req`, or parse request schemas. They should still enforce business rules and throw shared app errors such as `NotFoundError`, `ValidationError`, or `ConflictError` when needed.

Use explicit service names:

- `createResource`
- `updateResource`
- `getResources`
- `getResourceById`
- `deleteResource`

Persistence-free example:

```ts
import { NotFoundError } from '@src/common/errors/not-found-error';
import type {
  GetResourcesOptions,
  PaginatedResources,
  Resource,
  ResourceCreateInput,
  ResourceUpdateInput,
} from './types';

const resources = new Map<string, Resource>();

export async function createResource(data: ResourceCreateInput): Promise<Resource> {
  const now = new Date();
  const resource = {
    id: crypto.randomUUID(),
    name: data.name,
    description: data.description ?? null,
    createdAt: now,
    updatedAt: now,
  };

  resources.set(resource.id, resource);

  return resource;
}

export async function updateResource(
  id: string,
  data: ResourceUpdateInput,
): Promise<Resource> {
  const resource = resources.get(id);

  if (!resource) {
    throw new NotFoundError('Resource not found');
  }

  const updated = { ...resource, ...data, updatedAt: new Date() };
  resources.set(id, updated);

  return updated;
}

export async function getResources({
  page,
  pageSize,
}: GetResourcesOptions): Promise<PaginatedResources<Resource>> {
  const all = [...resources.values()];
  const start = (page - 1) * pageSize;
  const data = all.slice(start, start + pageSize);

  return {
    data,
    meta: {
      page,
      pageSize,
      total: all.length,
      totalPages: Math.ceil(all.length / pageSize),
    },
  };
}

export async function getResourceById(id: string): Promise<Resource> {
  const resource = resources.get(id);

  if (!resource) {
    throw new NotFoundError('Resource not found');
  }

  return resource;
}
```

Use a real persistence skill instead of this in-memory example for production data.

For authenticated ownership checks, pass the authenticated user id from the controller to the service and query by both ids:

```ts
export async function getResourceById(userId: string, resourceId: string) {
  const resource = await prisma.resource.findFirst({
    where: {
      id: resourceId,
      userId,
    },
  });

  if (!resource) {
    throw new NotFoundError('Resource not found');
  }

  return resource;
}
```

## Mounting Routes

In `src/index.ts`, import and mount module routers under the app's base path.

```ts
import resourceRouter from '@src/modules/resource/route';

app.route('/resources', resourceRouter);
```

Mount public exceptions before global JWT/auth middleware. Mount protected modules after global auth unless the module applies its own middleware intentionally.

## Checklist

When creating a module, verify:

- The folder is under `src/modules/<module-name>/`.
- Module files use the fixed `route.ts`, `controller.ts`, `schema.ts`, `service.ts`, `types.ts`, and optional `utils.ts` names.
- `route.ts` uses `createRouter()` and only registers controller handlers.
- `route.ts` does not use `zValidator()` or `c.req.valid()`.
- `controller.ts` exists and contains HTTP concerns only.
- Controllers validate body, query, and params with `Schema.parse(...)`.
- Controllers call services with parsed data and return HTTP responses.
- `service.ts` owns domain operations, persistence calls, ownership checks, and business rules.
- `service.ts` imports service input/options types from `types.ts`.
- `schema.ts` contains request schemas for body, query, and params.
- `types.ts` owns module-local types, Prisma aliases, inputs, options, DTOs, and pagination shapes.
- Paginated services return `{ data, meta }` with `page`, `pageSize`, `total`, and `totalPages`.
- Imports use `@src/*` outside the current module and relative imports inside it.
- The router is mounted in the correct auth/public position.
