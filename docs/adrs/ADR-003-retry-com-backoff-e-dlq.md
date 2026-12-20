# ADR-003: Retentar com backoff exponencial (5 retentativas) e mover a falha permanente para uma DLQ em tabela separada

## Status

Aceito

| Campo | Valor |
|---|---|
| Data | Reunião técnica de webhooks (quinta-feira, 09:00); registrada em 20/12/2026 |
| Decisores | Tech Lead, Engenheiro Sênior de Plataforma, Engenheiro Pleno de Pedidos, Product Manager |
| Afeta | [RFC](../RFC.md), [FDD](../FDD.md), [PRD](../PRD.md) |
| Relacionados | Relacionado a [ADR-002](ADR-002-worker-separado-em-polling.md) · Relacionado a [ADR-004](ADR-004-at-least-once-com-x-event-id.md) |

## Contexto

O endpoint do cliente pode estar fora do ar ou lento. Um cliente já ficou duas horas indisponível numa manutenção planejada ([09:16] Diego). O sistema precisa insistir por tempo suficiente para cobrir indisponibilidades assim, sem deixar evento pendurado para sempre ([09:15] Diego). E precisa guardar o que falhou de vez para investigar e reenviar ([09:18] Diego).

## Fatores de decisão

- Cobrir indisponibilidades de horas, com uma janela de 12 a 24 horas ([09:15] Diego).
- Não deixar evento pendurado indefinidamente ([09:15] Diego).
- Manter a leitura da outbox principal limpa ([09:18] Diego).
- Permitir reprocessamento manual e auditável ([09:18] Diego, [09:36] Sofia).

## Decisão

Opção 2, backoff exponencial com teto. Uma falha (erro ou timeout) agenda nova tentativa ([09:15] Diego, [09:42] Diego). São 5 retentativas, com espera de 1 min, 5 min, 30 min, 2 h e 12 h. Somam 14 h 36 min, a «quase 15 horas» da reunião ([09:17] Diego, [09:17] Larissa «Decidido»).

**Contagem, ponto ambíguo na reunião:** o resumo final diz «total 5 tentativas» ([09:48] Larissa), mas a progressão tem 5 intervalos e soma «quase 15 horas entre primeira falha e última tentativa» ([09:17] Diego). As duas leituras não fecham juntas: com 5 chamadas no total só cabem 4 intervalos (1m/5m/30m/2h, cerca de 2 h 36 min), o que contradiz as 15 horas. Este ADR adota a leitura que preserva a janela de 15 horas, a justificativa dada para não usar 3 tentativas ([09:16] Diego): o primeiro envio mais 5 retentativas, no máximo 6 chamadas por evento. Leitura confirmada pelo dono da documentação em 20/12/2026; o PRD, o RFC e o FDD usam a mesma frase.

Esgotadas as retentativas, o evento vira falha permanente e vai para a tabela separada `webhook_dead_letter`, com o payload, o motivo da falha e o timestamp ([09:18] Diego, resumo em [09:48] Larissa). O reprocessamento é manual, por um endpoint de administração que recoloca o evento na outbox como pendente: `POST /admin/webhooks/dead-letter/:id/replay` ([09:18] Diego, [09:35] Diego). Esse endpoint exige o papel ADMIN e registra quem fez o replay ([09:36] Sofia, [09:36] Larissa).

## Alternativas Consideradas

1. **Retry indefinido com backoff.** Descartada: o evento fica pendurado para sempre se o cliente sumiu ([09:15] Diego).
2. **5 retentativas com backoff 1m/5m/30m/2h/12h (escolhida).**
3. **3 retentativas, mais agressivo.** Descartada: três tentativas em 30 minutos matariam o evento numa indisponibilidade de manhã, e já houve cliente duas horas fora ([09:16] Bruno propõe, [09:16] Diego responde).
4. **Marcar a falha permanente com status «failed» na própria outbox.** Descartada em favor da tabela separada, que deixa a leitura da outbox principal mais limpa e guarda evidência para debug e reprocessamento ([09:17] Larissa pergunta, [09:18] Diego).

## Consequências

**Boas:**

- Cobre indisponibilidades de até cerca de 15 horas ([09:17] Diego). O Product Manager aceita que um cliente fora por mais tempo já tem um problema dele ([09:17] Marcos).
- A DLQ separada fica fácil de consultar e auditar.
- O replay só por ADMIN, com registro de autor, protege a fila de entregas ([09:36] Sofia).

**Ruins:**

- Duas tabelas para manter (outbox e dead letter), e o replay precisa copiar de volta para a outbox.
- Um evento pode chegar com até cerca de 15 horas de atraso, fora da meta de 10 s, quando o cliente está fora.
- Avisar o cliente de que o webhook dele está falhando (por email) ficou fora desta fase ([09:37] Larissa). Até lá, o cliente não recebe aviso ativo; o histórico de entregas pedido na reunião mostra sucesso e falha ([09:34] Marcos).

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Retry indefinido | nunca desiste | evento pendurado para sempre |
| 2. 5 retentativas, 1m→12h | cobre ~15 h; termina | atraso longo no pior caso |
| 3. 3 retentativas | resolve rápido | mata o evento em indisponibilidade comum |
| 4. Status «failed» na outbox | uma tabela só | mistura falhas na leitura principal |

## Mais informações

Rever se a DLQ crescer de forma contínua, ou quando o aviso ao cliente por email entrar no escopo.
