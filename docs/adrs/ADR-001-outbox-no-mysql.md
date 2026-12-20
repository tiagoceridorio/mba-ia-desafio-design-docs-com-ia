# ADR-001: Registrar o evento de webhook com padrão outbox no MySQL, na mesma transação da mudança de status

## Status

Aceito

| Campo | Valor |
|---|---|
| Data | Reunião técnica de webhooks (quinta-feira, 09:00); registrada em 20/12/2026 |
| Decisores | Tech Lead, Engenheiro Sênior de Plataforma, Engenheiro Pleno de Pedidos |
| Afeta | [RFC](../RFC.md), [FDD](../FDD.md), [PRD](../PRD.md) |
| Relacionados | Base de [ADR-002](ADR-002-worker-separado-em-polling.md) · Base de [ADR-004](ADR-004-at-least-once-com-x-event-id.md) · Relacionado a [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) |

## Contexto

Três clientes B2B pediram para ser avisados quando o status dos pedidos muda. Hoje eles fazem polling em `GET /orders`, o que deixa a integração lenta e cara ([09:00] Marcos). Para eles, «tempo real» é qualquer coisa abaixo de 10 segundos ([09:02] Marcos).

A mudança de status acontece em `OrderService.changeStatus` (src/modules/orders/order.service.ts), dentro de um `$transaction`. Essa transação atualiza a order, cria o registro em `OrderStatusHistory` e, em algumas transições, mexe no estoque ([09:04] Bruno; código: src/modules/orders/order.status.ts). O problema é garantir que toda mudança de status de interesse dos webhooks do cliente fique registrada para envio, sem pôr uma chamada HTTP para o cliente dentro dessa transação.

## Fatores de decisão

- Consistência: status que mudou tem de ter evento registrado; rollback não pode deixar evento solto ([09:06] Diego, [09:40] Bruno).
- Isolamento: um cliente lento ou fora do ar não pode travar a mudança de status de outros pedidos ([09:04] Bruno).
- Custo de operação: o time é pequeno e não quer subir infraestrutura nova ([09:07] Diego).
- Atender a meta de menos de 10 s ([09:02] Marcos).

## Decisão

Opção 2, padrão outbox no MySQL existente. Dentro da mesma transação SQL que atualiza `orders` e `order_status_history`, inserir uma linha numa tabela `webhook_outbox` com o evento. Um worker separado lê essa tabela e faz as chamadas HTTP ([09:06] Diego). Se a transação commita, o evento existe; se dá rollback, o evento some junto. A decisão foi fechada em [09:08] Larissa: «Tá decidido então: outbox em MySQL».

Se a inserção na outbox falhar, a transação inteira dá rollback ([09:40] Bruno, [09:41] Diego). Só se insere quando algum webhook do customer quer aquele status ([09:34] Bruno, [09:34] Diego). O evento guarda o payload já renderizado no momento da inserção, um snapshot, para refletir o pedido de quando o status mudou ([09:52] Larissa, [09:52] Bruno «Decidido»). O id da linha é UUID, como no resto do projeto ([09:51] Larissa).

## Alternativas Consideradas

1. **Disparo síncrono dentro de `changeStatus`.** Descartada: a transação já é pesada, um cliente lento travaria a mudança de status de outros pedidos, e um cliente fora do ar obrigaria a escolher entre perder o aviso ou desfazer a mudança de status ([09:04] Bruno; [09:06] Diego: «Síncrono está fora de questão»).
2. **Outbox no MySQL (escolhida).**
3. **Redis Streams ou Redis Cluster como fila.** Descartada: exigiria subir e operar infraestrutura nova, o que é overengineering para um time pequeno ([09:07] Larissa, [09:07] Diego).

## Consequências

**Boas:**

- Atomicidade entre mudança de status e evento, sem coordenação distribuída ([09:06] Diego).
- Nenhuma infraestrutura nova: usa o MySQL e o Prisma que o projeto já tem ([09:07] Diego).
- A mudança de status não depende da disponibilidade do cliente.

**Ruins:**

- A tabela cresce; ela precisa de índice em status e `created_at`, e as linhas entregues precisam ser arquivadas depois. O arquivamento ficou fora do escopo desta feature ([09:08] Diego).
- A latência passa a depender do intervalo de leitura do worker ([ADR-002](ADR-002-worker-separado-em-polling.md)).
- A transação de `changeStatus` ganha mais uma escrita.

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Síncrono | menor latência | trava outros pedidos; sem saída boa quando o cliente cai |
| 2. Outbox no MySQL | atômico; sem infraestrutura nova | tabela cresce; latência do polling |
| 3. Redis Streams | reativo, escala melhor | infraestrutura nova para um time pequeno |

## Mais informações

Rever se o volume de eventos tornar a tabela um gargalo, ou se o time passar a operar um broker por outro motivo.
