# Verificação

Execute as verificações disponíveis no projeto usando Bun: formatter/linter, TypeScript e testes automatizados. Rode o build quando houver script. Não declare sucesso sem executar.

Para testes HTTP, prefira a fábrica da aplicação e `app.request(...)`, sem inicializar um listener. Verifique também pelo endereço real do servidor para cobrir a integração com `Bun.serve`.

| Área | Casos relevantes |
| --- | --- |
| Fundação | Health, URL base, CORS preflight, cota do rate limiter e headers do `429` |
| Erros | Cada classe/código implementado, rota ausente, status preservado, sem vazamento de causa ou stack |
| Validação | Body, params e query válidos/inválidos; JSON malformado e PATCH vazio |
| JWT | Token ausente, malformado, expirado, assinatura inválida, claims inválidas e permissão insuficiente |
| Módulos | Status `200`/`201`/`204`, contrato dos DTOs e erros de domínio |
| Prisma | CRUD, conflitos, recurso ausente, paginação e isolamento entre contas em banco de teste |
| Socket.IO | Conexão autenticada, acesso às rooms, evento publicado e reconexão; Redis entre instâncias se configurado |

Verifique que falhas de domínio ou banco após a autenticação não sejam convertidas em `401` pelo catch do middleware JWT. Use dados e credenciais de teste, preserve o ambiente do usuário e não inicie migrações destrutivas para validar o setup.
