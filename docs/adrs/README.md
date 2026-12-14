# Decisões arquiteturais da Horalis (2019–2025)

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`docs/ARQUITETURA.md`, `docs/postmortems/`, `contexto/`). Cada ADR segue o formato MADR, trata de uma única decisão e cita os commits, arquivos e rastros em que se apoia. O que as fontes não respondem está marcado como **Needs Input**.

O inventário usado para montar as ADRs (esqueleto de decisões, relações e evidências) está em [mapeamento-legado.md](mapeamento-legado.md).

## Linha do tempo

| Nº | Data | Título | Status |
|----|------|--------|--------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | 2019-04-02 | Monólito Laravel com telas em Blade | Accepted |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | 2019-04-02 | PostgreSQL como banco de dados | Accepted |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | 2019-04-02 | Isolamento por schema por clínica | Superseded |
| [ADR-004](ADR-004-lembretes-enviados-por-comando-agendado-sincrono.md) | 2019-06-04 | Lembretes enviados por comando agendado síncrono | Superseded |
| [ADR-005](ADR-005-anexos-em-disco-local.md) | 2019-06-07 | Anexos em disco local | Superseded |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | 2020-02-12 | Fila Redis com worker dedicado para lembretes | Accepted |
| [ADR-007](ADR-007-abstracao-de-canal-para-lembretes.md) | 2020-03-10 | Abstração de canal para lembretes | Accepted |
| [ADR-008](ADR-008-lembretes-por-sms-via-twilio.md) | 2020-03-10 | Lembretes por SMS via Twilio | Accepted |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | 2021-02-17 | API REST versionada na URL | Accepted |
| [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md) | 2021-02-17 | Autenticação da API com Sanctum | Accepted |
| [ADR-011](ADR-011-migracao-da-vps-para-a-aws.md) | 2021-05-11 | Migração da VPS para a AWS | Accepted |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | 2021-08-10 | Anexos no S3 com URL pré-assinada | Accepted |
| [ADR-013](ADR-013-sessoes-no-redis.md) | 2021-08-10 | Sessões no Redis | Accepted |
| [ADR-014](ADR-014-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) | 2022-05-04 | Criptografia de CPF e notas clínicas em nível de campo | Accepted |
| [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | 2022-05-20 | Schema único com tenant_id e escopo global | Accepted |
| [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md) | 2023-09-12 | WhatsApp Cloud API como canal principal com fallback para SMS | Accepted |

Leitura por tema:

- **Base da aplicação:** ADR-001 → ADR-002 → ADR-009 → ADR-010.
- **Multi-tenancy e LGPD:** ADR-003 → (postmortem de 2022) → ADR-014 → ADR-015.
- **Lembretes:** ADR-004 → ADR-006 → ADR-007 → ADR-008 → ADR-016.
- **Infraestrutura e escala horizontal:** ADR-005 → ADR-011 → ADR-012 e ADR-013.

## Grafo de relações

Cada seta corresponde a uma relação declarada nos metadados das ADRs (lida da ADR de origem para a de destino). Substituição e emenda também aparecem, no sentido inverso (`superseded by`, `amended by`), na ADR de destino. ADRs em cinza estão `Superseded`.

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002<br/>PostgreSQL"]
    ADR003["ADR-003<br/>Schema por clínica"]
    ADR004["ADR-004<br/>Lembretes síncronos no cron"]
    ADR005["ADR-005<br/>Anexos em disco local"]
    ADR006["ADR-006<br/>Fila Redis + worker"]
    ADR007["ADR-007<br/>Abstração CanalLembrete"]
    ADR008["ADR-008<br/>SMS via Twilio"]
    ADR009["ADR-009<br/>API REST /api/v1"]
    ADR010["ADR-010<br/>Sanctum"]
    ADR011["ADR-011<br/>Migração para a AWS"]
    ADR012["ADR-012<br/>Anexos no S3"]
    ADR013["ADR-013<br/>Sessões no Redis"]
    ADR014["ADR-014<br/>Criptografia de campos"]
    ADR015["ADR-015<br/>Schema único + tenant_id"]
    ADR016["ADR-016<br/>WhatsApp + fallback SMS"]

    ADR003 -->|depends on| ADR002
    ADR006 -->|supersedes| ADR004
    ADR007 -->|depends on| ADR006
    ADR008 -->|depends on| ADR007
    ADR009 -->|relates to| ADR001
    ADR010 -->|depends on| ADR009
    ADR011 -->|relates to| ADR006
    ADR012 -->|supersedes| ADR005
    ADR012 -->|depends on| ADR011
    ADR013 -->|depends on| ADR006
    ADR013 -->|relates to| ADR012
    ADR015 -->|supersedes| ADR003
    ADR015 -->|depends on| ADR014
    ADR015 -->|relates to| ADR010
    ADR016 -->|amends| ADR008
    ADR016 -->|depends on| ADR007

    classDef superseded fill:#e5e5e5,stroke:#888,color:#555
    class ADR003,ADR004,ADR005 superseded
```

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es do curso. Uma decisão só vira ADR se for **estrutural** (muda como o sistema é construído ou integrado), **evidente** (outras pessoas vão precisar entender o porquê) e **estável** (dura meses ou anos, não semanas). Falhou em um dos três, ficou fora.

| # | Candidato | Evidência | Por que não virou ADR (3 Es) |
|---|-----------|-----------|------------------------------|
| 1 | Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57` (2023-05-16/18) e os reverts `a9de541`, `307e564`, `c99efbb` (2023-06-06); `contexto/slack/geral.md` 2023-05-09 a 2023-06-07 | Falha em **estável**: foi uma prova de conceito com prazo de duas semanas ("ok, mas é teste. duas semanas e a gente decide", Rafael, 2023-05-09) e foi revertida por inteiro. Nada dela ficou no sistema. |
| 2 | Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf` (2023-01-10); `contexto/slack/geral.md` 2023-01-10; `pint.json` | Falha em **estrutural**: é ferramenta de formatação de código. Não muda como o sistema é construído, integrado ou executado. |
| 3 | Ajuste de `$timeout`, `$tries` e `$backoff` do job de lembrete e das flags do worker | `83763e2` (2024-03-12); `contexto/slack/arquitetura.md` 2024-03-12 | Falha em **estrutural**: são valores de configuração de uma decisão que já existe (a fila da [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)). Trocar um número não muda a arquitetura; é parâmetro operacional, não decisão. |
| 4 | Upgrades de versão do Laravel/PHP (6/7.4, 8/8.0, 9/8.1, 10/8.2) e do Postgres (13, 15, 16) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `ea99585`, `3962b4f`, `c83bd4a`; `contexto/slack/arquitetura.md` 2023-07-05 ("só dependência") | Falha em **evidente**: é manutenção de versão das escolhas já registradas ([ADR-001](ADR-001-monolito-laravel-com-blade.md), [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)), sem alternativa em discussão nem mudança de desenho. Não há porquê a explicar além de "manter atualizado". |
| 5 | Remoção do canal de e-mail dos lembretes | `5b4aca3` (2023-12-05) apaga `app/Lembretes/Canais/EmailCanal.php`; em `16d93d2` (2023-09-12) a `app/Lembretes/FabricaDeCanais.php` já só monta `whatsapp` e `sms`, e desde `ecca671` (2020-03-16) o canal padrão era `sms` | Falha em **estrutural**: o commit remove código que já não era usado por nenhuma configuração. A mudança de canal que importa já está registrada em [ADR-008](ADR-008-lembretes-por-sms-via-twilio.md) e [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-para-sms.md); a remoção é limpeza. |
| 6 | Evento `AgendamentoStatusAlterado` com listeners (log de status e aviso à lista de espera) | `8aad4ed` (2022-10-04), `9c5c3ab` (2022-10-06), `3f24942` (2023-11-14); `app/Events/AgendamentoStatusAlterado.php` | Falha em **estrutural**: são eventos internos do Laravel, síncronos, dentro do mesmo processo e restritos a poucos arquivos; não mudam containers, integrações nem contratos. Sem rastro de discussão. |
| 7 | Extração da disponibilidade da agenda para um serviço | `e3b2252` (2025-01-21), `8cd4f7d` (2025-02-18); `app/Agenda/Disponibilidade.php` | Falha em **estrutural**: refatoração interna do monólito (uma classe reaproveitada pelo painel e pela API), sem efeito em fronteiras, integrações ou dados. |
| 8 | Microsserviço da agenda e API GraphQL previstos para 2020 | `docs/ARQUITETURA.md`, seção "Próximos passos" (`fd9a487`, `dd800dc`, 2019) | Falha em **estável** e **evidente**: eram intenções, nunca implementadas. O microsserviço não existe no código; a API que existe é REST ([ADR-009](ADR-009-api-rest-versionada-na-url.md)). Não há decisão tomada a registrar. |
| 9 | Sessão em arquivo (`SESSION_DRIVER=file`) em 2019 | `c5c258b` (`.env.example`); `docs/ARQUITETURA.md`, seção "Autenticação" ("A sessão é a padrão do Laravel, em arquivo") | Falha em **evidente**: era o padrão do framework, sem escolha deliberada nem alternativa avaliada. A decisão de fato é a da troca, registrada em [ADR-013](ADR-013-sessoes-no-redis.md). |
| 10 | Regras de deploy: nada de deploy na sexta, janela fora do horário comercial, congelamento de fim de ano | `contexto/slack/arquitetura.md` 2020-02-14, 2020-11-27, 2021-08-13, 2022-12-15; `docs/postmortems/2022-04-12-deploy-travado.md` (ações); `contexto/slack/geral.md` 2024-12-13; commit `a3612e0` (postmortem) | Falha em **estrutural**: são regras de processo da equipe, não de arquitetura do sistema. |
| 11 | Correção do fuso dos lembretes ("agora" calculado em PHP no fuso da clínica) | `81c9949` (2022-11-08); `contexto/slack/geral.md` 2022-11-08 | Falha em **estrutural** e **estável** como decisão: é correção de bug introduzido na reescrita do comando em 2022, não escolha entre alternativas. |
| 12 | Entrypoint do compose que espera o Postgres e roda migrations/seed; imagens com tag fixa | `eff7ee9` (2025-03-11), `989d7cc` (2025-11-18); `docker/entrypoint.sh` | Falha em **estrutural**: conveniência do ambiente de desenvolvimento, sem efeito na arquitetura de produção. |
