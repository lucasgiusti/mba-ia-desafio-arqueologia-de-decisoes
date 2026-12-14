# ADR-006: Fila Redis com worker dedicado para lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relações:**
  - supersedes [ADR-004: Lembretes enviados por comando agendado síncrono](ADR-004-lembretes-enviados-por-comando-agendado-sincrono.md)

## Contexto e problema

Desde 2019 o comando `lembretes:enviar` rodava a cada 10 minutos e enviava os e-mails de forma síncrona
(ADR-004; #arquitetura, 2019-06-03 15:40–15:42). Em fevereiro de 2020 a Clínica Movimento reclamou de
pacientes recebendo o lembrete duas ou três vezes (#arquitetura, 2020-02-11 09:14, Marcos Teixeira).

O diagnóstico: a execução das 18h levou 14 minutos; como o cron chama o comando a cada 10 minutos, a execução
seguinte começava antes de a anterior acabar e as duas pegavam os mesmos agendamentos
(#arquitetura, 2020-02-11 09:15–09:16, Marcos Teixeira). O envio era síncrono, com uma conexão SMTP por e-mail,
e o SMTP da VPS ficava lento à tarde (#arquitetura, 2020-02-11 09:22, Juliana Prado). Quando o comando foi
escrito eram 3 clínicas e ele rodava em 20 segundos (#arquitetura, 2020-02-11 09:21, Juliana Prado).

## Fatores de decisão

- Resolver a duplicação **e** o tempo de execução, não só a duplicação
  (#arquitetura, 2020-02-11 09:31, Juliana Prado).
- Não pesar no Postgres, que "já fica apertado na VPS de tarde" (#arquitetura, 2020-02-12 10:15, Rafael Lima).
- Não depender de infraestrutura fora da VPS: "a gente nem tá na aws"
  (#arquitetura, 2020-02-12 10:18–10:19, Juliana Prado e Rafael Lima).
- Leveza do componente novo: "redis eu topo, é leve" (#arquitetura, 2020-02-12 10:23, Juliana Prado).
- Não despachar o mesmo lembrete duas vezes se o worker atrasar (#arquitetura, 2020-02-12 10:28, Juliana Prado).

## Opções consideradas

1. **Só `withoutOverlapping` no agendamento** — paliativo proposto por Rafael. Resolve a duplicação, mas a
   execução seguinte só pula e os lembretes atrasam (#arquitetura, 2020-02-11 09:30–09:31, Rafael Lima e
   Juliana Prado). Mantido apenas como complemento: "o withoutOverlapping entra junto"
   (#arquitetura, 2020-02-11 09:33, Rafael Lima).
2. **Fila com driver database** — o mais fácil, só precisa da tabela `jobs` (#arquitetura, 2020-02-12 10:12,
   Marcos Teixeira). Descartada: polling e lock na tabela `jobs` pesariam no Postgres, e havia dúvida sobre em
   qual schema a tabela ficaria (#arquitetura, 2020-02-12 10:15–10:16, Rafael Lima).
3. **Fila no SQS** — descartada por não estarem na AWS; "não vou abrir conta na aws só pra ter fila. se um dia a
   gente for pra lá a gente revê" (#arquitetura, 2020-02-12 10:18–10:19, Juliana Prado e Rafael Lima).
4. **Fila no Redis com worker em container separado** — proposta de Marcos (#arquitetura, 2020-02-12 10:21).

## Decisão

Opção escolhida: **fila no Redis com worker dedicado**: "fechado: redis + worker dedicado"
(#arquitetura, 2020-02-12 10:25, Rafael Lima), porque o driver database pesaria no Postgres e o SQS exigiria
abrir conta na AWS (opções 2 e 3 acima).

Desenho registrado na mesma conversa:

- o comando vira `lembretes:enfileirar`, que só seleciona o que tem de sair e despacha um job por lembrete
  (#arquitetura, 2020-02-12 10:25, Rafael Lima);
- job `EnviarLembreteAgendamento`, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá"
  (#arquitetura, 2020-02-12 10:26, Rafael Lima);
- trava contra despacho duplicado com lock no cache por agendamento
  (#arquitetura, 2020-02-12 10:28–10:29, Juliana Prado e Marcos Teixeira);
- `withoutOverlapping` no agendamento do comando (#arquitetura, 2020-02-11 09:33; commit `d79772d`).

## Consequências

### Positivas

- Após o deploy, o `lembretes:enfileirar` passou a rodar em 3 segundos
  (#arquitetura, 2020-02-17 11:20, Juliana Prado) e não houve mais reclamação de duplicado
  (#arquitetura, 2020-02-18 09:05, Marcos Teixeira).
- No incidente de 12/04/2022, os jobs de lembrete ficaram no Redis e puderam ser reprocessados com
  `queue:retry` (docs/postmortems/2022-04-12-deploy-travado.md, "O que funcionou" e linha do tempo 15h50).

### Negativas

- Um componente novo para operar: worker no container `worker`, reiniciado por supervisor
  (#arquitetura, 2020-02-17 09:40, Marcos Teixeira; `scripts/supervisor/horalis-worker.conf`, commit `e4cf1d5`).
- No incidente de 2022, jobs da fila `notificacoes` falharam para clínicas não migradas; cerca de 1.900
  lembretes saíram com atraso e cerca de 300 não saíram, e não havia procedimento para pausar o worker durante
  deploy com migration (docs/postmortems/2022-04-12-deploy-travado.md, Impacto e "O que não funcionou").
- Em 2024-03-11, com o Twilio instável, o timeout do job (120 s) maior que o do worker (60 s) fez jobs voltarem
  à fila depois de o SMS já ter saído, gerando repetidos (#arquitetura, 2024-03-12 09:50–09:52, Thiago Fonseca);
  ajustado no commit `83763e2`.

### Evolução posterior

- Com a migração para a AWS, a fila continuou no Redis, agora no ElastiCache (#arquitetura, 2021-06-07 09:35,
  Rafael Lima; docs/postmortems/2022-04-12-deploy-travado.md, Contexto da infraestrutura).
  **Needs Input:** se o SQS foi reavaliado na ida para a AWS, como prometido em 2020-02-12 10:19. Quem poderia
  responder: Rafael Lima ou Thiago Fonseca.

## Evidências

- **Data da decisão (2020-02-12):** #arquitetura, 2020-02-12 10:25, Rafael Lima ("fechado: redis + worker
  dedicado"); no mesmo dia o commit `e4cf1d5` adiciona Redis e worker ao docker-compose.
- **Commits:** `e4cf1d5` (2020-02-12 — redis e worker no docker-compose), `2fb26b9` (2020-02-13 — job de envio
  do lembrete), `d79772d` (2020-02-17 — lembretes:enviar vira lembretes:enfileirar), `8142e75` (2020-02-27 —
  evita lembrete duplicado na fila), `83763e2` (2024-03-12 — chore: ajusta timeout, tries e backoff dos jobs).
- **Arquivos:** `docker-compose.yml` (serviços `redis` e `worker`, commit `e4cf1d5`),
  `scripts/supervisor/horalis-worker.conf` (worker na VPS, commit `e4cf1d5`),
  `app/Jobs/EnviarLembreteAgendamento.php` (job na fila `notificacoes`, commit `2fb26b9`),
  `config/queue.php` (conexão padrão `redis`, commit `2fb26b9`),
  `app/Console/Commands/EnfileirarLembretes.php` (enfileiramento e lock `Cache::add`, commits `d79772d` e `8142e75`),
  `app/Console/Kernel.php` (`everyTenMinutes()->withoutOverlapping()`, commit `d79772d`).
- **Rastros:** contexto/slack/arquitetura.md, 2020-02-11 a 2020-02-18 (problema, opções, decisão e resultado) e
  2024-03-12 (timeouts); docs/postmortems/2022-04-12-deploy-travado.md (fila no incidente).
