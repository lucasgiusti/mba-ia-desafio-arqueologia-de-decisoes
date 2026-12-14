# ADR-010: Autenticação da API com Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - depends on [ADR-009: API REST versionada na URL](ADR-009-api-rest-versionada-na-url.md)

## Contexto e problema

A API `/api/v1` do app do paciente (ADR-009) precisava de autenticação para os pacientes. Até então só
a equipe da clínica fazia login, por e-mail e senha, com a sessão padrão do Laravel
(`docs/ARQUITETURA.md`, seção "Autenticação"). Beatriz Nogueira propôs JWT com `tymon/jwt-auth`,
que usava no emprego anterior (#arquitetura, 2021-02-17 10:20, Beatriz Nogueira).

O problema levantado foi a revogação: "jwt stateless é chato de revogar. paciente perde o celular,
clínica bloqueia o paciente, como derruba o token?" (#arquitetura, 2021-02-17 10:24, Juliana Prado).

## Fatores de decisão

- Poder revogar o acesso de um paciente (celular perdido, paciente bloqueado pela clínica)
  (#arquitetura, 2021-02-17 10:24, Juliana Prado).
- Não "reinventar sessão em cima de jwt" com blacklist ou refresh (#arquitetura, 2021-02-17 10:27,
  Rafael Lima).
- Ser pacote oficial do Laravel, "menos uma dependência de terceiro" (#arquitetura, 2021-02-17 10:28,
  Beatriz Nogueira).

## Opções consideradas

1. **JWT com `tymon/jwt-auth`** — proposta inicial de Beatriz (#arquitetura, 2021-02-17 10:20);
   descartada por ser difícil de revogar (10:24, Juliana Prado).
2. **JWT com blacklist no cache, ou token curto com refresh** — resposta de Beatriz à objeção da
   revogação (#arquitetura, 2021-02-17 10:25, Beatriz Nogueira); descartada porque seria reinventar
   sessão em cima de JWT (10:27, Rafael Lima).
3. **Laravel Sanctum** — token opaco guardado no banco; revogar é apagar a linha (#arquitetura,
   2021-02-17 10:27, Rafael Lima).

## Decisão

Opção escolhida: **Laravel Sanctum, com um token por dispositivo**, porque o token opaco fica no banco e
revogar é apagar a linha, sem reinventar sessão sobre JWT, e porque é pacote oficial do Laravel
(#arquitetura, 2021-02-17 10:27–10:30, Rafael Lima e Beatriz Nogueira). Registro do fechamento:
"fechado: REST, /api/v1, Sanctum com um token por dispositivo" (#arquitetura, 2021-02-17 10:30,
Rafael Lima).

## Consequências

### Positivas

- Login do paciente por token na `/api/v1/auth/token`, com o nome do dispositivo no token
  (commit `e75f608`, `app/Http/Controllers/Api/V1/AuthController.php`: `createToken($dados['dispositivo'] ?? 'app')`).
- As rotas autenticadas da API usam o guard `auth:sanctum` até o HEAD (`routes/api.php`).

### Negativas

- Com um schema por clínica (ADR-003), a tabela `personal_access_tokens` ficou no schema da clínica, e o
  paciente faz login antes de a aplicação saber a clínica; o app passou a mandar o slug da clínica no
  login e no header `X-Clinica`, e o middleware ajusta o `search_path` antes do Sanctum (#arquitetura,
  2021-02-18 15:12–15:20, Beatriz Nogueira e Rafael Lima; commit `e75f608` em
  `app/Http/Middleware/DefinirSchemaTenant.php`; migration em `database/migrations/tenant`, commit
  `4381c6b`).
- Depois da unificação do banco, a identificação do tenant na API passou a vir do dono do token, e o
  middleware de cabeçalho foi removido (commit `9356b12`, 2022-07-12; ata 2022-05-20, "Opções
  avaliadas", (d)). Isso é tratado no ADR-015.

## Evidências

- **Data da decisão (2021-02-17):** #arquitetura, 2021-02-17 10:30, Rafael Lima ("fechado: REST,
  /api/v1, Sanctum com um token por dispositivo"); instalação no commit `4381c6b` (2021-03-02).
- **Commits:** `4381c6b` (2021-03-02 — feat(api): instala sanctum), `e75f608` (2021-03-04 — feat(api):
  login do paciente por token), `9356b12` (2022-07-12 — fix(api): tenant identificado pelo dono do
  token).
- **Arquivos:** `config/sanctum.php` (configuração do Sanctum), `routes/api.php` (`auth:sanctum` nas
  rotas da v1), `app/Http/Controllers/Api/V1/AuthController.php` (emissão do token por dispositivo),
  `database/migrations/tenant/2019_12_14_000001_create_personal_access_tokens_table.php` (tabela de
  tokens criada nos schemas de clínica).
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17 10:20–10:30; 2021-02-18 15:12–15:20);
  `docs/ARQUITETURA.md` ("Autenticação", situação de 2019).
