# ADR-012: Anexos no S3 com URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - supersedes [ADR-005: Anexos em disco local](ADR-005-anexos-em-disco-local.md)
  - depends on [ADR-011: Migração da VPS para a AWS](ADR-011-migracao-da-vps-para-a-aws.md)

## Contexto e problema

Desde 2019, os anexos (exames e documentos enviados pela recepção) ficavam no disco local do servidor,
no disco `anexos` de `config/filesystems.php`, e o download passava pelo Laravel (`docs/ARQUITETURA.md`, seção "Anexos";
commit `33e9bfb`).

Em 2021-08-09, já na AWS, Thiago Fonseca subiu a segunda instância da aplicação atrás do balanceador
(#arquitetura, 2021-08-10 09:12, Thiago Fonseca). No dia seguinte a Clínica Movimento relatou que "o
anexo sumiu": o exame enviado de manhã dava 404 ao abrir, de forma intermitente (#arquitetura,
2021-08-10 10:40–10:42, Marcos Teixeira). A causa: o arquivo ia para o disco local, "upload caiu numa
instância e o download na outra" (#arquitetura, 2021-08-10 10:45, Juliana Prado). A segunda instância
foi retirada até a correção (#arquitetura, 2021-08-10 10:50–10:51, Rafael Lima e Thiago Fonseca).

## Fatores de decisão

- O arquivo precisa estar acessível a partir de qualquer instância da aplicação (#arquitetura,
  2021-08-10 10:45, Juliana Prado).
- O arquivo nunca pode ficar público; o link de download deve expirar em poucos minutos (#arquitetura,
  2021-08-10 11:05, Rafael Lima).

## Opções consideradas

1. **S3 com download por URL pré-assinada (`temporaryUrl`)** — proposta e decidida por Rafael
   (#arquitetura, 2021-08-10 11:05, Rafael Lima).
2. **Needs Input:** as fontes não registram outras alternativas avaliadas (por exemplo, se alguma outra
   forma de armazenamento compartilhado foi cogitada). Quem pode responder: Rafael Lima, Juliana Prado
   ou Thiago Fonseca.

## Decisão

Opção escolhida: **anexos no S3, com download por URL pré-assinada expirando em poucos minutos**,
porque o disco local não é compartilhado entre as instâncias atrás do balanceador e porque, assim, "o
arquivo nunca fica público" (#arquitetura, 2021-08-10 10:45 e 11:05, Juliana Prado e Rafael Lima). O
bucket teria bloqueio de acesso público e criptografia, e a aplicação uma role só com put/get nele
(#arquitetura, 2021-08-10 11:08, Thiago Fonseca).

## Consequências

### Positivas

- Bucket e role prontos em produção em 2021-08-12 (#arquitetura, 2021-08-12 10:15, Thiago Fonseca).
- Cerca de 41 mil arquivos copiados para o S3 pelo comando `anexos:migrar-para-s3`, e as duas
  instâncias voltaram ao balanceador (#arquitetura, 2021-08-18 08:50, Thiago Fonseca; commit `220dd2e`).
- Upload e download testados alternando instância, sem erro (#arquitetura, 2021-08-18 10:02, Marcos
  Teixeira); os arquivos do disco local foram apagados após conferir as contagens (#arquitetura,
  2021-08-18 10:05 e 2021-08-19 11:40, Juliana Prado).
- O download deixou de passar o arquivo pelo Laravel: o controller redireciona para a URL temporária,
  com validade de 10 minutos (commit `1eec607`, `app/Anexos/ArmazenamentoAnexos.php`,
  `VALIDADE_MINUTOS = 10`).
- O ambiente de desenvolvimento ganhou um S3 local (MinIO) no compose (#arquitetura, 2021-08-10 11:12,
  Thiago Fonseca; commit `72295a3`).

### Negativas

- Os anexos subiram sem o `ContentType` do arquivo, corrigido depois (commit `6ac7756`, 2021-08-24 —
  fix: content-type dos anexos).
- Exigiu uma operação de cópia dos arquivos existentes e a convivência temporária com uma única
  instância durante a migração (#arquitetura, 2021-08-10 10:51 a 2021-08-18 08:50, Thiago Fonseca).

## Evidências

- **Data da decisão (2021-08-10):** #arquitetura, 2021-08-10 11:05, Rafael Lima ("anexos vão pro S3.
  download por URL pré-assinada (`temporaryUrl`)"); no mesmo dia, commit `72295a3` (disco S3 no
  compose).
- **Commits:** `72295a3` (2021-08-10 — feat: disco s3 e serviço s3 local no compose), `1eec607`
  (2021-08-11 — feat: anexos no s3 com url temporária), `220dd2e` (2021-08-12 — chore: comando para
  migrar anexos locais para o s3), `6ac7756` (2021-08-24 — fix: content-type dos anexos).
- **Arquivos:** `app/Anexos/ArmazenamentoAnexos.php` (disco `s3`, caminho por tenant e `temporaryUrl`
  com validade de 10 minutos), `app/Http/Controllers/AnexoController.php` (download por redirecionamento
  à URL temporária), `config/filesystems.php` (disco `s3`), `app/Console/Commands/MigrarAnexosParaS3.php`
  (cópia dos anexos locais), `docker-compose.yml` (serviço `s3` com MinIO).
- **Rastros:** `contexto/slack/arquitetura.md` (2021-08-10 09:12–11:12; 2021-08-12 10:15–11:40;
  2021-08-18 08:50–10:05; 2021-08-19 11:40); `docs/ARQUITETURA.md` ("Anexos", situação de 2019).
