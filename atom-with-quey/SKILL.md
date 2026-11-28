---
name: atom-with-quey
description: Use when setting up Jotai atomWithQuery with jotai-tanstack-query, TanStack Query v5, QueryClientProvider, queryClientAtom hydration, Next.js client providers, Suspense, mutations, infinite queries, SSR, and devtools.
compatibility: opencode
metadata:
  audience: developers
  difficulty: intermediate
  tags: [jotai, atom-with-query, tanstack-query, react-query, nextjs, bun]
---

# atomWithQuery Setup

Use this skill when the user needs to configure `atomWithQuery` from `jotai-tanstack-query` or combine Jotai atoms with TanStack Query v5 server state.

This skill is intentionally focused only on the `atomWithQuery`/`jotai-tanstack-query` setup extracted from the project setup guide and the official Jotai Query documentation.

## What To Install

`jotai-tanstack-query` supports TanStack Query v5.

Install Jotai, the Jotai TanStack Query extension, TanStack Query core, and React Query:

```bash
bun add jotai jotai-tanstack-query @tanstack/query-core @tanstack/react-query
```

If the project uses pnpm:

```bash
pnpm add jotai jotai-tanstack-query @tanstack/query-core @tanstack/react-query
```

For devtools:

```bash
bun add @tanstack/react-query-devtools
```

## Core Rule

Always ensure `atomWithQuery` and React Query hooks use the same `QueryClient` instance.

Wrap the app with both:

- `QueryClientProvider` from `@tanstack/react-query`
- `Provider` from `jotai/react`

Then hydrate `queryClientAtom` with the same `queryClient` passed to `QueryClientProvider`.

Without this, `atomWithQuery` can use a different `QueryClient` than `useQueryClient()`, causing invalidations and cache updates not to affect Jotai query atoms.

## Next.js App Router Provider

Create a client provider component.

`components/query-client-provider.tsx`

```tsx
"use client"

import type { ReactNode } from "react"
import { QueryClient, QueryClientProvider } from "@tanstack/react-query"
import { Provider } from "jotai/react"
import { useHydrateAtoms } from "jotai/react/utils"
import { queryClientAtom } from "jotai-tanstack-query"

const queryClient = new QueryClient()

function HydrateAtoms({ children }: { children: ReactNode }) {
  useHydrateAtoms(new Map([[queryClientAtom, queryClient]]))
  return children
}

export function AppQueryProvider({ children }: { children: ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      <Provider>
        <HydrateAtoms>{children}</HydrateAtoms>
      </Provider>
    </QueryClientProvider>
  )
}
```

Use `new Map([[queryClientAtom, queryClient]])` with TypeScript to avoid hydration typing issues.

Apply it in the root layout.

`app/layout.tsx`

```tsx
import { AppQueryProvider } from "@/components/query-client-provider"

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <AppQueryProvider>{children}</AppQueryProvider>
      </body>
    </html>
  )
}
```

## Required Project Pattern: Query Keys and Store-Scoped Client

Define and export a domain key factory at the top of each atoms file, after imports and before atom declarations. Use readonly tuples (`as const`) and derive related keys from a shared prefix. Include every request parameter that changes the result.

Reuse these keys in queries, `invalidateQueries`, `setQueryData`, cache removal, and tests. Import the owning domain's factory for cross-domain invalidations; never repeat key literals at call sites. Keep existing cache identities when compatibility requires them; a hierarchy migration must update every consumer and fixture together. Mutation keys identify operations, not cached query results.

Inside atoms, use `get(queryClientAtom)` for cache operations rather than importing a global `queryClient`. Query and mutation atoms should normally omit the optional client argument and use the hydrated store's client. The singleton belongs in provider/bootstrap code, not domain atoms. React Query hooks may use `useQueryClient()` under that same provider.

```ts
import { atomWithMutation, atomWithQuery, queryClientAtom } from "jotai-tanstack-query"
import { createTodo, fetchTodoList } from "../services/todos"

export const todoKeys = {
  all: ["todos"] as const,
  list: () => [...todoKeys.all, "list"] as const,
  detail: (id: string) => [...todoKeys.all, "detail", id] as const,
}

export const todosAtom = atomWithQuery(() => ({
  queryKey: todoKeys.list(),
  queryFn: fetchTodoList,
}))

export const createTodoAtom = atomWithMutation((get) => ({
  mutationKey: [...todoKeys.all, "create"],
  mutationFn: createTodo,
  onSuccess: () =>
    get(queryClientAtom).invalidateQueries({ queryKey: todoKeys.all }),
}))
```

Use the broad prefix to invalidate the domain, or a list/detail factory for a narrow update. Return/await invalidations when `isPending` must include the refetch; use `void` only for intentionally background refreshes. In tests, configure `queryClientAtom` on the test store with the client used to seed/assert the cache.

For a client-only SPA with an explicit store, setting `store.set(queryClientAtom, queryClient)` before rendering `<Provider store={store}>` is a valid alternative to `useHydrateAtoms`. Do not move module-level singletons into SSR request handling; isolate clients/stores per request there.

## API Shape

All exported helpers follow this shape:

```ts
const dataAtom = atomWithSomething(getOptions, getQueryClient)
```

The first parameter returns TanStack Query observer options. The optional second parameter returns a `QueryClient`.

Primary exports:

- `atomWithQuery` for `useQuery`
- `atomWithInfiniteQuery` for `useInfiniteQuery`
- `atomWithMutation` for `useMutation`
- `atomWithSuspenseQuery` for `useSuspenseQuery`
- `atomWithSuspenseInfiniteQuery` for `useSuspenseInfiniteQuery`
- `atomWithMutationState` for `useMutationState`

## Basic atomWithQuery Example

```tsx
import { atom, useAtom } from "jotai"
import { atomWithQuery } from "jotai-tanstack-query"

const userIdAtom = atom(1)

export const userKeys = {
  all: ["users"] as const,
  detail: (id: number) => [...userKeys.all, "detail", id] as const,
}

export const userAtom = atomWithQuery((get) => ({
  queryKey: userKeys.detail(get(userIdAtom)),
  queryFn: async ({ queryKey: [, , id] }) => {
    const response = await fetch(
      `https://jsonplaceholder.typicode.com/users/${id}`,
    )

    if (!response.ok) {
      throw new Error("Failed to fetch user")
    }

    return response.json()
  },
}))

export function UserData() {
  const [{ data, isPending, isError }] = useAtom(userAtom)

  if (isPending) return <div>Loading...</div>
  if (isError) return <div>Error</div>

  return <div>{JSON.stringify(data)}</div>
}
```

## Incremental Adoption

You can replace an existing `useQuery` call with `atomWithQuery` gradually.

Existing React Query usage:

Define `todoKeys` once at the top of the module and reuse it before and after migration:

```tsx
export const todoKeys = {
  all: ["todos"] as const,
  list: () => [...todoKeys.all, "list"] as const,
}

const { data, isPending, isError } = useQuery({
  queryKey: todoKeys.list(),
  queryFn: fetchTodoList,
})
```

Jotai equivalent:

```tsx
import { useAtom } from "jotai"
import { atomWithQuery } from "jotai-tanstack-query"

const todosAtom = atomWithQuery(() => ({
  queryKey: todoKeys.list(),
  queryFn: fetchTodoList,
}))

const [{ data, isPending, isError }] = useAtom(todosAtom)
```

## Mutation With Invalidation

Use the shared `QueryClient` when mutations need to invalidate query atoms.

```tsx
import { useMutation, useQueryClient } from "@tanstack/react-query"
import { atomWithQuery } from "jotai-tanstack-query"

type TodoInput = {
  title: string
}

export const todoKeys = {
  all: ["todos"] as const,
  list: () => [...todoKeys.all, "list"] as const,
}

export const todosAtom = atomWithQuery(() => ({
  queryKey: todoKeys.list(),
  queryFn: async () => {
    const response = await fetch("/api/todos")

    if (!response.ok) {
      throw new Error("Failed to fetch todos")
    }

    return response.json()
  },
}))

export function useCreateTodoMutation() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: async (body: TodoInput) => {
      const response = await fetch("/api/todos", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(body),
      })

      if (!response.ok) {
        throw new Error("Failed to create todo")
      }

      return response.json()
    },
    onSuccess: () => {
      void queryClient.invalidateQueries({ queryKey: todoKeys.list() })
    },
  })
}
```

## atomWithMutation Example

Use `atomWithMutation` when the mutation itself should be represented as an atom.

```tsx
import { useAtom } from "jotai"
import { atomWithMutation, queryClientAtom } from "jotai-tanstack-query"

export const postKeys = {
  all: ["posts"] as const,
  list: () => [...postKeys.all, "list"] as const,
}

const createPostAtom = atomWithMutation((get) => ({
  mutationKey: [...postKeys.all, "create"],
  mutationFn: async ({ title }: { title: string }) => {
    const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
      method: "POST",
      headers: { "Content-Type": "application/json; charset=UTF-8" },
      body: JSON.stringify({ title, body: "body", userId: 1 }),
    })

    if (!response.ok) {
      throw new Error("Failed to create post")
    }

    return response.json()
  },
  onSuccess: () =>
    get(queryClientAtom).invalidateQueries({ queryKey: postKeys.all }),
}))

export function CreatePostButton() {
  const [{ mutate, status }] = useAtom(createPostAtom)

  return (
    <div>
      <button onClick={() => mutate({ title: "foo" })}>Create post</button>
      <pre>{JSON.stringify(status, null, 2)}</pre>
    </div>
  )
}
```

## Infinite Query Example

Use `atomWithInfiniteQuery` for paginated data. Provide `initialPageParam` and `getNextPageParam`.

```tsx
import { useAtom } from "jotai"
import { atomWithInfiniteQuery } from "jotai-tanstack-query"

export const postKeys = {
  all: ["posts"] as const,
  infinite: () => [...postKeys.all, "infinite"] as const,
}

const postsAtom = atomWithInfiniteQuery(() => ({
  queryKey: postKeys.infinite(),
  queryFn: async ({ pageParam }) => {
    const response = await fetch(
      `https://jsonplaceholder.typicode.com/posts?_page=${pageParam}`,
    )

    if (!response.ok) {
      throw new Error("Failed to fetch posts")
    }

    return response.json()
  },
  initialPageParam: 1,
  getNextPageParam: (_lastPage, _allPages, lastPageParam) => lastPageParam + 1,
}))

export function Posts() {
  const [{ data, fetchNextPage, isPending, isError }] = useAtom(postsAtom)

  if (isPending) return <div>Loading...</div>
  if (isError) return <div>Error</div>

  return (
    <>
      {data.pages.map((page, index) => (
        <div key={index}>
          {page.map((post: { id: number; title: string }) => (
            <div key={post.id}>{post.title}</div>
          ))}
        </div>
      ))}
      <button onClick={() => fetchNextPage()}>Next</button>
    </>
  )
}
```

## Suspense Example

Use `atomWithSuspenseQuery` when the consuming tree is wrapped in Suspense and should not branch on loading state inside the component.

```tsx
import { atom, useAtom } from "jotai"
import { atomWithSuspenseQuery } from "jotai-tanstack-query"

const userIdAtom = atom(1)

export const userKeys = {
  all: ["users"] as const,
  detail: (id: number) => [...userKeys.all, "detail", id] as const,
}

const userAtom = atomWithSuspenseQuery((get) => ({
  queryKey: userKeys.detail(get(userIdAtom)),
  queryFn: async ({ queryKey: [, , id] }) => {
    const response = await fetch(
      `https://jsonplaceholder.typicode.com/users/${id}`,
    )

    if (!response.ok) {
      throw new Error("Failed to fetch user")
    }

    return response.json()
  },
}))

export function UserData() {
  const [{ data }] = useAtom(userAtom)

  return <div>{JSON.stringify(data)}</div>
}
```

## SSR Notes

All query atoms can be used in SSR apps such as Next.js and Gatsby.

Use the same approaches supported by TanStack Query:

- Hydration APIs for prefetched server data
- `initialData` for simple SSR data injection

For Next.js App Router, keep the Jotai/TanStack provider in a client component and render it from the server `layout.tsx`.

## Error Handling

Fetch errors should be thrown from the `queryFn` or `mutationFn`.

Query errors can be handled through returned status fields like `isError`, or caught by an Error Boundary depending on the query mode and component tree.

## Devtools Setup

Install devtools and render `ReactQueryDevtools` inside `QueryClientProvider`.

```tsx
"use client"

import type { ReactNode } from "react"
import { QueryClient, QueryClientProvider } from "@tanstack/react-query"
import { ReactQueryDevtools } from "@tanstack/react-query-devtools"
import { Provider } from "jotai/react"
import { useHydrateAtoms } from "jotai/react/utils"
import { queryClientAtom } from "jotai-tanstack-query"

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: Number.POSITIVE_INFINITY,
    },
  },
})

function HydrateAtoms({ children }: { children: ReactNode }) {
  useHydrateAtoms(new Map([[queryClientAtom, queryClient]]))
  return children
}

export function AppQueryProvider({ children }: { children: ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      <Provider>
        <HydrateAtoms>{children}</HydrateAtoms>
      </Provider>
      <ReactQueryDevtools />
    </QueryClientProvider>
  )
}
```

## Migration Reminder

Modern `jotai-tanstack-query` returns a single atom.

Use this:

```tsx
const dataAtom = atomWithQuery(() => ({
  queryKey: todoKeys.list(),
  queryFn: fetchTodoList,
}))

const [{ data, isPending, isError }] = useAtom(dataAtom)
```

Do not use the older tuple form:

```tsx
const [dataAtom, statusAtom] = atomsWithQuery(() => ({
  queryKey: todoKeys.list(),
  queryFn: fetchTodoList,
}))
```
