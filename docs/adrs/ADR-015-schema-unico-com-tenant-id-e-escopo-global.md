# ADR-015: Schema único com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - supersedes [ADR-003: Isolamento por schema por clínica](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-014: Criptografia de CPF e notas clínicas em nível de campo](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)
  - relates to [ADR-010: Autenticação da API com Sanctum](ADR-010-autenticacao-da-api-com-sanctum.md)

## Contexto e problema

Cada clínica tinha um schema `clinica_<slug>`, e as migrations das tabelas da clínica rodavam schema por
schema com `php artisan tenants:migrate` (docs/ARQUITETURA.md, seção "Banco de dados e clínicas"). Em
12/04/2022 o `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas, e as clínicas ainda
não migradas tiveram erro 500 nesse intervalo (docs/postmortems/2022-04-12-deploy-travado.md, "Resumo"
e "Impacto"). A ação "Avaliar o modelo de multi-tenancy" ficou com Rafael, com prazo 2022-05-20
(postmortem, "Ações").

Na reunião de 2022-05-20, Rafael lembrou os dois problemas a resolver: o tempo de migration cresce com
o número de clínicas (380, com previsão de passar de 600 até o fim de 2023) e o deploy tem estado misto
(ata 2022-05-20, "Contexto").

### Divergência entre as fontes

- **Ata 2022-05-20 (registro formal da decisão):** o motivo é o deploy. A economia de RDS foi citada por
  Thiago como "efeito colateral bem-vindo", mas "**Não foi motivo da escolha**; Rafael pediu para não
  vender a mudança internamente como economia, porque o motivo é o deploy" (ata 2022-05-20, opção (d)).
- **#geral 2023-10-17:** Helena, montando apresentação para o conselho, escreveu que "a unificação do
  banco foi pra economizar no RDS", e Thiago respondeu "sim, a conta caiu bastante depois disso"
  (#geral, 2023-10-17 15:00 e 15:04, Helena Duarte e Thiago Fonseca).

**Fonte adotada: a ata.** É contemporânea da decisão (a mensagem do #geral veio 17 meses depois), é o
registro formal redigido na reunião (ata 2022-05-20, "Redação: Marcos Teixeira") e traz a palavra de
quem decidiu, Rafael, que rejeitou a economia como motivo de forma explícita. Helena não está entre os
participantes da reunião (ata 2022-05-20, "Participantes"). A resposta de Thiago confirma a queda de
custo, que a própria ata previa como efeito colateral, e não contradiz o motivo registrado.

## Fatores de decisão

- O tempo de migration não pode crescer com o número de clínicas (ata 2022-05-20, "Contexto", item 1).
- O deploy não pode ter estado misto entre clínicas (ata 2022-05-20, "Contexto", item 2).
- O time precisa conseguir operar a solução com segurança; ninguém dominava RLS (ata 2022-05-20,
  opção (c)).
- O limite de conexões do RDS já era uma preocupação (ata 2022-05-20, opção (b)).
- A unificação tira a proteção da separação física e exige criptografia de campos antes (e-mail
  2022-05-03, itens 1 e 4, Paula Mendes; ata 2022-05-20, "Condição para a migração").

## Opções consideradas

1. **(a) Manter schema por clínica com migrations em paralelo** — protótipo da Juliana: 8 processos
   reduziriam 5h30 para perto de 50 minutos. Descartada: o tempo continua crescendo, o estado misto
   continua e o paralelismo é limitado pela carga no banco (ata 2022-05-20, opção (a)).
2. **(b) Um banco por clínica** — levantada por Thiago. Descartada: seriam 380 bancos para migrar e
   complicaria custo e gestão de conexões (ata 2022-05-20, opção (b)).
3. **(c) Schema único com Row Level Security do Postgres** — trazida por Beatriz. Descartada: conflita
   com o pool de conexões (risco de herdar a variável de sessão de outra clínica) e ninguém dominava RLS;
   Rafael registrou que pode ser revisitada se o time ganhar experiência (ata 2022-05-20, opção (c)).
4. **(d) Schema único com `tenant_id` e escopo global na aplicação** — proposta de Rafael e Marcos
   (ata 2022-05-20, opção (d)).

## Decisão

Opção escolhida: **(d) schema único com `tenant_id`, trait `BelongsToTenant` com escopo global,
middleware que identifica a clínica do usuário logado "ou do token, na API" e `tenant_id` no payload
dos jobs**, porque "a migration passa a rodar uma vez só, independentemente do número de clínicas, e o
deploy deixa de ter estado misto" (ata 2022-05-20, opção (d)). O `tenants:migrate` deixa de existir
(ata 2022-05-20, opção (d)). A migração só começaria com a criptografia de campos em produção (ata
2022-05-20, "Condição para a migração").

## Consequências

### Positivas

- As migrations da clínica saíram de `database/migrations/tenant` para `database/migrations` (commit
  `08fab1a`) e o `TenantsMigrate` foi removido junto com o `DefinirSchemaTenant` (commit `827b1b7`).
- A janela de migração de sábado terminou "com contagens batendo em todas as tabelas" (#arquitetura,
  2022-06-27 09:10, Thiago Fonseca).
- A API passou a identificar o tenant pelo dono do token Sanctum (`auth:sanctum` seguido de `tenant`),
  removendo o `IdentificarTenantPorCabecalho`, que lia o cabeçalho `X-Clinica` (commit `9356b12`), como
  previa a opção (d) ("ou do token, na API"). **Needs Input:** o que motivou esse "fix" duas semanas
  após a unificação não está registrado. Quem poderia responder: Beatriz Nogueira (autora).
- A conta de infraestrutura caiu depois da unificação (#geral, 2023-10-17 15:04, Thiago Fonseca),
  efeito previsto na ata, mas que não foi motivo (ata 2022-05-20, opção (d)).

### Negativas

- Uma consulta fora do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de
  outra clínica; mitigação: testes de isolamento e revisão obrigatória desses usos (ata 2022-05-20,
  "Riscos discutidos"; commit `f61f605`).
- A reescrita do `lembretes:enfileirar` na unificação passou a comparar horários em UTC, e lembretes
  saíram 3h adiantados até o hotfix de 2022-11-08 (#geral, 2022-11-08 21:52 a 21:56, Juliana Prado e
  Marcos Teixeira; commit `81c9949`).
- **Needs Input:** as fontes não confirmam se o RIPD foi atualizado após a migração (ata 2022-05-20,
  último item da tabela). Quem poderia responder: Paula Mendes (DPO).

## Evidências

- **Data da decisão (2022-05-20):** `contexto/atas/2022-05-20-reuniao-tenancy.md`, opção (d)
  "Escolhida"; #arquitetura, 2022-05-20 12:30, Rafael Lima ("ata da reunião de hoje tá no Notion").
- **Commits:** `396964c` (2022-06-07 — feat: escopo global de tenant nos models), `e75b0d0`
  (2022-06-08 — feat: middleware IdentificarTenant), `08fab1a` (2022-06-09 — feat: tabelas da clínica
  no schema public com tenant_id), `f60eb60` (2022-06-14 — chore: comando para copiar os dados dos
  schemas), `f61f605` (2022-06-21 — test: isolamento entre clínicas), `827b1b7` (2022-06-28 —
  refactor: remove schema por clínica), `9356b12` (2022-07-12 — fix(api): tenant identificado pelo
  dono do token), `81c9949` (2022-11-08 — fix: lembretes saindo 3h adiantados).
- **Arquivos:** `app/Tenancy/BelongsToTenant.php` (escopo global e preenchimento de `tenant_id`),
  `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php` (tenant pelo
  `tenant_id` do usuário autenticado), `routes/api.php`,
  `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`,
  `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`, `app/Console/Commands/TenantsMigrate.php`
  (removido em `827b1b7`).
- **Rastros:** `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`;
  `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-05-20 12:30;
  2022-06-27 09:10); `contexto/slack/geral.md` (2022-11-08; 2023-10-17 15:00 a 15:05).
