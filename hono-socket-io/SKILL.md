---
name: hono-socket-io
description: Use when adding Socket.IO realtime support to Bun/Hono APIs, especially with @socket.io/bun-engine, /api/ws, src/realtime/server.ts, handlers.ts, publisher.ts, and Hono + Bun.serve integration.
---

# Hono Socket.IO Realtime Pattern

Use this skill when a Bun + Hono API needs Socket.IO realtime events with a clean separation between HTTP modules and realtime infrastructure.

This pattern is designed for projects where Hono handles REST routes and Bun's native server handles the Socket.IO Engine.IO upgrade path.

## When To Use

Use this skill when the user asks to:

- Add Socket.IO to a Hono API.
- Add websocket/realtime events to a Bun server.
- Use `@socket.io/bun-engine` with `Bun.serve`.
- Create `/api/ws` for Socket.IO.
- Emit domain events to channels/rooms.
- Refactor socket code out of `src/modules/*/route.ts`.
- Structure Socket.IO with `src/realtime/server.ts`, `handlers.ts`, and `publisher.ts`.

Do not put Socket.IO setup inside `src/modules/<module>/route.ts`. Module routes are for Hono routers. Socket.IO is realtime infrastructure.

## Dependencies

Install:

```bash
bun add socket.io @socket.io/bun-engine
```

If the app needs horizontal scaling across multiple server instances, also install Redis support:

```bash
bun add ioredis @socket.io/redis-adapter
```

For browser clients, use one of:

```html
<script src="https://cdn.socket.io/4.8.1/socket.io.min.js"></script>
```

or:

```bash
bun add socket.io-client
```

## Recommended Structure

```txt
src/
├── realtime/
│   ├── server.ts
│   ├── handlers.ts
│   └── publisher.ts
├── modules/
│   └── <domain>/
│       ├── route.ts
│       ├── controller.ts
│       ├── service.ts
│       └── types.ts
└── index.ts
```

Responsibilities:

- `src/realtime/server.ts`: create and export `io`, `engine`, and `websocket`.
- `src/realtime/handlers.ts`: register socket lifecycle/event handlers.
- `src/realtime/publisher.ts`: expose domain-specific publish functions.
- `src/index.ts`: route `/api/ws` to `engine.handleRequest` and pass `websocket` into `Bun.serve`.
- Domain services call publisher functions, not `io` directly.

## Server Setup

Create `src/realtime/server.ts`:

```ts
import { Server as Engine } from '@socket.io/bun-engine';
import { Server } from 'socket.io';

const corsOrigins = [
  'http://localhost:3000',
  'http://localhost:3001',
  'http://localhost:4111',
  'http://localhost:5173',
];

const io = new Server({
  path: '/api/ws',
  cors: {
    origin: corsOrigins,
  },
  pingInterval: 15000,
  pingTimeout: 10000,
});

const engine = new Engine({
  cors: {
    origin: corsOrigins,
  },
});

io.bind(engine);

const { websocket } = engine.handler();

export { engine, io, websocket };
```

Notes:

- `io.bind(engine)` is required so Socket.IO receives Engine.IO connections.
- `path: '/api/ws'` must match the browser/client `path` option.
- Export `websocket` from `engine.handler()` and pass it to `Bun.serve`.

## Optional Redis Adapter

Use Redis Adapter when there can be more than one application instance handling Socket.IO connections. Without Redis, `io.to(room).emit(...)` only reaches sockets connected to the same process. With Redis Adapter, room joins and broadcasts work across instances.

Install:

```bash
bun add ioredis @socket.io/redis-adapter
```

Create `src/lib/redis.ts`:

```ts
import Redis from 'ioredis';

const redisUrl = process.env.REDIS_URL ?? 'redis://localhost:6379';

const pubClient = new Redis(redisUrl);
const subClient = pubClient.duplicate();

pubClient.on('error', (error) => {
  console.error('Redis pub client error:', error);
});

subClient.on('error', (error) => {
  console.error('Redis sub client error:', error);
});

pubClient.on('ready', () => {
  console.log(`Redis pub client connected: ${redisUrl}`);
});

subClient.on('ready', () => {
  console.log(`Redis sub client connected: ${redisUrl}`);
});

export { pubClient, subClient };
```

Then update `src/realtime/server.ts`:

```ts
import { Server as Engine } from '@socket.io/bun-engine';
import { createAdapter } from '@socket.io/redis-adapter';
import { Server } from 'socket.io';
import { pubClient, subClient } from '@src/lib/redis';

const corsOrigins = [
  'http://localhost:3000',
  'http://localhost:3001',
  'http://localhost:4111',
  'http://localhost:5173',
];

const io = new Server({
  path: '/api/ws',
  cors: {
    origin: corsOrigins,
  },
  pingInterval: 15000,
  pingTimeout: 10000,
});

const engine = new Engine({
  cors: {
    origin: corsOrigins,
  },
});

io.adapter(createAdapter(pubClient, subClient));
io.bind(engine);

const { websocket } = engine.handler();

export { engine, io, websocket };
```

Notes:

- Call `io.adapter(createAdapter(pubClient, subClient))` before `io.bind(engine)`.
- Keep `pubClient` and `subClient` as long-lived singletons.
- Do not create Redis clients inside every request or socket connection.
- Use `REDIS_URL` in production.
- `ioredis` connects lazily by default when created, so no top-level `await connect()` is needed.
- Keep `error` listeners on both clients; otherwise Redis connection errors can be hard to diagnose.

Example `docker-compose.yml` service:

```yaml
services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

Example `.env`:

```env
REDIS_URL="redis://localhost:6379"
```

If the project should support both local single-instance mode and Redis mode, make Redis conditional:

```ts
if (process.env.REDIS_URL) {
  io.adapter(createAdapter(pubClient, subClient));
}
```

But prefer a single clear deployment mode unless the user explicitly needs both.

## Handlers Setup

Create `src/realtime/handlers.ts`:

```ts
import { io } from './server';

export function registerRealtimeHandlers() {
  io.on('connection', (socket) => {
    console.log(`Cliente conectado: ${socket.id}`);

    socket.on('join', (channelId: string) => {
      socket.join(channelId);
      console.log(`${socket.id} entrou no canal ${channelId}`);
    });

    socket.on('disconnect', () => {
      console.log(`Cliente desconectado: ${socket.id}`);
    });
  });
}
```

Register only inbound client events here.

Do not register events that the server emits to the client unless the client is also supposed to emit them back. For example, if the server publishes `webhook:event`, that usually belongs in `publisher.ts`, not in `handlers.ts`.

Example with domain-specific inbound events:

```ts
import { io } from './server';
import type { ChannelMessagePayload } from '@src/types';

export function registerRealtimeHandlers() {
  io.on('connection', async (socket) => {
    console.log(`Cliente conectado: ${socket.id}`);

    socket.on('join', (channelId: string) => {
      socket.join(channelId);
      console.log(`${socket.id} entrou no canal ${channelId}`);
    });

    socket.on('message:add', async (payload: ChannelMessagePayload) => {
      // Validate payload and call a service. Do not put domain persistence inline if it grows.
    });

    socket.on('contact', (sessionId: string) => {
      // Handle contact/session subscription or lookup.
    });

    socket.on('disconnect', () => {
      console.log(`Cliente desconectado: ${socket.id}`);
    });
  });
}
```

For non-trivial inbound events, handlers should validate payloads and call services. Keep persistence/business rules out of `handlers.ts` when possible.

## Publisher Setup

Create domain-specific publishers in `src/realtime/publisher.ts`:

```ts
import type { WebhookEvent } from '../../generated/prisma/client';
import { io } from './server';

export function publishWebhookEvent(publicId: string, event: WebhookEvent) {
  io.to(publicId).emit('webhook:event', event);
}
```

Domain services should import publisher functions:

```ts
import { publishWebhookEvent } from '@src/realtime/publisher';

const event = await prisma.webhookEvent.create({ data });
publishWebhookEvent(publicId, event);
```

This keeps domain modules from depending directly on Socket.IO internals.

## Hono + Bun.serve Integration

In `src/index.ts`:

```ts
import { logger } from 'hono/logger';
import { errorHandler } from './common/http/error-handler';
import { notFoundHandler } from './common/http/not-found-handler';
import { corsMiddleware } from './common/middlewares/cors';
import { rateLimitMiddleware } from './common/middlewares/rate-limit';
import { config } from './config';
import createApp from './create-app';
import { registerRealtimeHandlers } from './realtime/handlers';
import { engine, websocket } from './realtime/server';

const app = createApp().basePath('/api');

app.onError(errorHandler);

app.use('*', logger());
app.use('*', corsMiddleware);
app.use('*', rateLimitMiddleware);

app.get('/health', (c) => {
  return c.json({ ok: true });
});

// app.route('/resources', resourceRouter);

app.notFound(notFoundHandler);

registerRealtimeHandlers();

Bun.serve({
  port: config.port,
  idleTimeout: 90,
  fetch(req: Request, server: any) {
    const url = new URL(req.url);

    if (url.pathname.startsWith('/api/ws')) {
      return engine.handleRequest(req, server);
    }

    return app.fetch(req, server);
  },
  websocket,
});

console.log(`http://localhost:${config.port}`);
```

Important:

- Handle `/api/ws` before `app.fetch`.
- Pass `websocket` to `Bun.serve`.
- Call `registerRealtimeHandlers()` once during startup.
- Keep Hono routes under `app.route(...)`; keep realtime under `src/realtime`.

## Browser Client Example

With CDN:

```html
<script src="https://cdn.socket.io/4.8.1/socket.io.min.js"></script>
<script>
  const socket = io('http://localhost:3001', {
    path: '/api/ws',
    transports: ['websocket'],
  });

  socket.on('connect', () => {
    socket.emit('join', 'channel-id');
  });

  socket.on('webhook:event', (event) => {
    console.log(event);
  });
</script>
```

With `socket.io-client`:

```ts
import { io } from 'socket.io-client';

const socket = io('http://localhost:3001', {
  path: '/api/ws',
  transports: ['websocket'],
});

socket.on('connect', () => {
  socket.emit('join', 'channel-id');
});
```

## Testing With Postman

Socket.IO is not plain WebSocket. Postman can connect only if you speak the Engine.IO/Socket.IO frame protocol manually.

Use URL:

```txt
ws://localhost:3001/api/ws/?EIO=4&transport=websocket
```

Then send as text:

```txt
40
```

This completes the Socket.IO namespace connection and triggers `io.on('connection')`.

Then join a room/channel:

```txt
42["join","channel-id"]
```

Emit a custom client event:

```txt
42["event",{"hello":"world"}]
```

For real testing, prefer `socket.io-client` over Postman.

## Common Mistakes

- Putting Socket.IO setup in `src/modules/socket/route.ts`.
- Forgetting `io.bind(engine)`.
- Forgetting to pass `websocket` into `Bun.serve`.
- Sending Postman messages without first sending `40`.
- Using `ws://localhost:3001/api/ws` without `?EIO=4&transport=websocket` in raw WebSocket clients.
- Registering server-emitted events as inbound handlers.
- Importing `io` directly in domain services instead of using `publisher.ts`.
- Letting Hono handle `/api/ws` before `engine.handleRequest`.
- Adding Redis Adapter after connections are already bound/active.
- Creating Redis clients per socket connection instead of once at startup.
- Expecting Redis Adapter to store message history. It only coordinates broadcasts/rooms across instances.

## Checklist

When implementing this pattern, verify:

- `socket.io` and `@socket.io/bun-engine` are installed.
- If scaling horizontally, `ioredis` and `@socket.io/redis-adapter` are installed.
- `src/realtime/server.ts` exports `io`, `engine`, and `websocket`.
- `io.bind(engine)` is called exactly once.
- If using Redis, `io.adapter(createAdapter(pubClient, subClient))` is called before `io.bind(engine)`.
- `src/realtime/handlers.ts` exports `registerRealtimeHandlers()`.
- `src/realtime/publisher.ts` exposes domain-specific publish functions.
- `src/index.ts` routes `/api/ws` to `engine.handleRequest` before `app.fetch`.
- `Bun.serve` includes `websocket`.
- The client uses the same Socket.IO `path` (`/api/ws`).
- CORS origins include the frontend origin.
- `bun run typecheck` passes.
