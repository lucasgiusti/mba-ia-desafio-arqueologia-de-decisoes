# Arqueologia de Decisões: o porquê da Horalis reconstruído com IA

> Entrega do desafio do módulo "Design Docs com IA" do MBA em Engenharia de Software com IA (Full Cycle).
> O enunciado original está no repositório base: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md).

A Horalis é um monólito Laravel de agendamento para clínicas, no ar desde 2019, cujas decisões nunca foram registradas. O trabalho foi reconstruí-las a partir de três fontes: o código no HEAD, o histórico do git (163 commits, 2019-04-01 a 2026-11-26) e os rastros (`docs/ARQUITETURA.md`, `docs/postmortems/` e `contexto/`). Com isso também foi escrito o retrato da arquitetura de hoje, sem inventar nada. O código, a configuração, os testes e os rastros não foram alterados.

## Como navegar a entrega

| Arquivo | O que é |
|---|---|
| [`docs/adrs/README.md`](docs/adrs/README.md) | Índice das decisões: linha do tempo, grafo de relações em Mermaid e os 12 candidatos que não viraram ADR, com a justificativa pelos 3 Es |
| [`docs/adrs/ADR-001` … `ADR-016`](docs/adrs/) | 16 ADRs em MADR, de 2019-04-02 a 2023-09-12, cada uma com status, data, relações, opções, consequências e evidências (commits, arquivos e rastros) |
| [`docs/adrs/mapeamento-legado.md`](docs/adrs/mapeamento-legado.md) | Artefato intermediário: o esqueleto de decisões, datas, relações, Needs Input e divergências fechado antes da redação |
| [`docs/HLD.md`](docs/HLD.md) | High Level Design da Horalis como está no HEAD, com links para as ADRs vigentes e a seção de riscos |
| [`docs/c4/`](docs/c4/) | `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers), `horalis-c3.puml` (componentes da aplicação), com a biblioteca C4-PlantUML |

**Ordem sugerida de leitura:**

1. `docs/adrs/README.md`, para ter a linha do tempo e o grafo.
2. As ADRs por tema: base (001, 002, 009, 010), multi-tenancy e LGPD (003 → 014 → 015), lembretes (004 → 006 → 007 → 008 → 016) e infraestrutura (005 → 011 → 012, 013).
3. `docs/HLD.md`, para o sistema de hoje.
4. Os três diagramas C4, do 1 ao 3.

## Ferramentas de IA utilizadas

Usei só o **Claude Code (Anthropic)**, em arranjo de orquestração:

- **Orquestrador (sessão principal, Claude Opus):**
  - leu os rastros inteiros e o `git log` completo, e conferiu os commits-chave com `git show`;
  - montou o inventário de decisões e escreveu os prompts;
  - fez a revisão crítica de cada artefato contra as fontes e aplicou as correções;
  - escreveu o índice das ADRs, o script de validação e este README.
- **Subagentes Claude Opus (produção):**
  - um gerou o mapa técnico verificado do código no HEAD;
  - quatro redigiram as ADRs em paralelo, quatro cada;
  - um redigiu o HLD e outro os diagramas C4.
- **Plugins do professor** ([devfullcycle/claude-mkt-place](https://github.com/devfullcycle/claude-mkt-place)): `adrs-management` e `diagrams-generator`. Não usei os geradores como estão, porque o enunciado avisa que eles traduzem status e Needs Input, usam outro formato de data, não citam commits e, no caso do C4, partem de um FDD. Li os prompts e reaproveitei o filtro de identificação do `adr-analyzer` (Step 0, Red Flags e a regra dos 3 Es) para decidir o que vira ADR, e o formato MADR do `adr-generator`, adaptado ao pedido. O `c4-diagram-generator` serviu de referência de estilo, com o mapa de código no lugar do FDD.
- **Ferramentas de conferência (sem IA):**
  - `git cat-file` e `git log` para validar evidências;
  - um script Python próprio que confere os critérios de aceite;
  - o `plantuml.jar` oficial (v1.2026.10), rodado via Docker (`eclipse-temurin:21-jre`) porque a máquina não tem Java.

## Como o trabalho foi organizado

1. **Fork e clone completo**, sem `--depth`. O último commit do base (`683762f`) é ancestral da `main`.
2. **Leitura integral dos rastros pelo orquestrador**, começando por `contexto/LEIA-ME.md`, que avisa que o material é incompleto e escrito de memória. Em seguida, o `git log --reverse` completo e o `git show --stat` dos ~45 commits que tocam arquitetura.
3. **Mapa técnico do HEAD em paralelo:** um subagente varreu o código e produziu um relatório literal, com containers, rotas, tenancy, lembretes, criptografia, modelo de dados e ausências comprovadas por `grep` (canal de e-mail, mailhog, meilisearch, `tenants:migrate`, schemas `clinica_*`). Esse relatório foi a fonte do HLD e do C4.
4. **Triagem com os 3 Es:** cada candidato passou pelo filtro do `adr-analyzer`. Ficaram 16 decisões e 12 candidatos descartados, com justificativa.
5. **Esqueleto de consistência antes de escrever** ([`mapeamento-legado.md`](docs/adrs/mapeamento-legado.md)), com cada ADR já fechada:
   - número, nome do arquivo, status e data (com a fonte da data);
   - commits e fontes do porquê;
   - pontos de Needs Input e a divergência;
   - 16 relações com a sustentação de cada uma.

   Com isso, as ADRs escritas em paralelo não precisaram de retrabalho para as referências cruzadas e os links baterem.
6. **Redação paralela das ADRs** por quatro subagentes com o mesmo prompt de regras duras. Cada um devolveu a lista das afirmações que cortou por falta de fonte.
7. **Índice** ([`docs/adrs/README.md`](docs/adrs/README.md)) escrito pelo orquestrador a partir do esqueleto.
8. **HLD e C4 em paralelo**, a partir do mapa técnico. O `-checkonly` do avaliador rodou assim que os diagramas ficaram prontos, não no fim.
9. **Validação mecânica** com o script, que confere:
   - quantidade, nome e numeração das ADRs, e a numeração na ordem das datas;
   - status, data e seções obrigatórias;
   - se cada hash existe (`git cat-file -e`) e se cada caminho tem histórico (`git log main -- <caminho>`);
   - se a data coincide com um commit ou rastro citado;
   - a reciprocidade de supersedes/amends;
   - se as setas do Mermaid batem com os metadados;
   - o `git diff --stat` contra o base, fora das pastas permitidas.
10. **Revisão crítica do orquestrador**, ADR por ADR, contra as fontes. Foi onde os erros abaixo apareceram.

## Prompts

Trecho do prompt comum dos redatores de ADR (o esqueleto fecha o "o quê"; o prompt fecha o "de onde"):

```text
REGRAS DURAS (reprovam a entrega se violadas):
2. Motivos, alternativas e consequências vêm SOMENTE das fontes, cada afirmação com a citação da fonte
   entre parênteses, ex.: "(#arquitetura, 2020-02-12 10:15, Rafael Lima)", "(ata 2019-04-02, §3)",
   "(commit `d79772d`)". Consequências observadas depois também precisam de fonte.
3. O que as fontes não respondem (motivo, alternativas, data exata, consequência) fica marcado literalmente
   como `**Needs Input:**` seguido do que falta saber e de quem poderia responder. NUNCA preencha lacuna
   com algo plausível. Em "Opções consideradas", se as fontes não trazem alternativas, escreva Needs Input
   em vez de inventar opções.
4. Divergência entre fontes sobre o motivo: registre as duas versões com citação, diga qual adotou e por quê
   (critérios: contemporaneidade, ser registro formal da decisão vs. lembrança posterior, quem decidiu).
5. Todo hash citado deve existir (`git cat-file -e <hash>`) e todo caminho citado deve existir no HEAD ou em
   algum commit da main (`git log main --oneline -- <caminho>` não vazio). CONFIRA cada um com esses comandos
   antes de escrever.
7. Status SEMPRE em inglês, exatamente: Proposed, Accepted, Rejected, Deprecated ou Superseded. [...]
   A marcação é sempre `Needs Input` (em inglês). Data no formato AAAA-MM-DD.
[...]
Devolva: lista dos arquivos escritos, resultado da conferência, e uma lista de TODA afirmação que você
considerou incluir mas cortou por não ter fonte (isso me interessa).
```

O pedido final ("liste o que você cortou") foi a parte mais útil. Ele obriga o modelo a expor os palpites em vez de escondê-los no texto. Por exemplo, o redator da ADR-008 cortou a afirmação de que o SMS "reduziu as faltas de 22% para 18%": os 22% são de uma clínica em fevereiro de 2020 e os 18% são do piloto de 40 clínicas em 2023, números que não se comparam.

Trecho do prompt do mapa técnico do código (pedir trechos literais e ausências comprovadas evita que o modelo "lembre" o que já foi removido):

```text
Preciso de um MAPA TÉCNICO VERIFICADO do estado ATUAL (HEAD) para escrever um HLD e diagramas C4 (níveis 1–3).
Todo caminho citado deve existir no HEAD; cite trechos literais curtos dos pontos-chave. Não invente nada:
se algo não existe no código, diga "ausente" e como verificou (grep feito).
[...]
2. Integrações externas reais no código [...] Diga explicitamente se ainda existe canal de e-mail de lembrete,
   mailhog, meilisearch/scout, tenants:migrate, schemas clinica_*, search_path, disco local de anexos,
   sessão em arquivo — presente ou ausente no HEAD.
```

Trecho do prompt do C4 (no lugar do FDD que o gerador do professor espera, entrou o mapa de código mais a lista do que **não** pode aparecer):

```text
- C2: TODOS os containers de hoje: nginx, app (PHP-FPM/Laravel: painel Blade + API /api/v1), worker (queue:work
  redis fila notificacoes), scheduler (schedule:work), PostgreSQL (schema único com tenant_id), Redis (fila, cache,
  sessão), armazenamento de objetos S3 (anexos). CADA relação (Rel) diz a tecnologia/protocolo no 4º argumento [...]
  Nenhum container que não existe mais (schemas clinica_*, disco local, VPS, mailhog, meilisearch).
COMPILAÇÃO OBRIGATÓRIA: [...] java -jar /p/plantuml.jar -checkonly "docs/c4/*.puml"; echo exit=$?
Itere até exit=0.
```

## Erros da IA que foram pegos

1. **"SMS além do e-mail" (ADR-007).** O primeiro rascunho dizia que, em março de 2020, "decidiu-se mandar lembretes por SMS **além do** e-mail". Soa razoável, mas as fontes mostram o contrário:
   - o Rafael decidiu "um canal pra todo mundo, configurado no .env" (`contexto/slack/arquitetura.md`, 2020-03-10 10:27);
   - o commit `ecca671` troca o padrão de `'canal' => env('LEMBRETES_CANAL', 'email')` para `'sms'`.

   Com isso, o e-mail deixou de ser canal de lembrete em 2020: o SMS **substituiu** o e-mail. A frase foi corrigida e a ADR passou a registrar que o `EmailCanal` ficou no código sem uso.

2. **Uma "decisão" que era limpeza de código (triagem do orquestrador).** Na primeira triagem, a remoção do canal de e-mail (`5b4aca3`, 2023-12-05, "chore: remove canal de e-mail dos lembretes") entrou como candidata a ADR, com Needs Input para o motivo, porque não há nenhum rastro sobre ela. Dois diffs desmontaram a hipótese:
   - `git show 16d93d2`: desde 2023-09-12 a `app/Lembretes/FabricaDeCanais.php` só monta `whatsapp` e `sms`;
   - `git show 8aad430` + `ecca671`: desde 2020 o canal padrão já era `sms`.

   O commit de 2023-12 só apagou um arquivo que nenhuma configuração usava. Ele saiu da lista de ADRs e foi para a lista de candidatos descartados (falha em "estrutural"). O redator da ADR-007 tinha cometido o mesmo erro, com um Needs Input pedindo "o motivo da remoção", e a passagem foi reescrita.

3. **Caminho de arquivo que nunca existiu no git (ADR-005 e ADR-012).** Os dois redatores citaram `` `storage/app/anexos` `` como caminho, porque é assim que o `docs/ARQUITETURA.md` descreve o lugar dos anexos. A conferência `git log main --oneline -- storage/app/anexos` voltou vazia: é um diretório de runtime, ignorado pelo git. Pelo critério do avaliador, isso seria "caminho inventado" e reprovaria a ADR. A citação foi trocada pelo que de fato está versionado: o disco `anexos` em `config/filesystems.php`, criado no commit `33e9bfb`.

4. **"tenant_id nullable em todas as tabelas" (mapa técnico).** O resumo do subagente do mapa de código dizia que o `tenant_id` era nullable e sem FK "nas 7 tabelas" e também em `users`. O redator do HLD, instruído a conferir no código tudo o que usasse do mapa, abriu as migrations e achou uma situação diferente:
   - `database/migrations/2014_10_12_000000_create_users_table.php` declara `unsignedBigInteger('tenant_id')->index()`, que é NOT NULL, só sem FK;
   - o `nullable()` só existe em `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`.

   O risco R3 do HLD foi escrito com a distinção correta. Isso mostra por que o mapa de uma IA não serve de fonte final para outra: toda afirmação foi conferida de novo no arquivo.

5. **Relação sem tecnologia no C2.** O diagrama compilou de primeira, mas a relação "Paciente → App do paciente" ficou sem o 4º argumento, e o enunciado exige tecnologia ou protocolo em toda relação do C2. A falha apareceu na leitura do `.puml`, não na compilação, e foi corrigida. No mesmo C2, o subagente percebeu ao olhar o PNG que o `--` de `--queue=` saía tachado, porque é marcação de formatação do PlantUML, e reescreveu a descrição.

## Decisões de julgamento que vale explicar

- **Datas.** Cada ADR é datada pelo rastro em que a decisão aparece (ata, mensagem ou e-mail). Quando não há discussão, a data é a do primeiro commit que a implementa. Na ADR-011 (migração para a AWS), as fontes só registram a migração já concluída. A data, 2021-05-11, é a do primeiro sinal no código (`69b2887`, aplicação preparada para rodar atrás de balanceador), e a ADR diz explicitamente que a data real da decisão é Needs Input.
- **Divergência registrada.** A ADR-015 traz duas versões do motivo da unificação do banco:
  - a ata de 2022-05-20 diz que o motivo foi o deploy e que a economia de RDS "não foi motivo da escolha";
  - no #geral de 2023-10-17, a Helena diz que a unificação "foi pra economizar no RDS".

  A ata foi adotada por quatro razões: é contemporânea, é o registro formal, traz a palavra de quem decidiu, e a Helena não estava na reunião.
- **Needs Input mais fortes:**
  - PostgreSQL (ADR-002): a ata diz só "o Rafael já deixou configurado";
  - anexos em disco local (ADR-005);
  - migração para a AWS (ADR-011);
  - abandono da API GraphQL prevista no documento de 2019 (ADR-009).
- **O que não é ADR.** A POC do Meilisearch, revertida em três commits, ficou fora em qualquer status, porque falha em "estável": era um teste de duas semanas. Também ficaram fora o Pint, o ajuste de timeout/tries, os upgrades de versão, as regras de deploy e mais seis candidatos, todos listados no índice.
