# ADR-008: Lembretes por SMS via Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - depends on [ADR-007: Abstração de canal para lembretes](ADR-007-abstracao-de-canal-para-lembretes.md)
  - amended by [ADR-016: WhatsApp Cloud API como canal principal com fallback para SMS](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)

## Contexto e problema

Até março de 2020 os pacientes recebiam o lembrete só por e-mail (docs/ARQUITETURA.md, §Lembretes).
Helena conversou com 6 clínicas e todas relataram o mesmo: "paciente não lê e-mail"
(#arquitetura, 2020-03-10 10:02, Helena Duarte). A Odonto Vila Mariana mediu faltas de 22% em fevereiro
(#arquitetura, 2020-03-10 10:03, Helena Duarte). As clínicas pediam SMS e muitas pediam WhatsApp
(#arquitetura, 2020-03-10 10:06, Helena Duarte).

## Fatores de decisão

- O paciente não abre o e-mail; o problema não é o horário do envio
  (#arquitetura, 2020-03-10 10:14, Helena Duarte).
- Reduzir as faltas: "ficar só no e-mail não resolve as faltas" (#arquitetura, 2020-03-10 10:15, Rafael Lima).
- Rapidez de implementação: "sms dá pra fazer rápido" (#arquitetura, 2020-03-10 10:10, Juliana Prado).
- Usar provedor externo, sem construir nada próprio: "provedor externo, não vou inventar nada"
  (#arquitetura, 2020-03-10 10:18, Rafael Lima).
- API simples e número brasileiro no provedor (#arquitetura, 2020-03-10 10:18, Rafael Lima).

## Opções consideradas

1. **Continuar só no e-mail, melhorando texto e horário** (por exemplo, 24h e 2h antes) — proposta de Marcos
   (#arquitetura, 2020-03-10 10:12). Descartada: "o paciente não abre o e-mail, não é questão de horário"
   (#arquitetura, 2020-03-10 10:14, Helena Duarte; 10:15, Rafael Lima).
2. **WhatsApp** — pedido por muitas clínicas, mas "whatsapp oficial hoje é bem burocrático"
   (#arquitetura, 2020-03-10 10:06 e 10:10, Helena Duarte e Juliana Prado). Ficou para o futuro: "um dia vai ter
   WhatsApp, deixa preparado" (#arquitetura, 2020-03-10 10:22, Helena Duarte).
3. **SMS por provedor externo (Twilio)** — "olhei o Twilio, API simples e tem número brasileiro"
   (#arquitetura, 2020-03-10 10:18, Rafael Lima).

**Needs Input:** se outros provedores de SMS foram avaliados além do Twilio e qual foi a comparação de custo; a
planilha de custo por SMS citada em 2020-03-11 14:15 não está no material. Quem poderia responder: Rafael Lima
ou Marcos Teixeira.

## Decisão

Opção escolhida: **lembretes por SMS via Twilio**: "vamos de SMS" (#arquitetura, 2020-03-10 10:15, Rafael Lima),
porque o paciente não lê e-mail e mudar texto ou horário não resolveria as faltas
(#arquitetura, 2020-03-10 10:14–10:15), e o Twilio tem API simples e número brasileiro
(#arquitetura, 2020-03-10 10:18, Rafael Lima).

O SMS entra como uma implementação de `CanalLembrete` (ADR-007), a classe `SmsTwilio`, com as credenciais no
.env de produção (commit `8aad430`; #arquitetura, 2020-03-11 14:10, Marcos Teixeira). O canal padrão passou a ser `sms`
(commit `ecca671`). A implantação começou pelas 3 parceiras e seguiria para as demais na semana seguinte se não
houvesse problema (#arquitetura, 2020-03-16 11:45, Marcos Teixeira).

## Consequências

### Positivas

- O SMS foi ao ar seis dias depois da decisão, primeiro nas 3 parceiras (#arquitetura, 2020-03-16 11:45,
  Marcos Teixeira).

**Needs Input:** o efeito do SMS sobre as faltas logo após a implantação; as fontes não trazem medição de 2020.
Quem poderia responder: Helena Duarte.

### Negativas

- Custo por mensagem: "uns centavos" (#arquitetura, 2020-03-11 14:15, Marcos Teixeira). Em 2023, o SMS foi
  descrito como "caro por mensagem" e lido "muito menos que whatsapp" (#geral, 2023-09-12 10:18, Rafael Lima).
- Telefones sem DDD exigiram correção no canal (commit `13eb367`, "corrige telefone sem ddd no sms").
- Dependência do provedor: em 2024-03-11 o Twilio ficou instável, estourando timeout, e houve jobs de lembrete
  presos e repetidos (#arquitetura, 2024-03-12 09:50, Thiago Fonseca); ajustado no commit `83763e2`.

### Emenda

Em 2023-09-12 o WhatsApp passou a ser o canal principal e o SMS virou fallback para quem não deu aceite ou quando
a mensagem falha (#geral, 2023-09-12 10:00–10:01, Rafael Lima; commit `16d93d2`). Com o SMS, as faltas nas
clínicas do piloto eram de 18%; com o WhatsApp, 11% (#geral, 2023-09-12 10:02 e 10:18, Rafael Lima). Ver ADR-016.

## Evidências

- **Data da decisão (2020-03-10):** #arquitetura, 2020-03-10 10:15 ("vamos de SMS") e 10:18 (Twilio), Rafael Lima.
- **Commits:** `8aad430` (2020-03-12 — canal de sms (twilio)), `ecca671` (2020-03-16 — config dos lembretes no
  env), `4c4d6a8` (2020-05-06 — testes dos canais de lembrete), `13eb367` (2020-09-09 — corrige telefone sem ddd
  no sms), `16d93d2` (2023-09-12 — feat: whatsapp como canal principal com fallback para sms).
- **Arquivos:** `app/Lembretes/Canais/SmsTwilio.php` (envio pela API do Twilio, commit `8aad430`),
  `config/lembretes.php` (credenciais `TWILIO_*` e canal `sms` como padrão, commits `8aad430` e `ecca671`),
  `.env.example` (`LEMBRETES_CANAL=sms`, commit `ecca671`), `tests/Unit/SmsTwilioTest.php` (commit `4c4d6a8`).
- **Rastros:** contexto/slack/arquitetura.md, 2020-03-10 10:02–10:31, 2020-03-11 e 2020-03-16;
  contexto/slack/geral.md, 2023-09-12 10:00–10:18.
