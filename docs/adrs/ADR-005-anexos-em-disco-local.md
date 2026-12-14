# ADR-005: Anexos em disco local

- **Status:** Superseded
- **Data:** 2019-06-07
- **Relações:**
  - superseded by [ADR-012: Anexos no S3 com URL pré-assinada](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

Em junho de 2019, durante a construção do MVP, a recepção passou a poder enviar exames e documentos ligados a
um agendamento (commit `33e9bfb`). Era preciso decidir onde guardar esses arquivos.

Na época, a produção rodava numa única VPS, com nginx, PHP-FPM, PostgreSQL e o cron no mesmo servidor
(docs/ARQUITETURA.md, §Infraestrutura). A ata do kickoff não lista anexos no escopo do MVP nem trata de
armazenamento de arquivos (ata 2019-04-02, §1 e §2).

**Needs Input:** qual problema ou pedido motivou o upload de anexos em junho de 2019 e se houve discussão sobre
onde guardá-los. Quem poderia responder: Juliana Prado (autora do commit `33e9bfb`) ou Rafael Lima
(responsável pelo servidor no MVP, ata 2019-04-02, §4).

## Fatores de decisão

- **Needs Input:** as fontes não registram os fatores considerados. O único contexto documentado é que havia
  um único servidor em produção (docs/ARQUITETURA.md, §Infraestrutura). Atribuir a escolha a esse fato seria
  inferência, não registro. Quem poderia responder: Juliana Prado ou Rafael Lima.

## Opções consideradas

1. **Disco local do servidor** — disco `anexos` do Laravel com driver `local` e raiz
   `storage_path('app/anexos')`, arquivos separados por agendamento (commit `33e9bfb`; docs/ARQUITETURA.md, §Anexos).

**Needs Input:** as fontes não registram nenhuma alternativa avaliada em 2019 (por exemplo, se armazenamento
em nuvem chegou a ser cogitado). Quem poderia responder: Juliana Prado ou Rafael Lima.

## Decisão

Opção escolhida: **guardar os anexos no disco local do servidor**, no disco `anexos` definido em
`config/filesystems.php`, com o download passando pelo Laravel (`GET /anexos/{id}`), que confere o login antes
de entregar o arquivo (docs/ARQUITETURA.md, §Anexos; commit `33e9bfb`).

**Needs Input:** o motivo da escolha. O docs/ARQUITETURA.md descreve o arranjo, mas não diz por quê.
Quem poderia responder: Juliana Prado ou Rafael Lima.

## Consequências

### Positivas

- O download passava pela aplicação, que conferia o login antes de entregar o arquivo
  (docs/ARQUITETURA.md, §Anexos; `app/Http/Controllers/AnexoController.php` no commit `33e9bfb`).

### Negativas

- Quando a segunda instância da aplicação entrou atrás do balanceador, em 2021-08-09, os anexos passaram a
  dar 404 de forma intermitente: "upload caiu numa instância e o download na outra"
  (#arquitetura, 2021-08-10 10:40–10:45, Marcos Teixeira e Juliana Prado).
- A segunda instância foi retirada até a correção (#arquitetura, 2021-08-10 10:50–10:51, Rafael Lima e
  Thiago Fonseca).
- A saída exigiu migrar os arquivos existentes: comando `anexos:migrar-para-s3` (commit `220dd2e`), que copiou
  "uns 41 mil arquivos" (#arquitetura, 2021-08-18 08:50, Thiago Fonseca), e conferência de contagens antes de
  apagar o disco local (#arquitetura, 2021-08-19 11:40, Juliana Prado).

### Substituição

Em 2021-08-10 decidiu-se levar os anexos para o S3 com download por URL pré-assinada
(#arquitetura, 2021-08-10 11:05, Rafael Lima), implementado nos commits `1eec607` e `220dd2e`. Ver ADR-012.

## Evidências

- **Data da decisão (2019-06-07):** commit `33e9bfb` (2019-06-07, Juliana Prado), que cria o disco `anexos`
  e o upload. Não há rastro escrito da discussão; a data é a do commit.
- **Commits:** `33e9bfb` (2019-06-07 — upload de anexos no agendamento), `1eec607` (2021-08-11 — feat: anexos
  no s3 com url temporária), `220dd2e` (2021-08-12 — chore: comando para migrar anexos locais para o s3).
- **Arquivos:** `config/filesystems.php` (disco `anexos` com driver `local`, no commit `33e9bfb`),
  `app/Http/Controllers/AnexoController.php` (upload e download pelo disco `anexos`, no commit `33e9bfb`),
  `app/Models/Anexo.php` (model criado no commit `33e9bfb`),
  `app/Console/Commands/MigrarAnexosParaS3.php` (migração dos arquivos locais, commit `220dd2e`).
- **Rastros:** docs/ARQUITETURA.md, §Anexos e §Infraestrutura (julho de 2019, descreve sem motivo);
  contexto/slack/arquitetura.md, 2021-08-10 (404 com duas instâncias) e 2021-08-18/19 (migração concluída);
  contexto/atas/2019-04-02-kickoff-tecnico.md, §1 (anexos fora do escopo listado do MVP).
