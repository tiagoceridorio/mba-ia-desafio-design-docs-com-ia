# ADR-004: Garantir entrega at-least-once, com X-Event-Id para o cliente descartar repetições

## Status

Aceito

| Campo | Valor |
|---|---|
| Data | Reunião técnica de webhooks (quinta-feira, 09:00); registrada em 20/12/2026 |
| Decisores | Tech Lead, Engenheiro Sênior de Plataforma, Engenheira de Segurança, Product Manager |
| Afeta | [RFC](../RFC.md), [FDD](../FDD.md), [PRD](../PRD.md) |
| Relacionados | Depende de [ADR-001](ADR-001-outbox-no-mysql.md) · Relacionado a [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) |

## Contexto

Com outbox e retentativas ([ADR-001](ADR-001-outbox-no-mysql.md), [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)), um evento pode ser enviado mais de uma vez. Um exemplo (inferência, não citado na reunião) é quando o cliente processou a chamada mas a resposta não chegou dentro do timeout. O sistema precisa dizer qual garantia oferece e como o cliente trata a repetição ([09:24] Diego, [09:25] Bruno).

## Fatores de decisão

- Simplicidade de implementação dos dois lados ([09:25] Diego).
- Seguir o padrão de mercado que os clientes já conhecem ([09:25] Diego).
- Dar ao cliente uma forma inequívoca de reconhecer a repetição ([09:25] Diego).

## Decisão

Opção 1, at-least-once. O cliente pode receber o mesmo evento mais de uma vez e deve estar preparado ([09:24] Diego). Cada evento leva o header `X-Event-Id` com um UUID gerado quando o evento entra na outbox, único por evento. O cliente descarta a repetição pelo `event_id` ([09:25] Diego). A decisão foi fechada em [09:26] Larissa.

O Product Manager documenta esse comportamento em destaque no portal do desenvolvedor ([09:26] Marcos).

## Alternativas Consideradas

1. **At-least-once com X-Event-Id (escolhida).**
2. **Exactly-once.** Descartada: exigiria coordenação dos dois lados e fica muito mais complexa ([09:25] Diego).

## Consequências

**Boas:**

- Implementação simples: o lado emissor pode retentar sem coordenar com o cliente, desde que o cliente descarte repetições pelo `X-Event-Id`.
- É o padrão de mercado; Stripe e GitHub fazem assim ([09:25] Diego).

**Ruins:**

- Joga a responsabilidade de descartar repetições para o cliente ([09:25] Sofia). Cliente que não fizer isso pode processar o mesmo evento duas vezes.
- Exige documentação clara e destacada no portal ([09:26] Marcos).

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. At-least-once + X-Event-Id | simples; padrão conhecido | o cliente precisa descartar repetições |
| 2. Exactly-once | o cliente não precisa descartar | coordenação dos dois lados, muito mais complexo |

## Mais informações

Rever se clientes relatarem problemas recorrentes com repetição apesar do `X-Event-Id`.
