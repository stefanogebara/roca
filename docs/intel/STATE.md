# Estado do repositório — Stevi (roca)

> Escrito pela sexta passada do `/intel` em 2026-12-07. Janela: desde 30/11
> (data no topo da versão anterior deste arquivo).
> HEAD `41a319f`, branch `master`.
> Reescrito a cada `/intel`. Fonte: o git e o banco, não o config.

## O parágrafo

**Nada mudou. Literalmente: zero linha de produto, zero usuário novo, zero
mensagem — os mesmos números da rodada de 30/11, byte a byte, sete dias
depois.** O único commit em `master` na janela inteira é o memo semanal do
PM do Scorecard (`a27ca19`, 07/dez). O voo de 60 dias fechou há **87 dias**
(11/set, veredito qualitativo MATAR/PIVOTAR) e o banco não recebe mensagem
de ninguém — produtor, teste ou founder — há **68 dias** (última em 30/set).
O achado real desta rodada não é de mercado: é que o próprio processo de
`/intel` já tem **11 pull requests semanais abertas desde 14/set, nenhuma
revisada nem mesclada** — esta rodada abre a 12ª. O pipeline continua
girando sobre um projeto dormente, empilhando decisões que ninguém tomou.

## O que shipou (30/11 → hoje)

Nada. `git log --since="2026-11-30" --all -- api/ web/ public/` devolve zero
commits. O único commit em `master` nesta janela é `a27ca19` — o memo
semanal do PM do Scorecard, que por convenção desta série não conta como
"shipagem" (é o próprio instrumento de medição se registrando).

## O que está em voo

Nada novo. A pilha de branches de intel não-mescladas cresceu: confirmado via
`gh api repos/.../pulls?state=open`, são **11 PRs abertas** com cabeça em
`intel/2026-09-14` até `intel/2026-11-30` (#32, #34–#43), nenhuma com revisão
ou merge desde que `#30` (26 itens, 07/09) foi a última intel efetivamente
integrada a `master`. Cada rodada semanal lê o git real e o banco real e
produz um veredito atualizado — mas como nada é mesclado, `master` continua
congelado em 07/09 para `STATE.md`/`INTEL.md`/`seen.jsonl`, e cada nova
rodada (inclusive esta) precisa decidir se parte de `master` (defasado) ou da
ponta da pilha não-mesclada (mais completa, mas também não-revisada). Esta
rodada partiu de `intel/2026-11-30` — a mais recente — para não reprocessar
o que a `#43` já triou, e mesclou o commit do memo de `master` por cima. Isso
não resolve o problema, só evita piorá-lo.

## O que morreu

Nada nesta janela. Nenhuma decisão nova do Stefano chegou a nenhum dos itens
"Em aberto" das três últimas rodadas (Gemini shutdown, KrishokTech/`reason.ts`,
conectividade MobileTime) — todos continuam abertos, todos ainda dentro do
prazo de 21 dias antes de envelhecerem para o Arquivo.

## Medição de 07/12 — o que o banco diz agora

Consulta somente-leitura no projeto `ruuflfeqcmxpziernaop`, sem PII.

- **`users`: 30 no total — idêntico a 30/11, idêntico a agosto.** 20
  `empresa`, 9 `teste`, 1 `produtor` (Gaia Tech). Zero usuário novo em mais
  de 125 dias.
- **Mensagens nos últimos 30 dias: ZERO, para todos os `kind`** (`empresa`,
  `teste`, `produtor` — as três contagens vieram vazias). Última mensagem
  inbound de toda a base continua sendo **30/set** — **68 dias** de silêncio
  total.
- **`farmer_alerts`: 2 linhas, inalterado desde 14/08** (`kind='teste'`,
  ambas `fire`). O loop proativo não disparou para ninguém, de novo.
- Números idênticos aos que o memo do PM do Scorecard de 07/dez já havia
  medido via a rotina separada — conferido de forma independente aqui, sem
  herdar o número de lá.

## Achado novo desta rodada — SoilGrids ainda fora do ar

Testei diretamente a URL exata que `api/_lib/tools/soil.ts` e o canário
(`api/_lib/canary.ts:125`) usam:
`https://rest.isric.org/soilgrids/v2.0/properties/query?...` — **timeout
consistente em duas tentativas (20s e 45s)**, enquanto a página estática
raiz (`rest.isric.org/`) responde normalmente e não mostra banner de
indisponibilidade. A API dinâmica do SoilGrids está fora do ar desde pelo
menos 09/11 (achado de rodada anterior) — **quase um mês depois, confirmado
de novo, agora por teste direto, não por leitura de página de notícia**. Vira
item DISCUTIR abaixo.

## Estado do tripwire

| Lado | Número |
|---|---|
| Commits em `master` nos últimos 7 dias | **1** (`a27ca19`, memo do PM do Scorecard) |
| Commits de engenharia/produto nos últimos 7 dias | **0** |
| Mensagens de produtor (`kind='produtor'`) nos últimos 7 dias | **0** — medido no banco, direto, não estimado |
| Conversas com produtores externos reais na semana | **0** |
| Leitura ao pé da letra (commits > conversas) | 1 > 0 → **disparado** |
| Leitura pelo espírito (engenharia × campo) | 0 × 0 → **não disparado** — os dois lados mudos |
| Dias desde o fechamento do voo (11/set) | **87** |
| Dias de silêncio total no banco | **68** |
| PRs de `/intel` abertas sem revisão | **11** (crescendo há 12 semanas) |

Mesma leitura das últimas dez rodadas: o tripwire não dispara no espírito da
regra porque não há engenharia nem campo — mas o número bruto de PRs de
intel não revisadas é, ele mesmo, uma forma de "commits > conversas" que o
tripwire original não previu: trabalho automatizado se acumulando sem
decisão humana, semana após semana, sobre um sistema sem produtor.

## Divergências com o config

Nenhuma foi aplicada sozinha. `bets` e `settled` só o Stefano mexe.

1. Nenhuma divergência nova identificada nesta rodada — o config já registra
   o estado dormente via `known_gaps` de rodadas anteriores (este arquivo os
   herda, não os reescreve).
