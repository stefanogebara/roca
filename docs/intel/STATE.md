# Estado do repositório — Stevi (roca)

> Escrito pela quinta passada do `/intel` em 2026-11-30. Janela: desde 07/09
> (data no topo da versão anterior deste arquivo), mas o fato relevante é
> outro — ver abaixo.
> HEAD `f5e4755` (detached), branch `master`.
> Reescrito a cada `/intel`. Fonte: o git e o banco, não o config.

## O parágrafo

**O voo de 60 dias fechou em 11/set com veredito qualitativo MATAR/PIVOTAR, e
desde então o repositório está, na prática, dormente: 61 dias sem uma única
mensagem no banco (última em 30/set), 110+ dias sem usuário novo, e a única
atividade de git nas últimas 12 semanas são memos semanais do PM do
Scorecard — nenhuma linha de produto.** Entre 07/09 (data da última passada
do `/intel`) e hoje, o repositório teve só **14 commits** em quase 3 meses:
um fechamento de intel (26 itens, 07/09), dois commits de site (`#29`, `#30`,
ambos ainda em 07-08/09, antes do fechamento) e **11 commits idênticos em
formato** — um memo semanal do PM do Scorecard (`.claude/plans/memos-scorecard/README.md`),
toda segunda-feira, de 14/09 a 23/11. O próprio memo mais recente (23/nov)
já registra, pela décima primeira vez consecutiva, que ninguém decidiu
reduzir essa cadência — a rotina continua rodando semanalmente sobre um
sistema sem sinal novo.

## O que shipou (07/09 → hoje)

- **`830e81c` — fechamento do `/intel` de 07/09** (26 itens, tripwire
  disparado, Fecon fecha em zero). Já coberto na rodada anterior.
- **`76132fa` / `328cd3d` — últimos dois commits de produto da campanha**,
  ambos em 07-08/09, antes do fechamento do voo: ajuste de copy na landing
  ("Manda a foto.", números de geada visíveis) e remoção de 4 imagens não
  usadas. Nada depois disso toca `api/`, `web/` ou `public/`.
- **`a01212c` — FECHAMENTO dia 60 (11/set), veredito qualitativo
  MATAR/PIVOTAR.** Todos os critérios booleanos do scorecard (parceiros com
  PIX, indicação espontânea produtor→produtor) ficaram em **zero absoluto**
  nos 60 dias; a coorte D7 nunca saiu de n=1 (piso de leitura: n≥15) — não
  dá para forçar VENTURE/NEGÓCIO/MATAR pelo piso literal, mas os booleanos
  não precisam de piso e todos vieram vazios. Recomendação do memo: encerrar
  prospecção fria B2B no formato atual, decisão explícita sobre Gaia
  Tech/Michel, e nenhuma linha de código nova em landing/prospecção/retenção
  até essas decisões saírem da gaveta.
- **10 memos semanais subsequentes** (14/09, 28/09, 05/10, 12/10, 19/10,
  26/10, 02/11, 09/11, 16/11, 23/11) — todos reportam a mesma leitura: zero
  mensagem nova, zero usuário novo, zero commit de engenharia, as mesmas 5
  decisões em aberto (reduzir cadência do próprio memo, Gaia Tech, CNPJ,
  acordo com Michel, envs de alerta na Vercel) cada vez mais velhas.

## O que está em voo

- **Nada.** A branch órfã de 76 commits (`claude/xenodochial-moore-9dc540`)
  segue sem PR — não foi possível reconfirmar presença no remoto nesta
  passada (HEAD está detached; não há acesso de rede confirmado às branches
  remotas além de `master`), mas nenhum commit nesta janela sugere que ela
  tenha sido tocada.
- PR #4 (scorecard 10/ago) — status não reconfirmado nesta passada.

## O que morreu

- **O voo de 60 dias morreu oficialmente em 11/set**, com veredito
  qualitativo MATAR/PIVOTAR registrado no memo de fechamento. Nenhuma
  decisão explícita de "matar", "pivotar" ou "continuar" foi registrada
  pelo Stefano depois disso — o repositório ficou num limbo de 80 dias sem
  commit de produto e sem declaração formal do próximo passo.

## Medição de 30/11 — o que o banco diz agora

Consulta somente-leitura no projeto `ruuflfeqcmxpziernaop`, via Supabase
MCP, sem PII.

- **`users`: 30 no total — idêntico desde início de agosto.** 1 produtor
  (Gaia Tech, `kind='produtor'`), 20 empresa, 9 teste. Nenhum usuário novo
  em mais de 110 dias.
- **`messages`: a última linha de toda a base é de 2026-09-30 07:03 UTC —
  61 dias de silêncio total até hoje.** Nenhuma mensagem nos últimos 7 dias,
  de nenhum `kind` (produtor, empresa ou teste).
- O memo de 23/nov já tinha medido o mesmo padrão (`produtores_conversados_7d`
  = 0, `messages` últimos 14 dias = 0) — esta passada reconfirma com query
  fresca que nada mudou na semana seguinte.

## Estado do tripwire

| Lado | Número |
|---|---|
| Commits nos últimos 7 dias (`git log --since="7 days ago"`) | **0** |
| Mensagens de produtor (`kind='produtor'`) nos últimos 7 dias | **0** — medido no banco |
| Usuários novos nos últimos 7 dias | **0** |
| Última mensagem de qualquer `kind` na base | **2026-09-30** (61 dias atrás) |
| Dias desde o fechamento do voo de 60 dias | **80** |

**Tripwire NÃO disparado esta semana** — pela primeira vez desde que este
arquivo existe. Mas não porque o produto melhorou: é 0 commits × 0
conversas, não excesso de código sobre conversa. O tripwire foi desenhado
para pegar o founder escrevendo código em vez de falar com produtor; o que
está acontecendo agora é mais simples e mais grave — não há nem código nem
conversa. A régua certa para esta fase não é mais o tripwire do voo (que
pressupõe uma campanha ativa); é a pergunta que os 11 memos consecutivos do
PM do Scorecard já vêm fazendo sem resposta: **alguém decidiu matar,
pivotar ou retomar?**

## Divergências com o config

Nenhuma foi aplicada sozinha. `bets` e `settled` só o Stefano mexe.

1. **`intel.config.json.verdict_note` descreve um flight plan com "restam 8
   dias até 11/set/2026" — esse prazo passou há 80 dias, e o voo já fechou
   com veredito registrado (MATAR/PIVOTAR qualitativo, `a01212c`).** A trava
   que o `verdict_note` impõe (PROTOTIPAR/IMPLEMENTAR só se ajudar a
   CONVERSAR ou ALERTAR) continua fazendo sentido como princípio geral do
   projeto, mas o texto específico sobre dias restantes e tripwire semanal
   do voo está desatualizado e merece revisão do Stefano — não é mecânico
   o suficiente para eu reescrever sozinho (a frase certa depende de uma
   decisão que ainda não foi tomada: o projeto está pausado, morto, ou
   recomeçando?).
2. **`known_gaps` segue sem entrada sobre o fechamento do voo nem sobre os
   80 dias de silêncio pós-fechamento.** Isso é fato objetivo do git e do
   banco (data do commit de fechamento, data da última mensagem), não
   julgamento — poderia ter entrado como adição mecânica, mas como
   `known_gaps` é frequentemente citado/discutido pelo Stefano e a lista já
   está longa e um tanto desatualizada em outros pontos, deixo como
   proposta no PR em vez de editar direto.
3. **Nenhuma mudança a `settled`** — nada nesta janela é fato inequívoco
   que já não estivesse coberto.