# ADR-004: Lembretes enviados por comando agendado síncrono

- **Status:** Superseded
- **Data:** 2019-06-04
- **Relações:**
  - superseded by [ADR-006: Fila Redis com worker dedicado para lembretes](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O escopo do MVP incluía o "lembrete do atendimento para o paciente por e-mail" (ata 2019-04-02, §1).
No kickoff, a forma de envio ficou como "Lembretes: comando agendado no cron (detalhes com a
Juliana)", e o e-mail sairia pelo "SMTP do provedor da VPS por enquanto" (ata 2019-04-02, §2). A
produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor
(docs/ARQUITETURA.md, "Infraestrutura").

O problema era como disparar o e-mail de lembrete com até 24 horas de antecedência para os
agendamentos de todas as clínicas, cada uma no seu schema (docs/ARQUITETURA.md, "Lembretes";
ADR-003).

## Fatores de decisão

- Volume pequeno na época: "por enquanto síncrono mesmo, são 3 clínicas" (#arquitetura, 2019-06-03
  15:42, Rafael Lima).
- A orientação do kickoff já apontava para um comando agendado no cron (ata 2019-04-02, §2).

## Opções consideradas

1. **Comando agendado no cron que envia os e-mails de forma síncrona** (`lembretes:enviar`, a cada
   10 minutos) (#arquitetura, 2019-06-03 15:40, Juliana Prado; commit `2187466`).

**Needs Input:** quais alternativas foram avaliadas em 2019, se alguma foi. As fontes não registram
outra opção discutida. Quem poderia responder: Rafael Lima (ex-CTO, saiu em 2024-06-28, #geral
2024-06-28 16:50) ou Juliana Prado (responsável pelos lembretes no MVP, ata 2019-04-02, §4; saiu em
2023-12-19, #geral 2023-12-19 17:30).

## Decisão

Opção escolhida: **comando `lembretes:enviar`, agendado no `app/Console/Kernel.php` para rodar a
cada 10 minutos, enviando o e-mail na hora**, porque eram só 3 clínicas e isso bastava "por
enquanto" (#arquitetura, 2019-06-03 15:40–15:42, Juliana Prado e Rafael Lima).

O comando passa por todas as clínicas, busca os agendamentos das próximas 24 horas que ainda não
tiveram lembrete, envia o e-mail de forma síncrona pelo SMTP do `.env` e grava
`lembrete_enviado_em`; o cron do servidor chama o `schedule:run` a cada minuto (docs/ARQUITETURA.md,
"Lembretes"; commit `2187466`).

## Consequências

### Positivas

- Com 3 clínicas, o comando rodava em cerca de 20 segundos (#arquitetura, 2020-02-11 09:21, Juliana
  Prado).
- O MVP entrou no ar com os lembretes por e-mail em 2019-07-01 (#arquitetura, 2019-06-03 15:40 e
  2019-07-01 09:00).

### Negativas

- O tempo do comando cresceu com o número de clínicas: em 2020-02-10, às 18h, levou 14 minutos
  (#arquitetura, 2020-02-11 09:15, Marcos Teixeira).
- Como o cron chamava o comando a cada 10 minutos, a execução seguinte começava antes da anterior
  acabar e as duas pegavam os mesmos agendamentos; pacientes receberam o lembrete duas ou três vezes
  (#arquitetura, 2020-02-11 09:14–09:16, Marcos Teixeira).
- O envio síncrono abria uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde
  (#arquitetura, 2020-02-11 09:22, Juliana Prado).
- `withoutOverlapping` foi avaliado como paliativo, mas "resolve a duplicação, não o tempo": a
  execução seguinte só pula e os lembretes atrasam (#arquitetura, 2020-02-11 09:30–09:31, Rafael
  Lima e Juliana Prado).
- Esses problemas levaram à substituição: em 2020-02-12 foi decidido tirar o envio de dentro do
  comando, com fila no Redis e worker dedicado; o comando virou `lembretes:enfileirar`, que só
  despacha um job por lembrete (#arquitetura, 2020-02-12 10:25–10:26, Rafael Lima; commit
  `d79772d`). Ver ADR-006.

## Evidências

- **Data da decisão (2019-06-04):** commit `2187466` (2019-06-04), que cria o comando
  `lembretes:enviar` e o agenda com `everyTenMinutes()`; a conversa que registra a escolha síncrona
  é da véspera (#arquitetura, 2019-06-03 15:40–15:42).
- **Commits:** `2187466` (2019-06-04 — lembrete de consulta por email), `4115d91` (2019-07-05 — nao
  mandar lembrete pra agendamento cancelado), `136dc02` (2019-09-18 — testes do comando de
  lembrete), `d79772d` (2020-02-17 — lembretes:enviar vira lembretes:enfileirar).
- **Arquivos:** `app/Console/Commands/EnviarLembretes.php` (laço por clínica com
  `Mail::to(...)->send(...)` síncrono; criado em `2187466`, removido em `d79772d`),
  `app/Console/Kernel.php` (agendamento `everyTenMinutes()`), `app/Mail/LembreteConsulta.php`
  (e-mail do lembrete).
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (§1, §2 e §4); `docs/ARQUITETURA.md`
  ("Lembretes" e "Infraestrutura"); `contexto/slack/arquitetura.md` (2019-06-03 15:40–15:42;
  2019-07-01 09:00; 2020-02-11 09:14–09:31; 2020-02-12 10:25–10:26).
