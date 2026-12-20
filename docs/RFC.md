# RFC: Webhooks de notificação de mudança de status de pedidos

| Campo | Valor |
|---|---|
| Autor | Larissa (Tech Lead), que ficou de abrir o documento de design ([09:50] Larissa) |
| Status | Em revisão. As decisões principais foram fechadas na reunião e estão nos ADRs; este RFC consolida a proposta e as questões em aberto para a revisão |
| Data | 20/12/2026, a partir da reunião técnica de quinta-feira, 09:00 |
| Revisores | Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |
| Documentos | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

## Resumo (TL;DR)

Propomos notificar os clientes B2B por webhook (saída, HTTPS) quando o status de um pedido muda, com atraso abaixo de 10 segundos. A mudança de status passa a gravar o evento numa tabela outbox no MySQL, dentro da mesma transação. Um worker em processo separado lê a outbox a cada 2 segundos e envia o evento assinado com HMAC-SHA256. Falhas são retentadas com backoff exponencial por cerca de 15 horas e depois vão para uma DLQ, com replay manual por um administrador. A entrega é at-least-once: o cliente descarta repetições pelo `X-Event-Id`. Nada de infraestrutura nova: o módulo segue os padrões que o projeto já tem.

## Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser avisados em tempo real quando o status dos pedidos muda. Hoje eles consultam `GET /orders` de tempos em tempos, o que deixa a integração lenta e cara para eles. A Atlas indicou que pode migrar para um concorrente se isso não for entregue até o fim do trimestre ([09:00] Marcos). Para os clientes, «tempo real» é qualquer coisa abaixo de 10 segundos ([09:02] Marcos). Os webhooks são só de saída: os clientes recebem e não enviam ([09:02] Marcos).

No código atual, a mudança de status é feita em `OrderService.changeStatus` (src/modules/orders/order.service.ts), dentro de um `$transaction` que valida a transição (src/modules/orders/order.status.ts), atualiza a order, grava o `OrderStatusHistory` e, nas transições que pedem isso, debita ou repõe estoque. A transação já é pesada ([09:04] Bruno), então colocar uma chamada HTTP para o cliente dentro dela não é aceitável.

## Proposta técnica

1. **Registro do evento junto com a mudança de status.** a mudança de status passa a inserir, na mesma transação, o evento na `webhook_outbox` para cada webhook do customer interessado naquele status. Se ninguém quer o status, nada é inserido. Se a inserção falha, a mudança de status inteira é desfeita. O evento guarda o payload pronto no momento da inserção. Ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md).
2. **Worker separado.** Um processo próprio, separado da API, lê os eventos pendentes mais antigos a cada 2 segundos, em lotes pequenos, e os envia. Há um worker só, o que mantém a ordem de criação no primeiro envio; com retentativas, essa ordem pode se perder (ver riscos). Ver [ADR-002](adrs/ADR-002-worker-separado-em-polling.md).
3. **Envio e falhas.** Cada chamada tem timeout de 10 segundos. Falha ou timeout agenda uma retentativa: 1 envio inicial e até 5 retentativas, após 1 min, 5 min, 30 min, 2 h e 12 h. A reunião diz «total 5 tentativas» no resumo ([09:48] Larissa), mas lista 5 intervalos que somam quase 15 horas ([09:17] Diego); adotamos a leitura que preserva as 15 horas, explicada no ADR-003. Esgotadas, o evento vai para a tabela `webhook_dead_letter`, de onde um ADMIN pode reenviá-lo. Ver [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md).
4. **Garantia de entrega.** At-least-once, com `X-Event-Id` único por evento para o cliente descartar repetições. Ver [ADR-004](adrs/ADR-004-at-least-once-com-x-event-id.md).
5. **Segurança.** Corpo assinado com HMAC-SHA256 no header `X-Signature`; secret única por endpoint, gerada por nós, com rotação e 24 h de convivência da antiga; só URLs https. Ver [ADR-005](adrs/ADR-005-hmac-sha256-secret-por-endpoint.md).
6. **API de configuração.** Endpoints autenticados para cadastrar, editar, remover e listar webhooks de um customer, consultar o histórico de entregas e, só para ADMIN, reenviar um evento da DLQ. Os contratos estão no [FDD](FDD.md).
7. **Padrões do projeto.** O módulo novo segue o molde dos módulos existentes e reaproveita o tratamento de erro, o logger e a validação que o projeto já tem. Ver [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md).

```mermaid
flowchart LR
  API[API: changeStatus] -- mesma transação --> DB[(MySQL: orders + history + webhook_outbox)]
  W[Worker separado, polling 2 s] -- lê pendentes --> DB
  W -- POST assinado HMAC --> C[Endpoint https do cliente]
  W -- falha permanente --> DLQ[(webhook_dead_letter)]
  ADM[ADMIN: replay] --> DLQ
```

## Alternativas consideradas

| ID | Alternativa | Por que foi descartada | Origem |
|---|---|---|---|
| RFC-ALT-01 | Envio síncrono dentro de `changeStatus` | Um cliente lento travaria a mudança de status de outros pedidos, e um cliente fora do ar obrigaria a escolher entre perder o aviso ou desfazer a mudança | [09:04] Bruno, [09:06] Diego |
| RFC-ALT-02 | Fila em Redis Streams ou Redis Cluster | Infraestrutura nova para operar; overengineering para um time pequeno | [09:07] Larissa, [09:07] Diego |
| RFC-ALT-03 | Trigger do MySQL para acordar o worker | MySQL não notifica processo externo (não tem NOTIFY/LISTEN); exigiria improviso | [09:09] Bruno, [09:09] Diego |
| RFC-ALT-04 | Worker dentro do processo da API | Se a API reinicia, o envio para junto | [09:11] Diego |
| RFC-ALT-05 | Retry indefinido, ou só 3 tentativas | Indefinido deixa evento pendurado para sempre; 3 tentativas em 30 min matam o evento numa indisponibilidade comum de 2 h | [09:15] Diego, [09:16] Bruno, [09:16] Diego |
| RFC-ALT-06 | Exactly-once | Exigiria coordenação dos dois lados; muito mais complexo | [09:25] Diego |
| RFC-ALT-07 | Secret global da plataforma | Um vazamento atingiria todos os clientes | [09:21] Sofia |

## Questões em aberto

Levantadas na reunião e não decididas ou adiadas:

1. **RFC-QA-01. Rate limiting de envio por cliente.** Se 50 pedidos mudam em um minuto, o cliente recebe 50 chamadas. Ficou como «observar e decidir depois» ([09:38] Diego, [09:39] Larissa).
2. **RFC-QA-02. Escalar para mais de um worker.** Particionar por `order_id` ou usar lock pessimista; enquanto houver um só, a ordem por pedido vale ([09:13] Diego, [09:13] Larissa).
3. **RFC-QA-03. Endurecer as permissões do CRUD de webhooks.** Hoje qualquer papel autenticado pode usar; «mais pra frente a gente pode endurecer» ([09:37] Sofia).
4. **RFC-QA-04. Aviso ao cliente por email quando o webhook falha.** Fora desta fase; talvez na próxima, depois de medir o impacto ([09:37] Larissa, [09:38] Marcos).

### Pontos novos desta revisão (não foram levantados na reunião)

Inferências da redação a partir das decisões; ficam separados das questões da reunião para não confundir a origem:

- **RFC-N1.** Como a secret é protegida em repouso, já que o worker precisa dela para assinar. A reunião prevê a revisão de segurança de HMAC e geração de secret antes do deploy ([09:46] Sofia), que é o lugar natural para fechar isso.
- **RFC-N2.** Durante as 24 h de rotação, qual secret assina o envio. A reunião decidiu só que a antiga continua válida ([09:21] Sofia).
- **RFC-N3.** Se um usuário autenticado pode cadastrar webhook para qualquer customer. A reunião decidiu que o `customer_id` vem no body ou no path, não do JWT ([09:32] Larissa), mas não discutiu a checagem de dono.
- **RFC-N4.** Ordem por pedido com retentativas (ver riscos).

## Impacto e riscos

**Impacto no que existe:**

- `changeStatus` ganha, dentro da transação, uma leitura dos webhooks interessados e uma inserção por webhook. Uma falha nessa escrita passa a desfazer a mudança de status ([09:40] Bruno).
- Um novo processo para implantar e monitorar (o worker), usando o mesmo banco e a mesma `DATABASE_URL` com PrismaClient próprio ([09:30] Bruno).
- Novas tabelas no schema Prisma: a outbox, a dead letter, a configuração dos webhooks e o registro de entregas. A modelagem está no FDD.

**Riscos:**

| ID | Risco | Efeito | Mitigação |
|---|---|---|---|
| RFC-RISCO-01 | Cliente não descarta repetições | Processa o mesmo evento duas vezes | Documentação destacada no portal do desenvolvedor ([09:26] Marcos) |
| RFC-RISCO-02 | Worker único ([09:12] Diego) parado | Eventos acumulam e o atraso passa de 10 s | Monitorar o tamanho da fila pendente; escalar é a RFC-QA-02 |
| RFC-RISCO-03 | Cliente fora por muito tempo ([09:17] Marcos) | Evento chega com até ~15 h de atraso ou vai para a DLQ | Histórico de entregas visível ao cliente; replay por ADMIN |
| RFC-RISCO-04 | Ordem por pedido com retentativas | Se o evento A de um pedido falha e aguarda retentativa, o evento B do mesmo pedido pode ser enviado antes; o cliente recebe SHIPPED antes de PROCESSING | A reunião só decidiu a ordem no caso de worker único ([09:12] Diego); o payload leva `from_status`, `to_status` e o timestamp para o cliente reordenar; segurar os eventos seguintes do pedido é decisão a tomar na revisão |
| RFC-RISCO-05 | Outbox crescendo | Leitura mais lenta | Índices na outbox; arquivar entregues é trabalho fora deste escopo ([09:08] Diego) |
| RFC-RISCO-06 | SSRF: URL https cadastrada apontando para a rede interna | O worker faria chamadas para dentro da nossa infraestrutura | Bloquear destinos internos no cadastro e no envio (FDD, seção 8); revisão de segurança |
| RFC-RISCO-07 | RFC-N3 sem resposta | Um usuário poderia apontar eventos de outro customer para a URL dele | Decidir na revisão antes do deploy |
| RFC-RISCO-08 | Prazo | A Atlas pediu o fim de novembro; a estimativa é de 3 sprints com 2 dias úteis de revisão de segurança ([09:45] Marcos, [09:46] Larissa, [09:46] Sofia) | Confirmar o prazo com o cliente ([09:47] Marcos) |

**Fora de escopo:** painel visual para o cliente ([09:40] Larissa), webhooks de entrada ([09:02] Marcos), ordem global de eventos ([09:13] Larissa) e arquivamento de linhas entregues ([09:08] Diego).

## Decisões relacionadas

- [ADR-001: Outbox no MySQL, na mesma transação da mudança de status](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker separado em polling de 2 s](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ em tabela separada](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: At-least-once com X-Event-Id](adrs/ADR-004-at-least-once-com-x-event-id.md)
- [ADR-005: HMAC-SHA256 com secret por endpoint e rotação](adrs/ADR-005-hmac-sha256-secret-por-endpoint.md)
- [ADR-006: Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
