# PRD: Sistema de webhooks de notificação de pedidos

| Campo | Valor |
|---|---|
| Responsável de produto | Marcos (Product Manager) |
| Status | Aprovado na reunião técnica; prazo a confirmar com o cliente ([09:47] Marcos) |
| Data | 20/12/2026, a partir da reunião técnica de quinta-feira, 09:00 |
| Documentos | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

## 1. Resumo e contexto da feature

A plataforma de gestão de pedidos vai avisar os clientes B2B, por webhook, sempre que o status de um pedido deles mudar. O cliente cadastra uma URL https e escolhe os status que quer receber. A cada mudança, recebe em menos de 10 segundos uma chamada assinada com os dados básicos do pedido. Hoje não há aviso: o cliente precisa consultar a API periodicamente.

A aplicação atual é uma API REST em Node.js com Express, Prisma e MySQL, com módulos de autenticação, usuários, clientes, produtos e pedidos (src/modules/). O pedido percorre os status PENDING → PAID → PROCESSING → SHIPPED → DELIVERED, com cancelamento possível até PROCESSING (src/modules/orders/order.status.ts).

## 2. Problema e motivação

- Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados em tempo real quando o status dos pedidos muda ([09:00] Marcos).
- Hoje eles consultam `GET /orders` de tempos em tempos, o que deixa a integração lenta e cara para eles ([09:00] Marcos).
- A Atlas indicou que pode migrar para um concorrente se isso não for entregue até o fim do trimestre ([09:00] Marcos). Ela pediu a entrega para o fim de novembro ([09:45] Marcos).
- O cliente não quer «ficar pendurado» atualizando manualmente ([09:02] Marcos).

## 3. Público-alvo e cenários de uso

**Público:**

- **Integrador do cliente B2B:** a equipe técnica que recebe os eventos no sistema do cliente.
- **Usuário que representa o cliente na plataforma:** cadastra e mantém os webhooks pela API, com o JWT da plataforma ([09:32] Marcos).
- **Administrador da plataforma (papel ADMIN):** reprocessa entregas que falharam de vez ([09:36] Sofia).

**Cenários:**

1. **Acompanhar a expedição.** A Nova Cargo cadastra um webhook só para SHIPPED e DELIVERED ([09:33] Marcos). Quando um pedido é enviado, o sistema dela recebe o aviso em segundos, sem consultar a API. O uso que o cliente faz do aviso não foi discutido; o exemplo de status é da reunião.
2. **Cliente em manutenção.** O endpoint da MaxDistribuição fica 2 horas fora numa manutenção planejada ([09:16] Diego). Os avisos são retentados e chegam quando o endpoint volta, sem ação de ninguém.
3. **Diagnóstico.** O integrador da Atlas acha que perdeu um aviso. Ele consulta o histórico de entregas do webhook e vê cada tentativa, com o status HTTP, a resposta e o tempo ([09:34] Marcos).
4. **Falha definitiva.** Um endpoint ficou fora por mais de 15 horas, e o aviso foi para a fila de falhas. Quando o cliente volta, um administrador reenvia o aviso ([09:18] Diego).
5. **Vazamento de secret (cenário ilustrativo).** A reunião lembrou que um cliente já vazou secret em log de aplicação ([09:22] Diego). Se isso acontecer, o cliente pede uma nova pela API e tem 24 horas para trocar nos sistemas dele ([09:21] Sofia).

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Origem |
|---|---|---|---|---|
| PRD-OBJ-01 | Avisar a mudança de status em «tempo real» | Tempo entre a mudança de status e o primeiro envio ao cliente, com o cliente respondendo | **abaixo de 10 s** (medido no p95: definição de medição proposta por este PRD) | [09:02] Marcos |
| PRD-OBJ-02 | Tirar os clientes do polling | Clientes que pediram a feature (Atlas, MaxDistribuição, Nova Cargo) recebendo eventos | **3 de 3** após o lançamento (meta proposta por este PRD; a reunião não definiu meta de adoção) | [09:00] Marcos |
| PRD-OBJ-03 | Não perder aviso por indisponibilidade temporária do cliente | Janela coberta por retentativas antes de o evento ir para a DLQ | **cerca de 15 h** (1m/5m/30m/2h/12h) | [09:17] Diego, [09:17] Marcos |
| PRD-OBJ-04 | Entregar no prazo do cliente | Sprints até a liberação, com revisão de segurança incluída | **3 sprints**: estimativa da Tech Lead («eu chuto três sprints»), ainda a confirmar com a Atlas, que pediu o fim de novembro | [09:46] Larissa, [09:45] Marcos, [09:47] Larissa, [09:47] Marcos |

O polling de 2 s acrescenta até 2 s de espera antes do envio, o que foi aceito por caber com folga na meta de 10 s ([09:10] Larissa, que chamou isso de «latência mínima de 2 segundos no pior caso»). A medição do PRD-OBJ-01 está definida no FDD, seção 9 (`webhook_first_attempt_latency_seconds`).

## 5. Escopo

### 5.1 Incluso

- Notificação de saída quando o status de um pedido muda, para os status escolhidos.
- API para cadastrar, editar, remover e listar webhooks de um customer.
- Secret gerada pela plataforma, com rotação.
- Histórico das últimas 100 entregas por webhook.
- Retentativas automáticas, fila de falhas (DLQ) e reenvio manual por administrador.

### 5.2 Fora de escopo

Itens descartados ou adiados na reunião:

| ID | Item | Situação | Origem |
|---|---|---|---|
| PRD-FORA-01 | Email avisando o cliente de que o webhook está falhando | Adiado: «fora de escopo dessa fase», talvez na próxima, depois de medir o impacto | [09:37] Larissa, [09:38] Marcos |
| PRD-FORA-02 | Painel visual para o cliente ver os webhooks | Descartado nesta fase: só endpoints; painel é projeto do time de frontend | [09:40] Larissa |
| PRD-FORA-03 | Rate limiting de envio por cliente | Adiado: observar e decidir depois | [09:39] Larissa |
| PRD-FORA-04 | Webhooks de entrada (o cliente enviar para a plataforma) | Descartado: os clientes querem só receber | [09:02] Marcos |
| PRD-FORA-05 | Garantia de ordem global dos eventos | Descartada: os clientes não pediram | [09:13] Larissa, [09:14] Marcos |
| PRD-FORA-06 | Mais de um worker em paralelo | Adiado: «problema do futuro» | [09:13] Diego |
| PRD-FORA-07 | Arquivamento das entregas antigas | Fora desta feature | [09:08] Diego |
| PRD-FORA-08 | Itens do pedido no aviso | Descartado: o cliente consulta `GET /orders/:id` se quiser detalhes | [09:43] Diego |

## 6. Requisitos funcionais

| ID | Requisito | Origem |
|---|---|---|
| PRD-FR-01 | O sistema envia um aviso ao cliente quando o status de um pedido dele muda, com o evento `order.status_changed` | [09:00] Marcos, [09:43] Diego |
| PRD-FR-02 | O usuário cadastra um webhook informando a URL e a lista de status que quer receber; a plataforma gera a secret e a devolve na criação | [09:31] Marcos |
| PRD-FR-03 | O customer do webhook é informado na requisição (body ou path), não deduzido do JWT, que é do usuário operador | [09:32] Bruno, [09:32] Larissa |
| PRD-FR-04 | O usuário edita um webhook (URL, status desejados, ativo ou inativo) | [09:33] Bruno, [09:21] Bruno |
| PRD-FR-05 | O usuário remove um webhook | [09:33] Bruno |
| PRD-FR-06 | O usuário lista os webhooks de um customer | [09:33] Bruno |
| PRD-FR-07 | Cada webhook recebe só os status escolhidos; se nenhum webhook do customer quer aquele status, nada é gerado | [09:33] Marcos, [09:34] Bruno |
| PRD-FR-08 | O usuário consulta as últimas 100 entregas de um webhook, com sucesso ou falha, payload, resposta e tempo de resposta (`GET /webhooks/:id/deliveries`) | [09:34] Marcos |
| PRD-FR-09 | O cliente pede uma nova secret pela API; a antiga continua válida por 24 h | [09:21] Sofia |
| PRD-FR-10 | Um administrador reenvia manualmente um evento da DLQ (`POST /admin/webhooks/dead-letter/:id/replay`), e o reenvio fica registrado com o autor | [09:18] Diego, [09:36] Sofia |
| PRD-FR-11 | O sistema retenta automaticamente o envio que falhou e, esgotadas as tentativas, guarda o evento na DLQ com o motivo | [09:18] Diego, [09:15] Diego |
| PRD-FR-12 | O aviso leva `event_id`, `event_type`, `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents`, sem os itens | [09:43] Diego |
| PRD-FR-13 | O aviso reflete o pedido no momento da mudança de status, mesmo que o pedido mude depois | [09:52] Larissa |

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
|---|---|---|
| PRD-NFR-01 | Latência: primeiro envio abaixo de 10 s após a mudança de status; o worker verifica a fila a cada 2 s | [09:02] Marcos, [09:09] Diego |
| PRD-NFR-02 | Consistência: o aviso é registrado na mesma transação da mudança de status; se o registro falha, a mudança é desfeita | [09:06] Diego, [09:40] Bruno |
| PRD-NFR-03 | Isolamento: um cliente lento ou fora do ar não atrasa a mudança de status de nenhum pedido | [09:04] Bruno |
| PRD-NFR-04 | Disponibilidade: o envio roda em processo separado da API | [09:11] Diego |
| PRD-NFR-05 | Retentativas: 1 envio inicial e até 5 retentativas, após 1 min, 5 min, 30 min, 2 h e 12 h (no máximo 6 chamadas) | [09:17] Diego, [09:48] Larissa, [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| PRD-NFR-06 | Timeout de 10 s por chamada ao cliente; acima disso conta como falha | [09:42] Diego |
| PRD-NFR-07 | Entrega at-least-once; o cliente descarta repetições pelo `X-Event-Id` | [09:24] Diego, [09:25] Diego |
| PRD-NFR-08 | Autenticidade: corpo assinado com HMAC-SHA256 no header `X-Signature`, com secret única por endpoint | [09:20] Sofia, [09:21] Sofia |
| PRD-NFR-09 | Transporte: só URLs https; http é recusado com erro de validação | [09:23] Sofia |
| PRD-NFR-10 | Tamanho: payload de até 64 KB; acima disso, erro, sem truncar | [09:23] Sofia, [09:24] Larissa |
| PRD-NFR-11 | Ordem: não há garantia de ordem global. Com um worker só, os primeiros envios saem na ordem de criação; com retentativa, um evento posterior do mesmo pedido pode chegar antes | [09:12] Diego, [09:13] Larissa |
| PRD-NFR-12 | Autorização: o reenvio da DLQ exige papel ADMIN; o restante da API aceita qualquer usuário autenticado nesta fase | [09:36] Sofia, [09:37] Sofia |
| PRD-NFR-13 | Headers do aviso: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` | [09:44] Diego, [09:44] Sofia |
| PRD-NFR-14 | Padrões: a feature segue os padrões de código, erros e logs que o projeto já tem, sem infraestrutura nova (detalhe no [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)) | [09:30] Larissa, [09:07] Diego |

A ressalva do PRD-NFR-11 sobre retentativas não foi discutida na reunião; ela veio da revisão do RFC. Ver os riscos abaixo e o [RFC](RFC.md).

## 8. Decisões e trade-offs principais

| ID | Decisão | Ganho | Custo aceito | ADR |
|---|---|---|---|---|
| PRD-DEC-01 | Outbox no MySQL, na mesma transação ([09:08] Larissa) | Nenhuma mudança de status sem aviso; sem infraestrutura nova | A tabela cresce; latência ligada ao polling | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| PRD-DEC-02 | Worker separado, polling de 2 s ([09:10] Larissa) | Simples; independe da API | Até 2 s de atraso; um worker só limita a vazão | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| PRD-DEC-03 | 5 retentativas em ~15 h, depois DLQ em tabela separada ([09:17] Diego, [09:18] Diego; contagem fechada no ADR-003) | Cobre manutenções longas; o evento não fica pendurado para sempre | Aviso pode chegar horas depois; reenvio manual | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| PRD-DEC-04 | At-least-once com `X-Event-Id` ([09:26] Larissa) | Simples; padrão de mercado (Stripe, GitHub) | O cliente precisa descartar repetições | [ADR-004](adrs/ADR-004-at-least-once-com-x-event-id.md) |
| PRD-DEC-05 | HMAC-SHA256 com secret por endpoint e rotação de 24 h ([09:22] Sofia) | Vazamento limitado a um endpoint; troca sem parada | Uma secret por endpoint para guardar | [ADR-005](adrs/ADR-005-hmac-sha256-secret-por-endpoint.md) |
| PRD-DEC-06 | Reuso dos padrões do projeto ([09:30] Larissa) | Consistência; nada novo para operar | Herda os limites atuais | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |

## 9. Dependências

| ID | Dependência | Tipo | Situação |
|---|---|---|---|
| PRD-DEP-01 | Fluxo de mudança de status em `OrderService.changeStatus` (src/modules/orders/order.service.ts) | Interna, código | Existe; ganha a gravação do aviso |
| PRD-DEP-02 | Banco MySQL existente (prisma/schema.prisma) | Interna, infraestrutura | Existe; ganha as tabelas da feature (FDD, seção 4) |
| PRD-DEP-03 | Novo processo de envio, separado da API ([09:11] Diego) | Interna, operação | A implantar |
| PRD-DEP-04 | Revisão de segurança da Sofia, 2 dias úteis antes do deploy | Pessoa | A agendar ([09:46] Sofia, [09:49] Sofia) |
| PRD-DEP-05 | Documentação no portal do desenvolvedor (dedup, assinatura, integração) | Produto | Com o Marcos ([09:26] Marcos, [09:40] Marcos) |
| PRD-DEP-06 | Endpoints https dos clientes ([09:23] Sofia), que respondam em até 10 s ([09:42] Diego) | Externa, clientes | A combinar com cada cliente |
| PRD-DEP-07 | Confirmação do prazo com a Atlas | Externa, cliente | Com o Marcos ([09:47] Marcos) |

## 10. Riscos e mitigação

Probabilidade e impacto são estimativas da redação deste PRD, para a revisão do time.

| ID | Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|---|
| PRD-RISCO-01 | Atlas migra para o concorrente se a entrega atrasar ([09:00] Marcos) | Média | Alto | Confirmar com a Atlas a estimativa de 3 sprints contra o pedido de fim de novembro ([09:47] Marcos: «Eu confirmo prazo com eles»); escopo enxuto, sem email nem painel |
| PRD-RISCO-02 | Cliente não descarta repetições e processa o mesmo evento duas vezes | Média | Médio | Documentação destacada no portal ([09:26] Marcos); `X-Event-Id` em todo envio |
| PRD-RISCO-03 | Eventos de um pedido chegam fora de ordem quando há retentativa | Média | Médio | `from_status`, `to_status` e `timestamp` no aviso para o cliente reordenar; decisão de segurar eventos na revisão do RFC |
| PRD-RISCO-04 | Worker único ([09:12] Diego) parado acumula avisos e passa dos 10 s | Baixa | Alto | Alertas de fila e de worker parado, sugeridos no FDD (seção 9) e a decidir pela operação |
| PRD-RISCO-05 | URL cadastrada aponta para a rede interna (SSRF); risco levantado na revisão do RFC, não na reunião | Baixa | Alto | Proposta do FDD: bloquear destinos internos no cadastro e no envio; decisão na revisão de segurança |
| PRD-RISCO-06 | Vazamento de secret | Baixa | Alto | Secret por endpoint, rotação com 24 h e secret fora dos logs ([09:21] Sofia, [09:22] Diego) |
| PRD-RISCO-07 | Cliente bombardeado por muitos avisos num minuto ([09:38] Diego) | Baixa | Médio | Observar o volume por cliente e decidir rate limiting depois ([09:39] Larissa) |

## 11. Critérios de aceitação

1. Um cliente com webhook para SHIPPED recebe, em menos de 10 s (p95, conforme o PRD-OBJ-01), um aviso assinado quando um pedido dele vai para SHIPPED; e não recebe nada quando o pedido vai para PAID.
2. O cliente confere a assinatura do aviso com a secret recebida no cadastro.
3. Cadastrar uma URL http é recusado com erro de validação.
4. Um endpoint fora do ar por 2 horas recebe o aviso quando volta, sem ação manual.
5. Um endpoint fora por mais de ~15 h tem o aviso na DLQ, e um ADMIN consegue reenviá-lo; um usuário sem papel ADMIN não consegue.
6. O histórico de entregas mostra até as últimas 100 tentativas, com sucesso ou falha, resposta e tempo.
7. Depois de rotacionar a secret, os avisos das 24 h seguintes conferem com a secret antiga e com a nova; depois disso, só com a nova.
8. Uma falha ao registrar o aviso desfaz a mudança de status do pedido.
9. Nenhum fluxo existente de pedidos muda de comportamento para quem não tem webhook.

Os critérios técnicos detalhados estão no [FDD](FDD.md), seção 13.

## 12. Estratégia de testes e validação

- **Testes automatizados** (Vitest, já usado em tests/): integração do `changeStatus` com a outbox (gravação e rollback), CRUD e validações da API, assinatura HMAC, cálculo dos intervalos de retry com relógio simulado, DLQ e replay, e permissão ADMIN. Os testes existentes (tests/orders.test.ts, tests/auth.test.ts) devem continuar passando.
- **Teste de ponta a ponta:** um endpoint de teste que responde conforme o roteiro (2xx, 500, demora acima de 10 s) para exercitar envio, retry, timeout e DLQ. A estimativa da reunião inclui meio sprint para integração e testes ponta a ponta ([09:46] Larissa).
- **Teste de latência (tamanho da amostra proposto por este PRD):** 100 mudanças de status, medindo o p95 até o primeiro envio contra a meta de 10 s.
- **Revisão de segurança:** 2 dias úteis com a Sofia antes do deploy, focada em HMAC e geração de secret ([09:46] Sofia).
- **Validação com os clientes:** piloto com Atlas, MaxDistribuição e Nova Cargo usando a documentação do portal, conferindo assinatura e descarte de repetições do lado deles.
- **Após o lançamento:** acompanhar o tempo até o primeiro envio, a taxa de falhas e o tamanho da DLQ; usar esses dados para decidir sobre email e rate limiting na próxima fase ([09:37] Larissa).
