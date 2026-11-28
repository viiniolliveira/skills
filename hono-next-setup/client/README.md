# Cliente HTTP e estado do frontend

O cliente consome a API da mesma origem. Para reproduzir a integração numa base que ainda não tem essas bibliotecas:

```sh
bun add axios 'jotai@^3' jotai-tanstack-query@^0.11 '@tanstack/react-query@^5' '@tanstack/query-core@^5' sonner
```

Separe cliente HTTP (`lib/axios.ts`), tratamento de erros (`lib/axios/show-error.ts`), serviços (`services/todos.ts`) e estado (`atoms/todos.ts`).

- Axios usa `baseURL: '/api'`, timeout de 15 s, credenciais e `Accept: application/json`. Os services importam apenas **tipos** do servidor, usam os métodos HTTP do módulo e encaminham o `AbortSignal` nas consultas. A exclusão `204` não tenta ler um DTO.
- O helper de erros de mutação redireciona para `/login` no `401`, e nos demais casos exibe `error.message` do envelope Hono ou a mensagem de fallback no toast. Better Auth mantém tratamento próprio. Para falha de leitura, a tela de referência oferece novo login ou retry conforme o caso.
- `createTodosQueryAtom(userId)` usa uma chave `['todos', 'list', userId]`, com `queryFn` recebendo `signal`. Criação, atualização e exclusão invalidam o prefixo `['todos']` após sucesso. O ID da query key separa caches; não é enviado como prova de autorização.

No provider cliente do App Router, crie um `QueryClient` estável com `useState`. Aninhe `QueryClientProvider` → `Provider` de Jotai → componente que hidrata `queryClientAtom` com o mesmo cliente (`useHydrateAtoms(new Map([[queryClientAtom, queryClient]]))`). Monte a integração no layout e mantenha um `Toaster` para erros de mutação.

```ts
function createTodosQueryAtom(userId: string) {
  return atomWithQuery(() => ({
    queryKey: ['todos', 'list', userId],
    queryFn: ({ signal }) => getTodos(signal),
  }))
}
```

Passe `userId` da sessão verificada à tela e remonte o componente quando a conta mudar (`key={session.user.id}`). Crie o atom da lista uma vez por montagem com `useState(() => createTodosQueryAtom(userId))` e leia com `useAtomValue`.
