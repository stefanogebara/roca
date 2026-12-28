# Estado do repositório — Stevi (roca)

> Escrito pela oitava passada do `/intel` em 2026-12-21. Janela: desde 14/12
> (data no topo da versão anterior deste arquivo).
> HEAD no momento da leitura: `5b7654f` (branch `master`); este arquivo é gravado
> na branch `intel/2026-12-21`, aberta a partir da ponta da pilha de PRs de intel
> não revisadas (`intel/2026-12-14`) com o memo de 21/dez do master mesclado por cima.
> Reescrito a cada `/intel`. Fonte: o git e o banco, não o config.

## O parágrafo

**Nada mudou. De novo — décima terceira vez que o próprio memo do PM do Scorecard registra
isso, e segunda vez seguida que este arquivo registra a mesma coisa de forma independente.**
30 usuários, 1 produtor real (Gaia Tech), zero mensagem de produtor nos últimos 7 e nos
últimos 14 dias, `farmer_alerts` parado em 2 linhas desde 14/08. O único commit em `master`
na janela inteira é o memo semanal do PM do Scorecard (`5b7654f`, 21/dez) — zero commit de
engenharia desde `830e81c` (07/09), **105 dias**. O voo de 60 dias fechou há **101 dias**
(11/set, veredito qualitativo MATAR/PIVOTAR) e o banco não recebe mensagem de ninguém há
**82 dias** (última em 30/set). O achado mais importante da rodada não é sobre o
repositório dormente — são dois desfechos reais em itens que rodadas anteriores desta
série deixaram em aberto por falta de confirmação: (1) o shutdown do `gemini-2.5-flash`
que a rodada de 30/11 viu chegando "amanhã" **já aconteceu** (01/12), confirmado agora
contra a página oficial, com sucessores nomeados e reroteamento automático sem quebra
dura; (2) a disputa CADE×Meta sobre "AI Providers" no WhatsApp, aberta em 14/12 sem
desfecho de dezembro localizado, **ganhou um desfecho real**: o CADE instaurou processo
administrativo formal contra a Meta em 11/12 (DOU 14/12), com achado de "evidências de
abuso de posição dominante" — escalação de inquérito pra processo, não notícia reciclada.
E o próprio processo de `/intel` segue empilhando: **há 13 pull requests semanais abertas
sem revisão desde 14/set (#32, #34–#45); esta rodada abre a 14ª.**

## O que shipou (14/12 → hoje)

Nada. `git log --since="2026-12-14" --all -- api/ web/ public/` devolve zero commits. O
único commit em `master` nesta janela é `5b7654f` — o memo semanal do PM do Scorecard, que
por convenção desta série não conta como "shipagem". Confirmado também: nenhuma das PRs de
`/intel`/memo abertas foi mesclada ou fechada desde a última leitura.

## O que está em voo

Nada novo de produto. A pilha de branches de intel não-mescladas **continua em 13**
(confirmado via `gh api repos/.../pulls?state=open`): `#32`, `#34`–`#45`, cabeça em
`intel/2026-09-14` até `intel/2026-12-14`, nenhuma revisada ou mesclada desde que `#30`
(26 itens, 07/09) foi a última intel efetivamente integrada a `master` — **105 dias**.
Esta rodada partiu da ponta da pilha (`intel/2026-12-14`) — não de `master`, que segue
congelado em 07/09 para `docs/intel/` — e mesclou o commit do memo de `master` (`5b7654f`)
por cima, seguindo o mesmo padrão das últimas quatro rodadas. Isso não resolve o acúmulo,
só evita piorá-lo. Há também duas PRs de memo do PM do Scorecard abertas sem revisão
(`#4`, de 10/ago, e `#31`, de 21/set) e uma PR de memo solta (`#33`, 21/set) — fora da
contagem de `/intel` porque não são a mesma série, mas mesmo padrão de acúmulo sem revisão
humana.

## O que morreu

Nada nesta janela. Nenhuma decisão nova do Stefano chegou a nenhum dos nove itens "Em
aberto" das rodadas de novembro/dezembro — todos continuam abertos. Os três itens mais
antigos (30/11: Gemini shutdown, KrishokTech/`reason.ts`, conectividade MobileTime) fazem
**21 dias exatos hoje** — no limite da regra de envelhecimento (">21 dias" sem decisão vai
pro Arquivo), mas ainda não ultrapassaram o prazo. Se a próxima rodada (28/12, se a
cadência semanal continuar) não trouxer decisão, esses três migram pro Arquivo por idade.

## Medição de 21/12 — o que o banco diz agora

Consulta somente-leitura no projeto `ruuflfeqcmxpziernaop`, sem PII, rodada direto por
esta sessão (não herdada do memo do PM do Scorecard, embora bata com ele).

- **`users`: 30 no total (20 empresa, 9 teste, 1 produtor) — idêntico a 14/12, idêntico a
  agosto.** 1 `produtor` (Gaia Tech), inalterado desde o início de agosto. O memo do PM do
  Scorecard desta semana corrigiu a decomposição por identidade (achou um segundo número
  do Stefano classificado como `teste`, não muda a contagem por `kind`, só o rótulo
  "externos" de empresa de 18 pra 20) — não contradiz a contagem por `kind` aqui.
- **Mensagens nos últimos 7 e nos últimos 14 dias: ZERO para produtores (`kind='produtor'`),
  em usuários distintos.** Query direta: `count(distinct user_id) = 0`, `count(*) = 0` pra
  `kind='produtor'` desde `now() - 7 dias`. `applications`: 0. `triage_events`: 0. Último
  usuário criado: 03/09 (109 dias). Última mensagem de qualquer `kind`: 30/09 (**82 dias**
  de silêncio total).
- **`farmer_alerts`: 2 linhas, inalterado desde 14/08.** O loop proativo não disparou para
  ninguém, de novo.

## Estado do tripwire

| Lado | Número |
|---|---|
| Commits em `master` nos últimos 7 dias | **1** (`5b7654f`, memo do PM do Scorecard) |
| Commits de engenharia/produto nos últimos 7 dias | **0** |
| Produtores externos reais que conversaram na semana | **0** — medido direto no banco (`users.kind='produtor'`, `messages` últimos 7 dias) |
| Leitura ao pé da letra (commits > conversas) | 1 > 0 → **disparado** |
| Leitura pelo espírito (engenharia × campo) | 0 × 0 → **não disparado** — os dois lados mudos |
| Dias desde o fechamento do voo (11/set) | **101** |
| Dias de silêncio total no banco | **82** |
| Dias sem commit de engenharia (`api/`/`web/`/`public/`) | **105**, desde `830e81c` (07/09) |
| PRs de `/intel`/memo abertas sem revisão | **16** no total (13 de `/intel` + 3 de memo PM Scorecard); esta rodada abre a 14ª de `/intel` |

Mesma leitura das últimas doze rodadas: o tripwire não dispara no espírito da regra
porque não há engenharia nem campo — mas o número de PRs não revisadas segue sendo, ele
mesmo, uma forma de "commits > conversas" que o tripwire original não previu, e que já foi
registrada nesta série nas últimas cinco rodadas sem que a pilha pare de crescer.

## Divergências com o config

Nenhuma foi aplicada sozinha. `bets` e `settled` só o Stefano mexe.

1. **Achado novo, candidato a `known_gap` (proposto aqui, não aplicado): a disputa
   CADE×Meta sobre "AI Providers" no WhatsApp, já registrada como item "Em aberto" em
   14/12, teve um desfecho de dezembro real — processo administrativo formal instaurado
   em 11/12, publicado em DOU 14/12. Isso reforça (não substitui) a proposta já feita na
   rodada anterior de registrar o risco regulatório/plataforma como `known_gap` — a
   decisão de editar o config continua pro Stefano, não é mecânica o suficiente pra eu
   aplicar sozinho.
2. **Nota de dedup com julgamento, não mecânica:** a URL
   `aistudio.google.com/docs/deprecations` já estava em `seen.jsonl` desde 30/11 com
   score 10/DISCUTIR — mas a releitura desta rodada encontrou confirmação material nova
   (data firme em vez de "earliest possible", sucessores nomeados). Registrei uma SEGUNDA
   linha pra essa URL em `seen.jsonl` (21/12, DISCUTIR 10) em vez de tratar como dedup
   puro — mesma exceção deliberada ao G3 já usada pela rodada de 14/12 pra outra URL; a
   atualização entrou como parágrafo no item já aberto, não como entrada nova.
3. Nenhuma outra divergência nova identificada nesta rodada.
