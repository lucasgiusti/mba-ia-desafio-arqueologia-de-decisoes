# ADR-001: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:** nenhuma

## Contexto e problema

O Horalis precisava de um MVP para três clínicas parceiras (agenda por profissional, cadastro de
pacientes, marcação pela recepção, lembrete por e-mail e relatório mensal), em produção no começo de
julho de 2019 (ata 2019-04-02, §1). O prazo de três meses foi tratado como inegociável porque a
primeira mensalidade das parceiras começava a contar em julho (ata 2019-04-02, §1). App para o
paciente, pagamento online, prontuário completo e convênios ficaram fora do MVP (ata 2019-04-02,
§1).

O problema era escolher a stack e a forma de construir o sistema com o time disponível na época:
Rafael Lima (CTO) e Juliana Prado (desenvolvedora) (ata 2019-04-02, participantes e §4).

## Fatores de decisão

- O time (Rafael e Juliana) domina PHP e Laravel e já entregou projetos assim (ata 2019-04-02, §2).
- Com três meses de prazo, não havia espaço para aprender stack nova nem para manter dois projetos,
  API e front (ata 2019-04-02, §2).
- As telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica (ata
  2019-04-02, §2).

## Opções consideradas

1. **Monólito PHP/Laravel com telas renderizadas no servidor em Blade, sem front-end separado** (ata
   2019-04-02, §2).
2. **Back-end em Node com uma SPA em React** — ninguém do time tinha experiência real com essa
   combinação (ata 2019-04-02, §2).

## Decisão

Opção escolhida: **monólito Laravel com telas em Blade**, porque o time domina a stack, o prazo de
três meses não comportava a curva de aprendizado de Node + React nem a manutenção de dois projetos,
e as telas do MVP eram simples (ata 2019-04-02, §2). Rafael registrou que "pode fazer sentido rever
no futuro se houver app ou front mais rico, mas não agora" (ata 2019-04-02, §2).

No código, o projeto nasceu como Laravel 5.8 (commit `c5c258b`) e, no mesmo dia, o front-end de
exemplo do skeleton (Vue, Bootstrap, Laravel Mix) foi removido com a mensagem "vamos de blade puro"
(commit `92b00f0`).

## Consequências

### Positivas

- Não há front-end separado nem build de JavaScript: cada tela é uma view Blade e o visual vem de um
  CSS simples em `public/css/painel.css` (docs/ARQUITETURA.md, "Visão geral"; commit `92b00f0`
  remove `package.json` e `webpack.mix.js`).
- O MVP entrou no ar para as três parceiras em 2019-07-01, dentro do prazo combinado (#arquitetura,
  2019-07-01 09:00, Rafael Lima).

### Negativas

- Quando veio o app do paciente, em 2021, não existia API: "hoje tudo é Blade, né?" — "tudo blade. a
  api mora no mesmo monolito, em routes/api.php" (#arquitetura, 2021-02-17 10:02–10:03, Beatriz
  Nogueira e Rafael Lima). A API passou a ser construída dentro do monólito (commit `4381c6b`,
  2021-03-02, "feat(api): instala sanctum"); essa decisão é tratada na ADR-009.

**Needs Input:** se a revisão da stack que Rafael deixou em aberto ("rever no futuro se houver app
ou front mais rico") chegou a ser discutida quando o app foi feito em 2021, e se o plano de "separar
a agenda num microsserviço em 2020" (docs/ARQUITETURA.md, "Próximos passos") foi avaliado e
abandonado. As fontes não registram nenhuma das duas discussões. Quem poderia responder: Rafael Lima
(ex-CTO, saiu em 2024-06-28, #geral 2024-06-28 16:50) ou Beatriz Nogueira.

## Evidências

- **Data da decisão (2019-04-02):** ata do kickoff técnico de 2019-04-02, §2 ("**Decidido:** um
  monólito em PHP com Laravel, com as telas renderizadas no servidor em Blade"). Os commits
  `c5c258b` e `92b00f0` são de 2019-04-01, véspera da reunião, e já refletem a escolha.
- **Commits:** `c5c258b` (2019-04-01 — projeto inicial (laravel 5.8)), `92b00f0` (2019-04-01 —
  remove frontend do skeleton, vamos de blade puro), `4381c6b` (2021-03-02 — feat(api): instala
  sanctum).
- **Arquivos:** `resources/views` (telas Blade, presentes até o HEAD), `public/css/painel.css` (CSS
  único do painel), `package.json` (removido em `92b00f0`, junto com o front-end Vue do skeleton),
  `routes/api.php` (API adicionada depois, dentro do mesmo monólito).
- **Rastros:** `contexto/atas/2019-04-02-kickoff-tecnico.md` (§1 e §2); `docs/ARQUITETURA.md`
  ("Visão geral" e "Próximos passos", julho de 2019); `contexto/slack/arquitetura.md` (2019-07-01
  09:00; 2021-02-17 10:02–10:03).
