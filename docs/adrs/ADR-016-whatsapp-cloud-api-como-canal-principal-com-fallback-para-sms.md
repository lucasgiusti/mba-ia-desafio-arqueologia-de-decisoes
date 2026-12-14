# ADR-016: WhatsApp Cloud API como canal principal com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:**
  - amends [ADR-008: Lembretes por SMS via Twilio](ADR-008-lembretes-por-sms-via-twilio.md)
  - depends on [ADR-007: Abstração de canal para lembretes](ADR-007-abstracao-de-canal-para-lembretes.md)

## Contexto e problema

Desde 2020 os lembretes saíam por SMS via Twilio, com um canal único para todas as clínicas configurado
no `.env` (#arquitetura, 2020-03-10 10:15 a 10:27, Rafael Lima; commit `ecca671`). Já em 2020 as
clínicas pediam WhatsApp, mas o WhatsApp oficial era "bem burocrático" naquele momento (#arquitetura,
2020-03-10 10:06 e 10:10, Helena Duarte e Juliana Prado), e Helena pediu para deixar o sistema
preparado para ele (#arquitetura, 2020-03-10 10:22, Helena Duarte).

Em 2023 houve um piloto de WhatsApp em 40 clínicas, em julho e agosto, no qual as faltas caíram de 18%
para 11% (#geral, 2023-09-12 10:02, Rafael Lima). Segundo Rafael, "o SMS é o 18% do piloto. é caro por
mensagem e paciente lê muito menos que whatsapp" (#geral, 2023-09-12 10:18, Rafael Lima).

**Needs Input:** as fontes não dizem como o piloto foi executado (o canal de WhatsApp só entra na `main`
em 2023-09-05, commit `174d1ba`, depois do período do piloto), nem como as 40 clínicas foram escolhidas.
Quem poderia responder: Marcos Teixeira ou Juliana Prado.

## Fatores de decisão

- Redução de faltas medida no piloto: de 18% para 11% (#geral, 2023-09-12 10:02, Rafael Lima).
- SMS caro por mensagem e menos lido que WhatsApp (#geral, 2023-09-12 10:18, Rafael Lima).
- Não pôr mais um intermediário guardando dado de paciente nem pagar sobretaxa por mensagem (#geral,
  2023-09-12 10:24, Juliana Prado).
- Simplicidade da integração direta: "template aprovado no gerenciador da Meta e uma chamada HTTP por
  lembrete" (#geral, 2023-09-12 10:25, Rafael Lima).
- Encaixe na abstração existente: "mais uma implementação do `CanalLembrete`" (#geral, 2023-09-12
  10:05, Marcos Teixeira).

## Opções consideradas

1. **Continuar só no SMS** — descartada: o SMS corresponde aos 18% de faltas do piloto, é caro por
   mensagem e menos lido (#geral, 2023-09-12 10:15 e 10:18, Thiago Fonseca e Rafael Lima).
2. **WhatsApp por um BSP** — dois BSPs foram olhados; descartados porque cobram por mensagem em cima do
   que a Meta já cobra e seriam mais um intermediário guardando dado de paciente (#geral, 2023-09-12
   10:20 e 10:24, Thiago Fonseca e Juliana Prado).
3. **WhatsApp direto pela Cloud API da Meta, com SMS de fallback** — escolhida (#geral, 2023-09-12
   10:00 e 10:25, Rafael Lima).

## Decisão

Opção escolhida: **WhatsApp pela Cloud API da Meta como canal principal dos lembretes em todas as
clínicas, só para pacientes com `aceita_whatsapp` marcado, com SMS como fallback quando não há aceite ou
a mensagem falha** (#geral, 2023-09-12 10:00 e 10:01, Rafael Lima), porque o piloto reduziu as faltas
de 18% para 11% e o SMS é caro e pouco lido (#geral, 2023-09-12 10:02 e 10:18, Rafael Lima), e a
integração direta evita o custo e o intermediário de um BSP (#geral, 2023-09-12 10:24 e 10:25, Juliana
Prado e Rafael Lima).

A decisão emenda a ADR-008: o SMS deixa de ser o canal único e passa a ser fallback (#geral,
2023-09-12 10:00, Rafael Lima). No código, a configuração de canal único (`LEMBRETES_CANAL=sms`) foi
substituída pela cadeia `['whatsapp', 'sms']` montada por `CanalComFallback` (commit `16d93d2`).

## Consequências

### Positivas

- O canal entrou "com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job"
  (#geral, 2023-09-12 10:05, Marcos Teixeira); "a interface de 2020 se pagou" (#geral, 2023-09-12
  10:06, Juliana Prado).
- O resultado do piloto foi usado comercialmente: post no LinkedIn e 3 clínicas pedindo demo (#geral,
  2023-09-13 09:40, Helena Duarte).
- A cadeia de fallback ficou coberta por testes (commit `0e38e8f`).

### Negativas

- O aceite de WhatsApp ficou só no cadastro do paciente no painel; no app, só "na próxima versão"
  (#geral, 2023-09-12 10:09, Beatriz Nogueira).

## Evidências

- **Data da decisão (2023-09-12):** #geral, 2023-09-12 10:00, Rafael Lima ("a partir de hoje o WhatsApp
  é o canal principal"), e commit `16d93d2` do mesmo dia.
- **Commits:** `174d1ba` (2023-09-05 — feat: canal de whatsapp pela cloud api), `e1dc55f`
  (2023-09-06 — feat: opt-in de whatsapp no cadastro do paciente), `16d93d2` (2023-09-12 — feat:
  whatsapp como canal principal com fallback para sms), `0e38e8f` (2023-09-19 — test: fallback dos
  canais de lembrete).
- **Arquivos:** `app/Lembretes/Canais/WhatsAppCloud.php` (aceita só paciente com `aceita_whatsapp` e
  telefone), `app/Lembretes/CanalComFallback.php` (tenta cada canal em ordem),
  `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php` (`'canais' => ['whatsapp', 'sms']`),
  `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`,
  `tests/Unit/CanalComFallbackTest.php`.
- **Rastros:** `contexto/slack/geral.md` (2023-09-12 10:00 a 10:32; 2023-09-13 09:40);
  `contexto/slack/arquitetura.md` (2020-03-10 10:06 a 10:27).
