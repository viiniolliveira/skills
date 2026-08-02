---
name: hono-prisma-persistence
description: Use when connecting Hono modules to Prisma services, generated Prisma types, Prisma-backed CRUD, pagination, relation includes, and Prisma error mapping.
---

# Hono Prisma Persistence

Use this skill when a Hono module should use Prisma for persistence.

This skill assumes Prisma is already configured. If Prisma + SQLite setup is needed first, use `prisma-sqlite`.

This skill owns:

- Prisma-backed service functions.
- Generated Prisma type aliases in module `types.ts`.
- Pagination with Prisma.
- Optional relation includes.
- Providing a small Prisma error bridge for the shared API error contract.

It does not own base Hono setup, JWT auth, or route/controller organization. Use `hono-api-foundation`, `hono-jwt-setup`, and `hono-modules-pattern` for those.

## Service Import

Import Prisma from the project's Prisma client module, commonly:

```ts
import { prisma } from '@src/lib/prisma';
```

Match the target project's actual path.

## Generated Type Aliases

If a module uses generated Prisma types, import those types only in `types.ts`, then reexport module-local aliases.

```ts
import type { Resource as PrismaResource } from '../../../generated/prisma/client';
import type {
  ResourceCreateInput as PrismaResourceCreateInput,
  ResourceUpdateInput as PrismaResourceUpdateInput,
} from '../../../generated/prisma/models';

export type Resource = PrismaResource;
export type ResourceCreateInput = PrismaResourceCreateInput;
export type ResourceUpdateInput = PrismaResourceUpdateInput;

export interface GetResourcesOptions {
  page: number;
  pageSize: number;
  includeRelated?: boolean;
}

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

Other files should import these aliases from `./types`.

## CRUD Services

Services own database access and persistence rules.

```ts
import { prisma } from '@src/lib/prisma';
import type {
  GetResourcesOptions,
  PaginatedResources,
  Resource,
  ResourceCreateInput,
  ResourceUpdateInput,
} from './types';

export function createResource(data: ResourceCreateInput): Promise<Resource> {
  return prisma.resource.create({ data });
}

export function updateResource(
  id: string,
  data: ResourceUpdateInput,
): Promise<Resource> {
  return prisma.resource.update({
    where: { id },
    data,
  });
}

export async function getResources({
  page,
  pageSize,
}: GetResourcesOptions): Promise<PaginatedResources<Resource>> {
  const skip = (page - 1) * pageSize;
  const [data, total] = await prisma.$transaction([
    prisma.resource.findMany({
      skip,
      take: pageSize,
      orderBy: { createdAt: 'desc' },
    }),
    prisma.resource.count(),
  ]);

  return {
    data,
    meta: {
      page,
      pageSize,
      total,
      totalPages: Math.ceil(total / pageSize),
    },
  };
}

export function getResourceById(id: string): Promise<Resource | null> {
  return prisma.resource.findUnique({
    where: { id },
  });
}

export function deleteResource(id: string): Promise<Resource> {
  return prisma.resource.delete({
    where: { id },
  });
}
```

Keep direct CRUD services thin. Put persistence transforms in services, not controllers. Extract pure transforms to `utils.ts` when reused or easy to test.

## Optional Include Pattern

When an endpoint supports optional relation inclusion, keep include construction in the service layer.

```ts
function resourceInclude(includeRelated?: boolean) {
  return includeRelated
    ? {
        relatedItems: true,
      }
    : undefined;
}

export function getResourceById(
  id: string,
  options: { includeRelated?: boolean } = {},
) {
  return prisma.resource.findUnique({
    where: { id },
    include: resourceInclude(options.includeRelated),
  });
}
```

## Prisma Error Mapping

If `hono-error-contract` is used, map Prisma errors before returning generic unknown errors. Keep this as a small bridge called by the global `errorHandler`; do not add Prisma error-code branches in controllers.

One minimal approach is adding a helper:

```ts
import { ConflictError } from '@src/common/errors/conflict-error';
import { NotFoundError } from '@src/common/errors/not-found-error';

export function mapPrismaError(error: unknown) {
  if (typeof error !== 'object' || error === null || !('code' in error)) {
    return null;
  }

  const { code } = error;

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
```

Then call it from the project error handler before the generic unknown-error response.

For Prisma-backed APIs, the global error handler may include this helper directly, or import it from a persistence/error-mapping module. For non-Prisma APIs, omit the helper entirely.

Recommended order inside `errorHandler`:

1. Typed `AppError`.
2. Invalid JSON / validation errors.
3. Prisma bridge such as `mapPrismaError()`.
4. Hono `HTTPException` fallback.
5. Unknown error logging and generic `INTERNAL_SERVER_ERROR`.

## Quality Rules

- Keep Prisma access inside services.
- Keep controllers focused on HTTP concerns.
- Do not import generated Prisma types throughout the module; alias them through `types.ts`.
- Keep relation include construction in services.
- Use `$transaction` for list + count pagination.
- Let typed app errors handle missing resources when services return `null`.

## Verification

1. Run Prisma client generation if schema or output changed.
2. Run TypeScript verification if available.
3. Exercise create, list, detail, update, and delete routes if implemented.
4. Trigger a missing record and unique conflict if those paths are mapped.
