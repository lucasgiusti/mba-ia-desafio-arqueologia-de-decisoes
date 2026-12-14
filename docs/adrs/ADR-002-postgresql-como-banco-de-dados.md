# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:** nenhuma

## Contexto e problema

No kickoff técnico do MVP, entre os "outros pontos de stack", o banco aparece apenas como "Postgres
(o Rafael já deixou configurado)" (ata 2019-04-02, §2). A mesma reunião decidiu o monólito Laravel
(ver ADR-001) e o isolamento por schema por clínica (ata 2019-04-02, §2 e §3).

A ata registra o banco como fato já dado, sem discussão: não há motivo, nem alternativa, nem
responsável pela escolha além de quem deixou configurado. O commit inicial, um dia antes da reunião,
já traz `DB_CONNECTION=pgsql` no `.env.example`, `'default' => env('DB_CONNECTION', 'pgsql')` no
`config/database.php` e um serviço `postgres` (imagem `postgres:11`) no `docker-compose.yml` (commit
`c5c258b`).

**Needs Input:** por que o PostgreSQL foi escolhido. Nenhuma fonte (ata, documento de arquitetura,
Slack, e-mail) registra o motivo. Quem poderia responder: Rafael Lima (ex-CTO, que configurou o
banco; saiu em 2024-06-28, #geral 2024-06-28 16:50–16:55) ou Juliana Prado (presente no kickoff;
saiu em 2023-12-19, #geral 2023-12-19 17:30).

**Needs Input:** quando e por quem a escolha foi de fato feita. A configuração é anterior à reunião
(commit `c5c258b`, 2019-04-01), e a ata só a registra. Quem poderia responder: Rafael Lima.

## Fatores de decisão

- **Needs Input:** as fontes não registram fatores de decisão para o banco. O único registro é que o
  Rafael "já deixou configurado" (ata 2019-04-02, §2). Quem poderia responder: Rafael Lima.

## Opções consideradas

1. **PostgreSQL** — a opção configurada no projeto (commit `c5c258b`) e registrada na ata (ata
   2019-04-02, §2).

**Needs Input:** quais outras opções foram avaliadas, se alguma foi. As fontes não citam nenhuma
alternativa de banco; a presença de blocos `mysql` e `sqlite` no `config/database.php` do commit
`c5c258b` vem do skeleton padrão do Laravel e não indica avaliação. Quem poderia responder: Rafael
Lima.

## Decisão

Opção escolhida: **PostgreSQL**, configurado pelo Rafael antes do kickoff e registrado na ata como
ponto de stack (ata 2019-04-02, §2; commit `c5c258b`).

**Needs Input:** o porquê da escolha (ver "Contexto e problema").

## Consequências

### Positivas

- O isolamento por clínica decidido na mesma reunião foi implementado com recursos do PostgreSQL: um
  schema `clinica_<slug>` por clínica e troca do `search_path` da conexão a cada requisição
  (docs/ARQUITETURA.md, "Banco de dados e clínicas"; commit `7a4da6a`). Ver ADR-003.
- Em 2022, o Row Level Security do PostgreSQL entrou como opção (c) na avaliação do modelo de
  multi-tenancy, ainda que descartada (ata 2022-05-20, "Opções avaliadas", (c)).
- A escolha se manteve: na AWS o banco passou a ser "Postgres gerenciado na AWS (RDS)" (postmortem
  2022-04-12, "Contexto da infraestrutura"), e o `docker-compose.yml` no HEAD usa a imagem
  `postgres:16.15-alpine`.

### Negativas

**Needs Input:** as fontes não registram consequências negativas atribuídas à escolha do PostgreSQL
em si. Quem poderia responder: Thiago Fonseca (infra desde 2021-06-07) ou Camila Rocha (tech lead
atual).

## Evidências

- **Data da decisão (2019-04-02):** ata do kickoff técnico de 2019-04-02, §2 ("Banco: Postgres (o
  Rafael já deixou configurado)"); a configuração já estava no commit `c5c258b`, de 2019-04-01.
- **Commits:** `c5c258b` (2019-04-01 — projeto inicial (laravel 5.8): `DB_CONNECTION=pgsql` e
  serviço `postgres:11`), `7a4da6a` (2019-05-08 — schema por clinica: migrations da clinica
  separadas e search_path no middleware).
- **Arquivos:** `.env.example` (`DB_CONNECTION=pgsql`, desde `c5c258b` até o HEAD),
  `config/database.php` (conexão padrão `pgsql`), `docker-compose.yml` (serviço `postgres`, de
  `postgres:11` em `c5c258b` a `postgres:16.15-alpine` no HEAD).
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (§2); `docs/ARQUITETURA.md` ("Banco de
  dados e clínicas"); `docs/postmortems/2022-04-12-deploy-travado.md` ("Contexto da
  infraestrutura"); `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção (c)).
