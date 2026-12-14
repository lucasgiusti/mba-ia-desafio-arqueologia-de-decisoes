# ADR-013: Sessões no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-006: Fila Redis com worker dedicado para lembretes](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)
  - relates to [ADR-012: Anexos no S3 com URL pré-assinada](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

Até 2021 a sessão do painel era a padrão do Laravel, gravada em arquivo em
`storage/framework/sessions` (docs/ARQUITETURA.md, seção "Autenticação"). A produção rodava numa
única instância, então a sessão em disco local não causava problema (docs/ARQUITETURA.md, seção
"Infraestrutura").

Depois da migração para a AWS, Thiago subiu a segunda instância da aplicação atrás do balanceador
(#arquitetura, 2021-08-10 09:12, Thiago Fonseca). No mesmo dia apareceu a reclamação de "gente sendo
deslogada do nada" (#arquitetura, 2021-08-10 10:46, Thiago Fonseca). Juliana identificou a causa: a
sessão estava em arquivo, e "trocou de instância, perdeu a sessão" (#arquitetura, 2021-08-10 10:47,
Juliana Prado). A segunda instância foi retirada até a correção (#arquitetura, 2021-08-10 10:50 e
10:51, Rafael Lima e Thiago Fonseca).

O mesmo incidente revelou o problema dos anexos em disco local, tratado na ADR-012 (#arquitetura,
2021-08-10 10:45, Juliana Prado).

## Fatores de decisão

- A sessão precisa ser vista por todas as instâncias atrás do balanceador; em arquivo local ela se
  perde quando a requisição cai em outra instância (#arquitetura, 2021-08-10 10:47, Juliana Prado).
- Já existia um Redis gerenciado no ElastiCache, usado pela fila (#arquitetura, 2021-08-10 11:06,
  Rafael Lima; #arquitetura, 2021-06-07 09:35, Rafael Lima).
- Mudança mínima: "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (#arquitetura,
  2021-08-10 11:13, Rafael Lima).

## Opções consideradas

1. **Sessão no Redis já existente (ElastiCache)** — proposta por Rafael "no mesmo movimento" da ida
   dos anexos para o S3 (#arquitetura, 2021-08-10 11:06, Rafael Lima).

**Needs Input:** as fontes só citam o Redis. Não há registro de outras opções avaliadas, nem se
alguma foi discutida em call ou DM.
Quem poderia responder: Rafael Lima (decidiu) ou Thiago Fonseca (implementou).

## Decisão

Opção escolhida: **sessão no Redis, usando a conexão que já existia no ElastiCache**, porque a sessão
em arquivo se perdia ao trocar de instância (#arquitetura, 2021-08-10 10:47, Juliana Prado) e o Redis
já estava disponível, bastando trocar o driver (#arquitetura, 2021-08-10 11:06 e 11:13, Rafael Lima).

O commit da mudança também trocou o driver de cache de `file` para `redis` (commit `4e96d46`).
**Needs Input:** a conversa só fala da sessão; o motivo de mover também o cache no mesmo commit não
está registrado. Quem poderia responder: Thiago Fonseca (autor do commit `4e96d46`).

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador com a sessão no Redis (#arquitetura, 2021-08-18 08:50,
  Thiago Fonseca).
- Em 2022 a infraestrutura registrada já era "Redis gerenciado (ElastiCache) para fila e sessões",
  com duas instâncias da aplicação (docs/postmortems/2022-04-12-deploy-travado.md, seção "Contexto da
  infraestrutura").

### Negativas

- **Needs Input:** as fontes não registram consequência negativa observada desta decisão. Quem
  poderia responder: Thiago Fonseca (infra desde 2021) ou Camila Rocha (tech lead atual).

## Evidências

- **Data da decisão (2021-08-10):** #arquitetura, 2021-08-10 11:06 e 11:13, Rafael Lima ("no mesmo
  movimento a sessão vai pro Redis"; "sessão é só SESSION_DRIVER=redis"). A implementação veio depois,
  no commit `4e96d46` (2021-08-17).
- **Commits:** `4e96d46` (2021-08-17 — feat: sessões no redis; troca `SESSION_DRIVER` e
  `CACHE_DRIVER` de `file` para `redis`).
- **Arquivos:** `config/session.php` (driver padrão `redis`), `config/cache.php` (driver padrão
  `redis`), `.env.example` (`SESSION_DRIVER=redis`, `CACHE_DRIVER=redis`, ao lado de
  `QUEUE_CONNECTION=redis`).
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10 09:12 a 11:13; 2021-08-18 08:50);
  `docs/ARQUITETURA.md` (seção "Autenticação": sessão em arquivo em 2019);
  `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura").
