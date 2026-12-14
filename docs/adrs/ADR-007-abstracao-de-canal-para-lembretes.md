# ADR-007: Abstração de canal para lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - depends on [ADR-006: Fila Redis com worker dedicado para lembretes](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

Em março de 2020 decidiu-se mandar lembretes por SMS, porque "ficar só no e-mail não resolve as faltas"
(ADR-008; #arquitetura, 2020-03-10 10:15, Rafael Lima). Até então o job `EnviarLembreteAgendamento` chamava o envio de e-mail diretamente
(`Mail::to(...)->send(...)` no commit `2fb26b9`). Na mesma conversa, Helena registrou que o WhatsApp viria
depois: "e um dia vai ter WhatsApp, deixa preparado" (#arquitetura, 2020-03-10 10:22, Helena Duarte).

O problema: como fazer o job enviar por SMS sem amarrá-lo a um provedor específico, já sabendo que outros
canais viriam.

## Fatores de decisão

- Preparar o sistema para um canal futuro (WhatsApp) (#arquitetura, 2020-03-10 10:22, Helena Duarte).
- Não acoplar o job ao provedor: "o job não chama o Twilio direto" (#arquitetura, 2020-03-10 10:24, Rafael Lima).
- Manter simples a escolha do canal no primeiro momento (#arquitetura, 2020-03-10 10:27, Rafael Lima).

## Opções consideradas

1. **Job chamando o provedor de SMS diretamente** — afastada de forma explícita: "então o job não chama o Twilio
   direto" (#arquitetura, 2020-03-10 10:24, Rafael Lima).
2. **Interface `CanalLembrete` com uma implementação por canal** — "cria uma interface `CanalLembrete` com
   `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. o SMS é outra implementação.
   quando vier whatsapp é só mais uma" (#arquitetura, 2020-03-10 10:24, Rafael Lima).

Sobre quem escolhe o canal:

1. **Canal escolhido por clínica, nas configurações** — levantado como pergunta por Juliana
   (#arquitetura, 2020-03-10 10:25, Juliana Prado); não adotado.
2. **Um canal para todos, configurado no .env (`LEMBRETES_CANAL`)** — "por enquanto simples"
   (#arquitetura, 2020-03-10 10:27, Rafael Lima).

**Needs Input:** por que a escolha por clínica ficou para depois, além de "por enquanto simples". Quem poderia
responder: Rafael Lima.

## Decisão

Opção escolhida: **interface `CanalLembrete`, com o job dependendo dela e um único canal para todos definido no
.env (`LEMBRETES_CANAL`)**, porque o WhatsApp viria depois e cada canal novo seria só mais uma implementação
(#arquitetura, 2020-03-10 10:22–10:27, Helena Duarte e Rafael Lima).

No commit `850b301` (Rafael Lima, 2020-03-10), o job passa a receber `CanalLembrete` por injeção, o e-mail vira
`EmailCanal` e o `AppServiceProvider` faz o bind da interface. O canal passou a ser lido de `LEMBRETES_CANAL`
em `config/lembretes.php` (commits `8aad430` e `ecca671`).

## Consequências

### Positivas

- O SMS entrou como implementação separada (`SmsTwilio`) dois dias depois, sem mexer na lógica do job
  (commit `8aad430`; #arquitetura, 2020-03-10 10:30–10:31).
- Um canal `LogCanal` passou a ser usado em desenvolvimento (commit `8e6ba6a`, "canal log pros lembretes em dev").
- Em 2023, o WhatsApp "entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp
  e cai pro sms. quase não mexemos no job" (#geral, 2023-09-12 10:05, Marcos Teixeira); "a interface de 2020 se
  pagou" (#geral, 2023-09-12 10:06, Juliana Prado). Ver ADR-016.

### Negativas

- A interface precisou crescer para o fallback: o commit `16d93d2` acrescenta o método `aceita(Paciente)` ao
  `CanalLembrete` e cria `CanalComFallback` e `FabricaDeCanais`.
- O canal único no .env valia para todas as clínicas: com o padrão `LEMBRETES_CANAL=sms` (commit `ecca671`),
  o e-mail deixou de ser usado como lembrete, embora `EmailCanal` continuasse no código (#arquitetura,
  2020-03-10 10:27). **Needs Input:** se houve pedido de clínica por canal diferente entre 2020 e 2023. Quem
  poderia responder: Helena Duarte.
- A partir de `16d93d2` (2023-09-12), `app/Lembretes/FabricaDeCanais.php` só monta `whatsapp` e `sms`;
  `EmailCanal` ficou sem uso e foi apagado em `5b4aca3` (2023-12-05). A remoção é limpeza de código sem uso,
  não uma decisão à parte (ver o índice, candidatos que não viraram ADR).

## Evidências

- **Data da decisão (2020-03-10):** #arquitetura, 2020-03-10 10:24, Rafael Lima (interface proposta e aceita
  na conversa); commit `850b301` no mesmo dia, 10:40.
- **Commits:** `850b301` (2020-03-10 — interface de canal pros lembretes), `8aad430` (2020-03-12 — canal de sms
  (twilio)), `ecca671` (2020-03-16 — config dos lembretes no env), `8e6ba6a` (2020-07-08 — canal log pros
  lembretes em dev), `16d93d2` (2023-09-12 — feat: whatsapp como canal principal com fallback para sms),
  `5b4aca3` (2023-12-05 — chore: remove canal de e-mail dos lembretes).
- **Arquivos:** `app/Lembretes/CanalLembrete.php` (a interface, commit `850b301`),
  `app/Lembretes/Canais/EmailCanal.php` (e-mail como implementação, commit `850b301`),
  `app/Jobs/EnviarLembreteAgendamento.php` (job recebe `CanalLembrete`, commit `850b301`),
  `app/Providers/AppServiceProvider.php` (bind da interface), `config/lembretes.php` (canal por `LEMBRETES_CANAL`),
  `app/Lembretes/CanalComFallback.php` (cadeia de canais, commit `16d93d2`).
- **Rastros:** contexto/slack/arquitetura.md, 2020-03-10 10:22–10:31; contexto/slack/geral.md,
  2023-09-12 10:05–10:06.
