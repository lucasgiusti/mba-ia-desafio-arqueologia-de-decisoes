# ADR-003: Isolamento por schema por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - depends on [ADR-002: PostgreSQL como banco de dados](ADR-002-postgresql-como-banco-de-dados.md)
  - superseded by [ADR-015: Schema único com tenant_id e escopo global](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

O Horalis guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis (ata 2019-04-02,
§3). O advogado da empresa (Dr. Otávio) recomendou que os dados de cada clínica ficassem isolados
uns dos outros "da forma mais forte que for viável, para que um erro de programação não exponha
pacientes de uma clínica para outra" (ata 2019-04-02, §3). O MVP atenderia três clínicas parceiras
desde o início (ata 2019-04-02, §1).

O problema era como separar os dados das clínicas no banco PostgreSQL (ADR-002).

## Fatores de decisão

- Orientação do advogado, por se tratar de dado sensível sob a LGPD (ata 2019-04-02, §3;
  docs/ARQUITETURA.md, "Banco de dados e clínicas": "Essa foi a orientação do advogado da empresa").
- Evitar que uma consulta sem filtro mostre pacientes de outra clínica: "Com schemas separados, uma
  consulta esquecida não enxerga outra clínica" (ata 2019-04-02, §3).
- Custo operacional reconhecido na hora: seria preciso rodar as migrations em todos os schemas e
  criar o schema de cada clínica nova (ata 2019-04-02, §3, observação do Rafael).

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) com as mesmas tabelas, e a aplicação apontando para
   o schema da clínica do usuário logado em cada requisição (ata 2019-04-02, §3).
2. **Banco único com coluna `clinica_id` em cada tabela**, filtrando nas consultas — descartada
   "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar
   dados de outra clínica" (ata 2019-04-02, §3).

## Decisão

Opção escolhida: **um schema por clínica**, porque, seguindo a orientação do advogado, um filtro
esquecido numa consulta não tem como mostrar o paciente de outra clínica (ata 2019-04-02, §3;
docs/ARQUITETURA.md, "Banco de dados e clínicas").

Implementação: o schema `public` guarda só `tenants` e `users`; o middleware `DefinirSchemaTenant`
troca o `search_path` para `clinica_<slug>, public`; as migrations da clínica ficam em
`database/migrations/tenant` e rodam com `tenants:migrate`; `tenants:criar` cria clínica, schema e
admin (docs/ARQUITETURA.md, "Banco de dados e clínicas"; commits `3b304c1`, `7a4da6a`, `797ec44`,
`47031f4`).

## Consequências

### Positivas

- Isolamento físico entre clínicas: os dados de saúde de uma clínica nunca ficam na mesma tabela que
  os de outra (docs/ARQUITETURA.md, "Banco de dados e clínicas"). A DPO descreveu esse nível de
  proteção como algo que "vem 'de graça' pela separação" (e-mail DPO 2022-05-03, Paula Mendes).

### Negativas

- Toda migration de tabela da clínica precisa ir para `database/migrations/tenant`; se for para a
  pasta normal, "a tabela é criada só no `public` e a tela quebra" (docs/ARQUITETURA.md, "Banco de
  dados e clínicas").
- Recursos novos precisaram resolver em qual schema ficam: a tabela `jobs` foi um dos argumentos
  contra o driver de fila `database` (#arquitetura, 2020-02-12 10:16, Rafael Lima); a
  `personal_access_tokens` do Sanctum ficou no schema da clínica, e o app passou a mandar o slug no
  login e no header `X-Clinica` (#arquitetura, 2021-02-18 15:12–15:20, Beatriz Nogueira e Rafael
  Lima).
- O `tenants:migrate` percorre os schemas em sequência, e o tempo total cresce com o número de
  clínicas: em 2020, com cerca de 60 clínicas, uma migration parecida levava uns 10 minutos; em
  2022-04-12, com 380 schemas e cerca de 50 segundos por schema, levou cerca de 5h30 (postmortem
  2022-04-12, "Resumo" e "Causa raiz", item 1).
- Estado misto durante o deploy: com o código novo no ar antes de todos os schemas migrados, as
  clínicas ainda não migradas receberam erro 500 no painel e no app; cerca de 1.900 lembretes saíram
  atrasados e cerca de 300 não saíram; 112 chamados de suporte no dia (postmortem 2022-04-12,
  "Impacto" e "Causa raiz", item 2).
- Rollback e paralelização manual não ajudavam: desfazer exigiria rodar o `down` em cada schema
  migrado, com o mesmo problema de tempo, e uma segunda execução do comando foi interrompida pelo
  risco de dois processos pegarem o mesmo schema (postmortem 2022-04-12, linha do tempo 10h40 e
  11h05).
- O comando recebeu ajustes ao longo do tempo: barra de progresso (commit `6d40f5d`), seguir adiante
  se um schema falhar (commit `827eee1`) e, como ação do postmortem, registro do tempo de cada
  schema no log (commit `d2bbdab`; #arquitetura, 2022-04-20 11:30, Juliana Prado).
- Esses problemas levaram à substituição da decisão. O postmortem abriu a ação "Avaliar o modelo de
  multi-tenancy" (postmortem 2022-04-12, "Ações"). Na reunião de 2022-05-20, os dois problemas a
  resolver foram o tempo de migration crescendo com o número de clínicas e o estado misto no deploy;
  foi escolhida a opção (d), schema único com `tenant_id` e escopo global (ata 2022-05-20,
  "Contexto" e opção (d)). O schema por clínica foi removido em 2022-06-28 (commit `827b1b7`), após
  a janela de migração de sábado (#arquitetura, 2022-06-27 09:10, Thiago Fonseca). Ver ADR-015.

## Evidências

- **Data da decisão (2019-04-02):** ata do kickoff técnico de 2019-04-02, §3 ("**Decidido:**
  isolamento por um schema por clínica no banco").
- **Commits:** `3b304c1` (2019-05-06 — wip tenancy), `7a4da6a` (2019-05-08 — schema por clinica:
  migrations da clinica separadas e search_path no middleware), `797ec44` (2019-05-10 — comando
  tenants:migrate), `47031f4` (2019-05-17 — comando pra criar clinica nova (tenants:criar)),
  `6d40f5d` (2019-11-05 — tenants:migrate mostra progresso), `827eee1` (2020-12-02 — tenants:migrate
  segue se um schema falhar), `d2bbdab` (2022-04-20 — chore: tenants:migrate registra no log o tempo
  de cada schema), `827b1b7` (2022-06-28 — refactor: remove schema por clínica).
- **Arquivos:** `app/Http/Middleware/DefinirSchemaTenant.php` (troca do `search_path`, criado em
  `7a4da6a` e removido em `827b1b7`), `app/Tenancy/GerenciadorSchemas.php` (criação, migração e
  troca de schema), `app/Console/Commands/TenantsMigrate.php` (laço sequencial por schema),
  `app/Console/Commands/CriarTenant.php` (`tenants:criar`), `database/migrations/tenant` (migrations
  por clínica).
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (§3); `docs/ARQUITETURA.md` ("Banco de
  dados e clínicas"); `contexto/slack/arquitetura.md` (2019-05-14 10:07–10:09; 2020-02-12 10:16;
  2021-02-18 15:12–15:20; 2022-06-27 09:10); `docs/postmortems/2022-04-12-deploy-travado.md`;
  `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/atas/2022-05-20-reuniao-tenancy.md`.
