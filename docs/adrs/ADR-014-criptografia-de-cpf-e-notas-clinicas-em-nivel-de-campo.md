# ADR-014: Criptografia de CPF e notas clínicas em nível de campo

- **Status:** Accepted
- **Data:** 2022-05-04
- **Relações:** nenhuma

## Contexto e problema

Desde 2019 cada clínica tinha o próprio schema no Postgres; o isolamento por schema existia "por causa
da LGPD", para que um filtro esquecido não mostrasse paciente de outra clínica (docs/ARQUITETURA.md,
seção "Banco de dados e clínicas"). Depois do deploy travado de 12/04/2022, a equipe passou a avaliar
juntar os dados de todas as clínicas numa base só (docs/postmortems/2022-04-12-deploy-travado.md,
seção "Ações"; ata 2022-05-20, "Contexto").

Rafael e Helena consultaram a DPO, Paula Mendes, sobre essa unificação (e-mail 2022-05-03 17:42,
Paula Mendes). A resposta: unificar "não é proibido, mas muda o nível de proteção que hoje vem 'de
graça' pela separação" (e-mail 2022-05-03, Paula Mendes). O conteúdo das notas clínicas é "dado de
saúde, portanto sensível" (e-mail 2022-05-03, item 1).

## Fatores de decisão

- Sem a separação física, uma consulta mal escrita ou qualquer acesso direto ao banco enxerga os dados
  em texto claro (e-mail 2022-05-03, item 2, Paula Mendes).
- A criptografia de disco do RDS já estava ativa, mas protege só contra o roubo do disco ou de um
  backup, não contra acesso pela aplicação nem consultas (e-mail 2022-05-03, item 2).
- A recepção busca paciente por CPF o tempo todo, e o CPF criptografado não pode ser pesquisado
  diretamente (e-mail 2022-05-03, item 3).
- A chave do hash de busca deve ficar separada do banco, como a de criptografia (e-mail 2022-05-03,
  item 3).

## Opções consideradas

1. **Confiar só na criptografia em repouso do RDS** — já ativa; a DPO a considerou insuficiente para o
   cenário de base unificada (e-mail 2022-05-03, item 2).
2. **Criptografia em nível de campo de CPF e notas clínicas, com hash com chave do CPF para a busca** —
   orientação da DPO (e-mail 2022-05-03, itens 1 e 3).

**Needs Input:** as fontes não registram alternativas técnicas avaliadas para a busca por CPF além do
hash com chave sugerido pela DPO. Quem poderia responder: Rafael Lima ou Juliana Prado.

## Decisão

Opção escolhida: **criptografar `cpf` e `notas_clinicas` campo a campo pela aplicação e guardar ao lado
um `cpf_hash` (HMAC com chave própria) para a busca**, porque com a base unificada a criptografia de
disco não protege contra consultas e acessos pela aplicação (e-mail 2022-05-03, item 2) e a busca por
CPF precisa continuar funcionando (e-mail 2022-05-03, item 3). Rafael aceitou a orientação: "Vamos
fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por
CPF do jeito que você descreveu" (e-mail 2022-05-04 09:15, Rafael Lima).

A implementação usa o cast `encrypted` do Laravel e HMAC-SHA256 para o `cpf_hash` (ata 2022-05-20,
"Condição para a migração"; commits `1be1d22` e `98ff77d`). A conversão dos dados existentes foi feita
por comando próprio, schema por schema (commit `1896d92`).

## Consequências

### Positivas

- Os casts e o `cpf_hash` estavam em produção desde 17/05/2022 (ata 2022-05-20, "Condição para a
  migração").
- A criptografia passou a ser a condição para a unificação dos schemas: "A unificação só começa depois
  que estiver em produção a criptografia de campos pedida pela DPO" (ata 2022-05-20, "Condição para a
  migração"; ver ADR-015).
- A busca por CPF continuou disponível no painel, pelo hash (commit `98ff77d`), coberta por testes
  (commit `0b019de`).

### Negativas

- Exigiu converter os dados já gravados em todos os schemas; em 20/05/2022 ainda faltava confirmar que
  a conversão tinha rodado sem pendência (ata 2022-05-20, "Condição para a migração" e tabela de
  responsáveis, item de Juliana Prado com prazo 2022-05-27).
- **Needs Input:** as fontes não registram se a conversão foi confirmada nem se o RIPD foi atualizado
  pela DPO, como ela recomendou (e-mail 2022-05-03; e-mail 2022-05-04, Rafael Lima). Quem poderia
  responder: Juliana Prado (conversão) e Paula Mendes (RIPD).

## Evidências

- **Data da decisão (2022-05-04):** resposta de Rafael Lima à DPO, e-mail 2022-05-04 09:15, e
  encaminhamento ao time às 09:21 ("CPF e notas clínicas criptografados campo a campo + hash do CPF
  para busca"). O primeiro commit, `1be1d22`, é de 2022-05-10.
- **Commits:** `1be1d22` (2022-05-10 — feat: criptografia de cpf e notas clínicas), `98ff77d`
  (2022-05-12 — feat: busca de paciente por cpf com hash), `1896d92` (2022-05-17 — chore: comando
  para criptografar dados existentes), `0b019de` (2022-05-24 — test: criptografia de campos e busca
  por cpf).
- **Arquivos:** `app/Models/Paciente.php` (cast `encrypted` em `cpf`), `app/Models/Agendamento.php`
  (cast `encrypted` em `notas_clinicas`), `app/Criptografia/HashCpf.php` (`hash_hmac('sha256', ...)`
  com `cpf_hash_key`), `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`,
  `tests/Unit/HashCpfTest.php`, `tests/Feature/CriptografiaTest.php`.
- **Rastros:** `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail da DPO de 2022-05-03, itens
  1 a 4; resposta de Rafael de 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção
  "Condição para a migração").
