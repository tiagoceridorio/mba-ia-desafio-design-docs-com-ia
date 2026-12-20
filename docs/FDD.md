# FDD: Webhooks de notificação de mudança de status de pedidos

| Campo | Valor |
|---|---|
| Status | Pronto para implementar, após a revisão dos pontos RFC-N1 a RFC-N4 do [RFC](RFC.md) |
| Data | 20/12/2026 |
| Requisitos | [PRD](PRD.md) |
| Decisões | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) · [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) · [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) · [ADR-004](adrs/ADR-004-at-least-once-com-x-event-id.md) · [ADR-005](adrs/ADR-005-hmac-sha256-secret-por-endpoint.md) · [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| Rastreabilidade | [TRACKER](TRACKER.md) |

**Arquivos novos × existentes.** Os caminhos em `src/modules/webhooks/` e o `src/worker.ts` são arquivos **novos, a criar** por esta feature; todos os outros caminhos citados existem hoje no repositório.

**Convenção deste documento.** Cada regra traz a origem: `[hh:mm] Nome` quando veio da reunião, o caminho do arquivo quando veio do código. O que a reunião não decidiu e este FDD propõe está marcado como **(proposta do FDD)** e entra na revisão com o time.

## 1. Contexto e motivação técnica

Três clientes B2B querem ser avisados quando o status dos pedidos muda, em menos de 10 segundos, em vez de consultar `GET /orders` periodicamente ([09:00] Marcos, [09:02] Marcos). A mudança de status acontece em `OrderService.changeStatus` (src/modules/orders/order.service.ts), dentro de um `prisma.$transaction` que hoje:

1. lê a order com os itens;
2. valida a transição com `canTransition` (src/modules/orders/order.status.ts);
3. debita estoque só em PENDING → PAID (`shouldDebitStock`) e repõe só em PAID/PROCESSING → CANCELLED (`shouldReplenishStock`);
4. atualiza `orders.status` e cria a linha em `order_status_history`.

Uma chamada HTTP ao cliente dentro dessa transação travaria outros pedidos e deixaria sem resposta o caso de cliente fora do ar ([09:04] Bruno). Por isso o evento é gravado numa outbox na mesma transação e enviado por um worker separado ([ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-separado-em-polling.md)).

## 2. Objetivos técnicos

| ID | Objetivo | Medida | Origem |
|---|---|---|---|
| FDD-OT-01 | Avisar o cliente da mudança de status | abaixo de 10 s entre o commit da mudança e o primeiro envio, com o cliente respondendo; medido no p95 (proposta do FDD; a reunião deu só o limite) | [09:02] Marcos |
| FDD-OT-02 | Nenhuma mudança de status sem evento, nenhum evento sem mudança de status | evento gravado na mesma transação; falha na gravação desfaz a mudança | [09:06] Diego, [09:40] Bruno |
| FDD-OT-03 | Cliente fora do ar não perde evento | até 5 retentativas em ~15 h, depois DLQ com replay manual | [09:17] Diego, [09:18] Diego |
| FDD-OT-04 | Cliente verifica origem e integridade | HMAC-SHA256 do corpo com secret por endpoint | [09:22] Sofia |
| FDD-OT-05 | Cliente descarta repetições | `X-Event-Id` único por evento | [09:25] Diego |
| FDD-OT-06 | Impacto pequeno e previsível em `changeStatus` | uma leitura indexada e uma inserção por webhook interessado; nenhuma chamada de rede dentro da transação | [09:04] Bruno |

## 3. Escopo e exclusões

**Dentro:**

- evento `order.status_changed` para os status escolhidos por webhook ([09:33] Marcos, [09:43] Diego);
- CRUD de configuração de webhooks por customer, rotação de secret, histórico de entregas e replay da DLQ ([09:31] Marcos, [09:33] Bruno, [09:34] Marcos, [09:35] Diego, [09:21] Sofia);
- worker em processo separado com retry, backoff e DLQ.

**Fora:**

| ID | Item | Origem |
|---|---|---|
| FDD-FORA-01 | Aviso ao cliente por email quando o webhook falha | [09:37] Larissa |
| FDD-FORA-02 | Painel visual para o cliente | [09:40] Larissa |
| FDD-FORA-03 | Webhooks de entrada (cliente enviando para nós) | [09:02] Marcos |
| FDD-FORA-04 | Rate limiting de saída (observar e decidir depois) | [09:39] Larissa |
| FDD-FORA-05 | Mais de um worker em paralelo | [09:13] Diego |
| FDD-FORA-06 | Arquivamento das linhas entregues da outbox | [09:08] Diego |
| FDD-FORA-07 | Itens do pedido no payload | [09:43] Diego |

## 4. Modelo de dados

Quatro tabelas novas em prisma/schema.prisma. Ids UUID `@db.Char(36)`, como as entidades do schema ([09:51] Larissa; prisma/schema.prisma; a exceção é o contador `OrderNumberSequence`). Os nomes `webhook_outbox` e `webhook_dead_letter` vêm da reunião ([09:06] Diego, [09:18] Diego). Os nomes das outras duas tabelas e as colunas que a reunião não citou são **(proposta do FDD)**.

| ID | Tabela | Colunas principais | Índices |
|---|---|---|---|
| FDD-DADOS-01 | `webhook_endpoints` (url, secret, customer_id e estado ativo: [09:21] Bruno) | `id`, `customer_id` (FK customers), `url`, `secret`, `previous_secret`, `previous_secret_expires_at`, `events` (JSON, lista de `OrderStatus`), `active`, `created_at`, `updated_at` | `customer_id`; `(customer_id, active)` |
| FDD-DADOS-02 | `webhook_outbox` ([09:06] Diego) | `id` (é o `event_id`), `webhook_id` (FK), `order_id`, `event_type`, `payload` (JSON, snapshot), `status` (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`), `attempts`, `next_attempt_at`, `last_error`, `request_id`, `claim_id`, `locked_at`, `created_at`, `delivered_at` | `(status, next_attempt_at)`; `created_at` |
| FDD-DADOS-03 | `webhook_deliveries` (histórico de entregas: [09:34] Marcos) | `id`, `outbox_id` (FK), `webhook_id`, `attempt`, `success`, `status_code`, `response_body` (truncado em 2 KB), `duration_ms`, `error_code`, `created_at` | `(webhook_id, created_at)` |
| FDD-DADOS-04 | `webhook_dead_letter` ([09:18] Diego) | `id`, `outbox_id` (FK), `webhook_id`, `payload`, `failure_reason`, `attempts`, `failed_at`, `replayed_at`, `replayed_by_id` | `webhook_id`; `failed_at` |

Semântica dos status da outbox. A reunião lista «pendente, processando, falhou, entregue» ([09:08] Diego):

- `PENDING`: aguardando envio. Inclui a espera entre retentativas, controlada por `next_attempt_at`.
- `PROCESSING`: o worker pegou o evento e está enviando.
- `FAILED`: falha **permanente**. Toda linha `FAILED` tem uma linha correspondente na `webhook_dead_letter` e sai do polling. Não há outro caminho para `FAILED`.
- `DELIVERED`: o cliente respondeu 2xx.

**Secret.** A secret precisa ser lida pelo worker para assinar, então não pode ser guardada só como hash. **(proposta do FDD)**: guardar a secret cifrada com AES-256-GCM, usando uma chave em variável de ambiente nova (`WEBHOOK_SECRET_KEY`). A proposta está sujeita à revisão de segurança ([09:46] Sofia; RFC, ponto RFC-N1).

## 5. Fluxos detalhados

### 5.1 FDD-FLUXO-01: Criação do evento na outbox (dentro de `changeStatus`)

1. `changeStatus` faz o que já faz hoje (seção 1), até criar a linha em `order_status_history`.
2. Em seguida, ainda no mesmo `tx`, chama `publishWebhookEvent(tx, order, from, to, { requestId })` ([09:41] Bruno, [09:41] Diego). O quinto argumento é **(proposta do FDD)**: o `requestId` vem de `req.id` (src/middlewares/request-logger.middleware.ts), e para chegar até aqui o `OrderController` passa a repassá-lo a `changeStatus`, que ganha um parâmetro opcional.
3. `publishWebhookEvent` busca os `webhook_endpoints` ativos do `order.customerId` cujo `events` contém `to` ([09:34] Bruno: filtrar na inserção).
4. Se não houver nenhum, retorna sem inserir ([09:34] Bruno: «nem insere»).
5. Para cada webhook encontrado, monta o payload (seção 6.3) e insere uma linha em `webhook_outbox` com `status = PENDING`, `next_attempt_at = now()`, `attempts = 0` e o `request_id` da requisição. O payload é um snapshot do momento da inserção ([09:52] Larissa, [09:52] Bruno).
6. Se qualquer inserção falhar, `publishWebhookEvent` captura o erro do Prisma, registra o original no log e lança `WebhookOutboxInsertError` (`WEBHOOK_OUTBOX_INSERT_FAILED`, 500). O `$transaction` desfaz tudo, inclusive a mudança de status e o movimento de estoque ([09:40] Bruno).

Custo dentro da transação: uma leitura indexada por `customer_id` e N inserções, sendo N o número de webhooks interessados. Nenhuma chamada de rede ([09:04] Bruno).

### 5.2 FDD-FLUXO-02: Processamento pelo worker

O worker é o processo `src/worker.ts` (arquivo novo, a criar), iniciado com `npm run worker` ([09:11] Larissa, [09:28] Bruno). A lógica fica em `src/modules/webhooks/webhook.processor.ts` (arquivo novo). O worker cria o seu próprio PrismaClient com `createPrismaClient()` (src/config/database.ts) e usa a mesma `DATABASE_URL` ([09:30] Bruno).

A decisão é ter um worker só ([09:12] Diego). Ainda assim, reinício com sobreposição ou execução acidental de dois processos não pode enviar o mesmo lote duas vezes, então a aquisição é atômica **(proposta do FDD)**:

1. **A cada 2 segundos** ([09:09] Diego), primeiro a **recuperação**: linhas `PROCESSING` com `locked_at` há mais de 5 minutos voltam para `PENDING`. São de um worker que caiu; 5 minutos ficam acima do pior lote, de 20 × 10 s.
2. **Aquisição:** gera um `claim_id` (UUID) e executa, num único comando, `UPDATE webhook_outbox SET status = 'PROCESSING', claim_id = ?, locked_at = now() WHERE status = 'PENDING' AND next_attempt_at <= now() ORDER BY created_at LIMIT 20` (via `$executeRaw`; o MySQL aceita `ORDER BY ... LIMIT` em `UPDATE`). O limite de 20 é **(proposta do FDD)** para o «batch pequeno» de [09:08] Diego.
3. Lê as linhas com aquele `claim_id`. Só elas são processadas, e todas as atualizações seguintes incluem `WHERE claim_id = ?`. Se outro processo recuperou a linha, a atualização não pega nada e o resultado é descartado.
4. Para cada linha, em sequência:
   1. carrega o webhook. URL e secret são lidas na hora do envio, então uma edição de URL ou uma rotação vale também para eventos já pendentes **(proposta do FDD)**. Se o webhook estiver inativo ou removido, vai para a DLQ (5.4) com `WEBHOOK_INACTIVE`, sem envio; um ADMIN pode reprocessar depois de reativá-lo **(proposta do FDD)**;
   2. se não houver secret utilizável (ausente, ou impossível de decifrar com `WEBHOOK_SECRET_KEY`), vai para a DLQ com `WEBHOOK_SECRET_REQUIRED`, sem envio;
   3. serializa o payload. Se passar de 64 KB, vai direto para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`, sem envio ([09:23] Sofia, [09:24] Diego, [09:24] Larissa);
   4. confere o destino contra SSRF (seção 8) e então assina e envia (seção 6.2), com timeout de 10 s ([09:42] Diego);
   5. grava uma linha em `webhook_deliveries` com o resultado;
   6. resposta 2xx: marca `DELIVERED` e `delivered_at`;
   7. qualquer outra resposta, erro de rede ou timeout: segue para o fluxo 5.3.
5. **Desligamento (proposta do FDD):** ao receber SIGTERM ou SIGINT, para de agendar ciclos, espera o item em andamento por até 15 s (acima do timeout de 10 s), desconecta o Prisma e sai. Itens que ficarem `PROCESSING` são recuperados pela regra do passo 1. Implantação: uma instância só, e a nova sobe depois que a antiga parou.

### 5.3 FDD-FLUXO-03: Retry

`attempts` conta as retentativas já agendadas. A política é: 1 envio inicial e até 5 retentativas, no máximo 6 chamadas ([ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)).

| ID | Chamada que falhou | Próxima tentativa em | Origem |
|---|---|---|---|
| FDD-RETRY-01 | envio inicial | +1 min | [09:17] Diego |
| FDD-RETRY-02 | 1ª retentativa | +5 min | [09:17] Diego |
| FDD-RETRY-03 | 2ª retentativa | +30 min | [09:17] Diego |
| FDD-RETRY-04 | 3ª retentativa | +2 h | [09:17] Diego |
| FDD-RETRY-05 | 4ª retentativa | +12 h | [09:17] Diego |
| FDD-RETRY-06 | 5ª retentativa | não há: vai para a DLQ (5.4) | [09:15] Diego |

Na falha com retentativa restante: `attempts += 1`, `status = PENDING`, `next_attempt_at = now() + intervalo`, `last_error = código`. **(proposta do FDD)** Toda resposta fora de 2xx conta como falha, inclusive 4xx, e redirecionamentos não são seguidos. A reunião não classificou os status HTTP. Tratar 400, 404 ou 410 como falha permanente imediata e respeitar `Retry-After` em 429 e 503 fica como evolução, a decidir com dados do histórico de entregas.

### 5.4 FDD-FLUXO-04: DLQ e replay

1. Na falha da 5ª retentativa, e nos casos que vão direto para a DLQ (5.2), numa mesma transação: insere em `webhook_dead_letter` o payload, o `failure_reason` (último código e status HTTP), `attempts` e `failed_at` ([09:18] Diego), e marca a linha da outbox como `FAILED`.
2. **Replay:** `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, só para ADMIN ([09:18] Diego, [09:36] Sofia). Numa transação, primeiro `UPDATE webhook_dead_letter SET replayed_at = now(), replayed_by_id = ? WHERE id = ? AND replayed_at IS NULL`. Se nenhuma linha mudar, responde `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`; isso impede dois replays simultâneos **(proposta do FDD)**. Depois, a linha da outbox volta para `PENDING`, com `attempts = 0` e `next_attempt_at = now()` ([09:18] Diego: «Recoloca na outbox como pendente»), Se o evento falhar de novo, ele gera uma nova linha na DLQ.
3. O replay mantém o mesmo `id` da outbox, ou seja, o mesmo `X-Event-Id`, para o cliente reconhecer a repetição se já tiver recebido o evento ([ADR-004](adrs/ADR-004-at-least-once-com-x-event-id.md)) **(proposta do FDD)**.
4. O log do replay registra quem fez ([09:36] Sofia), no campo `userId` **(proposta do FDD)**.

## 6. Contratos públicos

Todos os endpoints ficam sob `/api/v1`, como as rotas existentes (src/app.ts monta `buildApiRouter` em `/api/v1`), e exigem `Authorization: Bearer <JWT>` (`authenticate`, src/middlewares/auth.middleware.ts). A reunião citou as rotas sem o prefixo ([09:18] Diego, [09:34] Marcos). Os erros seguem o formato do error middleware existente: `{ "error": { "code", "message", "details?" } }` (src/middlewares/error.middleware.ts).

**Headers dos contratos da API:** na requisição, `Authorization: Bearer <JWT>` sempre e `Content-Type: application/json` quando há corpo. Na resposta, `Content-Type: application/json; charset=utf-8` e o `X-Request-Id` que o request-logger já devolve (src/middlewares/request-logger.middleware.ts). `204` não tem corpo.

O `customerId` vem no body ou na query, não do JWT, porque o JWT é do usuário operador ([09:32] Larissa). A escolha entre body e query segue o padrão de `createOrderSchema` e `listOrdersQuerySchema` (src/modules/orders/order.schemas.ts) **(proposta do FDD)**.

### 6.1 Endpoints de configuração e consulta

**FDD-CONTRATO-01. Cadastrar webhook:** `POST /api/v1/webhooks` ([09:31] Marcos)

Request:

```json
{
  "customerId": "6f1c2a4e-1d2b-4c3a-9e8f-0a1b2c3d4e5f",
  "url": "https://hooks.cliente-exemplo.com/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`. A secret aparece só aqui e na rotação ([09:31] Marcos):

```json
{
  "id": "0b6f3c1e-7a2d-4f1b-8c9e-1d2e3f4a5b6c",
  "customerId": "6f1c2a4e-1d2b-4c3a-9e8f-0a1b2c3d4e5f",
  "url": "https://hooks.cliente-exemplo.com/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "c2VjcmV0LWRlLWV4ZW1wbG8tbmFvLXVzYXItZW0tcHJvZA",
  "createdAt": "2026-12-20T12:00:00.000Z"
}
```

Status: `201`; `400 WEBHOOK_INVALID_URL` (URL que não é https, [09:23] Sofia); `400 VALIDATION_ERROR` (lista de eventos vazia ou status inexistente); `401`; `404 WEBHOOK_CUSTOMER_NOT_FOUND`.

**FDD-CONTRATO-02. Listar webhooks de um customer:** `GET /api/v1/webhooks?customerId=<uuid>` ([09:33] Bruno)

Response `200 OK`. A secret nunca é devolvida:

```json
{
  "data": [
    {
      "id": "0b6f3c1e-7a2d-4f1b-8c9e-1d2e3f4a5b6c",
      "customerId": "6f1c2a4e-1d2b-4c3a-9e8f-0a1b2c3d4e5f",
      "url": "https://hooks.cliente-exemplo.com/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-20T12:00:00.000Z",
      "updatedAt": "2026-12-20T12:00:00.000Z"
    }
  ]
}
```

Status: `200`; `400 VALIDATION_ERROR` (sem `customerId`); `401`.

**FDD-CONTRATO-03. Editar webhook:** `PATCH /api/v1/webhooks/:id` ([09:33] Bruno)

Request (todos os campos são opcionais):

```json
{ "url": "https://hooks.cliente-exemplo.com/v2/pedidos", "events": ["PAID", "SHIPPED", "DELIVERED"], "active": false }
```

Response `200 OK`: o mesmo corpo do item da listagem, já atualizado. Status: `200`; `400 WEBHOOK_INVALID_URL`; `400 VALIDATION_ERROR`; `401`; `404 WEBHOOK_NOT_FOUND`.

Como o filtro é aplicado na inserção ([09:34] Bruno), uma mudança de `events` vale só para as próximas mudanças de status. Já uma mudança de `url` vale também para os eventos pendentes, porque a URL é lida no envio (5.2) **(proposta do FDD)**.

**FDD-CONTRATO-04. Remover webhook:** `DELETE /api/v1/webhooks/:id` ([09:33] Bruno)

Response `204 No Content`. **(proposta do FDD)** A remoção é lógica (`active = false`), para manter o histórico de entregas e a DLQ. Eventos ainda pendentes do webhook não são enviados (5.2, passo 4.1). Status: `204`; `401`; `404 WEBHOOK_NOT_FOUND`.

**FDD-CONTRATO-05. Rotacionar a secret:** `POST /api/v1/webhooks/:id/rotate-secret` ([09:21] Sofia)

Request: corpo vazio. Response `200 OK`:

```json
{
  "id": "0b6f3c1e-7a2d-4f1b-8c9e-1d2e3f4a5b6c",
  "secret": "bm92YS1zZWNyZXQtZGUtZXhlbXBsby1uYW8tdXNhcg",
  "previousSecretExpiresAt": "2026-12-21T12:00:00.000Z"
}
```

A antiga continua válida por 24 h ([09:21] Sofia). Durante esse período, o envio leva as duas assinaturas (seção 6.2) **(proposta do FDD; RFC, ponto RFC-N2)**. Status: `200`; `401`; `404 WEBHOOK_NOT_FOUND`; `409 WEBHOOK_INACTIVE`.

**FDD-CONTRATO-06. Histórico de entregas:** `GET /api/v1/webhooks/:id/deliveries` ([09:34] Marcos)

Devolve as últimas 100 entregas, da mais recente para a mais antiga ([09:34] Marcos). Response `200 OK`:

```json
{
  "data": [
    {
      "id": "9d8c7b6a-5f4e-4d3c-2b1a-0f9e8d7c6b5a",
      "eventId": "3e2d1c0b-9a8f-4e7d-6c5b-4a3f2e1d0c9b",
      "eventType": "order.status_changed",
      "attempt": 0,
      "success": false,
      "statusCode": 503,
      "durationMs": 812,
      "responseBody": "Service Unavailable",
      "payload": { "event_id": "3e2d1c0b-9a8f-4e7d-6c5b-4a3f2e1d0c9b", "to_status": "SHIPPED" },
      "createdAt": "2026-12-20T12:00:03.120Z"
    }
  ]
}
```

O `payload` acima vem abreviado no exemplo; na resposta real ele é completo. Status: `200`; `401`; `404 WEBHOOK_NOT_FOUND`.

**FDD-CONTRATO-07. Replay de um evento da DLQ:** `POST /api/v1/admin/webhooks/dead-letter/:id/replay` ([09:18] Diego, [09:35] Diego)

Exige `requireRole('ADMIN')` (src/middlewares/auth.middleware.ts; [09:36] Larissa). Request: corpo vazio. Response `202 Accepted`:

```json
{ "deadLetterId": "5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d", "eventId": "3e2d1c0b-9a8f-4e7d-6c5b-4a3f2e1d0c9b", "status": "PENDING", "replayedBy": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d" }
```

Status: `202`; `401`; `403 FORBIDDEN` (papel diferente de ADMIN, vem do `requireRole` existente); `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`; `409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.

### 6.2 Requisição enviada ao cliente

`POST <url do webhook>` com estes headers ([09:44] Diego, [09:44] Sofia):

| ID | Header | Valor | Origem |
|---|---|---|---|
| FDD-HEADER-01 | `Content-Type` | `application/json` | [09:44] Diego |
| FDD-HEADER-02 | `X-Event-Id` | `id` da linha da outbox (UUID) | [09:25] Diego |
| FDD-HEADER-03 | `X-Webhook-Id` | `id` do webhook | [09:44] Sofia |
| FDD-HEADER-04 | `X-Timestamp` | instante do envio, ISO 8601 | [09:44] Diego |
| FDD-HEADER-05 | `X-Signature` | `sha256=<hex>`: HMAC-SHA256 dos bytes exatos do corpo com a secret do webhook | [09:20] Sofia, [09:22] Sofia |

O formato `sha256=<hex>` é **(proposta do FDD)**. Durante as 24 h de rotação, o header leva as duas assinaturas separadas por vírgula, a nova primeiro (`sha256=<nova>,sha256=<antiga>`), e o cliente aceita se alguma conferir **(proposta do FDD; RFC, ponto RFC-N2)**. O `X-Timestamp` não entra na assinatura, que é só sobre o corpo ([09:22] Sofia); o timestamp autenticado é o `timestamp` do payload.

### 6.3 FDD-CONTRATO-08: Payload do evento

Campos definidos na reunião ([09:43] Diego), sem os itens do pedido:

```json
{
  "event_id": "3e2d1c0b-9a8f-4e7d-6c5b-4a3f2e1d0c9b",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-20T12:00:01.000Z",
  "order_id": "7c6b5a4f-3e2d-4c1b-0a9f-8e7d6c5b4a3f",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2a4e-1d2b-4c3a-9e8f-0a1b2c3d4e5f",
  "total_cents": 125990
}
```

`timestamp` é o instante da mudança de status, gravado na inserção. O formato do `order_number` no exemplo é ilustrativo; o real vem de `orders.order_number`. Para detalhes do pedido, o cliente usa `GET /api/v1/orders/:id` ([09:43] Diego).

**Semântica para o cliente:** pode receber o mesmo `event_id` mais de uma vez e deve descartar a repetição ([09:24] Diego); a ordem entre eventos de um mesmo pedido não é garantida quando há retentativa (seção 10); responder 2xx em até 10 s confirma o recebimento.

## 7. Matriz de erros

Classes novas em `src/modules/webhooks/webhook.errors.ts` (arquivo novo), estendendo as de src/shared/errors/http-errors.ts, com prefixo `WEBHOOK_` ([09:28] Bruno, [09:29] Larissa).

| ID | Código | HTTP | Classe base | Quando | Onde |
|---|---|---|---|---|---|
| FDD-ERRO-01 | `WEBHOOK_NOT_FOUND` | 404 | `AppError` (404) | id de webhook inexistente | API |
| FDD-ERRO-02 | `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `AppError` (404) | `customerId` inexistente no cadastro | API |
| FDD-ERRO-03 | `WEBHOOK_INVALID_URL` | 400 | `BadRequestError` | URL que não é https ([09:23] Sofia), malformada ou apontando para a rede interna (seção 8) | API |
| FDD-ERRO-04 | `WEBHOOK_INACTIVE` | 409 | `ConflictError` | rotacionar a secret de webhook inativo | API |
| FDD-ERRO-05 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `AppError` (404) | id de DLQ inexistente | API |
| FDD-ERRO-06 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | `ConflictError` | replay de item já reprocessado | API |
| FDD-ERRO-07 | `WEBHOOK_SECRET_REQUIRED` | n/a | `AppError` | webhook sem secret utilizável no envio (5.2, passo 4.2); vai direto para a DLQ | worker |
| FDD-ERRO-08 | `WEBHOOK_INACTIVE` (worker) | n/a | `AppError` | evento de webhook inativo ou removido (5.2, passo 4.1); vai para a DLQ | worker |
| FDD-ERRO-09 | `WEBHOOK_PAYLOAD_TOO_LARGE` | n/a | `AppError` | payload acima de 64 KB; vai direto para a DLQ ([09:23] Sofia, [09:24] Diego) | worker |
| FDD-ERRO-10 | `WEBHOOK_DELIVERY_TIMEOUT` | n/a | `AppError` | sem resposta em 10 s ([09:42] Diego); entra no retry | worker |
| FDD-ERRO-11 | `WEBHOOK_DELIVERY_FAILED` | n/a | `AppError` | resposta fora de 2xx ou erro de rede; entra no retry | worker |
| FDD-ERRO-12 | `WEBHOOK_OUTBOX_INSERT_FAILED` | 500 | `AppError` | `publishWebhookEvent` captura a falha do Prisma ao gravar na outbox e lança esta classe (5.1, passo 6); a mudança de status é desfeita ([09:40] Bruno) | API (orders) |

`NotFoundError` existente gera sempre o código `NOT_FOUND`. Por isso os 404 com código próprio estendem `AppError` diretamente. A regra https é validada no service e não no schema Zod: o error middleware transforma todo `ZodError` em `VALIDATION_ERROR`, o que esconderia o código `WEBHOOK_INVALID_URL` pedido na reunião. Isso desvia da sugestão de [09:23] Sofia («validação no schema Zod») e precisa do aceite dela **(proposta do FDD)**. Os códigos do worker não chegam ao cliente da API: aparecem em `last_error`, em `webhook_deliveries.error_code`, na DLQ e nos logs.

## 8. Estratégias de resiliência

| ID | Situação | Estratégia | Origem |
|---|---|---|---|
| FDD-RES-01 | Cliente lento | timeout de 10 s por chamada | [09:42] Diego |
| FDD-RES-02 | Cliente fora do ar | 5 retentativas, 1m/5m/30m/2h/12h | [09:17] Diego |
| FDD-RES-03 | Falha permanente | DLQ em tabela separada, replay manual por ADMIN | [09:18] Diego |
| FDD-RES-04 | Fallback para o cliente | não há canal alternativo nesta fase (email fora); histórico de entregas e DLQ | [09:37] Larissa |
| FDD-RES-05 | Worker cai no meio do lote | linhas `PROCESSING` com `locked_at` antigo voltam a `PENDING`; o cliente pode receber de novo, coberto pelo at-least-once | (proposta do FDD), [ADR-004](adrs/ADR-004-at-least-once-com-x-event-id.md) |
| FDD-RES-06 | API reinicia | o worker não é afetado; é outro processo | [09:11] Diego |
| FDD-RES-07 | SSRF: URL https apontando para a rede interna | No cadastro, na edição e de novo no envio (contra DNS rebinding), resolver o host e recusar loopback, faixas privadas, link-local (inclui 169.254.169.254) e endereços IPv6 equivalentes, com `400 WEBHOOK_INVALID_URL` na API ou DLQ no worker; sem seguir redirecionamentos | (proposta do FDD), para a revisão de segurança ([09:46] Sofia) |
| FDD-RES-08 | Banco indisponível no polling | o worker registra o erro e tenta de novo no próximo ciclo de 2 s, sem sair | (proposta do FDD) |
| FDD-RES-09 | Falha ao gravar na outbox | rollback da mudança de status inteira | [09:40] Bruno |

## 9. Observabilidade

Sem bibliotecas novas ([09:29] Bruno, [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)): tudo sai em logs estruturados do Pino (src/shared/logger/index.ts). O projeto não tem coletor de métricas, então o próprio worker publica as métricas como um evento de log periódico, que qualquer agregador de logs consegue transformar em série e alerta **(proposta do FDD)**.

**Logs** (eventos Pino, nível `info` salvo indicação):

| Evento | Campos |
|---|---|
| `webhook_event_enqueued` | `eventId`, `webhookId`, `orderId`, `fromStatus`, `toStatus`, `requestId` |
| `webhook_delivery_attempt` | `eventId`, `webhookId`, `attempt`, `statusCode`, `durationMs`, `success`, `requestId` |
| `webhook_delivery_retry_scheduled` (`warn`) | `eventId`, `attempt`, `nextAttemptAt`, `errorCode` |
| `webhook_dead_lettered` (`error`) | `eventId`, `webhookId`, `failureReason`, `attempts` |
| `webhook_replayed` (`warn`) | `deadLetterId`, `eventId`, `userId` ([09:36] Sofia) |
| `webhook_secret_rotated` (`warn`) | `webhookId`, `userId` |
| `worker_poll` (`debug`) | `selected`, `durationMs` |

A secret e a assinatura nunca vão para o log: entram nos `redactPaths` do logger (`*.secret`, `*.previousSecret`, `*.signature`) **(proposta do FDD)**. Motivo: um cliente já vazou secret em log ([09:22] Diego).

**Métricas (proposta do FDD).** A cada 60 s, o worker consulta a outbox e a DLQ e emite `webhook_metrics` (`info`) com os campos abaixo. Os contadores por entrega vêm do evento `webhook_delivery_attempt`. Labels permitidos: `webhookId` e `success`, nunca `customerId` com dados pessoais.

- `webhook_outbox_pending`: linhas `PENDING` com `next_attempt_at <= now()`;
- `webhook_outbox_lag_seconds`: idade da linha pendente mais antiga, para acompanhar a meta de 10 s;
- `webhook_delivery_total{success}` e `webhook_delivery_duration_ms` (p50/p95);
- `webhook_dead_letter_open`: linhas da DLQ com `replayed_at` nulo;
- `webhook_first_attempt_latency_seconds`: tempo entre `created_at` e o primeiro envio, que mede o FDD-OT-01.

**Alertas sugeridos:** `webhook_outbox_lag_seconds` acima de 10 por 5 minutos; `webhook_dead_letter_open` crescendo por 1 hora; nenhum `worker_poll` por 1 minuto (worker parado).

**Tracing:** o projeto não tem biblioteca de tracing. A correlação usa o `X-Request-Id` que src/middlewares/request-logger.middleware.ts já gera por requisição. O `requestId` da chamada `PATCH /orders/:id/status` é gravado na linha da outbox e repetido em todos os logs do worker para aquele evento. Com isso dá para seguir uma mudança de status da API até cada tentativa de entrega. OpenTelemetry fica fora: seria uma dependência nova.

## 10. Riscos e mitigação

| ID | Risco | Mitigação |
|---|---|---|
| FDD-RISCO-01 | **Ordem com retentativa:** um evento em espera pode ser ultrapassado por um evento posterior do mesmo pedido | O payload leva `from_status`, `to_status` e `timestamp` para o cliente reordenar. Segurar os eventos seguintes do mesmo pedido e webhook enquanto houver um anterior pendente é a opção a decidir (RFC, RFC-N4) |
| FDD-RISCO-02 | **Envio sequencial:** um cliente lento (10 s × 20 itens) atrasa os outros clientes do lote | Lote pequeno; acompanhar `webhook_outbox_lag_seconds`; envio concorrente entre webhooks diferentes é evolução |
| FDD-RISCO-03 | **Customer de outro usuário:** qualquer usuário autenticado cadastra webhook para qualquer `customerId`, que vem do body e não do JWT ([09:32] Larissa) | Decidir na revisão (RFC, RFC-N3); o CRUD aceita qualquer papel nesta fase ([09:37] Sofia) |
| FDD-RISCO-04 | Secret vazada em log | Secret por endpoint ([09:21] Sofia) e `redact` do Pino (proposta do FDD) |
| FDD-RISCO-05 | SSRF pela URL cadastrada | Bloqueio de destinos internos (seção 8), revisão de segurança ([09:46] Sofia) |
| FDD-RISCO-06 | Outbox crescendo | Índices `(status, next_attempt_at)` e `created_at`; arquivamento fora do escopo ([09:08] Diego) |
| FDD-RISCO-07 | Trabalho extra em `changeStatus` (src/modules/orders/order.service.ts) | Uma leitura indexada e N inserções, sendo N o número de webhooks interessados; testar o p95 de `PATCH /orders/:id/status` antes e depois |

## 11. Integração com o sistema existente

| ID | Arquivo existente | Como o módulo de webhooks se integra |
|---|---|---|
| FDD-INT-01 | src/modules/orders/order.service.ts | `changeStatus` ganha o parâmetro opcional `requestId` e passa a chamar `publishWebhookEvent(tx, order, from, to, { requestId })` depois de `tx.orderStatusHistory.create`, dentro do mesmo `this.prisma.$transaction` ([09:41] Bruno). A função recebe o `tx` e não exige injetar um repository no `OrderService` ([09:41] Diego). `create` não publica evento: a reunião fala só de mudança de status. |
| FDD-INT-02 | src/modules/orders/order.status.ts | Não muda. `OrderStatus` define os valores aceitos em `events`; a transição já validada por `canTransition` é a que vira evento. |
| FDD-INT-03 | src/shared/errors/app-error.ts e src/shared/errors/http-errors.ts | As classes `WEBHOOK_*` (seção 7) estendem `AppError`, `BadRequestError` e `ConflictError`, como `InvalidStatusTransitionError` e `InsufficientStockError` já fazem ([09:28] Bruno). |
| FDD-INT-04 | src/middlewares/error.middleware.ts | Não muda: já converte `AppError`, `ZodError` e erros do Prisma no formato `{ error: { code, message, details } }` ([09:29] Bruno). |
| FDD-INT-05 | src/middlewares/auth.middleware.ts | `authenticate` protege todas as rotas novas; `requireRole('ADMIN')` protege o replay ([09:36] Larissa), como já é feito em src/modules/users/user.routes.ts. |
| FDD-INT-06 | src/middlewares/validate.middleware.ts | `validate({ body, params, query })` com os schemas Zod de `webhook.schemas.ts`, no padrão de src/modules/orders/order.routes.ts. |
| FDD-INT-07 | src/routes/index.ts | Ganha `webhooks: WebhookController` em `Controllers` e `router.use('/webhooks', ...)` e `router.use('/admin/webhooks', ...)`. |
| FDD-INT-08 | src/app.ts | Instancia o repository, o service e o controller de webhooks junto dos outros módulos e passa o controller para `buildApiRouter`. |
| FDD-INT-09 | src/config/database.ts | O worker chama `createPrismaClient()` para ter a sua instância ([09:30] Bruno). |
| FDD-INT-10 | src/server.ts | Modelo para o novo `src/worker.ts` (a criar): mesmo bootstrap, `logger.info` de início e desligamento em SIGINT e SIGTERM ([09:11] Larissa). |
| FDD-INT-11 | src/shared/logger/index.ts | Reuso do `logger`; acrescentar `*.secret`, `*.previousSecret` e `*.signature` aos `redactPaths`. |
| FDD-INT-12 | src/middlewares/request-logger.middleware.ts | Fonte do `requestId` (`req.id`) gravado na outbox (seção 9). |
| FDD-INT-13 | src/modules/orders/order.controller.ts | `changeStatus` do controller repassa `req.id` ao service. |
| FDD-INT-14 | src/config/env.ts | Ganha `WEBHOOK_SECRET_KEY` (proposta da seção 4) e, opcionalmente, `WEBHOOK_POLL_INTERVAL_MS` com padrão de 2000. |
| FDD-INT-15 | prisma/schema.prisma | As 4 tabelas da seção 4 e as relações com `Customer`; uma migration nova em prisma/migrations. |
| FDD-INT-16 | package.json | Script `"worker"` ([09:11] Larissa); nenhuma dependência nova. |

Arquivos novos em `src/modules/webhooks/`, no molde de src/modules/orders/ ([09:27] Bruno):

- `webhook.routes.ts`, `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.schemas.ts`, `webhook.errors.ts`;
- `webhook.publisher.ts`, com `publishWebhookEvent`;
- `webhook.processor.ts`, com o laço do worker ([09:28] Bruno);
- `webhook.signer.ts`, com o HMAC.

E `src/worker.ts` (também novo), a entry-point.

## 12. Dependências e compatibilidade

- **Sem dependências novas.** O projeto exige Node 20 ou mais novo (package.json, `engines`). O envio usa o `fetch` nativo do Node com `AbortSignal.timeout(10000)`. O HMAC e a geração da secret usam `node:crypto` (32 bytes aleatórios em base64url, **proposta do FDD**). Express, Prisma, Zod, Pino e uuid já estão em package.json.
- **Banco:** a migration só cria tabelas. Nenhuma tabela existente muda de coluna; `customers` ganha apenas a relação.
- **API existente:** nenhum contrato muda. `PATCH /api/v1/orders/:id/status` continua com o mesmo request e a mesma response; o único efeito novo é a possibilidade de falhar com `WEBHOOK_OUTBOX_INSERT_FAILED`.
- **Implantação:** um processo novo (`npm run worker`), com a mesma `DATABASE_URL`. Ordem: aplicar a migration, subir o worker, subir a API.
- **Clientes:** precisam aceitar HTTPS, conferir o `X-Signature` e descartar repetições pelo `X-Event-Id`. Isso será documentado no portal ([09:26] Marcos).

## 13. Critérios de aceite técnicos

1. Uma mudança de status com um webhook interessado grava exatamente uma linha na outbox por webhook, na mesma transação. Sem webhook interessado, não grava nenhuma.
2. Se a inserção na outbox falha, o status, o histórico e o estoque ficam como estavam (teste com falha forçada).
3. Com o cliente respondendo 2xx, o primeiro envio ocorre em até 10 s após o commit, no p95 de um teste com 100 mudanças.
4. O cliente consegue recalcular o `X-Signature` (`sha256=<hex>` do HMAC-SHA256 dos bytes exatos do corpo) com a secret. Nas 24 h após uma rotação, o header tem duas entradas separadas por vírgula, `sha256=<nova>,sha256=<antiga>`, e cada uma confere com a sua secret. Passadas as 24 h, o header volta a ter uma entrada só, e a secret antiga é apagada.
5. URL http no cadastro ou na edição responde `400 WEBHOOK_INVALID_URL`.
6. Um cliente que responde 500 recebe 6 chamadas nos intervalos 1m/5m/30m/2h/12h (teste com relógio simulado). Depois disso, o evento está na `webhook_dead_letter` com motivo e a outbox está `FAILED`.
7. O replay por um ADMIN recoloca o evento como `PENDING` com o mesmo `X-Event-Id`. Por um OPERATOR, responde `403`.
8. Um payload acima de 64 KB não é enviado e vai para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`.
9. Um cliente que não responde em 10 s gera `WEBHOOK_DELIVERY_TIMEOUT` e uma retentativa agendada.
10. `GET /webhooks/:id/deliveries` devolve no máximo 100 itens, do mais recente para o mais antigo, com sucesso, status, payload, resposta e duração.
11. Matar o worker no meio de um lote e reiniciá-lo não perde evento: as linhas `PROCESSING` voltam depois de 5 minutos e são enviadas. Dois workers rodando ao mesmo tempo nunca enviam a mesma linha no mesmo ciclo (teste do `claim_id`).
12. Dois replays simultâneos do mesmo item da DLQ: um responde `202` e o outro `409`.
13. Cadastro com URL https que resolve para 127.0.0.1, 10.0.0.0/8 ou 169.254.169.254 responde `400 WEBHOOK_INVALID_URL`.
14. Nenhuma secret aparece em log nem em resposta, exceto na criação e na rotação.
15. Os testes existentes (`tests/orders.test.ts`, `tests/auth.test.ts`) continuam passando sem alteração.
