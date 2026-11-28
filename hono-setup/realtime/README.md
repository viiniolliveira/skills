# Socket.IO com Bun/Hono

Use este guia somente quando a API standalone precisar de realtime. O caminho Socket.IO é tratado pelo servidor Bun antes do Hono, não por um router de domínio.

```sh
bun add socket.io @socket.io/bun-engine
```

## Responsabilidades

- `src/realtime/server.ts`: cria `io`, `engine` e exporta `websocket`.
- `src/realtime/handlers.ts`: registra conexão, desconexão e eventos recebidos do cliente.
- `src/realtime/publisher.ts`: funções de publicação por domínio; services chamam essas funções em vez de importar `io`.
- `src/index.ts`: registra handlers uma vez e integra Engine.IO ao mesmo `Bun.serve`.

Configuração mínima do servidor:

```ts
import { Server as Engine } from '@socket.io/bun-engine'
import { Server } from 'socket.io'

const io = new Server({ path: '/api/ws' })
const engine = new Engine()
io.bind(engine)
const { websocket } = engine.handler()
export { io, engine, websocket }
```

Configure as origens permitidas no Socket.IO e no Engine.IO conforme o ambiente. No `Bun.serve`, despache o caminho `/api/ws` (incluindo a barra final usada pelo cliente) para `engine.handleRequest(req, server)` antes de `app.fetch(req, server)` e passe `websocket` na configuração. Use a inferência de tipos do Bun; não declare `server: any`.

## Eventos e autorização

Autentique a conexão e autorize a inscrição antes de permitir que um socket entre em uma room privada. Não aceite um ID arbitrário do cliente como prova de acesso. Valide payloads recebidos e chame services para regras de negócio e persistência.

Exemplo mínimo de publisher, após a operação de domínio ter sucesso:

```ts
export function publishResourceChanged(room: string, payload: ResourceDto) {
  io.to(room).emit('resource:changed', payload)
}
```

Use no cliente `socket.io-client` com o mesmo `path: '/api/ws'`. Socket.IO não é WebSocket puro: prefira o client oficial para verificar eventos e reconexão.

## Redis opcional

Com mais de uma instância, use `ioredis` e `@socket.io/redis-adapter`. Crie conexões pub/sub duradouras, configure `io.adapter(createAdapter(pubClient, subClient))` antes de `io.bind(engine)` e trate erros das duas conexões. Use `REDIS_URL` no ambiente; não registre credenciais em logs. Redis coordena broadcasts entre instâncias, não armazena o histórico de mensagens.

Sem Redis, emissões chegam apenas aos clientes daquele processo. Não crie clientes Redis por requisição ou socket. Verifique conexão, inscrição autorizada, recebimento de evento e, se aplicável, broadcast entre instâncias.
