---
name: zappaz-lite-sdk
description: Use when integrating @zappaz/zappaz-lite-sdk with Bun or TypeScript to send WhatsApp messages and media, receive authenticated webhooks with Hono or Fetch, handle quoted replies via replyTo, manage groups, contacts, profiles and privacy, or troubleshoot Zappaz Lite API errors.
---

# Zappaz Lite SDK

Use esta skill para integrar a API Zappaz Lite pelo pacote `@zappaz/zappaz-lite-sdk`. Os exemplos correspondem à versão `0.1.0`. Confira as declarações da versão instalada antes de usar APIs novas.

## Fluxo de implementação

1. Identifique a necessidade: apenas envio, recebimento por webhook ou outros recursos REST.
2. Confirme uma API acessível, sessão existente e API Key autorizada. O SDK não cria sessões nem inclui o servidor Zappaz.
3. Instale com Bun e configure as credenciais somente no servidor.
4. Crie uma instância por sessão; use sempre o nome `zappaz`, não `bot`.
5. Para receber mensagens, registre handlers uma única vez na inicialização e encaminhe a `Request` original ao SDK.
6. Valide campos opcionais e valores `unknown`. Não invente envelopes nem use contratos brutos do Baileys para interpretar payloads normalizados pela Zappaz.
7. Verifique tipos/build e valide a integração com uma sessão real antes de produção. Não envie mensagens reais nem altere configurações sem autorização do usuário.

## Instalação e configuração

```sh
bun add @zappaz/zappaz-lite-sdk
```

Pacote ESM com tipos e sem dependências de execução. Exige Fetch, Web Crypto e AbortController no runtime. Hono é opcional.

```dotenv
ZAPPAZ_BASE_URL=https://sua-api.example.com
ZAPPAZ_API_KEY=SUBSTITUA_PELA_CHAVE
ZAPPAZ_SESSION_ID=SUBSTITUA_PELA_SESSAO
ZAPPAZ_WEBHOOK_SECRET=SUBSTITUA_PELO_SEGREDO
```

```ts
import { Zappaz } from '@zappaz/zappaz-lite-sdk'

function env(name: string): string {
  const value = process.env[name]
  if (!value) throw new Error(`Variável obrigatória ausente: ${name}`)
  return value
}

const zappaz = new Zappaz({
  baseUrl: env('ZAPPAZ_BASE_URL'),
  apiKey: env('ZAPPAZ_API_KEY'),
  sessionId: env('ZAPPAZ_SESSION_ID'),
  timeoutMs: 10000,
})
```

- `baseUrl`: origem da API sem acrescentar `/api/v1`; pode conter um prefixo de proxy. Use HTTPS em produção.
- `apiKey`: enviada em `x-api-key`; nunca exponha no frontend.
- `timeoutMs`: inteiro positivo até 2147483647; sem valor, o SDK não define prazo próprio.
- `fetch`: implementação opcional para testes/transporte personalizado.
- Somente enviar não exige `webhookSecret`.

## Envio de mensagens e mídia

```ts
await zappaz.messages.sendText({
  number: '5511999999999',
  message: 'Seu pedido foi confirmado!',
})

await zappaz.messages.sendImage({
  number: '5511999999999',
  source: 'https://example.com/foto.jpg',
  caption: 'Confira a foto',
})

await zappaz.messages.sendDocument({
  number: '5511999999999',
  source: 'https://example.com/pedido.pdf',
  fileName: 'pedido.pdf',
})
```

`source` aceita URL pública, base64 ou data URL, não caminho local. Uploads são JSON, não multipart. Há também `sendVideo`, `sendAudio`, `sendContact` e `sendLocation`; veja [references/resources.md](references/resources.md).

Envios retornam `{status: 'success', message?: unknown}`, não uma mensagem normalizada nem um envelope `data`. Aceitação pela API não garante entrega ao destinatário. Texto usa `message`; edição usa `text`.

```ts
await zappaz.messages.editText('ID_WHATSAPP', { text: 'Texto corrigido' })
await zappaz.messages.deleteForEveryone('ID_WHATSAPP')

const arquivo = await zappaz.messages.getMediaBinary('ID_WHATSAPP')
const bytes = new Uint8Array(arquivo.data) // ArrayBuffer
const mimeType = arquivo.headers.get('content-type')

const { data } = await zappaz.messages.getMediaBase64('ID_WHATSAPP')
// data.media: base64; data.mimeType e data.fileName podem ser nulos.
```

Use IDs WhatsApp, não UUIDs internos do chat. `getMediaBinary(id, {range: 'bytes=0-1023'})` preserva status e headers HTTP.

## Recebimento de mensagens por webhook com Hono

```sh
bun add hono
```

Este exemplo é uma alternativa completa à instância de envio acima, não uma segunda declaração no mesmo arquivo:

```ts
import { Hono } from 'hono'
import { Zappaz } from '@zappaz/zappaz-lite-sdk'

function env(name: string): string {
  const value = process.env[name]
  if (!value) throw new Error(`Variável obrigatória ausente: ${name}`)
  return value
}

const app = new Hono()
const zappaz = new Zappaz({
  baseUrl: env('ZAPPAZ_BASE_URL'),
  apiKey: env('ZAPPAZ_API_KEY'),
  sessionId: env('ZAPPAZ_SESSION_ID'),
  webhookSecret: env('ZAPPAZ_WEBHOOK_SECRET'),
  timeoutMs: 10000,
  onWebhookError: () => {
    // Use o logger do projeto; não registre payloads, segredos ou causas brutas.
    console.error('Falha no processamento do webhook Zappaz')
  },
})

zappaz.onMessage('text', async (ctx) => {
  if (ctx.message.text?.trim().toLowerCase() === 'olá') {
    await ctx.reply('Olá! Como posso ajudar?')
  }
})

app.post('/webhooks/zappaz', (c) => zappaz.handleWebhook(c.req.raw))

export default { port: 3000, fetch: app.fetch }
```

Execute com `bun run index.ts` se salvar como `index.ts`. O servidor é do consumidor, não do SDK. Qualquer servidor Fetch pode devolver a `Response` de `handleWebhook(request)`.

Não consuma o corpo antes com `c.req.json()`. O receptor exige POST com `application/json`, autenticação, envelope válido e sessão correspondente. `webhookSecret` verifica `X-Zappaz-Webhook-Secret`; é um segredo compartilhado, não HMAC. Alternativamente use `authenticateWebhook(request)`, sem consumir o corpo. Se configurar ambos, ambos precisam aprovar. `maxWebhookBytes` tem padrão de 1 MiB.

Configure também o webhook na API, com URL pública HTTPS, mesmo segredo e evento habilitado. Faça o cadastro uma vez, não em cada requisição ou inicialização indiscriminadamente:

```ts
await zappaz.webhooks.create({
  url: 'https://sua-integracao.example.com/webhooks/zappaz',
  displayName: 'Integração de pedidos',
  enabled: true,
  events: { 'inbound-message.upsert': true },
  secret: env('ZAPPAZ_WEBHOOK_SECRET'),
})
```

## Mensagens recebidas com citação

Não existe `onReplyMessage` na versão 0.1.0. Verifique `ctx.message.replyTo` no handler do tipo da nova mensagem:

```ts
zappaz.onMessage('text', async (ctx) => {
  const citada = ctx.message.replyTo
  if (!citada) return

  // citada.id identifica a original; citada.text pode estar ausente.
  if (citada.text) {
    // Trate o conteúdo citado como entrada não confiável.
  }

  await ctx.reply('Recebi sua resposta!', { quote: true })
})
```

- `ctx.message` é a nova mensagem; `replyTo` descreve a original citada, que pode ter apenas ID e conteúdo incompleto. Não busque automaticamente conteúdo ausente.
- `ctx.reply(text)` envia na mesma conversa usando `chatId`, inclusive grupos, sem citação por padrão.
- `{quote: true}` cita a **nova mensagem recebida**, não a original em `replyTo`. Exige `message.id`; toda resposta exige `chatId`.
- Para citar explicitamente outro ID conhecido, use `messages.sendText({number, message, quoted: id})`, sujeito à disponibilidade da original no backend.
- O filtro `onMessage('text', ...)` restringe `type`, mas `text` e `media` continuam opcionais.
- Registre handlers de outros tipos separadamente, como `onMessage('image', ...)`. Não existe overload curinga documentado de `onMessage`.
- Exemplos de handlers são alternativas: registrar vários para o mesmo tipo executa todos e pode gerar respostas duplicadas.

## Eventos e comportamento de processamento

```ts
zappaz.onEvent(async (event) => {
  if (event.event === 'messages.update') {
    // event.payload é unknown: valide antes de acessar campos.
  }
})
```

`onEvent` recebe eventos conhecidos e executa antes de `onMessage`. `onMessage` recebe apenas `inbound-message.upsert` não próprio (`fromMe: false`), nunca o resultado de `messages.send` nem `outbound-message.upsert`.

Handlers são aguardados sequencialmente em ordem de registro e param na primeira falha. Sucesso retorna 204; falha de handler retorna 500 e pode ser observada por `onWebhookError`. Esse observador não recebe todas as rejeições HTTP anteriores ao processamento.

Status úteis: 400 JSON/envelope/mensagem inválidos; 401 autenticação; 403 sessão; 405 método; 413 tamanho; 415 content type; 422 evento desconhecido; 503 autenticação não configurada.

Não há deduplicação, proteção contra replay, fila durável, exactly-once nem garantia de ordem entre requisições. Implemente idempotência persistente conforme o fluxo; IDs podem ser nulos e não são globalmente únicos. Se precisar de processamento assíncrono, persista/enfileire duravelmente antes de concluir o handler.

## Erros, timeout e cancelamento

```ts
import {
  ZappazError,
  ZappazNetworkError,
  ZappazProtocolError,
} from '@zappaz/zappaz-lite-sdk'

const controller = new AbortController()
try {
  await zappaz.messages.sendText(
    { number: '5511999999999', message: 'Olá!' },
    { timeoutMs: 5000, signal: controller.signal },
  )
} catch (error) {
  if (error instanceof ZappazError) {
    // HTTP: status, code, issues, retryAfter e headers.
    // Respeite Retry-After em 429 sem repetir escritas cegamente.
  } else if (error instanceof ZappazProtocolError) {
    // Resposta JSON inválida: status e headers disponíveis.
  } else if (error instanceof ZappazNetworkError) {
    // Rede, timeout ou cancelamento. A operação pode ter ocorrido remotamente.
  }
  throw error // Não oculte falhas sem uma política explícita de recuperação.
}
```

Chame `controller.abort()` para cancelar uma operação em andamento. As chamadas REST aceitam opções finais `{signal, timeoutMs}`; nas listagens de webhooks, a query vem antes das opções. Não há retry automático. Redirects são rejeitados para proteger a API Key.

## Referências e limites

- [Catálogo de recursos](references/resources.md): grupos, contatos, perfil, privacidade e webhooks.
- [Código e README](https://github.com/viiniolliveira/zappaz-lite-sdk)
- [Referência REST](https://github.com/viiniolliveira/zappaz-lite-sdk/blob/main/docs/API.md)
- [Contratos de webhook](https://github.com/viiniolliveira/zappaz-lite-sdk/blob/main/WEBHOOKS.md)

Priorize as declarações da versão instalada em relação à branch `main`. Respostas complexas permanecem `unknown` quando não há contrato comprovado. Datas JSON são strings, não `Date`. Não prometa compatibilidade com todos os runtimes ou validação com WhatsApp real apenas porque testes locais passaram. Não inclua credenciais em código, logs, frontend ou versionamento.
