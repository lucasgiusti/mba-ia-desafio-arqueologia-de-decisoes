# Mapeamento do legado: inventário de decisões

> Artefato intermediário (não é ADR). Foi o esqueleto de consistência montado **antes** da redação das ADRs: lista fechada de decisões, datas, relações, evidências, pontos de Needs Input e divergências. As ADRs foram escritas a partir deste arquivo e conferidas de volta contra as fontes.

Fontes: código no HEAD, `git log` da `main` (163 commits, 2019-04-01 a 2026-11-26) e os rastros (`docs/ARQUITETURA.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/atas/*`, `contexto/emails/*`, `contexto/slack/*`).

Legenda das fontes do porquê: **ATA19** = `contexto/atas/2019-04-02-kickoff-tecnico.md`; **ARQ** = `docs/ARQUITETURA.md`; **PM22** = `docs/postmortems/2022-04-12-deploy-travado.md`; **DPO** = `contexto/emails/2022-05-03-dpo-criptografia.md`; **ATA22** = `contexto/atas/2022-05-20-reuniao-tenancy.md`; **#arq** = `contexto/slack/arquitetura.md`; **#geral** = `contexto/slack/geral.md`.

## 1. Decisões que viraram ADR

| ADR | Decisão | Status | Data (fonte da data) | Commits | Porquê (fonte) | Needs Input / divergência |
|-----|---------|--------|----------------------|---------|----------------|---------------------------|
| 001 | Monólito Laravel com telas em Blade, sem front-end separado | Accepted | 2019-04-02 (ATA19) | `c5c258b`, `92b00f0` | ATA19 §2: time domina PHP/Laravel, prazo de 3 meses, telas simples; Node+React descartado | — |
| 002 | PostgreSQL como banco de dados | Accepted | 2019-04-02 (ATA19) | `c5c258b` (`DB_CONNECTION=pgsql`) | ATA19 só diz "o Rafael já deixou configurado" | **Needs Input**: motivo e alternativas |
| 003 | Isolamento de clínicas por um schema por clínica (`search_path`, `tenants:migrate`) | Superseded | 2019-04-02 (ATA19) | `3b304c1`, `7a4da6a`, `797ec44`, `47031f4` | ATA19 §3 e ARQ: orientação do advogado (LGPD, dado sensível); `clinica_id` descartado | — |
| 004 | Lembretes enviados de forma síncrona por comando agendado (`lembretes:enviar`, cron a cada 10 min) | Superseded | 2019-06-04 (commit `2187466`) | `2187466` | ATA19 §2 ("comando agendado no cron"); #arq 2019-06-03 ("por enquanto síncrono mesmo, são 3 clínicas") | **Needs Input**: alternativas avaliadas em 2019 |
| 005 | Anexos no disco local do servidor (disco `anexos`, `storage/app/anexos`) | Superseded | 2019-06-07 (commit `33e9bfb`) | `33e9bfb` | ARQ descreve, sem motivo | **Needs Input**: motivo e alternativas |
| 006 | Fila no Redis com worker dedicado para os lembretes (`lembretes:enfileirar` + job `EnviarLembreteAgendamento` na fila `notificacoes`) | Accepted | 2020-02-12 (#arq) | `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75` | #arq 2020-02-11/12: execução de 14 min duplicava lembretes; database e SQS descartados; `withoutOverlapping` só paliativo | — |
| 007 | Abstração `CanalLembrete` para os canais de lembrete | Accepted | 2020-03-10 (#arq) | `850b301` | #arq 2020-03-10: "um dia vai ter WhatsApp, deixa preparado"; job não chama provedor direto; canal único no `.env` | — |
| 008 | Lembretes por SMS via Twilio | Accepted (amended by 016) | 2020-03-10 (#arq) | `8aad430`, `ecca671` | #arq 2020-03-10: paciente não lê e-mail, faltas 22%; "só e-mail com texto/horário melhor" descartado; WhatsApp burocrático; Twilio = API simples + número BR | — |
| 009 | API REST no próprio monólito, versionada na URL (`/api/v1`) | Accepted | 2021-02-17 (#arq) | `4381c6b`, `e75f608`, `4f09b9c` | #arq 2021-02-17: app de loja não força atualização; versão no header descartada | ARQ previa GraphQL: **Needs Input** sobre por que foi abandonado |
| 010 | Autenticação da API com Laravel Sanctum (token opaco por dispositivo) | Accepted | 2021-02-17 (#arq) | `4381c6b`, `e75f608` | #arq 2021-02-17: JWT (tymon/jwt-auth) difícil de revogar; Sanctum oficial, revogar = apagar linha | — |
| 011 | Migração da VPS para a AWS (RDS, ElastiCache, instâncias atrás de balanceador) | Accepted | 2021-05-11 (commit `69b2887`) | `69b2887`, `cad4e26`, `d93c79b`, `3f8c39d` | #arq 2021-06-07 só registra a conclusão; PM22 descreve a infra | **Needs Input**: motivo, alternativas e data da decisão |
| 012 | Anexos no S3 com download por URL pré-assinada | Accepted | 2021-08-10 (#arq) | `72295a3`, `1eec607`, `220dd2e` | #arq 2021-08-10: 2ª instância → upload numa, download noutra (404) | — |
| 013 | Sessões (e cache) no Redis | Accepted | 2021-08-10 (#arq) | `4e96d46` | #arq 2021-08-10: deslogamento ao trocar de instância | **Needs Input**: alternativas (só Redis foi citado) |
| 014 | Criptografia em nível de campo de CPF e notas clínicas + `cpf_hash` (HMAC) para busca | Accepted | 2022-05-04 (DPO, resposta do Rafael) | `1be1d22`, `98ff77d`, `1896d92`, `0b019de` | DPO: unificação tira a proteção da separação física; criptografia de disco do RDS não basta | — |
| 015 | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 (ATA22) | `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12` | ATA22: tempo de migration cresce com nº de clínicas + estado misto no deploy (PM22); opções (a) paralelo, (b) banco por clínica, (c) RLS descartadas | **Divergência**: #geral 2023-10-17 diz que foi "pra economizar no RDS"; ATA22 diz que economia "não foi motivo da escolha". Adotada ATA22 |
| 016 | WhatsApp (Cloud API da Meta) como canal principal, com fallback para SMS e opt-in | Accepted | 2023-09-12 (#geral + commit `16d93d2`) | `174d1ba`, `e1dc55f`, `16d93d2`, `0e38e8f` | #geral 2023-09-12: piloto 18%→11% de faltas; SMS caro e pouco lido; BSP descartado (custo + intermediário com dado de paciente) | — |

## 2. Relações

| De | Relação | Para | Sustentação |
|----|---------|------|-------------|
| 003 | depends on | 002 | schemas e `search_path` são recursos do Postgres (ARQ) |
| 006 | supersedes | 004 | `d79772d`: `lembretes:enviar` vira `lembretes:enfileirar` |
| 007 | depends on | 006 | `850b301` muda o job `EnviarLembreteAgendamento` para chamar o canal |
| 008 | depends on | 007 | #arq 2020-03-10: "o SMS é outra implementação" |
| 009 | relates to | 001 | #arq 2021-02-17: "a api mora no mesmo monolito" |
| 010 | depends on | 009 | Sanctum autentica a `/api/v1` |
| 011 | relates to | 006 | #arq 2020-02-12: SQS adiado "se um dia a gente for pra lá a gente revê" |
| 012 | supersedes | 005 | `1eec607`, `220dd2e` |
| 012 | depends on | 011 | bucket e role criados na AWS (#arq 2021-08-10/12) |
| 013 | depends on | 006 | "usa a conexão que já existe" (Redis da fila, no ElastiCache) |
| 013 | relates to | 012 | mesma causa (2ª instância), mesmo dia |
| 015 | supersedes | 003 | `827b1b7` remove schema por clínica |
| 015 | depends on | 014 | DPO item 4 e ATA22 "Condição para a migração" |
| 015 | relates to | 010 | `9356b12`: tenant da API passa a vir do dono do token |
| 016 | amends | 008 | SMS deixa de ser o canal único e vira fallback |
| 016 | depends on | 007 | #geral 2023-09-12: "mais uma implementação do `CanalLembrete`" |

## 3. Candidatos avaliados que não viraram ADR

Ver a seção correspondente em [README.md](README.md).
