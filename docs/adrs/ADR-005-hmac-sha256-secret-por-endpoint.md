# ADR-005: Assinar cada envio com HMAC-SHA256, com secret única por endpoint e rotação com 24 h de convivência

## Status

Aceito

| Campo | Valor |
|---|---|
| Data | Reunião técnica de webhooks (quinta-feira, 09:00); registrada em 20/12/2026 |
| Decisores | Engenheira de Segurança, Tech Lead, Engenheiro Sênior de Plataforma |
| Afeta | [RFC](../RFC.md), [FDD](../FDD.md), [PRD](../PRD.md) |
| Relacionados | Relacionado a [ADR-004](ADR-004-at-least-once-com-x-event-id.md) |

## Contexto

Os eventos carregam dados de pedidos e saem para um endpoint fora da nossa infraestrutura. O cliente precisa validar que a requisição veio de nós e que ninguém alterou o payload no caminho ([09:19] Sofia). Um cliente já vazou uma secret no log da aplicação dele ([09:22] Diego).

## Fatores de decisão

- Autenticidade e integridade verificáveis pelo cliente ([09:19] Sofia).
- Limitar o estrago de um vazamento ([09:21] Sofia).
- Permitir trocar a secret sem interromper a integração ([09:21] Sofia).
- Usar algo que todo cliente sério já tem em biblioteca ([09:20] Sofia).

## Decisão

Opção 2. Cada envio é assinado com HMAC-SHA256 sobre o corpo da requisição, e a assinatura vai no header `X-Signature` ([09:20] Sofia, [09:22] Sofia «Decidido»).

Cada endpoint de webhook tem a sua própria secret, gerada pela plataforma e devolvida ao cliente na criação ([09:21] Sofia, [09:31] Marcos). O cliente pode pedir uma secret nova pela API. Quando rotaciona, a antiga continua válida por 24 horas em paralelo e depois deixa de valer ([09:21] Sofia).

Na mesma linha de segurança, a URL cadastrada tem de ser https; http é recusado na validação. Isso foi tratado como validação, não como decisão de arquitetura ([09:23] Sofia).

## Alternativas Consideradas

1. **Secret global da plataforma.** Descartada: se uma vaza, vazam todas ([09:21] Sofia).
2. **HMAC-SHA256 com secret por endpoint e rotação de 24 h (escolhida).**

A reunião não discutiu outros algoritmos de assinatura. SHA-256 foi escolhido por ser o padrão de mercado ([09:20] Sofia).

## Consequências

**Boas:**

- O cliente confirma origem e integridade com bibliotecas comuns ([09:20] Sofia).
- Um vazamento atinge só um endpoint.
- A rotação com convivência de 24 h dá tempo ao cliente de migrar ([09:21] Sofia).

**Ruins:**

- A plataforma guarda uma secret por endpoint. O worker precisa dela em forma utilizável para assinar, então ela não pode ser guardada só como hash. Como protegê-la em repouso não foi discutido na reunião e fica para o FDD e a revisão de segurança.
- Durante as 24 h de convivência há duas secrets válidas, e o FDD precisa definir como o envio se comporta nesse período.
- A assinatura cobre só o corpo, como decidido ([09:22] Sofia). O `X-Timestamp` vai como header para o cliente poder detectar replay se quiser ([09:44] Diego), mas, fora da assinatura, ele não é autenticado: quem capturar um envio pode reenviá-lo com outro timestamp. O payload traz o seu próprio timestamp ([09:43] Diego), que está assinado.
- A Engenheira de Segurança pediu dois dias úteis para revisar a geração de secret e o HMAC antes do deploy ([09:46] Sofia).

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Secret global | uma secret só para gerir | vazamento atinge todos os clientes |
| 2. Secret por endpoint + rotação | estrago limitado; troca sem parada | muitas secrets para guardar com cuidado |

## Mais informações

Rever se algum cliente exigir assinatura que inclua o timestamp, ou se a revisão de segurança apontar outro esquema.
