# ADR-009: API REST versionada na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - relates to [ADR-001: Monólito Laravel com telas em Blade](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em fevereiro de 2021, Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do app do
paciente: ver horários livres, marcar, ver os agendamentos e cancelar (#arquitetura, 2021-02-17 10:00,
Rafael Lima). Até então o sistema era todo em Blade e não havia API para o app consumir
(#arquitetura, 2021-02-17 10:02, Beatriz Nogueira; 10:03, Rafael Lima). O documento de arquitetura de
2019 já listava como próximo passo um "App do paciente em React Native, consumindo uma API GraphQL"
(`docs/ARQUITETURA.md`, seção "Próximos passos").

O problema a resolver era o formato da API e como evoluí-la sem quebrar o app instalado nos celulares:
"app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha
instalada" (#arquitetura, 2021-02-17 10:10, Beatriz Nogueira).

**Needs Input:** por que a API GraphQL prevista em `docs/ARQUITETURA.md` (2019) não foi adotada. As
fontes de 2021 não mencionam GraphQL; não se sabe se foi avaliada e descartada ou simplesmente
esquecida. Também não há registro de que o app tenha sido feito em React Native. Quem pode responder:
Beatriz Nogueira (autora da proposta de REST) ou Rafael Lima (autor do documento de 2019, ex-CTO).

## Fatores de decisão

- Não é possível forçar a atualização de app de loja; a API não pode quebrar contrato com versões
  antigas (#arquitetura, 2021-02-17 10:10–10:11, Beatriz Nogueira).
- Facilidade de enxergar a versão no log e de rotear; no app, a versão fica só na base URL
  (#arquitetura, 2021-02-17 10:15, Beatriz Nogueira).
- Simplicidade (#arquitetura, 2021-02-17 10:16, Rafael Lima: "vai de URL. simples").
- A API mora no próprio monólito, em `routes/api.php` (#arquitetura, 2021-02-17 10:03, Rafael Lima).

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`)** — proposta de Beatriz; mudança incompatível vira
   `/api/v2` e a v1 continua viva até o pessoal atualizar (#arquitetura, 2021-02-17 10:10–10:11,
   Beatriz Nogueira).
2. **Versão no header** — levantada por Marcos como "mais 'correto'" (#arquitetura, 2021-02-17 10:13,
   Marcos Teixeira); descartada pelos fatores de log, roteamento e base URL (10:15, Beatriz Nogueira).
3. **API GraphQL** — prevista em 2019 (`docs/ARQUITETURA.md`, "Próximos passos").
   **Needs Input:** se chegou a ser considerada em 2021 e por que saiu (Beatriz Nogueira, Rafael Lima).

## Decisão

Opção escolhida: **REST com a versão na URL (`/api/v1`), no próprio monólito**, porque o app de loja
não pode ser forçado a atualizar e a versão na URL é mais fácil de enxergar no log, de rotear e de
configurar no app (#arquitetura, 2021-02-17 10:10–10:16, Beatriz Nogueira e Rafael Lima). Registro do
fechamento: "fechado: REST, /api/v1, Sanctum com um token por dispositivo" (#arquitetura, 2021-02-17
10:30, Rafael Lima).

## Consequências

### Positivas

- `/api/v1` entrou em produção em 2021-03-24, com o app enviado às lojas (#arquitetura, 2021-03-24
  10:05, Beatriz Nogueira).
- O upgrade para Laravel 10 não mudou nada da API "pra fora" (#arquitetura, 2023-07-05 10:04–10:05,
  Beatriz Nogueira e Rafael Lima).
- O app 3.0 continuou usando `/api/v1`, sem precisar de v2 (#arquitetura, 2023-08-01 14:30, Beatriz
  Nogueira); no HEAD, `routes/api.php` só tem o grupo `v1`.

### Negativas

- **Needs Input:** as fontes não registram consequência negativa atribuída ao formato ou ao
  versionamento da API. Quem pode responder: Beatriz Nogueira.

## Evidências

- **Data da decisão (2021-02-17):** #arquitetura, 2021-02-17 10:30, Rafael Lima ("fechado: REST,
  /api/v1, Sanctum com um token por dispositivo"); primeiro código com o prefixo `v1` no commit
  `e75f608` (2021-03-04).
- **Commits:** `4381c6b` (2021-03-02 — feat(api): instala sanctum; prepara `routes/api.php`),
  `e75f608` (2021-03-04 — feat(api): login do paciente por token; cria `Route::prefix('v1')` e
  `app/Http/Controllers/Api/V1/AuthController.php`), `4f09b9c` (2021-03-23 — test(api): endpoints
  da v1).
- **Arquivos:** `routes/api.php` (rotas sob o prefixo `v1`), `app/Http/Controllers/Api/V1/AuthController.php`
  (namespace `Api\V1` dos controllers da API), `tests/Feature/Api/AgendamentosTest.php` (testes dos
  endpoints da v1), `docs/ARQUITETURA.md` (previsão de GraphQL em 2019).
- **Rastros:** `contexto/slack/arquitetura.md` (2021-02-17 10:00–10:30; 2021-03-24 10:05;
  2023-07-05 10:04; 2023-08-01 14:30); `docs/ARQUITETURA.md` ("Próximos passos").
