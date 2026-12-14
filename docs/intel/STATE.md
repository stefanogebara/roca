# Estado do repositório — Stevi (roca)

> Escrito pela sétima passada do `/intel` em 2026-12-14. Janela: desde 07/12
> (data no topo da versão anterior deste arquivo).
> HEAD no momento da leitura: `bdc5765` (branch `master`); este arquivo é gravado
> na branch `intel/2026-12-14`, aberta a partir da ponta da pilha de PRs de intel
> não revisadas (`intel/2026-12-07`) com o memo de 14/dez do master mesclado por cima.
> Reescrito a cada `/intel`. Fonte: o git e o banco, não o config.

## O parágrafo

**Nada mudou. De novo.** Os mesmos números da rodada de 07/12, confirmados agora de
forma independente direto no Supabase: 30 usuários, 1 produtor real (Gaia Tech), zero
mensagem de produtor nos últimos 14 dias, `farmer_alerts` parado em 2 linhas desde
14/08. O único commit em `master` na janela inteira é o memo semanal do PM do Scorecard
(`bdc5765`, 14/dez — o próprio memo relata a mesma coisa, de forma independente, batendo
com a medição direta feita aqui). O voo de 60 dias fechou há **94 dias** (11/set,
veredito qualitativo MATAR/PIVOTAR) e o banco não recebe mensagem de ninguém há **75
dias** (última em 30/set). O achado real desta rodada não é sobre o repositório
dormente — é que a Meta tentou banir globalmente assistentes de IA generativa do WhatsApp
Business API, o Brasil só escapou por intervenção do CADE, e a saída da Meta (uma taxa
específica pra "AI Providers") já foi tratada pelo próprio CADE como possível burla —
risco estrutural direto sobre a `bets[0]`, nunca antes registrado neste repositório. E o
próprio processo de `/intel` segue empilhando: **há 12 pull requests semanais abertas
sem revisão desde 14/set (#32, #34–#44); esta rodada abre a 13ª.**

## O que shipou (07/12 → hoje)

Nada. `git log --since="2026-12-07" --all -- api/ web/ public/` devolve zero commits. O
único commit em `master` nesta janela é `bdc5765` — o memo semanal do PM do Scorecard,
que por convenção desta série não conta como "shipagem".

## O que está em voo

Nada novo de produto. A pilha de branches de intel não-mescladas **cresceu para 12**
(confirmado via `gh api repos/.../pulls?state=open`): `#32`, `#34`–`#44`, cabeça em
`intel/2026-09-14` até `intel/2026-12-07`, nenhuma revisada ou mesclada desde que `#30`
(26 itens, 07/09) foi a última intel efetivamente integrada a `master`. Esta rodada
partiu da ponta da pilha (`intel/2026-12-07`) — não de `master`, que segue congelado em
07/09 para `docs/intel/` — e mesclou o commit do memo de `master` (`bdc5765`) por cima,
seguindo o mesmo padrão das últimas três rodadas. Isso não resolve o acúmulo, só evita
piorá-lo. Há também duas PRs de memo do PM do Scorecard abertas sem revisão (`#4`, de
10/ago, e `#31`, de 21/set) — fora da contagem de 12 porque não são `/intel`, mas mesmo
padrão de acúmulo sem revisão humana.

## O que morreu

Nada nesta janela. Nenhuma decisão nova do Stefano chegou a nenhum dos seis itens "Em
aberto" das três últimas rodadas (Gemini shutdown, KrishokTech/`reason.ts`, MobileTime
conectividade, SoilGrids, pipeline de voz, Beto/IMBR Agro) — todos continuam abertos,
todos ainda dentro do prazo de 21 dias antes de envelhecerem para o Arquivo (o mais
velho, de 30/11, está em 14 dias).

## Medição de 14/12 — o que o banco diz agora

Consulta somente-leitura no projeto `ruuflfeqcmxpziernaop`, sem PII, rodada direto por
esta sessão (não herdada do memo do PM do Scorecard, embora bata com ele).

- **`users`: 30 no total — idêntico a 07/12, idêntico a agosto.** 1 `produtor` (Gaia
  Tech), inalterado desde o início de agosto.
- **Mensagens nos últimos 14 dias: ZERO, para produtores (`kind='produtor'`), em
  usuários distintos.** Query direta: `count(distinct user_id) = 0`, `count(inbound) = 0`
  pra `kind='produtor'` desde `now() - 7 dias`. Última mensagem inbound de toda a base
  continua sendo **30/set** — **75 dias** de silêncio total.
- **`farmer_alerts`: 2 linhas, inalterado desde 14/08.** O loop proativo não disparou
  para ninguém, de novo.

## Estado do tripwire

| Lado | Número |
|---|---|
| Commits em `master` nos últimos 7 dias | **1** (`bdc5765`, memo do PM do Scorecard) |
| Commits de engenharia/produto nos últimos 7 dias | **0** |
| Produtores externos reais que conversaram na semana | **0** — medido direto no banco (`users.kind='produtor'`, `messages` últimos 7 dias) |
| Leitura ao pé da letra (commits > conversas) | 1 > 0 → **disparado** |
| Leitura pelo espírito (engenharia × campo) | 0 × 0 → **não disparado** — os dois lados mudos |
| Dias desde o fechamento do voo (11/set) | **94** |
| Dias de silêncio total no banco | **75** |
| PRs de `/intel` abertas sem revisão | **12** (crescendo há 13 semanas; esta rodada abre a 13ª) |

Mesma leitura das últimas onze rodadas: o tripwire não dispara no espírito da regra
porque não há engenharia nem campo — mas o número de PRs de intel não revisadas segue
sendo, ele mesmo, uma forma de "commits > conversas" que o tripwire original não previu.

## Divergências com o config

Nenhuma foi aplicada sozinha. `bets` e `settled` só o Stefano mexe.

1. **Achado novo que merece virar `known_gap` (proposto aqui, não aplicado): risco
   regulatório/plataforma do CADE x Meta sobre "AI Providers" no WhatsApp.** Esta rodada
   encontrou que a Meta tentou banir globalmente assistentes de IA generativa do WhatsApp
   Business API (jan/2026), o Brasil só escapou por intervenção do CADE, e a saída (uma
   taxa específica, ~10x mais cara que a tarifa comum) já foi questionada pelo próprio
   CADE como burla disfarçada. Isso ameaça `bets[0]` diretamente e não está em nenhum
   `known_gap` hoje. Fica como item "Em aberto" em `INTEL.md` (DISCUTIR 10/15) — a edição
   de `known_gaps` fica pro Stefano decidir, não é mecânica o suficiente pra eu aplicar
   sozinho (depende de confirmar se a Stevi se classifica como "AI Provider").
2. **Nota de dedup com julgamento, não mecânica:** a URL
   `developers.facebook.com/.../whatsapp/pricing/ai-providers` já estava em
   `seen.jsonl` desde 24/08/2026 com score 3/DESCARTAR — mas a leitura desta rodada
   (que incluiu a disputa do CADE, não examinada em 24/08) encontrou informação
   material nova. Registrei uma SEGUNDA linha pra essa URL em `seen.jsonl` (14/12,
   DISCUTIR 10) em vez de tratar como dedup puro — é uma exceção deliberada ao G3, não
   uma reinterpretação silenciosa; o item em si entrou em "Em aberto", não foi
   promovido por reinterpretação de score antigo.
3. Nenhuma outra divergência nova identificada nesta rodada.
