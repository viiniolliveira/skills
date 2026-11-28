# Catálogo de recursos

Referência complementar para `@zappaz/zappaz-lite-sdk@0.1.0`. Reutilize a instância `zappaz` da skill. Opções finais `{signal, timeoutMs}` são opcionais; exemplos alteram dados reais quando executados.

## Mensagens

- `messages.sendText({number, message, linkPreview?, signMessage?, signatureName?})`
- `messages.sendImage({number, source, caption?, fileName?})`
- `messages.sendVideo({number, source, caption?, fileName?, gifPlayback?})`
- `messages.sendAudio({number, source, caption?, asVoiceNote?})`
- `messages.sendDocument({number, source, caption?, fileName?})`
- `messages.sendContact({number, contact: {firstName, lastName, phoneNumber, displayName?, organization?, url?, email?}})`
- `messages.sendLocation({number, location: {degreesLatitude?, degreesLongitude?, name?, address?, url?, comment?}})`
- `messages.editText(id, {text})`, `messages.deleteForEveryone(id)`
- `messages.getMediaBase64(id)`, `messages.getMediaBinary(id, {range?})`

Campos comuns de envio: `mentions?: string[]`, `quoted?: string`, `delay?: number`. A aceitação pelo schema não garante encaminhamento de citação/menções em todos os tipos pelo backend. Defaults de assinatura e link preview são preservados quando omitidos; `signatureName` sozinho não ativa assinatura.

## Grupos

```ts
const grupos = await zappaz.groups.list() // unknown[], sem envelope data
await zappaz.groups.create({ subject: 'Pedidos', participants: ['5511999999999'] })
await zappaz.groups.update('123456789@g.us', { onlyAdminsCanPost: true })
await zappaz.groups.addParticipants('123456789@g.us', ['5511999999999'])
```

Outros métodos: `sendInvite(jid, {number, message?})`, `removeParticipants(jid, string[])`, `promoteParticipants(jid, string[])`, `demoteParticipants(jid, string[])`, `getInviteCode(jid)`, `revokeInviteCode(jid)` e `leave(jid)`. Criação aceita `description?`; atualização aceita `subject?`, `description?`, `onlyAdminsCanPost?` e `onlyAdminsCanEditInfo?`.

Arrays de participantes são diretos, não `{participants: [...]}` nesses métodos. Use JID de grupo terminado em `@g.us`. Resultados complexos são `unknown`; operações podem ter sucesso parcial. Não suponha que toda resposta contenha `data`.

## Perfil e contatos

```ts
const resultado = await zappaz.contacts.isOnWhatsApp('5511999999999@s.whatsapp.net')
if (resultado.isOnWhatsApp === true) {
  // Confirmação explícita; a propriedade pode estar ausente.
}
const foto = await zappaz.profile.getPicture('5511999999999@s.whatsapp.net')
// foto.url e foto.base64, sem envelope data.
```

- `profile.updatePicture({identifier, source})`
- `profile.updateName({name})`
- `profile.updateStatus({status})`
- `contacts.getAbout(jid)` retorna `unknown`
- `contacts.block(jid)`, `contacts.unblock(jid)`

Essas operações afetam o WhatsApp, não a agenda local da Zappaz.

## Privacidade

`privacy.get()` retorna `unknown`. Setters recebem o valor diretamente, não um objeto:

| Método | Valores |
| --- | --- |
| `setLastSeen`, `setProfilePicture`, `setStatus` | `all`, `contacts`, `contact_blacklist`, `none` |
| `setOnline` | `all`, `match_last_seen` |
| `setReadReceipts` | `all`, `none` |
| `setGroupsAdd` | `all`, `contacts`, `contact_blacklist` |
| `setDisappearingMode` | `ONE_DAY`, `ONE_WEEK`, `THREE_MONTHS`, `OFF` |

Exemplo: `await zappaz.privacy.setReadReceipts('none')`. Confirme a intenção antes de alterar privacidade.

## Webhooks e logs

```ts
const pagina = await zappaz.webhooks.list({ page: '1', pageSize: '20' })
// {status, data, page, pageSize, total}; page e pageSize são strings.

const logs = await zappaz.webhooks.listLogs('WEBHOOK_ID', {
  page: '1',
  pageSize: '20',
  event: 'inbound-message.upsert',
})
```

- `webhooks.create({url, events, enabled?, displayName?, headers?, secret?})`
- `webhooks.get(id)`, `webhooks.update(id, input)`, `webhooks.delete(id)`
- `webhooks.getLog(id, logId)` retorna o log diretamente, sem `data`
- `webhooks.retryLog(id, logId)` solicita reenvio real; não é consulta

Create/get/update/retry retornam `{status, data}`; listas incluem paginação. `listLogs` aceita também `status`, `startDate` e `endDate` como strings. Preserve filtros ao paginar; não há paginação automática.

Enviar `events` na atualização redefine eventos omitidos para `false`; enviar `headers` substitui o conjunto adicional. `secret: null` remove o segredo, omiti-lo preserva o existente. Não sobrescreva headers de transporte ou `X-Zappaz-Webhook-Secret` em `headers`.

Respostas de webhook incluem segredos e headers sensíveis: não registre o objeto completo. A sessão precisa estar habilitada. Os 26 nomes de eventos configuráveis são exportados em `WEBHOOK_EVENTS`; configurável não significa necessariamente emitido pelo backend atual. A referência conferida não identificou produtores de `chats.phoneNumberShare` e `group.join-request`.
