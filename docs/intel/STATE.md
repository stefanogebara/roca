# Estado do repositório — Stevi (roca)

> Escrito pela nona passada do `/intel` em 2026-12-28. Janela: desde 21/12
> (data no topo da versão anterior deste arquivo).
> HEAD no momento da leitura: `dc4ba19` (branch `master`); este arquivo é gravado
> na branch `intel/2026-12-28`, aberta a partir da ponta da pilha de PRs de intel
> não revisadas (`intel/2026-12-21`) com o memo de 28/12 do master mesclado por cima.
> Reescrito a cada `/intel`. Fonte: o git e o banco, não o config.

## O parágrafo

**Nada mudou — nona vez seguida que este arquivo registra a mesma coisa, décima
quinta vez que o memo do PM do Scorecard registra.** 30 usuários, 1 produtor real
(Gaia Tech), zero mensagem em qualquer janela recente, `farmer_alerts` parado em 2
linhas desde 14/08. O único commit em `master` na janela inteira é o memo semanal
do PM do Scorecard (`dc4ba19`, 28/12) — zero commit de engenharia desde `830e81c`
(07/09), **112 dias**. O voo de 60 dias fechou há **108 dias** (11/set, veredito
qualitativo MATAR/PIVOTAR) e o banco não recebe mensagem de ninguém há **89 dias**
(última em 30/09). O achado mais importante da rodada não é de mercado nem de
infra: é **de governança do próprio processo de intel**. Esta é a **décima quinta
PR semanal de `/intel` aberta sem revisão desde 14/set** (#32, #34–#46), e o memo
do PM do Scorecard relata, pela décima quarta vez consecutiva (desde 14/set, 105
dias), o mesmo pedido sem resposta: reduzir a cadência da própria rotina semanal
para mensal ou por evento. Ninguém tocou o cron do PM do Scorecard em 156 dias.
Duas correções de housekeeping nesta rodada, nenhuma delas notícia de mercado: (1)
um candidato de scout achou que `calendar.ts` ainda cobria só 17 das 22 UFs da
Portaria 1.579/2026 — falso: o gap fechou em 24/08/2026 (`7e891f5`, `9de441d`,
`d86a8a2`) e já foi arquivado em `INTEL.md` em 31/08; `intel.config.json` mantinha
as três entradas de `known_gaps` obsoletas havia 4 meses, corrigidas nesta rodada;
(2) `verdict_note` ainda dizia "restam 8 dias até 11/set" — corrigido pra refletir
que o voo fechou há mais de 100 dias.

## O que shipou (21/12 → hoje)

Nada. `git log --since="2026-12-21" --all -- api/ web/ public/` devolve zero
commits. O único commit em `master` nesta janela é `dc4ba19` — o memo semanal do
PM do Scorecard, que por convenção desta série não conta como "shipagem".

## O que está em voo

Nada novo de produto. A pilha de branches de intel não-mescladas **sobe de 14
para 15** com esta rodada (confirmado via `gh api repos/.../pulls?state=open`):
`#32`, `#34`–`#46`, cabeça em `intel/2026-09-14` até `intel/2026-12-21`, nenhuma
revisada ou mesclada desde que `#30` (26 itens, 07/09) foi a última intel
efetivamente integrada a `master` — **112 dias**. Há também **três** PRs de memo
do PM do Scorecard abertas sem revisão (`#4` de 10/ago, `#31` de 07/09, `#33` de
21/set) — fora da contagem de `/intel` porque não são a mesma série, mas mesmo
padrão de acúmulo sem revisão humana. **18 pull requests abertas no total**,
nenhuma tocada desde que foi aberta.

## O que morreu

Os três itens mais antigos de "Em aberto" (30/11: shutdown do Gemini 2.5,
KrishokTech/`reason.ts`, MobileTime/conectividade) completaram 28 dias sem
decisão do Stefano — passaram do limite de 21 dias da regra de envelhecimento e
foram movidos pro Arquivo nesta passada, com nota de "envelheceu sem decisão".
Nenhum dos três foi resolvido por fato ou por decisão; só saíram da fila ativa
por idade.

## Medição de 28/12 — o que o banco diz agora

Consulta somente-leitura no projeto `ruuflfeqcmxpziernaop`, sem PII, rodada
direto por esta sessão.

- **`users`: 30 no total, 1 `produtor`** (Gaia Tech) — idêntico a 21/12, idêntico
  a agosto. Nenhum usuário novo em mais de 140 dias.
- **Mensagens nos últimos 14 dias: ZERO**, qualquer `kind`. Última mensagem de
  qualquer tipo: **30/09** (**89 dias** de silêncio total).
- **`farmer_alerts`: 2 linhas, inalterado desde 14/08.**

## Estado do tripwire

| Lado | Número |
|---|---|
| Commits em `master` nos últimos 7 dias | **1** (`dc4ba19`, memo do PM do Scorecard) |
| Commits de engenharia/produto nos últimos 7 dias | **0** |
| Produtores externos reais que conversaram na semana | **0** — medido direto no banco (`users.kind='produtor'` join `messages`, últimos 7 dias) |
| Leitura ao pé da letra (commits > conversas) | 1 > 0 → **disparado** |
| Leitura pelo espírito (engenharia × campo) | 0 × 0 → **não disparado** — os dois lados mudos |
| Dias desde o fechamento do voo (11/set) | **108** |
| Dias de silêncio total no banco | **89** |
| Dias sem commit de engenharia (`api/`/`web/`/`public/`) | **112**, desde `830e81c` (07/09) |
| PRs de `/intel`/memo abertas sem revisão | **18** no total (15 de `/intel`, contando esta, + 3 de memo PM Scorecard) |
| Pedidos do PM do Scorecard pra reduzir a própria cadência, sem resposta | **14** (desde 14/09, 105 dias) |

Mesma leitura das últimas treze rodadas: o tripwire original não dispara no
espírito da regra porque não há engenharia nem campo. Mas o número de PRs não
revisadas — agora 18, com 15 só desta série — é, ele mesmo, uma forma de
"commits > conversas" que a regra original não previu: trabalho (de leitura,
não de código) continua sendo produzido e empilhado toda semana contra zero
decisão humana. A diferença desta rodada para as anteriores não é de grau, é
que o PRÓPRIO instrumento que mede isso (o memo do PM do Scorecard) já nomeou o
problema 14 vezes e pediu a própria desativação/redução — e a resposta, 105
dias depois, continua sendo silêncio.

## Divergências com o config

Duas aplicadas nesta rodada (mecânicas, não julgamento — ver justificativa):

1. **Aplicado:** três entradas de `known_gaps` sobre cobertura de UF do
   `calendar.ts`, `alertDedupKey` sem season, e `buildVazioAlertText` sem hedge
   regional foram consolidadas numa única entrada "CORRIGIDO" — confirmado por
   leitura direta da Portaria 1.579/2026, por `git log` (`7e891f5`, `9de441d`,
   `d86a8a2`, todos 24/08/2026) e por teste do código atual. Mecânico porque o
   próprio `docs/intel/INTEL.md` já registrava esse fechamento desde 31/08/2026
   — a edição só alinha o config a um fato que o repo já documentava.
2. **Aplicado:** `verdict_note` dizia "restam 8 dias até 11/set/2026 (contado em
   03/09)" — fato defasado por mais de 100 dias. Corrigido para declarar que o
   voo fechou em 11/set com veredito MATAR/PIVOTAR qualitativo. Mecânico (é só
   a data), mas a POLÍTICA de fundo (vale ainda travar capacidade em DISCUTIR
   com o voo fechado há tanto tempo, ou o `verdict_note` merece ser reescrito do
   zero agora que não há "voo" para proteger?) não foi decidida — fica proposta,
   não aplicada.
3. **Proposto, não aplicado (`bets`/`settled` só o Stefano mexe):** nada novo
   candidato a `settled` nesta rodada — nenhum fato novo e inequívoco surgiu que
   justifique mexer lá.
