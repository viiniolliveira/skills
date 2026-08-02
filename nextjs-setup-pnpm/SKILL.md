---
name: nextjs-setup-pnpm
description: Guia de configuração inicial para projetos Next.js utilizando Bun, Shadcn UI, Prisma, Better-Auth, Hono, Docker e Docker Compose.
compatibility: opencode
metadata:
  audience: developers
  difficulty: intermediate
  tags: [nextjs, pnpm, shadcn-ui, prisma, better-auth, hono, docker, docker-compose]
---


# 🚀 Project Setup Guide
  

Documentação de configuração inicial para projetos Next.js utilizando pnpm, Shadcn UI, Prisma, Better-Auth, Hono, Docker e Docker Compose.

## 📋 Tabela de Conteúdos
- [Shadcn UI & Themes](#shadcn-ui--themes)
- [React Hook Form & Zod](#react-hook-form--zod)
- [Jotai & Tanstack Query](#jotai--tanstack-query)
- [Prisma (Postgres)](#prisma-postgres---orm)
- [Better-Auth](#better-auth)
- [Hono API](#hono-api)
- [Scripts](#package-scripts)
- [Docker & Docker Compose](#docker--docker-compose)

  

---

## Shadcn UI & Themes

Inicialize o Shadcn e adicione suporte a temas.

```bash
pnpm dlx shadcn@latest init
pnpm add next-themes
```

### 1. Configurar Theme Provider

Crie o arquivo do provedor de tema:

`components/theme-provider.tsx`

```tsx

"use client"

  

import * as React from "react"
import { ThemeProvider as NextThemesProvider } from "next-themes"

export function ThemeProvider({
  children,
  ...props

}: React.ComponentProps<typeof NextThemesProvider>) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>
}

```

  

### 2. Aplicar no Layout

  

Envolva sua aplicação no `layout.tsx`:

  

`app/layout.tsx`

```tsx

import { ThemeProvider } from "@/components/theme-provider"

export default function RootLayout({ children }: RootLayoutProps) {
  return (

    <>
      <html lang="en" suppressHydrationWarning>
        <head />
        <body>
          <ThemeProvider
            attribute="class"
            defaultTheme="system"
            enableSystem
            disableTransitionOnChange
          >
            {children}
          </ThemeProvider>
        </body>
      </html>
    </>
  )
}

```

  

---

  

## React Hook Form & Zod

  

Instalação das bibliotecas de formulário e validação.

  

```bash
pnpm add react-hook-form zod @hookform/resolvers
```

  

### Exemplo de Uso

  

**Definição do Schema:**

  

```tsx

import { z } from 'zod';


const loginSchema = z.object({
  email: z.string().email("Invalid email address"),
  password: z.string().min(8, "Password must be at least 8 characters long"),

});

  
// Tipo inferido (opcional)
type LoginFormValues = z.infer<typeof loginSchema>;

```

  

**Componente de Formulário:**

  

```tsx

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';

  
const LoginForm = () => {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<LoginFormValues>({
    resolver: zodResolver(loginSchema),

  }); 
  const onSubmit = (data: LoginFormValues) => console.log(data);
  return (

    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <input {...register("email")} placeholder="Email" />
        {errors.email && <span>{errors.email.message}</span>}
      </div>
      <div>
        <input type="password" {...register("password")} placeholder="Password" />
        {errors.password && <span>{errors.password.message}</span>}
      </div>
      <button type="submit">Log In</button>
    </form>

  );

};

```

  

---

  

## Jotai & Tanstack Query

  

Gerenciamento de estado global e server-state.

  

```bash
pnpm add jotai
pnpm add jotai-tanstack-query @tanstack/query-core
pnpm add @tanstack/react-query
```

  

### 1. Configurar Provider

  

`components/query-client-provider.tsx`

```tsx

"use client";

import { QueryClientProvider } from "@tanstack/react-query";
import { QueryClient } from "@tanstack/query-core";
import { Provider } from "jotai";
import { useHydrateAtoms } from "jotai/react/utils";
import { queryClientAtom } from "jotai-tanstack-query";

const queryClient = new QueryClient();

const HydrateAtoms = ({ children }: { children: React.ReactNode }) => {
  useHydrateAtoms(new Map([[queryClientAtom, queryClient]]));
  return children;

};

  

export default function QueryClientProviderLayout({

  children,

}: Readonly<{

  children: React.ReactNode;

}>) {

  return (

    <QueryClientProvider client={queryClient}>
      <Provider>
        <HydrateAtoms>
          {children}
        </HydrateAtoms>
      </Provider>
    </QueryClientProvider>
  );
}

```

  

### 2. Aplicar no Layout

  

`app/layout.tsx`

```tsx

// ... imports

  

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {

  return (
    <html lang="en" suppressHydrationWarning>
      <body className={`${geistSans.variable} ${geistMono.variable} antialiased`}>
        <QueryClientProviderLayout>
          <ThemeProvider attribute="class" defaultTheme="light" enableSystem>
            {children}
            <Toaster position="bottom-right" />
          </ThemeProvider>
        </QueryClientProviderLayout>
      </body>
    </html>
  );
}

```

  

---

  

## Prisma (Postgres) - ORM

Configuração do Prisma com adaptador Postgres e geração de cliente customizada.

### 1. Instalação e Init


```bash
pnpm add -d prisma @types/pg
pnpm add @prisma/client @prisma/adapter-pg pg
pnpm dlx prisma init
```

  

### 2. Configuração de Ambiente


`.env`
```env
DATABASE_URL="your_direct_connection_string_here"
```

  

### 3. Schema e Geração

`prisma/schema.prisma`

```prisma
generator client {
  provider   = "prisma-client.js"
  output     = "../generated/prisma"
}

datasource db {
  provider = "postgresql"
}

```

  
**Gerar o cliente:**

```bash
pnpm dlx prisma generate
```

### 4. Configuração do Prisma (Bun)

`prisma.config.ts`
```ts

import { defineConfig, env } from 'prisma/config';

  

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: {
    path: 'prisma/migrations',
    seed: `pnpm run prisma/seed.ts`
  },
  datasource: {
    url: env('DATABASE_URL'),
  },
});

```

  

### 5. Instância do Cliente

`lib/prisma.ts`
```ts

import "dotenv/config";
import { PrismaPg } from '@prisma/adapter-pg'
import { PrismaClient } from '@/generated/prisma/client'

  

const connectionString = `${process.env.DATABASE_URL}` 
const adapter = new PrismaPg({ connectionString })
const prisma = new PrismaClient({ adapter })

export { prisma }

```

  

---

  

## Better-Auth


Autenticação completa integrada ao Prisma.

  

```bash
pnpm add better-auth
```

  

### 1. Configuração de Ambiente

  

`.env`

```env
BETTER_AUTH_SECRET=your-secret-here
BETTER_AUTH_URL=http://localhost:3000
```

  

### 2. Configuração da Lib

  

`lib/auth/auth.ts`
```ts

import { betterAuth } from "better-auth";
import { prismaAdapter } from "better-auth/adapters/prisma";
import { prisma } from "../prisma"; // Importa do seu arquivo lib/prisma.ts
import { nextCookies } from "better-auth/next-js";

  

export const auth = betterAuth({
  database: prismaAdapter(prisma, {
    provider: "postgresql",
  }),

  experimental: {
    joins: true
  },
  emailAndPassword: {
    enabled: true,
  },

  plugins: [nextCookies()],
  session: {
    cookieCache: {
      enabled: true,
      maxAge: 5 * 60, // 5 minutes

    }
  }
});

```

  

### 3. Atualizar o Banco de Dados

  
Gere as tabelas necessárias para o Better-Auth:

```bash
bunx @better-auth/cli@latest generate --config lib/auth/auth.ts -y

# Em seguida, faça o push ou migration do prisma

# bunx prisma db push (Nao rodar esse comando)s

```

  

### 4. Configurando Router

`/app/api/auth/[...all]/route.ts`
```ts
import { auth } from "@/lib/auth"; // path to your auth file
import { toNextJsHandler } from "better-auth/next-js";
  

export const { POST, GET } = toNextJsHandler(auth);

```

  

### 5. Server Actions

  

`lib/auth/actions.ts`

```ts
"use server";
  
import { auth } from "./auth";
import { headers } from "next/headers";

  

export const signUp = async ({ name, email, password }: any) => {
  const result = await auth.api.signUpEmail({
    body: {
      name,
      email,
      password,
      callbackURL: "/dashboard",
    },
  });
  return result;

}

  

export const signIn = async ({ email, password }: any) => {
  const result = await auth.api.signInEmail({
    body: {
      email,
      password,
      callbackURL: "/dashboard",
    },
  });
  return result;

};

  

export async function signOut() {
  await auth.api.signOut({
    headers: await headers(),
  });
  return { success: true };

}

  
export default async function getSession() {
  const session = await auth.api.getSession({
    headers: await headers(),

  });
  return session;

}

  

export async function updateProfile(data: {
  name?: string;
  email?: string;
  currentPassword?: string;
  password?: string;

}) {
  try {
    const session = await auth.api.getSession({
      headers: await headers(),
    });

    if (!session?.user) {
      return { error: "Não autenticado" };
    }

    const currentHeaders = await headers();
    // Update email if changed

    if (data.email && session.user.email !== data.email) {
      await auth.api.changeEmail({
        body: { newEmail: data.email },
        headers: currentHeaders,
      });
    }

    // Update password if provided
    if (data.password && data.currentPassword) {
      await auth.api.changePassword({
        body: {
          newPassword: data.password,
          currentPassword: data.currentPassword,
        },
        headers: currentHeaders,
      });

    }

  

    // Update name if changed

    if (data.name && session.user.name !== data.name) {
      await auth.api.updateUser({
        body: { name: data.name },
        headers: currentHeaders,
      });
    }

  

    return { success: true };
  } catch (error: any) {
    return { error: error.message || "Erro ao atualizar perfil" };
  }
}

```

  

---

  

## Hono API

  

Utilizando Hono como rota de API no Next.js App Router.

```bash
pnpm add hono@latest
```

`app/api/[[...route]]/route.ts`

> **Nota:** É crucial que a pasta se chame `[[...route]]` para capturar todas as rotas da API.

```ts
import { Hono } from 'hono'
import { handle } from 'hono/vercel'

  

const app = new Hono().basePath('/api')

  

app.get('/hello', (c) => {
  return c.json({
    message: 'Hello Next.js!',

  })

})

  

export const GET = handle(app)
export const POST = handle(app)

```

  

---

  

## Dockerfile setup

  

`Dockerfile`

  

```Dockerfile

FROM node:20-alpine AS base

FROM base AS deps

RUN apk add --no-cache libc6-compat

WORKDIR /app


COPY package.json yarn.lock* package-lock.json* pnpm-lock.yaml* .npmrc* ./
RUN \

  if [ -f yarn.lock ]; then yarn --frozen-lockfile; \
  elif [ -f package-lock.json ]; then npm ci; \
  elif [ -f pnpm-lock.yaml ]; then corepack enable pnpm && pnpm i --frozen-lockfile; \
  else echo "Lockfile not found." && exit 1; \
  fi

  
FROM base AS builder

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .
  
RUN \
  if [ -f yarn.lock ]; then yarn run build; \
  elif [ -f package-lock.json ]; then npm run build; \
  elif [ -f pnpm-lock.yaml ]; then corepack enable pnpm && pnpm run build; \
  else echo "Lockfile not found." && exit 1; \
  fi

  

# Production image, copy all the files and run next

FROM base AS runner

WORKDIR /app

ENV NODE_ENV=production
 

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

  
COPY --from=builder /app/public ./public

  

# Automatically leverage output traces to reduce image size

# https://nextjs.org/docs/advanced-features/output-file-tracing

COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
 
USER nextjs
 
EXPOSE 3000

ENV PORT=3000

ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

  

`.dockerignore`

  

```
node_modules
.next
.git
.gitignore
.dockerignore
Dockerfile
.env*.local
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.DS_Store
*.pem
```

  

---

  

## Docker Compose setup

  

`docker-compose.yml`

  

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:17-alpine
    container_name: {project-name}-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: {project-name}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
volumes:
  postgres_data:

# DB_URL=postgresql://postgres:postgres@localhost:5432/{project-name}

```

  

---

  

## Package Scripts

  

Sugestão de scripts para o `package.json`:


```json

{

  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint",
    "db:push": "pnpm dlx prisma db push",
    "db:generate": "pnpm dlx prisma generate",
    "db:start": "docker compose up -d",
    "db:seed": "pnpm dlx prisma db seed",
    "db:studio": "pnpm dlx prisma studio",
    "docker:build": "docker build -t {project-name}-app .",
    "docker:run": "docker run -p 3000:3000 --env-file .env {project-name}",
    "compose:up": "docker compose up -d"
  }
}

```