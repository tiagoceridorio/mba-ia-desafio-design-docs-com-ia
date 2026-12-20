# ADR-006: Construir os webhooks reaproveitando os padrões que o projeto já usa

## Status

Aceito

| Campo | Valor |
|---|---|
| Data | Reunião técnica de webhooks (quinta-feira, 09:00); registrada em 20/12/2026 |
| Decisores | Tech Lead, Engenheiro Pleno de Pedidos, Engenheiro Sênior de Plataforma |
| Afeta | [FDD](../FDD.md) |
| Relacionados | Relacionado a [ADR-001](ADR-001-outbox-no-mysql.md) |

## Contexto

O projeto já tem uma estrutura clara de módulos, erros, logs e validação ([09:27] Bruno). A feature de webhooks pode seguir esses padrões ou trazer outros. A decisão é sobre consistência da base de código e custo de manutenção.

Padrões existentes, conferidos no código:

- Módulos em `src/modules/<domínio>/`, cada um com controller, service, repository, routes e schemas. Exemplo: src/modules/orders/order.controller.ts, order.service.ts, order.repository.ts, order.routes.ts, order.schemas.ts ([09:27] Bruno).
- Erros: a classe `AppError` (src/shared/errors/app-error.ts) e subclasses com código em maiúsculas, como `InvalidStatusTransitionError` e `InsufficientStockError` (src/shared/errors/http-errors.ts) ([09:28] Bruno).
- Tratamento centralizado de erros em src/middlewares/error.middleware.ts, que já cobre AppError, Zod e Prisma ([09:29] Bruno).
- Logger Pino em src/shared/logger/index.ts ([09:29] Bruno).
- Autorização por papel com `requireRole` (src/middlewares/auth.middleware.ts) ([09:36] Larissa).
- Identificadores UUID em todas as tabelas (prisma/schema.prisma) ([09:51] Larissa).

## Fatores de decisão

- Consistência: quem conhece um módulo entende o outro.
- Nada novo para operar ou aprender ([09:29] Bruno).
- O tratamento de erro e os logs passam a valer para os webhooks sem mudança ([09:29] Bruno).

## Decisão

Opção 1, reuso máximo do que já existe ([09:30] Larissa «Decisão»):

- O módulo novo é `src/modules/webhooks` (proposto; ainda não existe), com a mesma estrutura dos outros ([09:27] Bruno).
- O processamento do worker fica num arquivo dentro do módulo, como `webhook.worker.ts` ou `webhook.processor.ts`, e a entry-point é `src/worker.ts` ([09:28] Bruno). Ver [ADR-002](ADR-002-worker-separado-em-polling.md).
- Os erros seguem o padrão de `AppError`, com códigos prefixados `WEBHOOK_`, como `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno, [09:29] Larissa).
- Logs com o Pino existente; validação com schemas Zod; tratamento pelo middleware de erro existente ([09:29] Bruno, [09:30] Larissa).
- O replay da DLQ usa o `requireRole` existente com o papel ADMIN ([09:36] Larissa).
- A integração com pedidos é uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o client da transação, chamada de dentro de `changeStatus` em src/modules/orders/order.service.ts. Não se injeta um repository inteiro no `OrderService` ([09:41] Bruno, [09:41] Diego).

## Alternativas Consideradas

1. **Reusar os padrões do projeto (escolhida).**
2. **Introduzir bibliotecas ou estruturas próprias para o módulo de webhooks** (outro logger, outro formato de erro). Alternativa plausível, não discutida na reunião. Ela é descartada pelos mesmos fatores: quebra a consistência e traz algo novo para operar.

## Consequências

**Boas:**

- O módulo novo fica previsível para quem já conhece o código.
- Os erros `WEBHOOK_*` saem pelo middleware existente sem mudança ([09:29] Bruno).
- A função `publishWebhookEvent(tx, …)` mantém o acoplamento com pedidos pequeno.

**Ruins:**

- O `OrderService` passa a depender do módulo de webhooks dentro da transação de `changeStatus`.
- O módulo fica preso às limitações dos padrões atuais. Por exemplo, o CRUD de webhooks aceita qualquer papel autenticado por enquanto, e endurecer isso fica para depois ([09:37] Sofia).

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Reusar padrões | consistente; nada novo para operar | herda os limites atuais |
| 2. Estruturas próprias | liberdade para o módulo | inconsistência; mais coisa para manter |

## Mais informações

Rever se o módulo de webhooks precisar de algo que os padrões atuais não cobrem.
