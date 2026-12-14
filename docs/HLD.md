# HLD: Horalis

> High Level Design da Horalis como ela está no HEAD do repositório. Duas origens de informação, sempre separadas no texto:
> **código** (o que está no repositório, incluindo o `docker-compose.yml`, que é o ambiente de **desenvolvimento**) e
> **rastros** (produção, que não está no código: `docs/postmortems/2022-04-12-deploy-travado.md` e `contexto/slack/arquitetura.md`).
> Decisões citadas apontam para as ADRs vigentes em [`docs/adrs/`](./adrs/); o inventário está em `docs/adrs/mapeamento-legado.md`.

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, ela precisa:

- servir o **painel** da recepção (agenda, agendamentos, pacientes, anexos, profissionais, lista de espera) e a **API do app do paciente** (horários livres, marcar, listar, cancelar/reagendar) a partir de um único código;
- isolar os dados de cada clínica num banco compartilhado;
- enviar **lembretes** de consulta 24 h antes, por WhatsApp com fallback para SMS, sem duplicar nem travar o fluxo web;
- guardar anexos de agendamento fora dos servidores da aplicação, com download temporário;
- proteger dado sensível (CPF, notas clínicas) em nível de campo.

Stack (código): PHP 8.2 (`php:8.2.34-fpm-bookworm` em `docker/Dockerfile`), Laravel 10 (`composer.json` `laravel/framework ^10.10`), Sanctum 3, PostgreSQL 16, Redis 7, cliente S3 via `league/flysystem-aws-s3-v3`, `sentry/sentry-laravel`.

## 2. Arquitetura geral

Monólito Laravel com telas em Blade e API no mesmo código ([ADR-001](./adrs/ADR-001-monolito-laravel-com-blade.md), [ADR-009](./adrs/ADR-009-api-rest-versionada-na-url.md)). O mesmo binário (imagem `horalis-app`) roda em três papéis: **web** (php-fpm), **worker** (fila) e **scheduler** (agendador). Estado fica fora dos processos: PostgreSQL ([ADR-002](./adrs/ADR-002-postgresql-como-banco-de-dados.md)), Redis para fila, cache e sessão ([ADR-006](./adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-013](./adrs/ADR-013-sessoes-no-redis.md)) e S3 para anexos ([ADR-012](./adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Isso permite várias instâncias web atrás de um balanceador, que é como produção roda segundo os rastros ([ADR-011](./adrs/ADR-011-migracao-da-vps-para-a-aws.md)).

```mermaid
flowchart LR
    recep[Recepção - navegador] -->|HTTP painel| nginx
    app_pac[App do paciente] -->|HTTP /api/v1 Bearer| nginx
    nginx -->|FastCGI :9000| app[app - php-fpm]
    app --> pg[(PostgreSQL)]
    app --> redis[(Redis: fila, cache, sessão)]
    app -->|put / URL pré-assinada| s3[(S3 - anexos)]
    recep -.->|download via URL temporária| s3
    scheduler[scheduler - schedule:work] -->|lembretes:enfileirar a cada 10 min| redis
    scheduler --> pg
    redis -->|fila notificacoes| worker[worker - queue:work]
    worker --> pg
    worker -->|HTTPS| meta[WhatsApp Cloud API - Meta]
    worker -->|HTTPS fallback| twilio[Twilio SMS]
    app -.->|exceções| sentry[Sentry]
    worker -.->|exceções| sentry
```

### Desenvolvimento (código: `docker-compose.yml`)

| Container | Imagem | Papel |
|---|---|---|
| `nginx` | `nginx:1.27.5-alpine`, porta `8080:80` | Serve `public/` e repassa PHP para `app:9000` (`docker/nginx/default.conf`, `client_max_body_size 20M`). |
| `app` | `horalis-app:dev` (build `docker/Dockerfile`) | php-fpm. O `docker/entrypoint.sh` espera o banco (`docker/aguardar-banco.php`), roda `migrate --force` e `db:seed --force` e cria `/tmp/horalis-pronto`, que é o healthcheck do container. |
| `worker` | `horalis-app:dev` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`. |
| `scheduler` | `horalis-app:dev` | `php artisan schedule:work` (não há cron). |
| `postgres` | `postgres:16.15-alpine` | Banco `horalis`; `docker/postgres/criar-banco-testes.sql` cria `horalis_test`. |
| `redis` | `redis:7.2.16-alpine` | Fila, cache e sessão. |
| `s3` | `adobe/s3mock:4.7.0`, porta `9090:9090` | Substituto local do S3, com bucket inicial `horalis-anexos`. |

`worker` e `scheduler` só sobem depois do `app` saudável (âncora `x-app`). O seed é idempotente (`database/seeders/DatabaseSeeder.php`) e cria duas clínicas de exemplo.

### Produção (rastros, não está no código)

- AWS desde 2021-06 ([ADR-011](./adrs/ADR-011-migracao-da-vps-para-a-aws.md)): "RDS, ElastiCache, aplicação e worker rodando lá" (`contexto/slack/arquitetura.md`, 2021-06-07).
- Retrato de 2022-04 (`docs/postmortems/2022-04-12-deploy-travado.md`, seção "Contexto da infraestrutura"): Postgres no RDS (uma instância), **duas instâncias** da aplicação atrás de um balanceador, **um contêiner de worker**, Redis no ElastiCache para fila e sessões, Sentry para erros, deploy por pipeline.
- Bucket S3 com bloqueio de acesso público e criptografia, e role da aplicação só com put/get (`contexto/slack/arquitetura.md`, 2021-08-10/12).
- Existe um ambiente de staging (`contexto/slack/arquitetura.md`, 2022-09-14 e 2023-07-05).

As fontes **não informam**: tamanho/tipo das instâncias, onde roda o `scheduler` em produção, o formato atual da pipeline de CI/CD (o postmortem descreve a de 2022, que ainda chamava um comando já removido), política de backup do RDS, réplicas, região, nem se o nginx é usado em produção.

## 3. Componentes

**Controllers do painel** (Blade, views em `resources/views/`):
- `app/Http/Controllers/Auth/LoginController.php`: login e logout por sessão.
- `app/Http/Controllers/AgendaController.php`: agenda do dia, com filtro por profissional.
- `app/Http/Controllers/AgendamentoController.php`: criação (fim calculado pela duração do serviço, checagem de conflito) e mudança de status.
- `app/Http/Controllers/AnexoController.php`: upload e download de anexos.
- `app/Http/Controllers/PacienteController.php`: lista, ficha, cadastro e busca por CPF.
- `app/Http/Controllers/ProfissionalController.php` e `app/Http/Controllers/ListaEsperaController.php`: telas só de leitura.

**Controllers da API v1** (`app/Http/Controllers/Api/V1/`):
- `app/Http/Controllers/Api/V1/AuthController.php`: emite token Sanctum para o `Paciente` ([ADR-010](./adrs/ADR-010-autenticacao-da-api-com-sanctum.md)).
- `app/Http/Controllers/Api/V1/HorarioController.php`: horários livres via `Disponibilidade`.
- `app/Http/Controllers/Api/V1/AgendamentoController.php`: lista, marca (com `DB::transaction` e `lockForUpdate` no profissional; conflito → 409, fora da grade → 422; `reagendar_de` cancela o anterior) e cancela.
- Saída por `app/Http/Resources/AgendamentoResource.php`.

**Middleware `IdentificarTenant`** (`app/Http/Middleware/IdentificarTenant.php`, alias `tenant` em `app/Http/Kernel.php`): o mesmo para painel e API. Lê `tenant_id` do usuário autenticado (`User` da sessão ou `Paciente` dono do token), responde 401 sem usuário e 403 sem clínica, e define o `TenantContext`. Não usa subdomínio, header nem slug.

**Tenancy** ([ADR-015](./adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)): schema único com coluna `tenant_id`.
- `app/Tenancy/TenantContext.php`: singleton (registrado em `app/Providers/AppServiceProvider.php`) com a clínica corrente.
- `app/Tenancy/TenantScope.php`: escopo global que filtra por `tenant_id` **somente quando há contexto ativo**.
- `app/Tenancy/BelongsToTenant.php`: aplica o escopo e preenche `tenant_id` na criação. Usado por `Agendamento`, `Anexo`, `Bloqueio`, `Disponibilidade`, `ListaEspera`, `Paciente`, `Profissional`, `Servico` e `User`.
- Histórico: substitui o schema por clínica ([ADR-003](./adrs/ADR-003-isolamento-por-schema-por-clinica.md), Superseded); a coluna `tenants.schema` foi removida por `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`.

**Comandos Artisan** (`app/Console/Commands/`):
- `lembretes:enfileirar` (`app/Console/Commands/EnfileirarLembretes.php`): agendado em `app/Console/Kernel.php` com `everyTenMinutes()->withoutOverlapping()` ([ADR-006](./adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).
- `pacientes:criptografar` (`app/Console/Commands/CriptografarDadosPacientes.php`): conversão única de dados legados ([ADR-014](./adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)); não agendado.
- `relatorios:faltas {clinica} {--mes=}` (`app/Console/Commands/RelatorioFaltas.php`): contagem de faltas/realizados por profissional no terminal; não agendado, sem rota.

**Job** `app/Jobs/EnviarLembreteAgendamento.php`: fila `notificacoes`, `$tries = 3`, `$timeout = 30`, `$backoff = [30, 120, 300]`. Carrega só o id do agendamento; ignora agendamento inexistente, inativo ou já lembrado; envia pelo `CanalLembrete` e grava `lembrete_enviado_em`.

**Canais de lembrete com fallback** (`app/Lembretes/`), abstração de [ADR-007](./adrs/ADR-007-abstracao-de-canal-para-lembretes.md):
- `app/Lembretes/CanalLembrete.php`: interface `nome()`, `aceita(Paciente)`, `enviar(Paciente, string)`.
- `app/Lembretes/Canais/WhatsAppCloud.php`: canal principal, só para paciente com `aceita_whatsapp` e telefone ([ADR-016](./adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md)).
- `app/Lembretes/Canais/SmsTwilio.php`: fallback ([ADR-008](./adrs/ADR-008-lembretes-por-sms-via-twilio.md), emendada pela ADR-016).
- `app/Lembretes/Canais/LogCanal.php`: decorator do driver `log` (padrão), que só registra no log.
- `app/Lembretes/FabricaDeCanais.php` monta `app/Lembretes/CanalComFallback.php` na ordem de `config/lembretes.php` (`['whatsapp', 'sms']`); o binding `CanalLembrete` está em `app/Providers/AppServiceProvider.php`.
- `CanalComFallback` pula canal que não aceita o paciente; em exceção registra warning e tenta o próximo; se todos falham, lança `app/Lembretes/FalhaNoEnvioDoLembrete.php` e o job é retentado.
- `app/Lembretes/Telefone.php` formata o telefone em E.164 (DDI 55).
- Histórico: e-mail não é mais canal de lembrete; o envio síncrono no cron ([ADR-004](./adrs/ADR-004-lembretes-enviados-por-comando-agendado-sincrono.md)) foi substituído pela ADR-006.

**Armazenamento de anexos** (`app/Anexos/ArmazenamentoAnexos.php`, [ADR-012](./adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)): disco `s3`, caminho `tenants/{tenant}/agendamentos/{agendamento}/{uuid}.{ext}`; download por `temporaryUrl` com `VALIDADE_MINUTOS = 10`. A chave `endpoint_publico` em `config/filesystems.php` assina a URL com o host público (em dev, `http://localhost:9090`). Histórico: substitui o disco local ([ADR-005](./adrs/ADR-005-anexos-em-disco-local.md), Superseded).

**Serviço `Disponibilidade`** (`app/Agenda/Disponibilidade.php`): `horariosLivres()` (grade semanal × duração do serviço, menos sobreposições não canceladas e horários passados), `conflita()` e `diaBloqueado()` (feriados de `config/feriados.php` e `bloqueios` do profissional ou da clínica).

**Criptografia** ([ADR-014](./adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)):
- casts `encrypted` em `Paciente.cpf` e `Agendamento.notas_clinicas`, com a cifra AES-256-CBC e a chave `APP_KEY` (`config/app.php`);
- `app/Criptografia/HashCpf.php` gera HMAC-SHA256 só dos dígitos com `CPF_HASH_KEY`; o valor vai para `pacientes.cpf_hash` no `saving` de `app/Models/Paciente.php` e serve para busca e unicidade por clínica;
- `app/Rules/Cpf.php` valida os dígitos verificadores.

**Redis** (`config/database.php`, cliente `predis`): conexão `default` (DB 0) para fila e sessão; conexão `cache` (DB 1) para o cache, onde ficam as chaves `lembretes:enfileirado:{id}`; locks de cache usam a conexão `default` (`config/cache.php`, `lock_connection`). Em produção, o Redis é o ElastiCache (rastros).

**Eventos/listeners** (`app/Providers/EventServiceProvider.php`, síncronos): `app/Events/AgendamentoStatusAlterado.php` é disparado por `Agendamento::alterarStatus()`. `app/Listeners/RegistrarMudancaDeStatus.php` registra a mudança no log; `app/Listeners/AvisarListaEspera.php`, no cancelamento, marca `avisado_em` nas entradas compatíveis da lista de espera e registra no log.

## 4. Fluxo de requisição

### Painel

1. Navegador → `nginx` → `app` (php-fpm), grupo `web`: cookies criptografados, sessão no Redis ([ADR-013](./adrs/ADR-013-sessoes-no-redis.md)), CSRF.
2. `auth` exige sessão (senão redireciona para `/login`); `tenant` (`IdentificarTenant`) define o contexto pela `users.tenant_id`.
3. O controller consulta models com `BelongsToTenant`: o `TenantScope` filtra a clínica; recurso de outra clínica resulta em 404 (`findOrFail`).
4. Mudança de status → `alterarStatus()` → evento → listeners síncronos na mesma requisição.
5. Upload de anexo grava no S3; `GET /anexos/{id}` responde redirect para a URL pré-assinada, e o navegador baixa direto do S3.

### API do app do paciente

1. `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo`: resolve a clínica pelo slug, define o contexto, busca o paciente já escopado, confere a senha e devolve `{token, tipo: Bearer, paciente}` (201) ou 422.
2. Demais rotas: `auth:sanctum` resolve o `Paciente` pelo token; `tenant` define o contexto pelo `pacientes.tenant_id` (tenant vindo do dono do token, conforme [ADR-015](./adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).
3. Marcação: transação + lock no profissional, checagem com `Disponibilidade`, 201/409/422. Cancelamento: só agendamento do próprio paciente (`$request->user()->agendamentos()`), 204.

### Lembrete ponta a ponta

1. `scheduler` dispara `lembretes:enfileirar` a cada 10 min, sem sobreposição.
2. Para cada clínica, no fuso de `tenants.timezone`, seleciona agendamentos `agendado`/`confirmado` sem `lembrete_enviado_em` com início nas próximas 24 h (`config/lembretes.php` `antecedencia_horas`), filtrando `tenant_id` explicitamente.
3. Para cada um, `Cache::add("lembretes:enfileirado:{id}", …, 1 hora)` no Redis; só despacha o job se a chave não existia.
4. `worker` consome `notificacoes` (antes de `default`); o job carrega o agendamento com paciente, profissional, serviço e clínica e monta a mensagem (com link de teleconsulta, se houver).
5. `CanalComFallback`: WhatsApp se o paciente aceitou e tem telefone; em falha, registra warning e tenta SMS; se todos falham, exceção → retry com backoff de 30/120/300 s, até 3 tentativas; depois, `failed_jobs`.
6. Sucesso → grava `lembrete_enviado_em`.

Limites de tempo encadeados (código): HTTP de saída 10 s, job 30 s, worker 60 s, `retry_after` da conexão Redis 90 s (`config/queue.php`). O motivo dessa ordem está registrado em `contexto/slack/arquitetura.md` (2024-03-12).

## 5. Modelo de dados

Banco único, schema `public` (`config/database.php` `search_path` fixo). Migrations em `database/migrations/` (sem subpastas).

| Tabela | Conteúdo principal | `tenant_id` |
|---|---|---|
| `tenants` | `nome`, `slug` (unique), `timezone` (default `America/Sao_Paulo`) | — (é a clínica) |
| `users` | usuários do painel; `email` unique global; `papel` (default `recepcao`) | unsignedBigInteger not null com índice, **sem FK** |
| `profissionais`, `servicos`, `disponibilidades`, `bloqueios` | cadastro e grade de atendimento; `bloqueios.profissional_id` nulo = clínica inteira, `data_fim` opcional | FK para `tenants`, nullable |
| `pacientes` | `nome`, `cpf` (text, criptografado), `cpf_hash` (64, índice), `telefone`, `email`, `senha` (hash), `aceita_whatsapp` | FK nullable; unique `(tenant_id, email)` |
| `agendamentos` | paciente/profissional/serviço, `inicio`, `fim`, `status`, `notas_clinicas` (criptografado), `convenio`, `link_teleconsulta`, `lembrete_enviado_em` | FK nullable |
| `anexos` | `agendamento_id`, `caminho` (chave S3), `nome_original`, `tipo`, `tamanho` | FK nullable |
| `lista_espera` | paciente, profissional/serviço opcionais, `data_desejada`, `observacao`, `avisado_em` | FK **not null** |
| `personal_access_tokens` | tokens Sanctum (morph para `Paciente`), `expires_at` | — |
| `failed_jobs`, `password_resets` | infraestrutura do framework | — |

- `tenant_id` foi adicionado às sete tabelas de clínica por `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, como `foreignId(...)->nullable()->constrained('tenants')` ([ADR-015](./adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Em `users` a coluna vem de `database/migrations/2014_10_12_000000_create_users_table.php`, com índice e sem FK.
- Campos criptografados: `pacientes.cpf` e `agendamentos.notas_clinicas`; `pacientes.cpf`, `cpf_hash` e `senha` ficam em `$hidden` ([ADR-014](./adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)).
- Não há tabelas `jobs`, `cache` nem `sessions`: fila, cache e sessão estão no Redis.
- Status do agendamento (`app/Models/Agendamento.php`): `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`.

## 6. Interfaces públicas

### Painel (`routes/web.php`, sessão)

| Grupo | Rotas |
|---|---|
| Público | `GET /health`; `GET`/`POST /login` (`guest`) |
| `auth` | `POST /logout` |
| `auth` + `tenant` | `GET /` (redirect para `/agenda`), `GET /agenda`, `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes`, `GET /profissionais`, `GET /lista-espera` |

Upload de anexo: `max:10240` (KB) e `mimes:pdf,jpg,jpeg,png,txt`.

### API do app (`routes/api.php`, prefixo `/api/v1`, [ADR-009](./adrs/ADR-009-api-rest-versionada-na-url.md))

| Verbo | URI | Auth |
|---|---|---|
| POST | `/api/v1/auth/token` | nenhuma (emite o token) |
| GET | `/api/v1/horarios` | Bearer Sanctum + `tenant` |
| GET | `/api/v1/agendamentos` | Bearer Sanctum + `tenant` |
| POST | `/api/v1/agendamentos` | Bearer Sanctum + `tenant` |
| DELETE | `/api/v1/agendamentos/{id}` | Bearer Sanctum + `tenant` |

Todas no grupo `api`, com rate limit de 60 req/min por usuário ou IP (`app/Providers/RouteServiceProvider.php`).

### Health check

`GET /health` devolve `{"status":"ok"}` estático, sem checar banco, Redis ou S3 (`tests/Feature/HealthTest.php`). O healthcheck do container `app` em dev é o arquivo `/tmp/horalis-pronto`, não o endpoint.

### Integrações de saída

| Destino | Código | Observações |
|---|---|---|
| WhatsApp Cloud API (Meta) | `app/Lembretes/Canais/WhatsAppCloud.php` | `graph.facebook.com/{versão}/{phone_number_id}/messages`, mensagem de template `pt_BR`, timeout 10 s; versão padrão `v18.0` em `config/lembretes.php` |
| Twilio SMS | `app/Lembretes/Canais/SmsTwilio.php` | `api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`, basic auth, timeout 10 s |
| S3 | `app/Anexos/ArmazenamentoAnexos.php` | put e URL pré-assinada; em dev, `s3mock` |
| Sentry | `app/Exceptions/Handler.php`, `config/sentry.php` | exceções não tratadas |

As duas integrações de mensagem são chamadas com `Http::` puro (sem SDK). Ambos os drivers são `log` por padrão (`.env.example`); só com driver diferente de `log` a chamada HTTP real acontece.

## 7. Escalabilidade

- **Web sem estado local**: sessão no Redis ([ADR-013](./adrs/ADR-013-sessoes-no-redis.md)) e anexos no S3 ([ADR-012](./adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)) são o que permitiu a segunda instância atrás do balanceador (`contexto/slack/arquitetura.md`, 2021-08-10 e 2021-08-18).
- **Envio assíncrono**: o comando só seleciona e enfileira; o envio vai para o worker ([ADR-006](./adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)). A fila `notificacoes` tem prioridade sobre `default` no worker.
- **Migração de esquema** roda uma vez para todas as clínicas (`php artisan migrate`), o que elimina o tempo linear por clínica e o estado misto do incidente de 2022 ([ADR-015](./adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Concorrência na marcação**: `lockForUpdate` na linha do profissional serializa marcações do mesmo profissional.
- **Pontos de atenção** (sem medição nas fontes): o `lembretes:enfileirar` percorre todas as clínicas em sequência num único processo; `agendamentos` tem índice `(profissional_id, inicio)` e índice simples em `tenant_id`, sem índice composto por clínica e data; os listeners de status rodam dentro da requisição.
- As fontes **não informam** volumes atuais (número de clínicas depois de 2022, agendamentos por dia), autoscaling, quantidade atual de workers nem limites do RDS/ElastiCache.

## 8. Segurança

- **Isolamento entre clínicas**: escopo global + middleware ([ADR-015](./adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)), coberto por `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` e `tests/Feature/Tenancy/IdentificarTenantTest.php`. Validações de chave estrangeira no painel também filtram por `tenant_id` (`Rule::exists(...)->where('tenant_id', ...)`).
- **Autenticação**: painel por sessão (`config/auth.php`, guard `web`, `session()->regenerate()` no login); API por token opaco Sanctum de `Paciente`, sem abilities ([ADR-010](./adrs/ADR-010-autenticacao-da-api-com-sanctum.md)).
- **Autorização**: não há policies, gates nem checagem de papel; o único controle é o escopo de clínica (e, na API, o vínculo do agendamento ao paciente).
- **Dados sensíveis**: criptografia em campo e hash com chave para busca ([ADR-014](./adrs/ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)); `send_default_pii` desligado no Sentry.
- **Anexos**: nunca públicos; acesso por URL assinada de 10 min, emitida só depois do escopo de clínica ([ADR-012](./adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Em produção, bucket com bloqueio de acesso público e criptografia (rastro de 2021-08-10).
- **Web**: CSRF no grupo `web`; cookie de sessão `http_only`, `same_site=lax`, `secure` por variável de ambiente. Não há cabeçalhos de segurança (HSTS, CSP, X-Frame-Options) na aplicação nem no `docker/nginx/default.conf`.
- **Rate limit**: só no grupo `api`.

## 9. Observabilidade

- **Logs**: `config/logging.php` (padrão `stack`); `.env.example` usa `LOG_CHANNEL=stderr` e `LOG_LEVEL=debug`. Logs de domínio: mudança de status, aviso da lista de espera, falha por canal no fallback e envio no driver `log`.
- **Erros**: Sentry via `Integration::captureUnhandledException` em `app/Exceptions/Handler.php`; em produção, o postmortem de 2022 mostra o Sentry como detector principal ("detectou o problema em dois minutos"). Tracing desligado no exemplo (`SENTRY_TRACES_SAMPLE_RATE=0`).
- **Fila**: jobs que esgotam tentativas vão para `failed_jobs` (`database-uuids`); não há Horizon nem painel de fila (`composer.json`).
- **Saúde**: `/health` estático; sem métricas próprias.
- As fontes **não informam** se o alerta de volume no Sentry pedido no postmortem (ação de 2022-04-22) existe hoje, nem onde os logs de produção são coletados.

## 10. Riscos

Problemas observados no HEAD e nas fontes. Sem propostas de correção.

| # | Risco | Evidência | Impacto |
|---|---|---|---|
| R1 | Escopo global só filtra com contexto ativo, e o job não define clínica. | `app/Tenancy/TenantScope.php` (`if ($contexto->ativo())`); `app/Jobs/EnviarLembreteAgendamento.php` carrega só `agendamentoId`. A ata de 2022-05-20 previa "os jobs carregam o `tenant_id` no payload" (`contexto/atas/2022-05-20-reuniao-tenancy.md`). | Hoje o job busca por id e funciona; qualquer consulta nova em job, comando ou listener fora de requisição roda sem filtro de clínica e pode cruzar dados. |
| R2 | Consulta fora do escopo global. | `app/Console/Commands/CriptografarDadosPacientes.php` usa `DB::table('pacientes')` e `DB::table('agendamentos')` em todas as clínicas. Não há `withoutGlobalScopes` no `app/`. | Hoje é intencional (conversão global); é o padrão que a ata marcou como de risco. Mitigação prevista na ata: revisão obrigatória de todo uso de `withoutGlobalScopes` ou `DB::table`. |
| R3 | `tenant_id` nullable nas tabelas de clínica; em `users`, obrigatório mas sem FK. | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` (`nullable()`); `database/migrations/2014_10_12_000000_create_users_table.php` (`unsignedBigInteger('tenant_id')->index()`, sem `constrained`). `BelongsToTenant` só preenche com contexto ativo. | Registro criado fora de requisição sem `tenant_id` explícito fica sem dono: some do painel e aparece em consultas sem contexto; usuário pode apontar para clínica inexistente (o middleware responde 403). |
| R4 | Sem autorização por papel. | `app/Models/User.php` define `ehAdmin()`, que não é chamado em lugar nenhum; `app/Providers/AuthServiceProvider.php` sem policies. | Recepção, profissional e admin têm o mesmo acesso, inclusive a notas clínicas e anexos da clínica. |
| R5 | `/login` do painel sem throttle. | `routes/web.php` (rota sem `throttle`); o limite de 60/min só existe no grupo `api`. | Força bruta de senha de usuário do painel sem limitação na aplicação. |
| R6 | CORS aberto. | `config/cors.php` `'allowed_origins' => ['*']` para `api/*`. | Qualquer origem pode chamar a API pelo navegador (sem credenciais de cookie, pois `supports_credentials` é false). |
| R7 | Token Sanctum sem expiração. | `config/sanctum.php` `'expiration' => null`; a coluna `expires_at` existe, mas nada a preenche. | Token de celular perdido vale até ser revogado manualmente; não há rota de logout/revogação na API (`routes/api.php`). |
| R8 | Sentry com DSN vazio no exemplo. | `.env.example` `SENTRY_LARAVEL_DSN=`; `config/sentry.php` ignora `'/up'`, rota que não existe (a real é `/health`). | Ambiente montado a partir do exemplo não reporta erros; o filtro de transações não cobre o health check. |
| R9 | Config de reset de senha aponta para tabela inexistente. | `config/auth.php` `'table' => 'password_reset_tokens'`; a migration cria `password_resets` (`database/migrations/2014_10_12_100000_create_password_resets_table.php`). | Qualquer fluxo de redefinição de senha falharia em runtime; hoje não há rota de reset. |
| R10 | Lista de espera não avisa o paciente. | `app/Listeners/AvisarListaEspera.php` só grava `avisado_em` e escreve log; não chama `CanalLembrete`. | A entrada fica marcada como "avisada" sem que ninguém tenha sido avisado; não há rota para criar entradas. |
| R11 | Dependência de Meta e Twilio. | `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/Canais/SmsTwilio.php`; instabilidade do Twilio já prendeu e repetiu jobs (`contexto/slack/arquitetura.md`, 2024-03-12). | Queda dos dois provedores esgota 3 tentativas e o lembrete não sai; mudança de versão da Graph API (padrão `v18.0`) ou de template afeta o canal principal. |
| R12 | Envio antes da marcação, sem lock no job. | `app/Jobs/EnviarLembreteAgendamento.php` envia e só depois grava `lembrete_enviado_em`; a trava `Cache::add` dura 1 hora (`app/Console/Commands/EnfileirarLembretes.php`). | Falha entre o envio e o `save`, ou job reprocessado, pode repetir o lembrete. |
| R13 | Dado pessoal no log do driver `log`. | `app/Lembretes/Canais/LogCanal.php` registra telefone e texto da mensagem (nome do paciente, clínica, horário, link de teleconsulta). | Se o driver `log` estiver ativo num ambiente com logs centralizados, dado pessoal vai para o log. |
| R14 | Feriados móveis só até 2020. | `config/feriados.php` lista `moveis` de 2019 e 2020. | Carnaval, Sexta-feira Santa e Corpus Christi de 2021 em diante não bloqueiam a agenda. |
| R15 | Health check raso. | `routes/web.php` (`/health` estático). | Balanceador pode manter em rota uma instância sem banco/Redis/S3. |
| R16 | Proxy de confiança desfeito no upgrade. | `app/Http/Middleware/TrustProxies.php` tem `protected $proxies;` (sem valor); o `'*'` entrou em `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer") e saiu em `40d1dc9` (2023-07-11, upgrade para Laravel 10). | Atrás do balanceador, a aplicação pode ver o IP do balanceador e o esquema HTTP em vez dos do cliente: o rate limit da API por IP passa a valer para todos juntos, e URLs geradas podem sair com `http`. |
| R17 | Lacunas de infraestrutura nas fontes. | Rastros param em 2024 para infra; postmortem descreve pipeline de 2022 com comando já removido. | Tamanho das instâncias, backup, CI/CD atual e local do scheduler em produção são desconhecidos para este documento. |
