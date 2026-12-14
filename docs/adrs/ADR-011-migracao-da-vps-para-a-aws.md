# ADR-011: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-05-11
- **Relações:**
  - relates to [ADR-006: Fila Redis com worker dedicado para lembretes](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

Desde o MVP, produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor
e deploy por `scripts/deploy.sh` (`docs/ARQUITETURA.md`, seção "Infraestrutura"; ata 2019-04-02, §2,
"Hospedagem: uma VPS contratada pelo Rafael"). Em 2020, ao escolher a fila dos lembretes, o SQS foi
deixado de lado porque o time não estava na AWS: "não vou abrir conta na aws só pra ter fila. se um
dia a gente for pra lá a gente revê" (#arquitetura, 2020-02-12 10:18–10:19, Juliana Prado e Rafael
Lima).

A decisão de migrar aparece nas fontes só depois de executada: "a migração da VPS pra AWS terminou na
sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (#arquitetura,
2021-06-07 09:35, Rafael Lima). Não há ata, mensagem ou e-mail com a discussão que levou a ela, o que
é coerente com o aviso de que "há decisões que aparecem só depois de tomadas, sem a discussão que levou
até elas" (`contexto/LEIA-ME.md`).

**Needs Input:** o motivo da migração. Quem pode responder: Rafael Lima (ex-CTO, responsável pelo
servidor desde 2019), Marcos Teixeira ou Helena Duarte (CEO). Thiago Fonseca entrou em 2021-06-07,
depois da migração concluída (#arquitetura, 2021-06-07 09:30), e não participou da decisão.

## Fatores de decisão

- **Needs Input:** as fontes não registram os fatores que pesaram (custo, escala, disponibilidade ou
  outro). Quem pode responder: Rafael Lima.

## Opções consideradas

1. **Migrar para a AWS (RDS, ElastiCache, aplicação e worker)** — o que foi feito (#arquitetura,
   2021-06-07 09:35, Rafael Lima).
2. **Needs Input:** se outras opções foram avaliadas (permanecer na VPS, outro provedor de nuvem ou
   outra configuração na AWS). As fontes não trazem alternativas. Quem pode responder: Rafael Lima.

## Decisão

Opção escolhida: **migrar a produção da VPS para a AWS**, com o banco no RDS, o Redis no ElastiCache e
a aplicação e o worker rodando na AWS (#arquitetura, 2021-06-07 09:35, Rafael Lima), e a aplicação
preparada para rodar atrás de um balanceador (commit `69b2887`).

**Needs Input:** o motivo da decisão e a data em que ela foi tomada. A data registrada nesta ADR,
2021-05-11, é a do primeiro sinal no código (commit `69b2887`), não a da decisão. Quem pode responder:
Rafael Lima.

## Consequências

### Positivas

- O deploy por SSH na VPS foi removido (`scripts/deploy.sh`, `scripts/crontab` e a configuração do
  supervisor do worker) (commit `cad4e26`, 2021-06-08); em 2022 o deploy era feito por pipeline, que
  atualiza o código nas instâncias, roda as migrations e reinicia o worker (postmortem 2022-04-12,
  "Contexto da infraestrutura").
- O scheduler ganhou contêiner próprio com `schedule:work`, no lugar do crontab da VPS (commit
  `d93c79b`, `docker-compose.yml`).
- A aplicação passou a poder rodar com mais de uma instância atrás do balanceador: a segunda instância
  subiu em 2021-08-09 (#arquitetura, 2021-08-10 09:12, Thiago Fonseca) e, em 2022, eram duas
  instâncias, um contêiner de worker, RDS e ElastiCache (postmortem 2022-04-12, "Contexto da
  infraestrutura").
- O banco gerenciado na AWS tinha criptografia de disco ativada (e-mail da DPO, 2022-05-03, item 2).

### Negativas

- A segunda instância expôs que anexos e sessões estavam no disco local de cada servidor: download de
  anexo com 404 e usuários deslogados, e a segunda instância foi retirada até a correção
  (#arquitetura, 2021-08-10 10:40–10:51). Tratado nos ADR-012 e ADR-013.
- O limite de conexões do RDS passou a ser "uma preocupação" citada na avaliação de multi-tenancy
  (ata 2022-05-20, "Opções avaliadas", (b)).

## Evidências

- **Data da decisão (2021-05-11):** commit `69b2887` (2021-05-11, Rafael Lima — "configuração para
  rodar atrás do load balancer"), primeiro sinal da migração no repositório. A conclusão foi anunciada
  em #arquitetura, 2021-06-07 09:35 ("terminou na sexta", ou seja, 2021-06-04).
- **Commits:** `69b2887` (2021-05-11 — chore: configuração para rodar atrás do load balancer; confia em
  qualquer proxy e manda log para `stderr`), `cad4e26` (2021-06-08 — chore: remove script de deploy da
  vps), `d93c79b` (2021-06-15 — feat(infra): scheduler em contêiner próprio), `3f8c39d` (2021-06-22 —
  feat: rota de health check).
- **Arquivos:** `app/Http/Middleware/TrustProxies.php` (`$proxies = '*'` em `69b2887`; no HEAD o valor
  não está mais definido, alteração feita no commit `40d1dc9`, upgrade para Laravel 10),
  `.env.example` (`LOG_CHANNEL=stderr`), `docker-compose.yml` (serviço `scheduler`),
  `scripts/deploy.sh` (deploy na VPS, removido em `cad4e26`), `routes/web.php` (rota `/health`).
- **Rastros:** `contexto/slack/arquitetura.md` (2020-02-12 10:18–10:19; 2021-06-07 09:30–09:35;
  2021-08-10 09:12–10:51); `docs/postmortems/2022-04-12-deploy-travado.md` ("Contexto da
  infraestrutura"); `contexto/emails/2022-05-03-dpo-criptografia.md` (item 2);
  `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção (b)); `docs/ARQUITETURA.md` ("Infraestrutura").
