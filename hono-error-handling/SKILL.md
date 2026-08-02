---
name: hono-error-handling
description: Compatibility alias for Hono error setup. Use hono-error-contract for AppError classes, standardized JSON errors, app.onError, app.notFound, unauthorized/forbidden errors, and validation handling.
---

# Hono Error Handling

This skill is kept as a compatibility alias for older prompts that mention Hono error handling.

For new work, use `hono-error-contract` as the source of truth.

## Responsibility

Delegate to `hono-error-contract` when the user asks for:

- `AppError` or typed HTTP errors.
- `ValidationError`, `NotFoundError`, `UnauthorizedError`, `ForbiddenError`, or `ConflictError`.
- A shared API error response shape.
- Global `app.onError(errorHandler)`.
- Global `app.notFound(notFoundHandler)`.
- Invalid JSON handling.
- Zod validation error formatting.
- Hono `HTTPException` formatting.

## Boundary

Do not implement a separate error contract from this alias. Use `hono-error-contract` as the source of truth.

Prisma-specific errors such as `P2025` or `P2002` should be mapped through the persistence bridge described by `hono-error-contract` and `hono-prisma-persistence`, not through ad hoc controller branches.

Do not add JWT auth responses from this alias. Use `hono-jwt-setup` and make its middleware throw `UnauthorizedError` or return the shared error contract.
