# Tracker de rastreabilidade

Cada item identificável dos documentos (ID na primeira coluna das tabelas, nos títulos dos fluxos e contratos, nas questões do RFC e nas decisões e alternativas dos ADRs) e a sua origem. **Fonte** = TRANSCRICAO (localização `[hh:mm] Nome`: as duas primeiras falas que sustentam o item, separadas por «;» quando o item junta duas falas; as demais estão citadas no próprio documento) ou CODIGO (caminho real no repositório).

Gerado por script a partir das citações já presentes nos documentos e conferido à mão; cada `[hh:mm] Nome` foi validado contra a TRANSCRICAO.md e cada caminho contra o repositório. O processo está no [README](../README.md).

**Cobertura:** 182 itens identificados; 172 com fonte na reunião ou no código (94%), sendo 154 TRANSCRICAO (89% das linhas) e 18 CODIGO. Os 10 restantes são propostas da documentação, sem fonte direta, listadas à parte no fim para não se passarem por decisão da reunião.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-OBJ-01 | docs/PRD.md | Objetivo/Métrica | Avisar a mudança de status em «tempo real» | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo/Métrica | Tirar os clientes do polling | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-03 | docs/PRD.md | Objetivo/Métrica | Não perder aviso por indisponibilidade temporária do cliente | TRANSCRICAO | [09:17] Diego; [09:17] Marcos |
| PRD-OBJ-04 | docs/PRD.md | Objetivo/Métrica | Entregar no prazo do cliente | TRANSCRICAO | [09:46] Larissa; [09:45] Marcos |
| PRD-FORA-01 | docs/PRD.md | Fora de escopo | Email avisando o cliente de que o webhook está falhando | TRANSCRICAO | [09:37] Larissa; [09:38] Marcos |
| PRD-FORA-02 | docs/PRD.md | Fora de escopo | Painel visual para o cliente ver os webhooks | TRANSCRICAO | [09:40] Larissa |
| PRD-FORA-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio por cliente | TRANSCRICAO | [09:39] Larissa |
| PRD-FORA-04 | docs/PRD.md | Fora de escopo | Webhooks de entrada (o cliente enviar para a plataforma) | TRANSCRICAO | [09:02] Marcos |
| PRD-FORA-05 | docs/PRD.md | Fora de escopo | Garantia de ordem global dos eventos | TRANSCRICAO | [09:13] Larissa; [09:14] Marcos |
| PRD-FORA-06 | docs/PRD.md | Fora de escopo | Mais de um worker em paralelo | TRANSCRICAO | [09:13] Diego |
| PRD-FORA-07 | docs/PRD.md | Fora de escopo | Arquivamento das entregas antigas | TRANSCRICAO | [09:08] Diego |
| PRD-FORA-08 | docs/PRD.md | Fora de escopo | Itens do pedido no aviso | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | O sistema envia um aviso ao cliente quando o status de um pedido dele muda, com o evento order.status_changed | TRANSCRICAO | [09:00] Marcos; [09:43] Diego |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | O usuário cadastra um webhook informando a URL e a lista de status que quer receber; a plataforma gera a secret e a… | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | O customer do webhook é informado na requisição (body ou path), não deduzido do JWT, que é do usuário operador | TRANSCRICAO | [09:32] Bruno; [09:32] Larissa |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | O usuário edita um webhook (URL, status desejados, ativo ou inativo) | TRANSCRICAO | [09:33] Bruno; [09:21] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | O usuário remove um webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | O usuário lista os webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Cada webhook recebe só os status escolhidos; se nenhum webhook do customer quer aquele status, nada é gerado | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | O usuário consulta as últimas 100 entregas de um webhook, com sucesso ou falha, payload, resposta e tempo de resposta… | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | O cliente pede uma nova secret pela API; a antiga continua válida por 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Um administrador reenvia manualmente um evento da DLQ (POST /admin/webhooks/dead-letter/:id/replay), e o reenvio fica… | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | O sistema retenta automaticamente o envio que falhou e, esgotadas as tentativas, guarda o evento na DLQ com o motivo | TRANSCRICAO | [09:18] Diego; [09:15] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | O aviso leva event_id, event_type, timestamp ISO 8601, order_id, order_number, from_status, to_status, customer_id e… | TRANSCRICAO | [09:43] Diego |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | O aviso reflete o pedido no momento da mudança de status, mesmo que o pedido mude depois | TRANSCRICAO | [09:52] Larissa |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência: primeiro envio abaixo de 10 s após a mudança de status; o worker verifica a fila a cada 2 s | TRANSCRICAO | [09:02] Marcos; [09:09] Diego |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Consistência: o aviso é registrado na mesma transação da mudança de status; se o registro falha, a mudança é desfeita | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Isolamento: um cliente lento ou fora do ar não atrasa a mudança de status de nenhum pedido | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Disponibilidade: o envio roda em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Retentativas: 1 envio inicial e até 5 retentativas, após 1 min, 5 min, 30 min, 2 h e 12 h (no máximo 6 chamadas) | TRANSCRICAO | [09:17] Diego; [09:48] Larissa |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s por chamada ao cliente; acima disso conta como falha | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Entrega at-least-once; o cliente descarta repetições pelo X-Event-Id | TRANSCRICAO | [09:24] Diego; [09:25] Diego |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Autenticidade: corpo assinado com HMAC-SHA256 no header X-Signature, com secret única por endpoint | TRANSCRICAO | [09:20] Sofia; [09:21] Sofia |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Transporte: só URLs https; http é recusado com erro de validação | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Tamanho: payload de até 64 KB; acima disso, erro, sem truncar | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| PRD-NFR-11 | docs/PRD.md | Requisito Não Funcional | Ordem: não há garantia de ordem global. Com um worker só, os primeiros envios saem na ordem de criação; com… | TRANSCRICAO | [09:12] Diego; [09:13] Larissa |
| PRD-NFR-12 | docs/PRD.md | Requisito Não Funcional | Autorização: o reenvio da DLQ exige papel ADMIN; o restante da API aceita qualquer usuário autenticado nesta fase | TRANSCRICAO | [09:36] Sofia; [09:37] Sofia |
| PRD-NFR-13 | docs/PRD.md | Requisito Não Funcional | Headers do aviso: X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id e Content-Type: application/json | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| PRD-NFR-14 | docs/PRD.md | Requisito Não Funcional | Padrões: a feature segue os padrões de código, erros e logs que o projeto já tem, sem infraestrutura nova (detalhe no… | TRANSCRICAO | [09:30] Larissa; [09:07] Diego |
| PRD-DEC-01 | docs/PRD.md | Trade-off | Outbox no MySQL, na mesma transação | TRANSCRICAO | [09:08] Larissa |
| PRD-DEC-02 | docs/PRD.md | Trade-off | Worker separado, polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | docs/PRD.md | Trade-off | 5 retentativas em ~15 h, depois DLQ em tabela separada | TRANSCRICAO | [09:17] Diego; [09:18] Diego |
| PRD-DEC-04 | docs/PRD.md | Trade-off | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-05 | docs/PRD.md | Trade-off | HMAC-SHA256 com secret por endpoint e rotação de 24 h | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-06 | docs/PRD.md | Trade-off | Reuso dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Fluxo de mudança de status em OrderService.changeStatus (src/modules/orders/order.service.ts) | CODIGO | src/modules/orders/order.service.ts |
| PRD-DEP-02 | docs/PRD.md | Dependência | Banco MySQL existente (prisma/schema.prisma) | CODIGO | prisma/schema.prisma |
| PRD-DEP-03 | docs/PRD.md | Dependência | Novo processo de envio, separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-DEP-04 | docs/PRD.md | Dependência | Revisão de segurança da Sofia, 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia; [09:49] Sofia |
| PRD-DEP-05 | docs/PRD.md | Dependência | Documentação no portal do desenvolvedor (dedup, assinatura, integração) | TRANSCRICAO | [09:26] Marcos; [09:40] Marcos |
| PRD-DEP-06 | docs/PRD.md | Dependência | Endpoints https dos clientes , que respondam em até 10 s | TRANSCRICAO | [09:23] Sofia; [09:42] Diego |
| PRD-DEP-07 | docs/PRD.md | Dependência | Confirmação do prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-RISCO-01 | docs/PRD.md | Risco | Atlas migra para o concorrente se a entrega atrasar | TRANSCRICAO | [09:00] Marcos; [09:47] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | Cliente não descarta repetições e processa o mesmo evento duas vezes | TRANSCRICAO | [09:26] Marcos |
| PRD-RISCO-04 | docs/PRD.md | Risco | Worker único parado acumula avisos e passa dos 10 s | TRANSCRICAO | [09:12] Diego |
| PRD-RISCO-06 | docs/PRD.md | Risco | Vazamento de secret | TRANSCRICAO | [09:21] Sofia; [09:22] Diego |
| PRD-RISCO-07 | docs/PRD.md | Risco | Cliente bombardeado por muitos avisos num minuto | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Envio síncrono dentro de changeStatus | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Fila em Redis Streams ou Redis Cluster | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger do MySQL para acordar o worker | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Worker dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Retry indefinido, ou só 3 tentativas | TRANSCRICAO | [09:15] Diego; [09:16] Bruno |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Exactly-once · Exigiria coordenação dos dois lados; muito mais complexo | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-07 | docs/RFC.md | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| RFC-RISCO-01 | docs/RFC.md | Risco | Cliente não descarta repetições | TRANSCRICAO | [09:26] Marcos |
| RFC-RISCO-02 | docs/RFC.md | Risco | Worker único parado | TRANSCRICAO | [09:12] Diego |
| RFC-RISCO-03 | docs/RFC.md | Risco | Cliente fora por muito tempo | TRANSCRICAO | [09:17] Marcos |
| RFC-RISCO-04 | docs/RFC.md | Risco | Ordem por pedido com retentativas | TRANSCRICAO | [09:12] Diego |
| RFC-RISCO-05 | docs/RFC.md | Risco | Outbox crescendo | TRANSCRICAO | [09:08] Diego |
| RFC-RISCO-08 | docs/RFC.md | Risco | Prazo · A Atlas pediu o fim de novembro; a estimativa é de 3 sprints com 2 dias úteis de revisão de segurança | TRANSCRICAO | [09:45] Marcos; [09:46] Larissa |
| RFC-QA-01 | docs/RFC.md | Questão em aberto | Rate limiting de envio por cliente | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| RFC-QA-02 | docs/RFC.md | Questão em aberto | Escalar para mais de um worker | TRANSCRICAO | [09:13] Diego; [09:13] Larissa |
| RFC-QA-03 | docs/RFC.md | Questão em aberto | Endurecer as permissões do CRUD de webhooks | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-04 | docs/RFC.md | Questão em aberto | Aviso ao cliente por email quando o webhook falha | TRANSCRICAO | [09:37] Larissa; [09:38] Marcos |
| RFC-N1 | docs/RFC.md | Questão nova da revisão (a fala citada é o contexto) | Como a secret é protegida em repouso, já que o worker precisa dela para assinar. A reunião prevê a revisão de… | TRANSCRICAO | [09:46] Sofia |
| RFC-N2 | docs/RFC.md | Questão nova da revisão (a fala citada é o contexto) | Durante as 24 h de rotação, qual secret assina o envio. A reunião decidiu só que a antiga continua válida | TRANSCRICAO | [09:21] Sofia |
| RFC-N3 | docs/RFC.md | Questão nova da revisão (a fala citada é o contexto) | Se um usuário autenticado pode cadastrar webhook para qualquer customer. A reunião decidiu que o customer_id vem no… | TRANSCRICAO | [09:32] Larissa |
| FDD-OT-01 | docs/FDD.md | Objetivo técnico | Avisar o cliente da mudança de status | TRANSCRICAO | [09:02] Marcos |
| FDD-OT-02 | docs/FDD.md | Objetivo técnico | Nenhuma mudança de status sem evento, nenhum evento sem mudança de status | TRANSCRICAO | [09:06] Diego; [09:40] Bruno |
| FDD-OT-03 | docs/FDD.md | Objetivo técnico | Cliente fora do ar não perde evento | TRANSCRICAO | [09:17] Diego; [09:18] Diego |
| FDD-OT-04 | docs/FDD.md | Objetivo técnico | Cliente verifica origem e integridade | TRANSCRICAO | [09:22] Sofia |
| FDD-OT-05 | docs/FDD.md | Objetivo técnico | Cliente descarta repetições | TRANSCRICAO | [09:25] Diego |
| FDD-OT-06 | docs/FDD.md | Objetivo técnico | Impacto pequeno e previsível em changeStatus | TRANSCRICAO | [09:04] Bruno |
| FDD-FORA-01 | docs/FDD.md | Fora de escopo | Aviso ao cliente por email quando o webhook falha | TRANSCRICAO | [09:37] Larissa |
| FDD-FORA-02 | docs/FDD.md | Fora de escopo | Painel visual para o cliente | TRANSCRICAO | [09:40] Larissa |
| FDD-FORA-03 | docs/FDD.md | Fora de escopo | Webhooks de entrada (cliente enviando para nós) | TRANSCRICAO | [09:02] Marcos |
| FDD-FORA-04 | docs/FDD.md | Fora de escopo | Rate limiting de saída (observar e decidir depois) | TRANSCRICAO | [09:39] Larissa |
| FDD-FORA-05 | docs/FDD.md | Fora de escopo | Mais de um worker em paralelo | TRANSCRICAO | [09:13] Diego |
| FDD-FORA-06 | docs/FDD.md | Fora de escopo | Arquivamento das linhas entregues da outbox | TRANSCRICAO | [09:08] Diego |
| FDD-FORA-07 | docs/FDD.md | Fora de escopo | Itens do pedido no payload | TRANSCRICAO | [09:43] Diego |
| FDD-DADOS-01 | docs/FDD.md | Modelo de dados | webhook_endpoints (url, secret, customer_id e estado ativo: [09:21] Bruno) | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | docs/FDD.md | Modelo de dados | webhook_outbox | TRANSCRICAO | [09:06] Diego |
| FDD-DADOS-03 | docs/FDD.md | Modelo de dados | webhook_deliveries (histórico de entregas: [09:34] Marcos) | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-04 | docs/FDD.md | Modelo de dados | webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| FDD-RETRY-01 | docs/FDD.md | Restrição | envio inicial | TRANSCRICAO | [09:17] Diego |
| FDD-RETRY-02 | docs/FDD.md | Restrição | 1ª retentativa | TRANSCRICAO | [09:17] Diego |
| FDD-RETRY-03 | docs/FDD.md | Restrição | 2ª retentativa | TRANSCRICAO | [09:17] Diego |
| FDD-RETRY-04 | docs/FDD.md | Restrição | 3ª retentativa | TRANSCRICAO | [09:17] Diego |
| FDD-RETRY-05 | docs/FDD.md | Restrição | 4ª retentativa | TRANSCRICAO | [09:17] Diego |
| FDD-RETRY-06 | docs/FDD.md | Restrição | 5ª retentativa | TRANSCRICAO | [09:15] Diego |
| FDD-HEADER-01 | docs/FDD.md | Contrato | Content-Type | TRANSCRICAO | [09:44] Diego |
| FDD-HEADER-02 | docs/FDD.md | Contrato | X-Event-Id · id da linha da outbox (UUID) | TRANSCRICAO | [09:25] Diego |
| FDD-HEADER-03 | docs/FDD.md | Contrato | X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| FDD-HEADER-04 | docs/FDD.md | Contrato | X-Timestamp | TRANSCRICAO | [09:44] Diego |
| FDD-HEADER-05 | docs/FDD.md | Contrato | X-Signature | TRANSCRICAO | [09:20] Sofia; [09:22] Sofia |
| FDD-ERRO-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Erro | WEBHOOK_CUSTOMER_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-03 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia |
| FDD-ERRO-04 | docs/FDD.md | Erro | WEBHOOK_INACTIVE | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-05 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-06 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-07 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-08 | docs/FDD.md | Erro | WEBHOOK_INACTIVE (worker) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-09 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE | TRANSCRICAO | [09:23] Sofia; [09:24] Diego |
| FDD-ERRO-10 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-11 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_FAILED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-12 | docs/FDD.md | Erro | WEBHOOK_OUTBOX_INSERT_FAILED | TRANSCRICAO | [09:40] Bruno |
| FDD-RES-01 | docs/FDD.md | Resiliência | Cliente lento | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Cliente fora do ar | TRANSCRICAO | [09:17] Diego |
| FDD-RES-03 | docs/FDD.md | Resiliência | Falha permanente | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | docs/FDD.md | Resiliência | Fallback para o cliente | TRANSCRICAO | [09:37] Larissa |
| FDD-RES-06 | docs/FDD.md | Resiliência | API reinicia · o worker não é afetado; é outro processo | TRANSCRICAO | [09:11] Diego |
| FDD-RES-07 | docs/FDD.md | Resiliência | SSRF: URL https apontando para a rede interna | TRANSCRICAO | [09:46] Sofia |
| FDD-RES-09 | docs/FDD.md | Resiliência | Falha ao gravar na outbox | TRANSCRICAO | [09:40] Bruno |
| FDD-RISCO-03 | docs/FDD.md | Risco | Customer de outro usuário: qualquer usuário autenticado cadastra webhook para qualquer customerId, que vem do body e… | TRANSCRICAO | [09:32] Larissa; [09:37] Sofia |
| FDD-RISCO-04 | docs/FDD.md | Risco | Secret vazada em log | TRANSCRICAO | [09:21] Sofia |
| FDD-RISCO-05 | docs/FDD.md | Risco | SSRF pela URL cadastrada | TRANSCRICAO | [09:46] Sofia |
| FDD-RISCO-06 | docs/FDD.md | Risco | Outbox crescendo | TRANSCRICAO | [09:08] Diego |
| FDD-RISCO-07 | docs/FDD.md | Risco | Trabalho extra em changeStatus (src/modules/orders/order.service.ts) | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-01 | docs/FDD.md | Integração | src/modules/orders/order.service.ts: changeStatus ganha o parâmetro opcional requestId e passa a chamar… | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | src/modules/orders/order.status.ts: Não muda. OrderStatus define os valores aceitos em events; a transição já validada… | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração | src/shared/errors/app-error.ts e src/shared/errors/http-errors.ts: As classes WEBHOOK_ (seção 7) estendem AppError,… | CODIGO | src/shared/errors/app-error.ts |
| FDD-INT-04 | docs/FDD.md | Integração | src/middlewares/error.middleware.ts: Não muda: já converte AppError, ZodError e erros do Prisma no formato { error: {… | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | src/middlewares/auth.middleware.ts: authenticate protege todas as rotas novas; requireRole('ADMIN') protege o replay ,… | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | src/middlewares/validate.middleware.ts: validate({ body, params, query }) com os schemas Zod de webhook.schemas.ts, no… | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-07 | docs/FDD.md | Integração | src/routes/index.ts: Ganha webhooks: WebhookController em Controllers e router.use('/webhooks', ...) e… | CODIGO | src/routes/index.ts |
| FDD-INT-08 | docs/FDD.md | Integração | src/app.ts: Instancia o repository, o service e o controller de webhooks junto dos outros módulos e passa o controller… | CODIGO | src/app.ts |
| FDD-INT-09 | docs/FDD.md | Integração | src/config/database.ts: O worker chama createPrismaClient() para ter a sua instância | CODIGO | src/config/database.ts |
| FDD-INT-10 | docs/FDD.md | Integração | src/server.ts: Modelo para o novo src/worker.ts (a criar): mesmo bootstrap, logger.info de início e desligamento em… | CODIGO | src/server.ts |
| FDD-INT-11 | docs/FDD.md | Integração | src/shared/logger/index.ts: Reuso do logger; acrescentar .secret, .previousSecret e .signature aos redactPaths | CODIGO | src/shared/logger/index.ts |
| FDD-INT-12 | docs/FDD.md | Integração | src/middlewares/request-logger.middleware.ts: Fonte do requestId (req.id) gravado na outbox (seção 9) | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-13 | docs/FDD.md | Integração | src/modules/orders/order.controller.ts: changeStatus do controller repassa req.id ao service | CODIGO | src/modules/orders/order.controller.ts |
| FDD-INT-14 | docs/FDD.md | Integração | src/config/env.ts: Ganha WEBHOOK_SECRET_KEY (proposta da seção 4) e, opcionalmente, WEBHOOK_POLL_INTERVAL_MS com… | CODIGO | src/config/env.ts |
| FDD-INT-15 | docs/FDD.md | Integração | prisma/schema.prisma: As 4 tabelas da seção 4 e as relações com Customer; uma migration nova em prisma/migrations | CODIGO | prisma/schema.prisma |
| FDD-INT-16 | docs/FDD.md | Integração | package.json: Script "worker" ; nenhuma dependência nova | TRANSCRICAO | [09:11] Larissa |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Criação do evento na outbox (dentro de changeStatus) | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Processamento pelo worker | TRANSCRICAO | [09:11] Larissa; [09:28] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Retry | TRANSCRICAO | [09:17] Diego; [09:15] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | DLQ e replay | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | Cadastrar webhook | TRANSCRICAO | [09:31] Marcos; [09:23] Sofia |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | Listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | Editar webhook | TRANSCRICAO | [09:33] Bruno; [09:34] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | Rotacionar a secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | Histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | Replay de um evento da DLQ | TRANSCRICAO | [09:18] Diego; [09:35] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Payload do evento | TRANSCRICAO | [09:43] Diego; [09:24] Diego |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Registrar o evento de webhook com padrão outbox no MySQL, na mesma transação da mudança de status | TRANSCRICAO | [09:06] Diego; [09:08] Larissa |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Disparo síncrono dentro de changeStatus | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Redis Streams ou Redis Cluster como fila | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Processar a outbox com um worker em processo separado, por polling a cada 2 segundos | TRANSCRICAO | [09:08] Diego; [09:09] Diego |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa descartada | Trigger do banco para notificar o worker | TRANSCRICAO | [09:09] Bruno; [09:09] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa descartada | Worker dentro do processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Retentar com backoff exponencial (5 retentativas) e mover a falha permanente para uma DLQ em tabela separada | TRANSCRICAO | [09:15] Diego; [09:42] Diego |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa descartada | Retry indefinido com backoff | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa descartada | 3 retentativas, mais agressivo | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-003-ALT-03 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa descartada | Marcar a falha permanente com status «failed» na própria outbox | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-004 | docs/adrs/ADR-004-at-least-once-com-x-event-id.md | Decisão | Garantir entrega at-least-once, com X-Event-Id para o cliente descartar repetições | TRANSCRICAO | [09:24] Diego; [09:25] Diego |
| ADR-004-ALT-01 | docs/adrs/ADR-004-at-least-once-com-x-event-id.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-005 | docs/adrs/ADR-005-hmac-sha256-secret-por-endpoint.md | Decisão | Assinar cada envio com HMAC-SHA256, com secret única por endpoint e rotação com 24 h de convivência | TRANSCRICAO | [09:20] Sofia; [09:22] Sofia |
| ADR-005-ALT-01 | docs/adrs/ADR-005-hmac-sha256-secret-por-endpoint.md | Alternativa descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Construir os webhooks reaproveitando os padrões que o projeto já usa | TRANSCRICAO | [09:30] Larissa; [09:27] Bruno |

## Propostas da documentação sem fonte direta

Itens que a reunião não discutiu e o código não determina. Estão marcados como «proposta» nos documentos e dependem da revisão do time.

| ID | Documento | Tipo | Conteúdo (resumo) |
|---|---|---|---|
| PRD-RISCO-03 | docs/PRD.md | Risco | Eventos de um pedido chegam fora de ordem quando há retentativa |
| PRD-RISCO-05 | docs/PRD.md | Risco | URL cadastrada aponta para a rede interna (SSRF); risco levantado na revisão do RFC, não na reunião |
| RFC-RISCO-06 | docs/RFC.md | Risco | SSRF: URL https cadastrada apontando para a rede interna |
| RFC-RISCO-07 | docs/RFC.md | Risco | RFC-N3 sem resposta |
| RFC-N4 | docs/RFC.md | Questão nova da revisão (a fala citada é o contexto) | Ordem por pedido com retentativas (ver riscos).  |
| FDD-RES-05 | docs/FDD.md | Resiliência | Worker cai no meio do lote |
| FDD-RES-08 | docs/FDD.md | Resiliência | Banco indisponível no polling |
| FDD-RISCO-01 | docs/FDD.md | Risco | Ordem com retentativa: um evento em espera pode ser ultrapassado por um evento posterior do mesmo pedido |
| FDD-RISCO-02 | docs/FDD.md | Risco | Envio sequencial: um cliente lento (10 s × 20 itens) atrasa os outros clientes do lote |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa descartada | Introduzir bibliotecas ou estruturas próprias para o módulo de webhooks |
