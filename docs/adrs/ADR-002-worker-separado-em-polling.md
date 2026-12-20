# ADR-002: Processar a outbox com um worker em processo separado, por polling a cada 2 segundos

## Status

Aceito

| Campo | Valor |
|---|---|
| Data | Reunião técnica de webhooks (quinta-feira, 09:00); registrada em 20/12/2026 |
| Decisores | Tech Lead, Engenheiro Sênior de Plataforma, Engenheiro Pleno de Pedidos, Product Manager |
| Afeta | [RFC](../RFC.md), [FDD](../FDD.md) |
| Relacionados | Depende de [ADR-001](ADR-001-outbox-no-mysql.md) · Relacionado a [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) |

## Contexto

Com a outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), alguém precisa ler os eventos pendentes e enviá-los. O cliente aceita até 10 segundos de atraso ([09:02] Marcos). O MySQL não tem um mecanismo nativo de notificação a processos externos, como o NOTIFY/LISTEN do Postgres ([09:09] Diego).

## Fatores de decisão

- Atender a meta de menos de 10 s ([09:02] Marcos).
- Simplicidade, sem mecanismo improvisado de notificação ([09:09] Diego).
- Disponibilidade: reiniciar a API não pode parar o envio ([09:11] Diego).
- Ordem de entrega dos eventos de um mesmo pedido ([09:12] Larissa pergunta); os clientes não pediram ordem global ([09:14] Marcos).

## Decisão

Opção 1, worker em polling. A cada 2 segundos, o worker busca os eventos pendentes mais antigos em lote pequeno, processa e marca ([09:08] Diego, [09:09] Diego). A latência adicional fica em até 2 segundos no pior caso, o que foi aceito ([09:10] Larissa).

O worker roda como processo separado da API ([09:11] Diego). É uma entry-point nova ao lado de `src/server.ts`, com um script `npm run worker`. Usa o mesmo banco e a mesma stack, mas uma instância própria de PrismaClient, porque é outro processo Node ([09:11] Larissa, [09:11] Bruno, [09:30] Bruno).

Por enquanto há um worker só. Ele processa em ordem de `created_at`, o que dá ordem por pedido. Não há garantia de ordem global, e escalar para vários workers fica para o futuro ([09:12] Diego, [09:13] Larissa).

## Alternativas Consideradas

1. **Polling de 2 s em processo separado (escolhida).**
2. **Trigger do banco para notificar o worker.** Descartada: no MySQL, a trigger só executa SQL e não avisa processo externo; avisar o worker exigiria improviso, como escrever em arquivo ou chamar um endpoint ([09:09] Bruno pergunta, [09:09] Diego responde).
3. **Worker dentro do processo da API.** Descartada: se a API reinicia, o worker para junto ([09:11] Diego).

## Consequências

**Boas:**

- Simples de entender e operar; 2 s cabem com folga na meta de 10 s ([09:09] Diego).
- Reiniciar a API não interrompe o envio ([09:11] Diego).
- Ordem de criação mantida no primeiro envio enquanto houver um worker ([09:12] Diego).

**Ruins:**

- O worker faz consultas a cada 2 s mesmo sem eventos.
- Um worker só é ponto único de vazão e de falha. Escalar exige particionar por `order_id` ou usar lock pessimista, o que perde a ordem implícita ([09:13] Diego). É uma limitação conhecida ([09:13] Larissa).
- Mais um processo para implantar e monitorar.
- Com retentativas ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)), um evento que aguarda nova tentativa pode ser ultrapassado por um evento posterior do mesmo pedido. A reunião não tratou esse caso; ele está nos riscos do [RFC](../RFC.md).

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Polling 2 s, processo separado | simples; independe da API | consulta contínua; um worker só |
| 2. Trigger no MySQL | reativa | MySQL não notifica processo externo |
| 3. Worker dentro da API | um processo a menos | para quando a API reinicia |

## Mais informações

Rever se o volume pedir mais de um worker, ou se a meta de latência cair para perto de 2 s.
