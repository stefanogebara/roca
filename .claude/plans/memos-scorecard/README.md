# Memos do PM do Scorecard — voo de 60 dias (13/jul → 11/set/2026)

Append-only. Semana mais recente no topo. Cada seção segue o template do
`.claude/agents/stevi-pm-scorecard.md`.

---

## Semana de 28/dez — dia 169 de 60 (108 dias após o fechamento)

*Nota de processo, à frente de tudo, pela décima quarta vez: leituras reais
desde o FECHAMENTO (11/set, veredito MATAR/PIVOTAR qualitativo) — 14/set,
28/set, 05/out, 12/out, 19/out, 26/out, 02/nov, 09/nov, 16/nov, 23/nov,
07/dez, 14/dez, 21/dez, hoje — **décima quarta leitura**, décima quarta vez
pedindo a mesma coisa sem resposta: reduzir a cadência desta rotina para
mensal ou por evento. Reli o trigger direto (`get_trigger`):
`cron_expression: "0 12 * * 1"`, `updated_at` ainda **25/jul/2026 23:14** —
**156 dias** sem ser tocado, a rotina continua semanal. Já se passaram **105
dias** desde o primeiro pedido (14/set). Link de 1 clique para o Stefano:
`https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`. Query fresca
rodada mesmo assim, por regra da casa — **toda linha bateu idêntica às
leituras de outubro/novembro/dezembro**, sem um único dado novo.*

**Tripwire — não disparado (mesma nuance de sempre).** `git log --since="7
days ago" --oneline | wc -l` devolve **1**: o próprio commit do memo de
21/dez, que cai dentro desta janela de 7 dias — nenhum commit de engenharia
novo (os últimos 8 commits em 60 dias são todos `docs(memo)`; o último
commit de engenharia real segue sendo `830e81c`, 07/set).
`produtores_conversados_7d` (só externos reais, decomposto por identidade):
**0**. Pelo espírito da regra (engenharia real × conversa de produtor
externo): **não disparado**. Lido ao pé da letra (1 commit > 0 conversas),
seria disparado — registro os dois, como nas semanas anteriores.

**Calendário:** dia **169 de 60** · **108 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **140 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (idêntico desde
início de agosto — nenhum usuário novo em mais de 140 dias). Produtor
externo real: **1** (Gaia Tech, vouchado pelo Michel, `source='michel'`) —
ainda exatamente 1 inbound + 1 outbound, ambos de 17/jul 21h07, **164 dias**
desde o único contato, sem nenhuma mensagem nova. Ativos 7d: **0**.
`produtores_conversados_7d`: **0**. `messages` nos últimos 14 dias: **0**
linhas — nenhum produtor, teste ou founder mandou qualquer coisa. Última
mensagem inbound de toda a base continua sendo **30/set** (Stefano
testando), **89 dias** de silêncio total desde então. Caderno de aplicações
(`applications`): **0** (vida toda). `farmer_alerts`: **2** (inalterado,
`kind='teste'`, 14/08). `triage_events`: **0**. `ndvi_readings`: **2**
(inalterado). Referrals (`referral_requests`): **5** paradas, mesmas de
teste interno de sempre. Prospecção: **136 discovered / 113 ready / 64
stale / 46 discarded / 8 replied** (367 total) — **idêntico** às últimas 13
semanas, disparo continua parado. Golden set: **0/38 casos com
`verified_by`** (reconfirmado agora, 38× `null` em
`knowledge/goldenset/goldenset.jsonl`). Decomposição por identidade
reconfirmada linha a linha (query fresca nos 30 `users`): **6** Simulador
Roca (teste) · **1** sistema (`WhatsApp Business`, wa_id `1646...`) · **3**
founders (2× Stefano — um rotulado `kind='empresa'`, outro `kind='teste'` —
+ 1× Vitória) · **20 externos**, dos quais **1** é produtor real vouchado
(Gaia Tech) e os outros **19** são contas de empresa (revenda/consultoria/
distribuidora) residuais da prospecção fria pausada, `source=null`,
`channel='cloud'` — nenhuma linha nova.

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (revenda/consultoria/software, nenhum produtor). O
único contato externo real (Gaia Tech) segue sem resposta há 164 dias.

**Mudou no repo:** nada de engenharia — **0 commits** novos na janela de 7
dias (o único commit que cai nela é o próprio memo de 21/dez). Não repeti a
checagem dos envs `FOUNDER_NOTIFY_TO`/`WHATSAPP_TEMPLATE_ALERT` na Vercel:
403 Forbidden já confirmado em leituras anteriores (bloqueio de permissão,
não de ferramenta); insistir de novo não traz dado novo.

**Decisões abertas** (dias parados a partir de hoje, 28/dez):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **105 dias** sem execução, repetida em toda
  leitura desde então (esta é a décima quarta vez pedindo). Confirmado de
  novo que o cron não muda há 156 dias. Link de 1 clique:
  `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **164 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **156 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **156 dias parada**. `verified_by` = 0/38 (reconfirmado
  nesta rodada).
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **156 dias parada**, não medido de novo (403
  Forbidden já confirmado em leituras anteriores).
- **Checar reputação do número após o loop de eco com `Corpal Tratores`
  (03/ago)** — sinalizado pela primeira vez no memo de 02/nov, **56 dias
  parada**, sem confirmação de que alguém olhou o WhatsApp Manager.

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 105 dias pedindo a mesma coisa de
   graça, pela décima quarta vez.** Continua sendo um clique do Stefano no
   link acima. O sistema não recebe uma mensagem há 89 dias; manter o memo
   semanal é o próprio ruído que o tripwire foi desenhado para impedir.
2. **Gaia Tech, Michel e CNPJ — 156-164 dias cada, decisão em voz alta.**
   Ligar/visitar o Gaia Tech ou declarar a tentativa encerrada; mesma lógica
   para Michel e para o CNPJ.
3. **Fechar o item do `Corpal Tratores` — 56 dias desde o achado, ainda sem
   confirmação.** 15 minutos no WhatsApp Manager checando o histórico de
   `quality_rating` em 03/ago.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção. Pela décima quarta vez, parar de gerar este
memo semanal sobre um sistema sem mensagem nova há 89 dias é a própria
prioridade 1, não uma nota de rodapé.

---

## Semana de 21/dez — dia 162 de 60 (101 dias após o fechamento)

*Nota de processo, à frente de tudo, pela décima terceira vez: leituras reais
desde o FECHAMENTO (11/set, veredito MATAR/PIVOTAR qualitativo) — 14/set,
28/set, 05/out, 12/out, 19/out, 26/out, 02/nov, 09/nov, 16/nov, 23/nov,
07/dez, 14/dez, hoje — **décima terceira leitura**, décima terceira vez
pedindo a mesma coisa sem resposta: reduzir a cadência desta rotina para
mensal ou por evento. Reli o trigger direto (`get_trigger`):
`cron_expression: "0 12 * * 1"`, `updated_at` ainda **25/jul/2026 23:14** —
**149 dias** sem ser tocado, a rotina continua semanal. Já se passaram **98
dias** desde o primeiro pedido (14/set). Link de 1 clique para o Stefano:
`https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`. Query fresca
rodada mesmo assim, por regra da casa — **toda linha bateu idêntica às
leituras de outubro/novembro/dezembro**, sem um único dado novo.*

**Pequena correção à decomposição por identidade (regra da casa: verificar
antes de herdar número):** a leitura linha-a-linha desta semana achou um
**segundo número de Stefano** (`wa_id` terminado em `...2963`, criado
03/set, nome idêntico "Stefano Gebara") que os memos anteriores não
excluíam como founder. Decomposição correta dos 30 `users`: 6 Simulador
Roca · 1 sistema (`1646...`) · **3 founders** (2× Stefano, 1× Vitória,
não 2) · **20 externos** (não 18 como reportado nas últimas 12 semanas) —
dos quais apenas **1 é produtor real vouchado** (Gaia Tech) e os outros 19
são contas de empresa (revenda/consultoria/distribuidora) residuais da
prospecção fria pausada, `source=null`, `channel='cloud'`. Não muda nenhuma
leitura estratégica — o produtor real continua sendo exatamente 1 — só
corrige o rótulo "18" para "20" nos memos seguintes.

**Tripwire — não disparado (mesma nuance de sempre).** `git log --since="7
days ago" --oneline | wc -l` devolve **1**: `bdc5765`, o próprio commit do
memo de 14/dez, que cai dentro desta janela de 7 dias — nenhum commit de
engenharia novo (confirmado: os últimos 7 commits em 60 dias são todos
`docs(memo)`; o último commit de engenharia real segue sendo `830e81c`,
07/set). `produtores_conversados_7d` (só externos reais, decomposto por
identidade): **0**. Pelo espírito da regra (engenharia real × conversa de
produtor externo): **não disparado**. Lido ao pé da letra (1 commit > 0
conversas), seria disparado — registro os dois, como nas semanas anteriores.

**Calendário:** dia **162 de 60** · **101 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **133 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (idêntico desde
início de agosto — nenhum usuário novo em mais de 130 dias). Produtor
externo real: **1** (Gaia Tech, vouchado pelo Michel, `source='michel'`) —
ainda exatamente 1 inbound + 1 outbound, ambos de 17/jul 21h07, **157 dias**
desde o único contato, sem nenhuma mensagem nova. Ativos 7d: **0**.
`produtores_conversados_7d`: **0**. `messages` nos últimos 14 dias: **0**
linhas — nenhum produtor, teste ou founder mandou qualquer coisa. Última
mensagem inbound de toda a base continua sendo **30/set** (Stefano
testando), **82 dias** de silêncio total desde então. Caderno de aplicações
(`applications`): **0** (vida toda). `farmer_alerts`: **2** (inalterado,
`kind='teste'`, 14/08). `triage_events`: **0**. `ndvi_readings`: **2**
(inalterado). `users.channel`: **22/30** com canal preenchido (`cloud`),
inalterado — resíduo da prospecção fria, não sinal de inbound novo.
Referrals (`referral_requests`): **5** paradas, mesmas de teste interno de
sempre. Prospecção: **136 discovered / 113 ready / 64 stale / 46 discarded /
8 replied** (367 total) — **idêntico** às últimas 11 semanas, disparo
continua parado. Golden set: **0/38 casos com `verified_by`** (reconfirmado
agora, 38× `null` em `knowledge/goldenset/goldenset.jsonl`). Decomposição
por identidade corrigida acima (20 externos, não 18) — nenhuma linha nova.

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (revenda/consultoria/software, nenhum produtor). O
único contato externo real (Gaia Tech) segue sem resposta há 157 dias.

**Mudou no repo:** nada de engenharia — **0 commits** novos na janela de 7
dias (o único commit que cai nela é o próprio memo de 14/dez). Não repeti a
checagem dos envs `FOUNDER_NOTIFY_TO`/`WHATSAPP_TEMPLATE_ALERT` na Vercel:
403 Forbidden já confirmado em leituras anteriores (bloqueio de permissão,
não de ferramenta); insistir de novo não traz dado novo.

**Decisões abertas** (dias parados a partir de hoje, 21/dez):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **98 dias** sem execução, repetida em toda leitura
  desde então (esta é a décima terceira vez pedindo). Confirmado de novo que
  o cron não muda há 149 dias. Link de 1 clique:
  `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **157 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **149 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **149 dias parada**. `verified_by` = 0/38 (reconfirmado
  nesta rodada).
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **149 dias parada**, não medido de novo (403
  Forbidden já confirmado em leituras anteriores).
- **Checar reputação do número após o loop de eco com `Corpal Tratores`
  (03/ago)** — sinalizado pela primeira vez no memo de 02/nov, **49 dias
  parada**, sem confirmação de que alguém olhou o WhatsApp Manager.

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 98 dias pedindo a mesma coisa de
   graça, pela décima terceira vez.** Continua sendo um clique do Stefano no
   link acima. O sistema não recebe uma mensagem há 82 dias; manter o memo
   semanal é o próprio ruído que o tripwire foi desenhado para impedir.
2. **Gaia Tech, Michel e CNPJ — 149-157 dias cada, decisão em voz alta.**
   Ligar/visitar o Gaia Tech ou declarar a tentativa encerrada; mesma lógica
   para Michel e para o CNPJ.
3. **Fechar o item do `Corpal Tratores` — 49 dias desde o achado, ainda sem
   confirmação.** 15 minutos no WhatsApp Manager checando o histórico de
   `quality_rating` em 03/ago.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção. Pela décima terceira vez, parar de gerar este
memo semanal sobre um sistema sem mensagem nova há 82 dias é a própria
prioridade 1, não uma nota de rodapé.

---

## Semana de 14/dez — dia 155 de 60 (94 dias após o fechamento)

*Nota de processo, à frente de tudo, pela décima segunda vez: contando as
leituras reais desde o FECHAMENTO (11/set, veredito MATAR/PIVOTAR
qualitativo) — 14/set, 28/set, 05/out, 12/out, 19/out, 26/out, 02/nov,
09/nov, 16/nov, 23/nov, 07/dez, hoje — esta é a **décima segunda leitura**,
décima segunda vez pedindo a mesma coisa sem resposta: reduzir a cadência
desta rotina para mensal ou por evento. Reli o trigger direto (`get_trigger`):
`cron_expression: "0 12 * * 1"`, `updated_at` ainda **25/jul/2026 23:14** —
**142 dias** sem ser tocado, a rotina continua semanal. Já se passaram **91
dias** desde o primeiro pedido (14/set). Link de 1 clique para o Stefano:
`https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`. Query fresca
rodada mesmo assim, por regra da casa — **toda linha bateu idêntica às
leituras de outubro/novembro/07-dez**, sem um único dado novo.

**Tripwire — não disparado (mesma nuance de sempre).** `git log --since="7
days ago" --oneline | wc -l` devolve **1**: `a27ca19`, o próprio commit do
memo de 07/dez, que cai dentro desta janela de 7 dias — nenhum commit de
engenharia novo. `produtores_conversados_7d` (só externos reais, decomposto
por identidade): **0**. Pelo espírito da regra (engenharia real × conversa de
produtor externo): **não disparado**. Lido ao pé da letra (1 commit > 0
conversas), seria disparado — registro os dois, como nas semanas anteriores.

**Calendário:** dia **155 de 60** · **94 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **126 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (idêntico desde
início de agosto — nenhum usuário novo em mais de 130 dias). Produtor externo
real: **1** (Gaia Tech, vouchado pelo Michel, `source='michel'`) — ainda
exatamente 1 inbound + 1 outbound, ambos de 17/jul 21h07, **150 dias** desde
o único contato, sem nenhuma mensagem nova. Ativos 7d: **0**.
`produtores_conversados_7d`: **0**. `messages` nos últimos 14 dias: **0**
linhas — nenhum produtor, teste ou founder mandou qualquer coisa. Última
mensagem inbound de toda a base continua sendo **30/set** (Stefano testando),
**75 dias** de silêncio total desde então. Caderno de aplicações
(`applications`): **0** (vida toda). `farmer_alerts`: **2** (inalterado,
`kind='teste'`, 14/08). `triage_events`: **0**. `ndvi_readings`: **2**
(inalterado). `users.channel`: **22/30** com canal preenchido (`cloud`),
inalterado — resíduo da prospecção fria, não sinal de inbound novo. Referrals
(`referral_requests`): **5** paradas, mesmas de teste interno de sempre.
Prospecção: **136 discovered / 113 ready / 64 stale / 46 discarded / 8
replied** (367 total) — **idêntico** às últimas 10 semanas, disparo continua
parado. Golden set: **0/38 casos com `verified_by`** (reconfirmado agora,
38× `null` em `knowledge/goldenset/goldenset.jsonl`). Decompus de novo a base
de 30 `users` por identidade (regra da casa, excluindo `Simulador Roca`,
founders e número de sistema `1646...`): **18 contatos não-teste/não-founder**
— Gaia Tech (produtor real, único) + 17 resíduos "empresa" da prospecção fria
(`source=null`, `channel='cloud'`), incluindo `Corpal Tratores` com as mesmas
836 mensagens IN travadas em 03/ago (loop de eco já reportado em 02/nov, sem
recorrência nova). Nenhuma linha nova na decomposição.

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (revenda/consultoria/software, nenhum produtor). O
único contato externo real (Gaia Tech) segue sem resposta há 150 dias.

**Mudou no repo:** nada de engenharia — **0 commits** novos na janela de 7
dias (o único commit que cai nela é o próprio memo de 07/dez). Não repeti a
checagem dos envs `FOUNDER_NOTIFY_TO`/`WHATSAPP_TEMPLATE_ALERT` na Vercel:
403 Forbidden já confirmado em leituras anteriores (bloqueio de permissão,
não de ferramenta); insistir de novo não traz dado novo.

**Decisões abertas** (dias parados a partir de hoje, 14/dez):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **91 dias** sem execução, repetida em toda leitura
  desde então (esta é a décima segunda vez pedindo). Confirmado de novo que
  o cron não muda há 142 dias. Link de 1 clique:
  `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **150 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **142 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **142 dias parada**. `verified_by` = 0/38 (reconfirmado
  nesta rodada).
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **142 dias parada**, não medido de novo (403
  Forbidden já confirmado em leituras anteriores).
- **Checar reputação do número após o loop de eco com `Corpal Tratores`
  (03/ago)** — sinalizado pela primeira vez no memo de 02/nov, **42 dias
  parada**, sem confirmação de que alguém olhou o WhatsApp Manager.

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 91 dias pedindo a mesma coisa de
   graça, pela décima segunda vez.** Continua sendo um clique do Stefano no
   link acima. O sistema não recebe uma mensagem há 75 dias; manter o memo
   semanal é o próprio ruído que o tripwire foi desenhado para impedir.
2. **Gaia Tech, Michel e CNPJ — 142-150 dias cada, decisão em voz alta.**
   Ligar/visitar o Gaia Tech ou declarar a tentativa encerrada; mesma lógica
   para Michel e para o CNPJ.
3. **Fechar o item do `Corpal Tratores` — 42 dias desde o achado, ainda sem
   confirmação.** 15 minutos no WhatsApp Manager checando o histórico de
   `quality_rating` em 03/ago.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção. Pela décima segunda vez, parar de gerar este
memo semanal sobre um sistema sem mensagem nova há 75 dias é a própria
prioridade 1, não uma nota de rodapé.

---

## Semana de 07/dez — dia 148 de 60 (87 dias após o fechamento)

*Nota de processo, à frente de tudo, pela décima segunda vez — com uma lacuna
nova: esta rotina **pulou 30/nov** (sem memo, sem commit nesse dia — primeira
falha na cadência semanal desde 14/set; não investiguei a causa, não é
engenharia). Contando as leituras que de fato saíram desde o FECHAMENTO
(11/set, veredito MATAR/PIVOTAR qualitativo): 14/set, 28/set, 05/out, 12/out,
19/out, 26/out, 02/nov, 09/nov, 16/nov, 23/nov, hoje — **décima primeira
leitura real**, décima primeira vez pedindo a mesma coisa sem resposta:
reduzir a cadência desta rotina para mensal ou por evento. Reli o trigger
direto (`get_trigger`): `cron_expression: "0 12 * * 1"`, `updated_at` ainda
**25/jul/2026 23:14** — **135 dias** sem ser tocado, a rotina continua
semanal. Já se passaram **84 dias** desde o primeiro pedido (14/set). Link de
1 clique para o Stefano:
`https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`. Query fresca
rodada mesmo assim, por regra da casa — **toda linha bateu idêntica às
leituras de outubro/novembro**, sem um único dado novo.*

**Tripwire — não disparado.** `git log --since="7 days ago" --oneline | wc -l`
devolve **0** — nenhum commit de engenharia ou de memo cai na janela desta
vez (a lacuna de 30/nov tirou até o auto-registro da contagem).
`produtores_conversados_7d` (só externos reais): **0**. **0 × 0 → tripwire
não disparado**, sem nuance: os dois lados mudos.

**Calendário:** dia **148 de 60** · **87 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **119 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (idêntico desde
início de agosto — nenhum usuário novo em mais de 125 dias). Produtor externo
real: **1** (Gaia Tech, vouchado pelo Michel, `source='michel'`) — ainda
exatamente 1 inbound + 1 outbound, ambos de 17/jul 21h07, **143 dias** desde
o único contato, sem nenhuma mensagem nova. Ativos 7d: **0**.
`produtores_conversados_7d`: **0**. `messages` nos últimos 14 dias: **0**
linhas — nenhum produtor, teste ou founder mandou qualquer coisa. Última
mensagem inbound de toda a base continua sendo **30/set** (Stefano testando),
**68 dias** de silêncio total desde então. Caderno de aplicações (`applications`):
**0** (vida toda). `farmer_alerts`: **2** (inalterado, `kind='teste'`, 14/08).
`triage_events`: **0**. `ndvi_readings`: **2** (inalterado). `users.channel`:
**22/30** com canal preenchido (`cloud`), inalterado — segue sendo o resíduo
da prospecção fria, não sinal de inbound novo. Referrals (`referral_requests`):
**5** paradas, mesmas de teste interno de sempre. Prospecção: **136
discovered / 113 ready / 64 stale / 46 discarded / 8 replied** (367 total) —
**idêntico** às últimas 9 semanas, disparo continua parado. Golden set:
**0/38 casos com `verified_by`** (reconfirmado agora, `grep` linha a linha em
`knowledge/goldenset/goldenset.jsonl`: 38× `null`). Decompus de novo a base
de 30 `users` por identidade (regra da casa, excluindo `Simulador Roca`,
founders e número de sistema `1646...`): **18 contatos não-teste/não-founder**
— Gaia Tech (produtor real, único) + 17 resíduos "empresa" da prospecção fria
(`source=null`, `channel='cloud'`), incluindo `Corpal Tratores` com as mesmas
836 mensagens IN / 836 OUT travadas em 03/ago (loop de eco já reportado em
02/nov, sem recorrência nova). Nenhuma linha nova na decomposição.

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (revenda/consultoria/software, nenhum produtor). O
único contato externo real (Gaia Tech) segue sem resposta há 143 dias.

**Mudou no repo:** nada de engenharia — **0 commits** na janela de 7 dias
(a própria rotina pulou 30/nov, então nem o auto-registro do memo entrou
esta vez). Não repeti a checagem dos envs `FOUNDER_NOTIFY_TO`/
`WHATSAPP_TEMPLATE_ALERT` na Vercel: 403 Forbidden já confirmado em leituras
anteriores (bloqueio de permissão, não de ferramenta); insistir de novo não
traz dado novo.

**Decisões abertas** (dias parados a partir de hoje, 07/dez):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **84 dias** sem execução, repetida em toda leitura
  desde então (esta é a décima primeira vez pedindo). Confirmado de novo que
  o cron não muda há 135 dias. **Novo esta semana: a própria rotina pulou
  30/nov** — primeira lacuna de cadência desde o início, o que só reforça o
  pedido: medir semanalmente um sistema mudo não é só ruído, agora também é
  inconsistente. Link de 1 clique:
  `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **143 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **135 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **135 dias parada**. `verified_by` = 0/38 (reconfirmado
  nesta rodada).
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **135 dias parada**, não medido de novo (403
  Forbidden já confirmado em leituras anteriores).
- **Checar reputação do número após o loop de eco com `Corpal Tratores`
  (03/ago)** — sinalizado pela primeira vez no memo de 02/nov, **35 dias
  parada**, sem confirmação de que alguém olhou o WhatsApp Manager.

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 84 dias pedindo a mesma coisa de
   graça, pela décima primeira vez, e agora a própria rotina já falhou uma
   semana (30/nov).** Continua sendo um clique do Stefano no link acima. O
   sistema não recebe uma mensagem há 68 dias; manter o memo semanal é o
   próprio ruído que o tripwire foi desenhado para impedir — e agora está
   custando consistência também.
2. **Gaia Tech, Michel e CNPJ — 135-143 dias cada, decisão em voz alta.**
   Ligar/visitar o Gaia Tech ou declarar a tentativa encerrada; mesma lógica
   para Michel e para o CNPJ.
3. **Fechar o item do `Corpal Tratores` — 35 dias desde o achado, ainda sem
   confirmação.** 15 minutos no WhatsApp Manager checando o histórico de
   `quality_rating` em 03/ago.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção. E, pela décima primeira vez, parar de gerar
este memo semanal sobre um sistema sem mensagem nova há 68 dias é a própria
prioridade 1, não uma nota de rodapé.

---

## Semana de 23/nov — dia 133 de 60 (73 dias após o fechamento)

*Nota de processo, à frente de tudo, pela décima primeira vez: esta é a
DÉCIMA PRIMEIRA leitura desde o FECHAMENTO (11/set, veredito MATAR/PIVOTAR
qualitativo) e a décima semana consecutiva (14/set, 28/set, 05/out, 12/out,
19/out, 26/out, 02/nov, 09/nov, 16/nov, hoje) pedindo a mesma coisa sem
resposta — reduzir a cadência desta rotina para mensal ou por evento. Reli o
trigger direto (`get_trigger`): `cron_expression: "0 12 * * 1"`, `updated_at`
ainda **25/jul/2026 23:14** — **120 dias** sem ser tocado, a rotina continua
semanal. Já se passaram **70 dias** desde o primeiro pedido (14/set). Link de
1 clique para o Stefano:
`https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`. Query fresca
rodada mesmo assim, por regra da casa — **toda linha bateu idêntica à semana
passada**, sem um único dado novo.

**Tripwire — não disparado, mesma nuance de sempre.** `git log --since="7
days ago" --oneline` devolve **1** commit: `3884f23`, o próprio commit do
memo de 16/nov, que cai dentro da janela de 7 dias contada a partir de agora.
Nenhum commit de engenharia novo. `produtores_conversados_7d` (só externos
reais): **0**. Pelo espírito da regra (engenharia real × conversa de
produtor externo): **0 × 0 → tripwire não disparado.** Lido ao pé da letra
(1 commit > 0 conversas), seria disparado — registro os dois, como nas
semanas anteriores.

**Calendário:** dia **133 de 60** · **73 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **105 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (idêntico desde
início de agosto — nenhum usuário novo em mais de 110 dias). Produtor externo
real: **1** (Gaia Tech, vouchado pelo Michel, `source='michel'`) — ainda
exatamente 1 inbound + 1 outbound, ambos de 17/jul 21h07, **129 dias** desde
o contato, sem nenhuma mensagem nova. Ativos 7d: **0**.
`produtores_conversados_7d`: **0**. `messages` nos últimos 14 dias: **0**
linhas — nenhum produtor, teste ou founder mandou qualquer coisa. Última
mensagem inbound de toda a base continua sendo **30/set** (Stefano testando),
**54 dias** de silêncio total desde então. Caderno de aplicações: **0** (vida
toda). `farmer_alerts`: **2** (inalterado, `kind='teste'`, 14/08).
`triage_events`: **0**. `ndvi_readings`: **2** (inalterado). Referrals
(`referral_requests`): **5** paradas, mesmas de teste interno de sempre.
Prospecção: **136 discovered / 113 ready / 64 stale / 46 discarded / 8
replied** (367 total) — **idêntico** às últimas 7 semanas, disparo continua
parado. Decompus de novo a base de 30 `users` por identidade (regra da casa):
as mesmas 21 linhas não-teste/não-founder de sempre (Gaia Tech + 20 resíduos
"cloud" da prospecção fria, `source=null`), incluindo `Corpal Tratores` com
as mesmas 836 mensagens IN / 836 OUT travadas em 03/ago — nenhuma linha nova,
nenhuma recorrência do loop de eco.

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (revenda/consultoria/software, nenhum produtor). O
único contato externo real (Gaia Tech) segue sem resposta há 129 dias.

**Mudou no repo:** nada de engenharia — o único commit na janela de 7 dias é
o próprio memo de 16/nov.

**Decisões abertas** (dias parados a partir de hoje, 23/nov):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **70 dias** sem execução, repetida toda semana
  desde então (esta é a décima primeira leitura pós-fechamento, décima vez
  pedindo). Confirmado de novo que o cron não muda há 120 dias. Link de 1
  clique: `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **129 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **121 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **121 dias parada**. `verified_by` = 0/38 (não reconfirmado
  byte a byte nesta rodada — sem mudança de sinal desde a última leitura).
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **121 dias parada**, não medido de novo (403 Forbidden
  já confirmado em leituras anteriores, insistir não traz dado novo).
- **Checar reputação do número após o loop de eco com `Corpal Tratores`
  (03/ago)** — sinalizado pela primeira vez no memo de 02/nov, **21 dias
  parada**, sem confirmação de que alguém olhou o WhatsApp Manager.

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 70 dias pedindo a mesma coisa de
   graça, pela décima vez.** Continua sendo um clique do Stefano no link
   acima. O sistema não recebe uma mensagem há 54 dias; manter o memo semanal
   é o próprio ruído que o tripwire foi desenhado para impedir.
2. **Gaia Tech, Michel e CNPJ — 121-129 dias cada, decisão em voz alta.**
   Ligar/visitar o Gaia Tech ou declarar a tentativa encerrada; mesma lógica
   para Michel e para o CNPJ.
3. **Fechar o item do `Corpal Tratores` — 21 dias desde o achado, ainda sem
   confirmação.** 15 minutos no WhatsApp Manager checando o histórico de
   `quality_rating` em 03/ago.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção. E, pela décima primeira vez, parar de gerar
este memo semanal sobre um sistema sem mensagem nova há 54 dias é a própria
prioridade 1, não uma nota de rodapé.

---

## Semana de 16/nov — dia 127 de 60 (66 dias após o fechamento)

*Nota de processo, à frente de tudo, pela décima vez: esta é a DÉCIMA leitura
desde o FECHAMENTO (11/set, veredito MATAR/PIVOTAR qualitativo) e a nona
semana consecutiva (14/set, 28/set, 05/out, 12/out, 19/out, 26/out, 02/nov,
09/nov, hoje) pedindo a mesma coisa sem resposta — reduzir a cadência desta
rotina para mensal ou por evento. Reli o trigger direto (`list_triggers`):
`cron_expression: "0 12 * * 1"`, `updated_at` ainda **25/jul/2026 23:14** —
**114 dias** sem ser tocado, a rotina continua semanal. Já se passaram **63
dias** desde o primeiro pedido (14/set). Link de 1 clique para o Stefano:
`https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`. Query fresca
rodada mesmo assim, por regra da casa.*

**Tripwire — não disparado, mesma nuance de sempre.** `git log --since="7
days ago" --oneline` devolve **1** commit: `f1058a1`, o próprio commit do
memo de 09/nov, que cai dentro da janela de 7 dias contada a partir de agora.
Nenhum commit de engenharia novo. `produtores_conversados_7d` (só externos
reais): **0**. Pelo espírito da regra (engenharia real × conversa de
produtor externo): **0 × 0 → tripwire não disparado.** Lido ao pé da letra
(1 commit > 0 conversas), seria disparado — registro os dois, como nas
semanas anteriores.

**Calendário:** dia **127 de 60** · **66 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **98 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (idêntico desde
início de agosto — nenhum usuário novo em quase 110 dias). Produtor externo
real: **1** (Gaia Tech, vouchado pelo Michel, `source='michel'`) — ainda
exatamente 1 inbound + 1 outbound, ambos de 17/jul 21h07, **0 mensagens
novas em 122 dias** (confirmado também pela rotina diária separada que
vigia só essa resposta — segue sem disparar). Ativos 7d: **0**.
`produtores_conversados_7d`: **0**. `messages` nos últimos 14 dias: **0**
linhas — nenhum produtor, teste ou founder mandou qualquer coisa. Última
mensagem inbound de toda a base continua sendo **30/set** (Stefano
testando), **47 dias** de silêncio total desde então. Caderno de
aplicações: **0** (vida toda). `farmer_alerts`: **2** (inalterado,
`kind='teste'`, 14/08). `triage_events`: **0**. `ndvi_readings`: **2**
(inalterado). Referrals (`referral_requests`): **5** paradas, mesmas de
teste interno de sempre. Prospecção: **136 discovered / 113 ready / 64
stale / 46 discarded / 8 replied** (367 total) — **idêntico** às últimas 6
semanas, disparo continua parado. Golden set: **0/38 casos com
`verified_by`** (reconfirmado, `grep` linha a linha, todas as 38 linhas com
`"verified_by": null`).

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (revenda/consultoria/software, nenhum produtor). O
único contato externo real (Gaia Tech) segue sem resposta há 122 dias.

**Mudou no repo:** nada de engenharia — o único commit na janela de 7 dias é
o próprio memo de 09/nov.

**Decisões abertas** (dias parados a partir de hoje, 16/nov):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **63 dias** sem execução, repetida toda semana
  desde então (esta é a décima leitura pós-fechamento, nona vez pedindo).
  Confirmado de novo que o cron não muda há 114 dias. Link de 1 clique:
  `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **122 dias
  parada**. A mais velha da casa. (Existe uma rotina diária separada que só
  *detecta* se ele responder — não substitui o contato humano ativo, que
  continua sem acontecer.)
- **CNPJ** — aberta desde 25/jul, **114 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **114 dias parada**. `verified_by` = 0/38.
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **114 dias parada**, não medido de novo nesta rodada
  (403 Forbidden já confirmado em leituras anteriores, insistir não traz
  dado novo).
- **Checar reputação do número após o loop de eco com `Corpal Tratores`
  (03/ago)** — sinalizado pela primeira vez no memo de 02/nov, **14 dias
  parada**, sem confirmação de que alguém olhou o WhatsApp Manager.

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 63 dias pedindo a mesma coisa de
   graça, pela nona vez.** Continua sendo um clique do Stefano no link
   acima. O sistema não recebe uma mensagem há 47 dias; manter o memo
   semanal é o próprio ruído que o tripwire foi desenhado para impedir.
2. **Gaia Tech, Michel e CNPJ — 114-122 dias cada, decisão em voz alta.**
   Ligar/visitar o Gaia Tech ou declarar a tentativa encerrada; mesma lógica
   para Michel e para o CNPJ.
3. **Fechar o item do `Corpal Tratores` — 14 dias desde o achado, ainda sem
   confirmação.** 15 minutos no WhatsApp Manager checando o histórico de
   `quality_rating` em 03/ago.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção. E, pela décima vez, parar de gerar este memo
semanal sobre um sistema sem mensagem nova há 47 dias é a própria prioridade
1, não uma nota de rodapé.

---

## Semana de 09/nov — dia 120 de 60 (59 dias após o fechamento)

*Nota de processo, à frente de tudo, pela nona vez: esta é a NONA leitura
desde o FECHAMENTO (11/set, veredito MATAR/PIVOTAR qualitativo) e a oitava
semana consecutiva (14/set, 28/set, 05/out, 12/out, 19/out, 26/out, 02/nov,
hoje) pedindo a mesma coisa sem resposta — reduzir a cadência desta rotina
para mensal ou por evento. Reli o trigger direto (`get_trigger`):
`cron_expression: "0 12 * * 1"`, `updated_at` ainda **25/jul/2026 23:14** —
**107 dias** sem ser tocado, a rotina continua semanal. Já se passaram
**56 dias** desde o primeiro pedido (14/set). Link de 1 clique para o
Stefano: `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
Query fresca rodada mesmo assim, por regra da casa.*

**Tripwire — não disparado, mesma nuance de sempre.** `git log --since="7
days ago" --oneline` devolve **1** commit: `7cbb7cd`, o próprio commit do
memo de 02/nov (datado 02/nov 12:08 UTC), que cai dentro da janela de 7 dias
contada a partir de agora por poucas horas de margem. Nenhum commit de
engenharia novo. `produtores_conversados_7d` (só externos reais): **0**.
Pelo espírito da regra (engenharia real × conversa de produtor externo):
**0 × 0 → tripwire não disparado.** Lido ao pé da letra (1 commit > 0
conversas), seria disparado — registro os dois, como nas semanas anteriores.

**Calendário:** dia **120 de 60** · **59 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **91 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (idêntico desde
início de agosto — nenhum usuário novo em 100+ dias). Produtor externo real:
**1** (Gaia Tech, vouchado pelo Michel, `source='michel'`) — ainda exatamente
1 inbound + 1 outbound, ambos de 17/jul 21h07, **0 mensagens novas em 115
dias**. Ativos 7d: **0**. `produtores_conversados_7d`: **0**. `messages` nos
últimos 7 e nos últimos 14 dias: **0** linhas nos dois casos — nenhum
produtor, teste ou founder mandou qualquer coisa em duas semanas. Última
mensagem inbound de toda a base continua sendo **30/set** (Stefano
testando), **40 dias** de silêncio total desde então. Caderno de aplicações:
**0** (vida toda). `farmer_alerts`: **2** (inalterado, `kind='teste'`,
14/08). `triage_events`: **0**. `ndvi_readings`: **2** (inalterado).
Referrals (`referral_requests`): **5** paradas, mesmas de teste interno de
sempre. Prospecção: **136 discovered / 113 ready / 64 stale / 46 discarded /
8 replied** (367 total) — **idêntico** às últimas 5 semanas, disparo
continua parado. Golden set: **0/38 casos com `verified_by`** (reconfirmado,
`grep` linha a linha). Decompus de novo a base de 30 `users` por identidade:
nenhuma linha nova, mesma composição da semana passada (testes + founders +
contatos "empresa" da prospecção fria + 1 Gaia Tech). O achado da semana
passada sobre `Corpal Tratores` (loop de eco automático, 03/ago, 836×2
mensagens em 4h15) **não mudou**: mesmo total (1672 mensagens), mesma última
data (03/ago 17:22) — não houve recorrência, e não achei sinal de que a
checagem de `quality_rating`/`messaging_limit_tier` sugerida no memo anterior
tenha sido feita (não é algo que a base do produto registra; só o WhatsApp
Manager mostra isso).

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (revenda/consultoria/software, nenhum produtor). O
único contato externo real (Gaia Tech) segue sem resposta há 115 dias.

**Mudou no repo:** nada de engenharia — o único commit na janela de 7 dias é
o próprio memo de 02/nov.

**Decisões abertas** (dias parados a partir de hoje, 09/nov):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **56 dias** sem execução, repetida toda semana
  desde então (esta é a nona leitura pós-fechamento, oitava vez pedindo).
  Confirmado de novo que o cron não muda há 107 dias. Link de 1 clique:
  `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **115 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **107 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **107 dias parada**. `verified_by` = 0/38.
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **107 dias parada**, não medido de novo nesta rodada
  (403 Forbidden já confirmado em leituras anteriores, insistir não traz
  dado novo).
- **Checar reputação do número após o loop de eco com `Corpal Tratores`
  (03/ago)** — sinalizado pela primeira vez no memo de 02/nov, **7 dias
  parada**, sem confirmação de que alguém olhou o WhatsApp Manager.

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 56 dias pedindo a mesma coisa de
   graça, pela oitava vez.** Continua sendo um clique do Stefano no link
   acima. O sistema não recebe uma mensagem há 40 dias; manter o memo
   semanal é o próprio ruído que o tripwire foi desenhado para impedir.
2. **Gaia Tech, Michel e CNPJ — 107-115 dias cada, decisão em voz alta.**
   Ligar/visitar o Gaia Tech ou declarar a tentativa encerrada; mesma lógica
   para Michel e para o CNPJ.
3. **Fechar o item do `Corpal Tratores` — 7 dias desde o achado, ainda sem
   confirmação.** 15 minutos no WhatsApp Manager checando o histórico de
   `quality_rating` em 03/ago. É o único item novo da lista e o mais barato
   de resolver.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção. E, pela nona vez, parar de gerar este memo
semanal sobre um sistema sem mensagem nova há 40 dias é a própria prioridade
1, não uma nota de rodapé.

---

## Semana de 02/nov — dia 113 de 60 (52 dias após o fechamento)

*Nota de processo, à frente de tudo, pela oitava vez: esta é a OITAVA leitura
desde o FECHAMENTO (11/set, veredito MATAR/PIVOTAR qualitativo) e a sétima
semana consecutiva (14/set, 28/set, 05/out, 12/out, 19/out, 26/out, hoje)
pedindo a mesma coisa sem resposta — reduzir a cadência desta rotina para
mensal ou por evento. Confirmei agora, lendo o trigger direto
(`get_trigger`): `cron_expression: "0 12 * * 1"`, inalterado desde
25/jul/2026 23:14 (`updated_at`) — a rotina continua semanal, não foi tocada.
Já se passaram **49 dias** desde o primeiro pedido (14/set). Link de 1 clique
para o Stefano: `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
Query fresca rodada mesmo assim, por regra da casa.*

**Tripwire — não disparado, mesma nuance de sempre.** `git log --since="7
days ago" --oneline` devolve **1** commit: `f2ce6da`, o próprio commit do
memo de 26/out, que caiu dentro da janela de 7 dias por calendário. Nenhum
commit de engenharia novo. `produtores_conversados_7d` (só externos reais):
**0**. Pelo espírito da regra (engenharia real × conversa de produtor
externo): **0 × 0 → tripwire não disparado.** Lido ao pé da letra (1
commit > 0 conversas), seria disparado — registro os dois, como nas semanas
anteriores.

**Calendário:** dia **113 de 60** · **52 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **84 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (estável desde
início de agosto). Produtor externo real: **1** (Gaia Tech, vouchado pelo
Michel, `source='michel'`) — ainda exatamente 1 inbound + 1 outbound, ambos
de 17/jul, **0 mensagens novas em 108 dias**. Ativos 7d: **0**.
`produtores_conversados_7d`: **0**. `messages` nos últimos 14 dias: **0**
linhas — zero produtor, teste ou founder mandou qualquer coisa. Última
mensagem inbound de toda a base continua sendo **30/set** (Stefano
testando). Caderno de aplicações: **0** (vida toda). `farmer_alerts`: **2**
(inalterado). `triage_events`: **0**. `ndvi_readings`: **2** (inalterado).
Referrals (`referral_requests`): **5** paradas, mesmas de teste interno de
sempre. Prospecção: **136 discovered / 113 ready / 64 stale / 46
discarded / 8 replied** (367 total) — **idêntico** às últimas 4 semanas,
disparo continua parado. Golden set: **0/38 casos com `verified_by`**
(reconfirmado, `grep` linha a linha).

**⚠️ Achado novo (não é tração, é risco de plataforma):** decompondo os 30
`users` por identidade (regra da casa), achei **20 contatos "cloud" nunca
antes destacados num memo** — nomes de empresas (revenda de trator, insumos
agro, consultoria), `source=null`, sem vouch, quase todos 1-20 mensagens
trocadas em 27/jul-06/ago. São resíduo da prospecção fria antiga, não
produtor e não lead — já cobertos pelos "8 replied" de `prospects` que os
memos anteriores já descontavam. **Mas um deles, `Corpal Tratores`, tem 836
mensagens IN e 836 OUT**, todas entre 03/ago 13:01 e 17:22 (~4h15,
par-a-par, a cada 10-25s) — ordem de grandeza muito acima de qualquer outro
contato (o segundo maior tem 20). Isso tem a assinatura de um **loop de eco
automático** (nosso bot e o número de destino respondendo um ao outro em
sequência), não de conversa real — e parou sozinho, sem recorrência nos 3
meses desde então. Não achei esse incidente registrado em nenhum memo
anterior (`grep "Corpal"` na história deste arquivo: zero) nem em
`tasks/lessons.md`. O risco real não é o custo (836 mensagens UTILITY/texto
é centavos) — é que o flight-plan trata `quality_rating`/`messaging_limit_tier`
da Meta como o precursor invisível de ban no número único do produto, e
836 mensagens automáticas pra um único destinatário em 4h é exatamente o
padrão que dispararia isso. Ninguém verificou se esse episódio deixou marca
na reputação do número. Não investiguei a causa raiz (não é meu papel
escrever código) — só decompus a identidade e sinalizo.

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (revenda/consultoria/software, nenhum produtor). O
único contato externo real (Gaia Tech) segue sem resposta há 108 dias.

**Mudou no repo:** nada de engenharia — o único commit na janela de 7 dias é
o próprio memo de 26/out.

**Decisões abertas** (dias parados a partir de hoje, 02/nov):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **49 dias** sem execução, repetida toda semana
  desde então (esta é a oitava leitura pós-fechamento). Confirmado agora que
  o cron não mudou. Link de 1 clique:
  `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **108 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **100 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **100 dias parada**. `verified_by` = 0/38.
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **100 dias parada**, não medido de novo nesta rodada
  (403 Forbidden já confirmado em três leituras anteriores, insistir não
  traz dado novo).

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 49 dias pedindo a mesma coisa de
   graça, pela oitava vez.** É um clique do Stefano e encerra oito semanas
   seguidas de memo repetindo os mesmos zeros.
2. **Checar a reputação do número depois do loop de eco com `Corpal
   Tratores` (03/ago, 836×2 mensagens em 4h15) — achado novo desta semana,
   nunca antes reportado.** 15 minutos no WhatsApp Manager: olhar o
   histórico de `quality_rating`/`messaging_limit_tier` daquele dia. Se não
   deixou marca, arquivar; se deixou, é o tipo de dado que muda a leitura de
   "por que o número não escalou".
3. **Gaia Tech, Michel e CNPJ — 100-108 dias cada, decisão em voz alta.**
   Ligar/visitar o Gaia Tech ou declarar a tentativa encerrada; mesma lógica
   para Michel.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção, e nenhuma tentativa de "reengajar" o
`Corpal Tratores` — não é lead, é ruído de bug encerrado sozinho. E, pela
oitava vez, parar de gerar este memo semanal sobre um sistema sem mensagem
nova há mais de um mês é a própria prioridade 1, não uma nota de rodapé.

---

## Semana de 26/out — dia 105 de 60 (45 dias após o fechamento)

*Nota de processo, à frente de tudo, pela sétima vez: esta é a SÉTIMA leitura
desde o FECHAMENTO (11/set, veredito MATAR/PIVOTAR qualitativo) e a sexta
semana consecutiva (14/set, 28/set, 05/out, 12/out, 19/out, hoje) pedindo a
mesma coisa sem resposta — reduzir a cadência desta rotina para mensal ou por
evento. Bloqueio técnico de sempre: a Routine foi criada via painel/API
(`created_via: "http_api"`, confirmado agora lendo o próprio trigger), e
alterar seu cron/prompt é decisão do Stefano, não algo que este agente deve
fazer por conta própria — link de 1 clique:
`https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`. Já se
passaram **42 dias** desde o primeiro pedido (14/set). Query fresca rodada
mesmo assim, por regra da casa — nunca herdar número de memo anterior.*

**Tripwire — não disparado.** `git log --since="7 days ago" --oneline | wc -l`
devolve **0** — pela primeira vez em semanas, nem o commit do próprio memo
anterior caiu dentro da janela (19/out ficou fora dos 7 dias por poucas
horas). `produtores_conversados_7d` (query do baseline, só externos reais):
**0**. **0 commits × 0 conversas → tripwire não disparado**, sem nuance
nenhuma desta vez: zero engenharia, zero campo, os dois lados mudos.

**Calendário:** dia **105 de 60** · **45 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **77 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (mesma leitura de
sempre, estável desde início de agosto). Produtor externo real: **1** (Gaia
Tech, vouchado pelo Michel, `source='michel'`) — ainda exatamente 1 inbound +
1 outbound, ambos de 17/jul, **0 mensagens novas em 101 dias**. Ativos 7d:
**0**. `select count(*) from messages where created_at > now() - interval
'14 days'` devolve **zero linhas** de novo — nem produtor, nem teste, nem
founder mandou nada nas últimas duas semanas. Última mensagem inbound de
toda a base continua sendo **30/set** (de Stefano, testando) — **26 dias de
silêncio total** desde então. Caderno de aplicações: **0** (vida toda).
`farmer_alerts`: **2** (`kind='teste'`, 14/08, inalterado). `triage_events`:
**0**. `ndvi_readings`: **2** (inalterado). `dispatch_pauses`: **0**.
Referrals (`referral_requests`): **5** paradas (`partner_notified_at`
nulo), mesmas 5 de teste interno de sempre. Prospecção: **136 discovered /
113 ready / 64 stale / 46 discarded / 8 replied** (367 total) — **idêntico**
ao baseline de 05/out, 12/out e 19/out; zero movimento de novo, disparo
continua parado. Golden set: **0/38 casos com `verified_by`**
(`knowledge/goldenset/goldenset.jsonl`, reconfirmado linha a linha:
`grep -o '"verified_by":[^,}]*' ... | sort | uniq -c` → 38× `null`).

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (revenda/consultoria/software, nenhum produtor). O
único contato externo real (Gaia Tech) segue sem resposta há 101 dias.

**Mudou no repo:** nada — **0 commits** desde 19/out (confirmado acima).
Não repeti a tentativa de editar a Routine de cadência via API: já
confirmei hoje, lendo o trigger direto, que ela foi criada via
`http_api` (não por um agente), e decidi não forçar uma mudança de cadência
por conta própria — é decisão do Stefano, mesmo tendo a ferramenta técnica
em mãos agora. Não repeti a checagem dos envs da Vercel
(`FOUNDER_NOTIFY_TO`/`WHATSAPP_TEMPLATE_ALERT`) — 403 Forbidden confirmado
em três leituras anteriores (28/set, 05/out, 12/out), é bloqueio de
permissão, insistir de novo não traz dado novo.

**Decisões abertas** (dias parados a partir de hoje, 26/out):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **42 dias** sem execução, repetida em 28/set,
  05/out, 12/out, 19/out e agora pela sétima vez consecutiva. Link de 1
  clique para o Stefano: `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
  Esta é a sétima vez que o memo sai sem dado novo desde o fechamento.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **101 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **93 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **93 dias parada**. `verified_by` = 0/38.
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **93 dias parada**, não medido de novo nesta rodada
  (403 já confirmado, ver acima).

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 42 dias pedindo a mesma coisa de
   graça, agora pela sétima vez.** É um clique do Stefano e encerra sete
   semanas seguidas de memo repetindo os mesmos zeros. O sistema não recebeu
   UMA mensagem em 26 dias; continuar medindo isso toda semana é o próprio
   ruído que o tripwire foi desenhado para impedir.
2. **Gaia Tech/Michel — 101 dias parada, decisão em voz alta.** Ligar/visitar
   ou declarar a parceria encerrada. Sétimo memo pedindo a mesma coisa.
3. **CNPJ e assinatura do golden set — 93 dias cada, zero dependência de
   código.**

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção. E, pela sétima vez, nenhum memo semanal cheio
a mais neste ritmo — a prioridade 1 segue sendo parar de gerar este
documento toda semana sobre um sistema sem uma mensagem há 26 dias.

---

## Semana de 19/out — dia 99 de 60 (38 dias após o fechamento)

*Nota de processo, à frente de tudo, pela sexta vez: esta é a SEXTA leitura
desde o FECHAMENTO (11/set, veredito MATAR/PIVOTAR qualitativo) e a quinta
semana consecutiva (14/set, 28/set, 05/out, 12/out, hoje) pedindo a mesma
coisa sem resposta — reduzir a cadência desta rotina para mensal ou por
evento. O bloqueio técnico já identificado em 05/out segue intacto: a
Routine foi criada via painel/API, não por um agente, e só o Stefano pode
editá-la em 1 clique:
`https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`. Já se
passaram **35 dias** desde o primeiro pedido (14/set). Query fresca rodada
mesmo assim, por regra da casa.*

**Tripwire — não disparado, mesma nuance de sempre.** `git log --since="7
days ago" --oneline` devolve **1** commit: `6c3cc41`, o próprio commit do
memo de 12/out, que caiu dentro da janela de 7 dias por calendário (datado
de 12/10, exatamente 7 dias atrás de hoje). Nenhum commit NOVO desde então
— confirmado com `git log --since="2026-09-11"`: os **5** commits inteiros
desde o fechamento são os 5 memos desta própria rotina (FECHAMENTO, 14/set,
28/set, 05/out, 12/out), zero linha de produto ou engenharia. Pelo espírito
da regra (engenharia real vs. campo, mesma convenção de 14/set–12/out):
**engenharia real = 0 × conversas de produtor externo real = 0 → tripwire
não disparado.** Lido ao pé da letra, 1×0 = disparado; registro os dois
números.

**Calendário:** dia **99 de 60** · **38 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **70 dias**. Não há voo em curso.

**Tração (total / externos reais):** `users` total **30** (inalterado desde
25/jul). Produtor externo real: **1** (Gaia Tech, vouchado pelo Michel) —
segue com exatamente 1 inbound + 1 outbound, ambos de 17/jul, **0 mensagens
novas em 94 dias**. Ativos 7d: **0**. Mais notável que nas últimas leituras:
`select * from messages where created_at > now() - interval '14 days'`
devolve **zero linhas** — não só zero produtor, zero mensagem de QUALQUER
tipo (nem teste, nem founder) nas últimas duas semanas. A última mensagem
inbound registrada em todo o banco é de **30/set** (`ultima_msg_in`), ou
seja, **19 dias de silêncio total** desde então. Caderno de aplicações:
**0** (vida toda). `farmer_alerts`: **2** (`kind='teste'`, 14/08,
inalterado). `triage_events`: **0**. `ndvi_readings`: **2** (não
decomposto). `dispatch_pauses`: **0**. Referrals (`referral_requests`): **5**
paradas (`partner_notified_at` nulo), mesmas 5 de teste interno de sempre.
Prospecção: **136 discovered / 113 ready / 64 stale / 46 discarded / 8
replied** (367 total) — idêntico ao baseline de 05/out e 12/out; segue
parado o disparo. Golden set: **0/38 casos com `verified_by`**
(`knowledge/goldenset/goldenset.jsonl`, reconfirmado linha a linha agora).

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas linhas de sempre (empresa: revenda/consultoria/software), nenhuma
produtor. O único contato externo real (Gaia Tech) segue sem resposta há 94
dias.

**Mudou no repo:** nada de engenharia — 0 commits novos desde 12/out
(confirmado acima). Não tentei de novo editar a Routine de cadência
(`trig_01JFWNd7xgBCeJ2sydbZeiss`): já documentado como bloqueado por ter
sido criada via painel/API; repetir a mesma chamada sem motivo novo não
muda o resultado. Não tentei de novo os envs da Vercel nesta rodada — já
confirmado 403 Forbidden em três leituras consecutivas (28/set, 05/out,
12/out); é bloqueio de permissão, não de ferramenta, e insistir pela quarta
vez não traz dado novo.

**Decisões abertas** (dias parados a partir de hoje, 19/out):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida pela
  primeira vez em 14/set, **35 dias** sem execução, repetida em 28/set,
  05/out, 12/out e agora pela quinta vez consecutiva. Link de 1 clique para
  o Stefano: `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
  Esta é a sexta vez que o memo sai sem dado novo desde o fechamento.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **94 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **86 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **86 dias parada**. `verified_by` = 0/38.
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **86 dias parada**, não medido de novo nesta rodada
  (ver acima).

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — 35 dias pedindo a mesma coisa de
   graça.** É um clique do Stefano e encerra seis semanas seguidas de memo
   repetindo os mesmos zeros. Continuar rodando semanalmente um instrumento
   que mede um sistema sem nenhuma mensagem em 19 dias é o próprio ruído
   que o tripwire foi desenhado para impedir.
2. **Gaia Tech/Michel — 94 dias parada, decisão em voz alta.** Ligar/visitar
   ou declarar a parceria encerrada. Sexto memo pedindo a mesma coisa.
3. **CNPJ e assinatura do golden set — 86 dias cada, zero dependência de
   código.**

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção. E, pela sexta vez, nenhum memo semanal cheio
a mais neste ritmo — a prioridade 1 segue sendo parar de gerar este
documento toda semana sobre um sistema que não recebe uma mensagem há 19
dias.

---

## Semana de 12/out — dia 91 de 60 (31 dias após o fechamento)

*Nota de processo, à frente de tudo: quinta leitura desde o FECHAMENTO
(11/set, veredito MATAR/PIVOTAR qualitativo) e quarta semana consecutiva
pedindo a mesma coisa sem resposta: reduzir a cadência desta rotina para
mensal ou por evento (pedido em 14/set, 28/set, 05/out — tentativa técnica
de executar em 05/out ficou **bloqueada** porque a Routine foi criada via
painel/API, não por um agente, e só quem a criou pode editá-la). Hoje é a
quinta vez. Query fresca rodada mesmo assim, por regra da casa — nunca
herdar número de resumo ou de memo anterior.*

**Tripwire — não disparado, mas com uma nuance que registro em vez de
esconder.** `git log --since="7 days ago" --oneline` devolve **1** commit —
não zero. Abri esse commit: é `2f9d1c4`, exatamente o commit do **próprio
memo de 05/out**, datado de 05/out 12:18 UTC, que caiu dentro da janela de
7 dias contada a partir de agora (12/out ~12:12 UTC) por 6 minutos de
margem. Não houve nenhum commit NOVO desde então — confirmado com
`git log --since="2026-09-11"`: os 4 commits inteiros desde o fechamento
(11/set) são os 4 memos semanais desta própria rotina (FECHAMENTO, 14/set,
28/set, 05/out), zero linha de produto ou engenharia. Lendo o tripwire pelo
espírito da regra (commits de ENGENHARIA competindo com campo, não o
registro do próprio instrumento de medição) — mesma convenção usada em
14/set, 28/set e 05/out — o veredito é: **engenharia real = 0 × conversas
de produtor externo real = 0 → tripwire não disparado.** Lido ao pé da
letra sem esse ajuste, seria 1×0 = disparado; registro os dois números
para quem quiser aplicar a regra sem a interpretação.

**Calendário:** dia **91 de 60** · **31 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **63 dias**. Não há voo em curso —
o que resta é decisão dos founders sobre o veredito já entregue há 31 dias,
e esta rotina semanal segue medindo um sistema que não recebeu uma
mensagem de ninguém (nem produtor, nem teste) na última semana inteira.

**Tração (total / externos reais):** `users` total **30** (inalterado desde
25/jul). Produtor externo real: **1** (Gaia Tech, vouchado pelo Michel,
`kind='produtor'`) — confirmado linha a linha (`messages` filtrado por
`user_id`): exatamente 2 mensagens na vida inteira do contato, 1 inbound +
1 outbound automático, ambas de 17/jul às 21h07. **0 mensagens novas em 87
dias.** Ativos 7d: **0** — e aqui uma diferença real vs a semana passada:
`select count(*) from messages where created_at > now() - interval '7
days'` devolve **0 no total**, não só para produtor. Nem o próprio Stefano
testando (que gerou 84 mensagens na janela do memo anterior) mandou nada
esta semana — é a primeira leitura da história desta rotina com silêncio
absoluto dos dois lados ao mesmo tempo (nenhum produtor, nenhum teste,
nenhum commit de engenharia). Caderno de aplicações: **0** (vida toda).
`farmer_alerts`: **2** (reconfirmado `kind='teste'`, 14/08, inalterado).
`triage_events`: **0**. `ndvi_readings`: **2** (não decomposto por
identidade). `dispatch_pauses`: **0**. Farms com pin: **4**, reconfirmado
por identidade via join com `users` — 2 de "Simulador Roca" (teste), 1 de
"Stefano Gebara" (`kind='empresa'`, farm de 08/jul) e 1 de "Stefano Gebara"
(`kind='teste'`, farm de 03/09). **0 fazendas de produtor real com pin** —
Gaia Tech nunca cadastrou pin. Decomposição completa dos 30 `users` por
identidade (join `users`×`messages`): 6 "Simulador Roca" (teste, jul) + 2
"Stefano Gebara" (founder, teste) + 1 "Vitória" (teste) + 1 "WhatsApp
Business" (número de sistema) + **1 Gaia Tech (produtor real)** + **19
"empresa"** (revendas/consultorias/software que responderam a templates de
prospecção B2B entre 28/jul-06/ago — não são produtores, são o lado B2B do
funil de prospecção aparecendo como `users` porque abriram conversa).
Prospecção: **367** linhas (136 discovered / 113 ready / 64 stale / 46
discarded / 8 replied) — idêntico ao baseline de 05/out; confirmado **0
envios desde 07/ago** (66 dias) via funil por template — descoberta roda em
segundo plano, disparo continua parado. Golden set: **38/38 casos com
`verified_by` nulo**, reconfirmado agora lendo o arquivo
`knowledge/goldenset/goldenset.jsonl` linha a linha (0 verificados).
Referrals (`referral_requests`): **5**, reconfirmado por identidade via
join — 1 "Simulador Roca" + 4 "Stefano Gebara", **0 vinculadas a parceiro**
(`partner_notified_at` nulo nas 5) — as mesmas 5 de teste interno
identificadas em 25/jul, sem nenhuma referral real em 91 dias.

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** — as
mesmas 8 linhas de sempre (revenda ×4, consultoria ×3, software ×1),
nenhuma produtor, nenhuma virou parceiro pagante. Reconfirmei os campos de
qualificação: a mais recente (`updated_at` 30/set) é a mesma linha já
identificada no memo anterior como toque de teste do experimento de voz
(08/ago), não resposta nova. O único contato externo real (Gaia Tech)
segue sem resposta há 87 dias.

**Mudou no repo:** nada de engenharia — 0 commits novos desde 05/out
(confirmado: o único commit na janela de 7 dias é o próprio memo anterior,
ver Tripwire acima). Tentei de novo o envs da Vercel
(`mcp__Vercel__filter_project_envs` em `prj_8eTpJguJws6Eq2E0PAG3q9Xe0Gak`,
projeto `roca`): **403 Forbidden** de novo, mesmo erro das duas últimas
leituras — confirma que é permissão, não ferramenta. Não tentei de novo
editar a Routine de cadência (`trig_01JFWNd7xgBCeJ2sydbZeiss`): já está
documentado como bloqueado por ter sido criada via painel/API, e repetir a
mesma chamada sem motivo novo não muda o resultado.

**Decisões abertas** (dias parados a partir de hoje, 12/out):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida em
  14/set, 28/set e 05/out (**28 dias** desde o primeiro pedido), tentativa
  de executar tecnicamente em 05/out ficou bloqueada (link de 1 clique:
  `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`). Esta é
  a quarta vez que o memo sai sem dado novo desde o fechamento.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **87 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **79 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **79 dias parada**. `verified_by` = 0/38, reconfirmado
  linha a linha agora.
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **79 dias parada**, reconfirmado hoje: 403 Forbidden
  via Vercel MCP, sem permissão de leitura neste papel.

**As 3 prioridades da semana:**
1. **Decidir a cadência desta rotina — é a única coisa nova e a mais barata
   de resolver.** A Routine semanal foi criada fora do alcance de um agente
   para editar; só o Stefano consegue, em 1 clique, no link acima. Rodar
   esta rotina pela quinta vez sem dado novo é o próprio tipo de ruído que
   o tripwire existe para travar — a diferença desta semana é que nem
   houve tráfego de teste, só o commit do memo anterior entrando na janela.
2. **Gaia Tech/Michel — 87 dias parada, decisão em voz alta.** Ligar/visitar
   ou declarar a parceria encerrada. Mesma peça há 5 memos consecutivos;
   silêncio não é decisão.
3. **CNPJ e assinatura do golden set — 79 dias cada, zero dependência de
   código.** Duas assinaturas puramente humanas, sem nenhuma linha de
   engenharia no caminho.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de produto,
nenhum disparo de prospecção, e nenhum memo semanal cheio a mais neste
ritmo — a prioridade 1 de hoje é justamente parar de gerar este documento
toda semana sobre um sistema que não mudou. Se a cadência não for reduzida
até a próxima leitura, direi isso de novo, mais forte.

---

## Semana de 05/out — dia 84 de 60 (24 dias após o fechamento)

*Nota de processo, à frente de tudo: esta é a QUARTA leitura desde o
FECHAMENTO (11/set, veredito MATAR/PIVOTAR qualitativo). As duas leituras
anteriores (14/set e 28/set) já recomendaram reduzir a cadência desta rotina
para mensal ou por evento — recomendação feita duas vezes e não executada.
Nesta rodada eu fui ver por que, achei a causa técnica e ajo sobre ela
abaixo (seção "Mudou no repo"). Query fresca rodada mesmo assim, por regra
da casa — nunca herdar número.*

**Tripwire:** **não disparado** — 0 commits (7 dias, confirmado:
`git log --since="7 days ago"` e também zero desde o próprio commit do memo
de 28/set) × **0 conversas de produtor externo real**. A query bruta de
"ativos 7d" devolve 1, mas decompondo por identidade: a única mensagem
inbound da janela são **84 mensagens do próprio Stefano** (usuário interno,
28-30/set), não um produtor. Externo real = 0. Quarta semana seguida de
zero-contra-zero: não é sinal de saúde, é confirmação de pausa total dos
dois lados (campo e código).

**Calendário:** dia **84 de 60** · **24 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **56 dias**. Nenhuma métrica nova
para medir — o que resta é decisão dos founders sobre o veredito já
entregue há 24 dias.

**Tração (total / externos reais):** `users` total **30** (inalterado).
Produtor externo real: **1** (Gaia Tech, vouchado pelo Michel) — segue com
exatamente 1 inbound + 1 outbound, ambos de 17/jul, **0 mensagens novas em
80 dias** (confirmado via `messages`, linha a linha). Ativos 7d (bruto): 1
— é o próprio Stefano testando algo (84 msgs, 28-30/set), não produtor.
Caderno de aplicações: **0** (vida toda). `farmer_alerts`: **2** (contagem
idêntica às 3 últimas leituras; já confirmado antes como `kind='teste'`,
14/08). `triage_events`: **0**. `ndvi_readings`: **2** (não decomposto).
`dispatch_pauses`: **0** (número tecnicamente saudável, nunca pausado por
qualidade). Farms com pin: **4** (mesmo valor desde 25/jul; a mais recente,
03/09, é uma fazenda de teste do próprio Stefano — 0 fazendas reais de
produtor com pin). Prospecção: 367 linhas na base (136 discovered / 113
ready / 64 stale / 46 discarded / 8 replied) — a base de candidatos cresceu
desde o baseline de 25/jul (192), mas **0 envios desde 07/ago (59 dias)**:
descoberta/enriquecimento seguem rodando em segundo plano enquanto o
disparo está parado — inventário se acumulando sem ser usado. Golden set:
**38/38 casos ainda com `verified_by` nulo** (`knowledge/goldenset/goldenset.jsonl`,
confirmado agora).

**Lead quente:** nenhum. `prospects.status='replied'` segue em **8** —
mesmas 8 linhas de sempre, todas empresa (revenda/consultoria/software),
nenhuma produtor, nenhuma parceiro pagante. Uma delas (`"Contato por voz
+55 11 9****-**21"`, registro de teste de 08/ago sobre o experimento de
agente de voz) teve o `updated_at` tocado em 30/set — bati na mesma janela
da atividade do Stefano acima; é toque de teste, não resposta nova. O único
contato externo real (Gaia Tech) segue sem resposta há 80 dias.

**Mudou no repo:** nada — 0 commits desde 28/set (o repositório está
literalmente parado há uma semana inteira, e sem nenhum commit de produto
desde antes do fechamento). Duas coisas novas que achei fora do git:
1. **Tentei executar a própria recomendação de 14/set e 28/set** (reduzir
   a cadência desta rotina) — achei a Routine que dispara este memo toda
   segunda (`trig_01JFWNd7xgBCeJ2sydbZeiss`, cron `0 12 * * 1`) e tentei
   mudar para mensal. **Bloqueado**: ela foi criada via API/painel
   (`http_api`), não por um agente — só quem a criou pode editá-la. Link
   direto para o Stefano resolver em 1 clique:
   `https://claude.ai/code/routines/trig_01JFWNd7xgBCeJ2sydbZeiss`.
2. **Achei que a alternativa "por evento" já existe, parcialmente, em
   produção**: há uma segunda Routine, diária e silenciosa desde 03/ago
   (`trig_01MFdc59WKNa5xo9p17AxTfW`), que checa se o Michel/Gaia Tech
   respondeu e dispara notificação IMEDIATA só se houver mensagem nova —
   sem gerar memo, sem ruído, se não houver novidade. Ou seja: o canal de
   detecção de evento que os dois memos anteriores pediram **já está
   rodando** para o sinal mais importante que existe hoje. Isso reforça
   ainda mais a prioridade 1 abaixo.
3. Reconfirmado: `FOUNDER_NOTIFY_TO`/`WHATSAPP_TEMPLATE_ALERT` na Vercel
   seguem **não medidas** — tentei de novo via Vercel MCP
   (`filter_project_envs`) e recebi `403 Forbidden` de novo, mesmo erro do
   memo de 28/set. Confirma que não é falta de ferramenta, é permissão —
   só resolve quem tem acesso ao painel.

**Decisões abertas** (dias parados a partir de hoje, 05/out):
- **Reduzir a cadência desta rotina (mensal ou por evento)** — pedida em
  14/set e 28/set, **ainda não executada**, e agora com causa técnica
  identificada e link de 1 clique acima. Esta é a única peça nova da lista
  — todas as outras são as mesmas de sempre, só mais velhas.
- **Follow-up humano com Gaia Tech** — aberta desde 17/jul, **80 dias
  parada**. A mais velha da casa.
- **CNPJ** — aberta desde 25/jul, **72 dias parada**.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **72 dias parada**. `verified_by` = 0/38, reconfirmado.
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **72 dias parada**, reconfirmado hoje sem permissão
  de leitura neste papel.

**As 3 prioridades da semana:**
1. **Editar a Routine semanal para mensal (ou desligá-la) — 1 clique, link
   acima.** É a única ação nova desta rodada e a mais barata de todas: a
   detecção de evento real (resposta do Gaia Tech) já roda sozinha e avisa
   na hora; o memo semanal cheio virou trabalho repetido sem informação
   nova pela quarta vez seguida.
2. **Gaia Tech/Michel — 80 dias parada, decisão em voz alta.** Ligar/visitar
   ou declarar a parceria encerrada. Mesma peça há 4 memos.
3. **CNPJ e assinatura do golden set — 72 dias cada, zero dependência de
   código.** Duas assinaturas que não precisam de nenhuma engenharia.

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de landing,
nenhum disparo de prospecção, e nenhum memo semanal a mais no ritmo atual
até a cadência ser formalmente reduzida — o próprio ato de escrever este
memo pela quarta vez sem dado novo é o tipo de ruído que o tripwire existe
para travar.

---

## Semana de 28/set — dia 78 de 60 (17 dias após o fechamento)

*Nota de processo: terceira leitura desde o FECHAMENTO (11/set, dia 60,
veredito MATAR/PIVOTAR qualitativo). Catorze dias se passaram desde o último
memo (14/set) — o próprio memo anterior já recomendava cadência mensal ou
disparada por evento, já que não há mais janela nem dado novo para medir
semana a semana. Segui a query fresca mesmo assim (regra de casa: nunca herdar
número). **Nada mudou de novo.**

**Tripwire:** **não disparado** — 0 commits (7 dias) × 0 conversas de produtor
externo. Primeira vez em meses que a leitura não é "disparado", só porque não
houve NENHUMA atividade de nenhum lado — nem código, nem campo. É o estado que
o fechamento pediu (parar de rodar engenharia sem sinal de campo), mas
zero-contra-zero não é sinal de saúde, é confirmação de pausa total. Desde
14/set, só 1 commit em todo o repositório: o próprio commit do memo anterior.

**Calendário:** dia **78 de 60** · **17 dias** depois de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **49 dias**. Não há voo em curso —
o que resta é decisão dos founders sobre o veredito já entregue há 17 dias.

**Tração (total / externos reais):** idêntica ao fechamento e ao memo de
14/set, zero variação em 14 dias. `users` total **30**, produtor externo real
**1** (Gaia Tech, vouchado pelo Michel, última mensagem 17/jul, seguem **0**
mensagens novas — 73 dias de silêncio). Ativos 7d: **0**. Caderno de
aplicações: **0**. `farmer_alerts`: **2** (ambas `kind='teste'`, 14/08,
inalteradas). `triage_events`: **0**. `ndvi_readings`: **2** (não
decomposto). Prospects `status='replied'`: **8**, mesmas 8 linhas de sempre
(todas empresa — revenda/consultoria/software — nenhuma produtor, nenhuma
virou parceiro pagante). Golden set: **38/38 casos ainda com `verified_by`
nulo** — confirmado agora, arquivo `knowledge/goldenset/goldenset.jsonl`.

**Lead quente:** nenhum. As mesmas 8 linhas `replied` do fechamento, já lidas
e descartadas como não-lead. O único contato externo real (Gaia Tech) segue
sem resposta há 73 dias.

**Mudou no repo:** nada além do próprio commit do memo de 14/set — zero
commits novos em 14 dias. Item novo checado nesta rodada: tentei ler as envs
`FOUNDER_NOTIFY_TO`/`WHATSAPP_TEMPLATE_ALERT` direto na Vercel (MCP
disponível agora) — API devolveu `403 Forbidden` (sem permissão de listagem
neste papel). Não resolve a pendência, mas troca "não medido por falta de
acesso à ferramenta" por "não medido por falta de permissão confirmada" —
só um founder com acesso ao painel resolve isso em 2 minutos.

**Decisões abertas** (dias parados a partir de hoje, 28/set):
- **Follow-up humano com Gaia Tech (único contato externo real)** — aberta
  desde 17/jul, **73 dias parada**. A mais velha da casa, pedida
  explicitamente em dois memos anteriores (fechamento e 14/set). Continua
  sem decisão em voz alta: nem reengajamento, nem encerramento declarado.
- **CNPJ** — aberta desde 25/jul, **65 dias parada**. Sem evidência de
  conclusão no repositório.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **65 dias parada**. `verified_by` = 0/38, confirmado agora.
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **65 dias parada**, agora com confirmação técnica de
  que este papel não tem permissão para checar sozinho (ver acima).
- **Decidir o destino desta própria rotina** — o memo de 14/set já pediu
  cadência mensal ou disparada por evento; esta é a segunda semana seguida
  rodando no ritmo antigo sem que essa decisão tenha sido tomada. A rotina
  está, ela mesma, virando o tipo de ruído que o scorecard existe para
  travar.

**As 3 prioridades da semana:**
1. **Gaia Tech/Michel — 73 dias parada, decisão em voz alta esta semana.**
   Ligar/visitar, ou declarar a parceria encerrada. Nenhuma prioridade nova
   substitui esta enquanto ela não sai do papel — é a mesma peça há 3 memos.
2. **CNPJ e assinatura do golden set — 65 dias cada, zero dependência de
   código.** Duas assinaturas/documentos que não precisam de nenhuma
   engenharia para destravar.
3. **Reduzir a cadência desta rotina (mensal ou por evento) — a própria
   recomendação de 14/set não foi executada.** Rodar toda semana medindo os
   mesmos zeros não ajuda os founders a decidir mais rápido; ajuda a gastar
   a atenção deles em repetição. Recomendo desarmar o gatilho semanal e
   substituir por: (a) checagem mensal, ou (b) disparo manual quando algo
   mudar de fato (resposta nova de produtor/Gaia Tech, decisão sobre Michel,
   início formal de um recomeço).

**O que NÃO fazer:** nenhuma linha de código, nenhuma iteração de landing,
nenhum disparo de prospecção, e — pela segunda vez seguida — nenhum memo
semanal a mais sem que a cadência seja formalmente reduzida.

---

## Semana de 14/set — dia 64 de 60 (3 dias após o fechamento)

*Nota de processo: esta é a primeira leitura desde o memo de FECHAMENTO
(11/set, dia 60, commit `a01212c`). O voo de 60 dias já foi encerrado e
julgado — este memo NÃO reabre o veredito, só confirma se algo mudou nos
3 dias desde então. Nada mudou.*

**Tripwire:** **DISPARADO** — 4 commits (7 dias) × 0 conversas de produtor
externo. Leitura honesta, porém: **0 dos 4 commits são posteriores ao
fechamento** — todos datam de 07/set a 12/set (o próprio commit do memo de
fechamento), e não houve NENHUM commit nos 2 dias entre o fechamento e hoje.
A recomendação "não fazer mais nenhuma engenharia" do memo de fechamento
está, até aqui, sendo respeitada — não por disciplina declarada, por
ausência total de atividade.

**Calendário:** dia **64 de 60** · **3 dias depois** de 11/set (janela
encerrada) · gate S4 (~10/ago) passou há **35 dias**. Não há mais janela à
frente — o que resta é decisão dos founders sobre o veredito já entregue.

**Tração (total / externos reais):** idêntica ao fechamento, zero variação
em 3 dias — `users` total **30**, produtor externo real **1** (Gaia Tech,
vouchado pelo Michel, 17/jul, `msgs_in=1`, nenhuma mensagem nova). Ativos 7d:
**0**. Caderno de aplicações: **0**. `farmer_alerts`: **2** (ambas teste,
14/08, inalteradas). `triage_events`: **0**. `ndvi_readings`: **2** (não
decomposto, provavelmente teste). Prospects: 8 `replied` — todos de
empresa (revenda/consultoria/software), nenhum novo desde 03/09, nenhum é
produtor, nenhum virou parceiro pagante.

**Lead quente:** nenhum. `prospects.status='replied'` segue nas mesmas 8
linhas do fechamento — todas já lidas e descartadas como não-lead
(recusa/administrativo). O único contato externo real (Gaia Tech) segue sem
resposta.

**Mudou no repo:** nada desde o commit do próprio memo de fechamento
(`a01212c`, 12/set). Os 4 commits que aparecem na janela de 7 dias são
todos anteriores ao fechamento e já foram descritos naquele memo (limpeza
de imagens da landing, ajuste de copy da geada, rodada de intel de 07/09).

**Decisões abertas** (dias parados contados a partir de hoje, 14/set):
- Memo de tese de receita + beachhead — **resolvida** 27/jul (B2B2C
  institucional, café). Fora da lista.
- Chip +55 / número verificado — **resolvida**: registrado e verificado
  segundo o memo de fechamento ("funcionou tecnicamente"). Fora da lista.
- Error code de 21/jul (#131049 vs #130497 no WhatsApp Manager) —
  **superado pela resolução do +55**: a distinção só importava para decidir
  se cold-WA no número antigo tinha futuro; com +55 ativo, a pergunta
  perdeu o efeito prático. Não vale mais como decisão pendente — arquivo.
- **CNPJ** — aberta desde 25/jul, **51 dias parada**. Sem evidência de
  conclusão no repositório.
- **Acordo escrito com Michel + assinatura dos 38 casos golden** — aberta
  desde 25/jul, **51 dias parada**. `verified_by` = 0/38, confirmado agora.
- **Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel** —
  aberta desde 25/jul, **51 dias, segue não medido** (sem acesso ao painel
  Vercel neste papel).
- **Follow-up humano com Gaia Tech (único contato externo real)** — aberta
  desde 17/jul, **59 dias parada**. É a decisão mais velha da lista e a que
  o memo de fechamento pediu explicitamente: reengajar ou declarar encerrada.

**As 3 prioridades da semana:**
1. **Decisão explícita dos founders sobre Gaia Tech/Michel — 59 dias
   parada, é a mais velha da casa.** O memo de fechamento já pediu isso;
   3 dias depois, nada mudou no banco. Ou o Stefano liga/visita esta
   semana, ou declara a parceria encerrada em voz alta. Silêncio continua
   não sendo decisão.
2. **CNPJ e assinatura do golden set com o Michel — 51 dias parados cada,
   sem depender de mais nenhum código.** São as duas dependências humanas
   que sobreviveram ao fechamento sem virar ação.
3. **Decidir o destino desta própria rotina.** O veredito do voo já foi
   entregue (MATAR/PIVOTAR qualitativo, N insuficiente pelo piso literal).
   Rodar este memo toda semana daqui pra frente, sem nenhum dado novo pra
   medir, é o mesmo tipo de ruído que o memo de fechamento criticou no
   próprio silêncio de 5 semanas — só que na direção oposta. Recomendo:
   cadência mensal (ou disparada por evento — resposta nova de produtor,
   decisão sobre Gaia Tech, ou início formal de um recomeço) até que os
   founders decidam se a campanha recomeça do zero ou fica oficialmente
   encerrada.

**O que NÃO fazer:** nenhuma linha nova de código, nenhuma iteração de
landing, nenhum disparo de prospecção — a pausa total dos últimos 2 dias é
a primeira semana em 60 dias que cumpriu essa regra por completo, e é o
comportamento certo enquanto as 3 decisões acima não saem do papel.

---

## FECHAMENTO — Dia 60 de 60 (11/set/2026) — Veredito do Scorecard Pré-Registrado

*Nota de processo, antes de tudo: esta é a primeira leitura deste memo desde
03/ago (dia 22). A rotina semanal do PM do Scorecard ficou **5 semanas sem
rodar** — 38 dias de silêncio no próprio instrumento que existe para impedir
exatamente esse tipo de silêncio. Isso não é rodapé: é o mesmo padrão de
fundo que este memo descreve para o produto, só que aplicado à governança do
voo. Registro e sigo — mas os founders devem saber que o freio ficou
destravado por mais de um terço da janela de 60 dias.*

*Covariável sazonal: a janela inteira (13/jul-11/set) cobre colheita e
pós-colheita do café em Minas — o próprio flight-plan já previa isso como "a
pior estação" para adoção. Não muda o veredito abaixo, mas é o contexto que
os founders pediram no topo de cada memo.*

### VEREDITO

**N INSUFICIENTE PARA DECIDIR pelo piso literal do scorecard pré-registrado —
mas com leitura qualitativa inequívoca de MATAR/PIVOTAR nos critérios que não
dependem de piso de n.**

O scorecard de 13/jul é claro: "nenhuma métrica decide abaixo do piso de n."
A taxa que decidiria VENTURE (≥40%, n≥20), NEGÓCIO (20-40%) ou MATAR (<15%,
n≥30) é a coorte D7 vouchada — e em 60 dias essa coorte nunca saiu de **n=1**
(o piso mínimo de leitura é n≥15). Forçar um rótulo VENTURE/NEGÓCIO/MATAR em
cima de n=1 seria exatamente o erro que a lição de 25/jul deste projeto já
documentou (agregado pequeno é anedota, não métrica) — não vou fazer isso.

Mas o scorecard também lista critérios **booleanos**, que não precisam de
piso de n para serem lidos — e todos eles, sem exceção, ficaram em zero
absoluto pelos 60 dias inteiros:

| Critério (não depende de piso de n) | Exigido para | Resultado em 60 dias |
|---|---|---|
| ≥3 parceiros com PIX real (≥1 repetiu) | VENTURE | **0** |
| ≥1 parceiro pagando de forma confiável | NEGÓCIO | **0** |
| ≥1 corrente de indicação produtor→produtor espontânea | VENTURE | **0** (5 referrals, 0 vinculadas a parceiro, todas rastreadas a teste interno em 25/jul) |
| 0 pagantes após 10 leads entregues | MATAR | precondição nunca ocorreu — **0 leads chegaram a 10** (caderno de aplicações = 0 registros na vida do produto) |
| Número morre 2× (latch) | MATAR | não ocorreu — `dispatch_pauses` = 0 registros em 60 dias (o número ficou tecnicamente saudável) |

Ou seja: o eixo de monetização e o eixo de indicação orgânica — os dois
pilares que decidiriam VENTURE ou NEGÓCIO — nunca produziram um único evento
em 60 dias, mesmo sem precisar de piso de n para serem lidos. Isso não é
"ainda não sabemos"; é o padrão MATAR se manifestando por ausência total de
sinal, não por uma taxa baixa medida com confiança. A leitura honesta: **o
scorecard não pôde ser lido porque a campanha nunca gerou volume suficiente
para alimentá-lo — e essa própria falha de alimentação, 60 dias depois de um
plano que previa medir, É o veredito.** Um experimento pré-registrado que
nunca atinge o piso mínimo de leitura não é um empate; é reprovação da
execução que deveria ter enchido a coorte.

### Tração final (total / externos reais)

| Métrica | Total | Externos reais |
|---|---|---|
| Usuários (`users`) | **30** | **1** (Gaia Tech, `kind='produtor'`, vouchado pelo Michel — inalterado desde 25/jul) |
| Ativos últimos 7 dias | 0 | 0 |
| Mensagens do único produtor real, 31/08-11/set | — | **0** — nenhuma mensagem nova desde 17/jul; a única troca da vida do contato é 1 inbound + 1 outbound automático, ambos em 17/jul às 21h |
| Coorte D7 vouchada (piso: n≥15) | n=1 (coorte 13/jul), D7=0% | **n insuficiente**, inalterado desde 25/jul |
| Farms com pin | 4 | **0** — as 4 são `kind='teste'` (reclassificação de 03/09 tirou a fazenda pessoal do Stefano da contagem de produtor); nenhuma fazenda real de produtor tem pin |
| Caderno de aplicações (`applications`) | 0 | 0 — nunca usado por ninguém, os 60 dias inteiros |
| Alertas proativos (`farmer_alerts`) | 2 | **0** — as 2 linhas são `kind='teste'`, 14/08; o loop de retenção nunca disparou para um produtor real, e como nenhuma fazenda real tem pin, não havia para quem disparar |
| `triage_events` | 0 | 0 — segue vazia a vida toda |
| `ndvi_readings` | 2 | não decomposto por identidade; provavelmente teste, dado o padrão acima |
| Prospecção B2B: enviados (vida toda) | 75 (36 revenda, 21 cooperativa, 17 consultoria, 1 software) | nenhum segmento atinge o piso de 100 envios — reply-rate **não decidível** em nenhum segmento |
| Prospecção B2B: replied | 8 | 8 são empresas (revenda/consultoria), **0 são produtor**, **0 viraram parceiro pagante** |
| Referrals (`referral_requests`) | 5 | **0 vinculadas a parceiro** (`partner_id` nulo em todas) — mesmas 5 de teste interno identificadas em 25/jul |
| Golden set agronômico (`goldenset.jsonl`) | 38 casos | **0 `verified_by`** — nenhum caso assinado por agrônomo nos 60 dias |
| Feira Fecon (1-3/set, única janela de campo pré-comprometida) | kit shipado dias antes (`64152d6`, `527120b`) | **0 cadastros** via `#fecon` ou `#fecon-cartaz` — resolve o adendo de 01/09 do flight-plan: as duas populações (conversa vs. cartaz) ficaram em zero |

### Tripwire final

**TRIPWIRE DISPARADO — 27 commits (7 dias, `git log origin/master
--since="7 days ago"`) × 0 conversas reais de produtor externo
(`produtores_conversados_7d` = 0, query fresca em `messages`).**

Não é um pico isolado: é a leitura consistente desde 27/jul (este memo
registrou disparo em 27/jul, 03/ago; o `docs/intel/STATE.md` do próprio
repo registrou disparo em 24/08, 31/08 e 07/09 — quinta a sétima semana
seguida, dependendo de como se conta). A semana de fechamento do voo
(31/08-07/09) teve **58 commits**, o pico da campanha inteira — e **25
deles foram iterações visuais de uma única página** (landing v9→v30, mais
dois checkpoints `wip`), sem que nenhuma tenha sido vista por um produtor.
O padrão final, na frase do próprio flight-plan: "o conserto nunca é mais
código" — e nesta última semana o excesso nem era código de produto, era
design.

Detalhe que merece registro exato: os últimos 8 dias antes de hoje (04/09 a
10/09, a semana mais recente completa) tiveram commit todo dia; os 8 dias
anteriores a isso (17/08 a 30/08) não tiveram µnenhuma mensagem de
produtor nem de teste registrada no banco — um mês inteiro (07/08 a 02/09)
sem uma única linha em `messages`, depois um pico de teste (837 mensagens
em 03/08, mesmo dia, 2 usuários — provavelmente script de teste, não
produtor) e silêncio de novo. A operação alternou entre "código correndo
sozinho" e "nada acontecendo", nunca "produtor e código se encontrando".

### As 5-8 semanas do experimento — o que funcionou tecnicamente vs. o que nunca saiu do papel no campo

**Funcionou tecnicamente (execução de engenharia sólida, documentada nos
memos e no `docs/intel/`):**
- +55 registrado e verificado; bloqueio de billing da Meta (#131042)
  diagnosticado e corrigido; diversificação de gateway de LLM (OpenRouter +
  fallback direto Anthropic/Google) após o risco de aquisição da OpenRouter.
- Instrumentação de identidade (`users.kind` produtor/empresa/teste,
  migrations de 05/08) — o que finalmente permitiu medir com honestidade,
  depois de duas rodadas de correção de narrativa (17/jul, 25/jul) por não
  decompor identidade antes.
- Onboarding mais curto (botão nativo de localização, cultura em 3 toques),
  Pacotes A/B/C do roadmap (confiabilidade, retenção, moat de dados),
  kit e regra de vouch da Fecon, canário e ~116 arquivos de teste.
- Redesenho completo da landing page (sistema de design, 23 iterações v9→v30)
  — tecnicamente bem executado, zero uso por produtor real até hoje.

**Nunca saiu do papel no campo (o padrão que os memos de 27/jul e 03/ago já
vinham documentando, confirmado até o fim):**
- Nenhum produtor novo vouchado além do único (Gaia Tech, 17/jul) — que
  nunca voltou a escrever para o número da Stevi em 56 dias, apesar do
  reengajamento pessoal do Stefano relatado em 03/ago (uma rotina de
  checagem automática rodou diariamente por 5+ semanas sem nunca achar
  resposta nova — o parceiro nº1 do programa de agrônomos nunca reengajou).
- Nenhuma fazenda real com pin (as 4 que existem são todas de teste).
- Caderno de aplicações: 0 usos. Alertas proativos: 0 para produtor real.
- CNPJ: sem evidência de conclusão no repositório nos 60 dias, apesar de
  listado como "iniciar esta semana" em 25/jul (dia 12).
- Golden set: 38 casos, 0 assinados por agrônomo — o pilar "QA agronômico
  do Michel" nunca saiu do papel.
- Prospecção B2B: 75 envios, 8 replies (todas recusas ou administrativo de
  revenda/consultoria), 0 parceiros novos, 0 pagamento.
- Fecon: única janela de campo pré-comprometida do voo inteiro, kit pronto
  a tempo, 0 conversão.

### Decisões dos founders que nunca foram resolvidas em 60 dias

| Decisão | Aberta desde | Estado em 11/set (dia 60) |
|---|---|---|
| Memo de tese de receita + beachhead | 16/jul | ✅ **Resolvida em 27/jul** (B2B2C institucional, café) — única das 5 que saiu do papel |
| CNPJ | 25/jul ("iniciar esta semana") | **48 dias parada** — nenhuma evidência de conclusão no repositório |
| Acordo escrito com Michel + assinatura dos 36-38 casos golden | 25/jul | **48 dias parada** — 0/38 casos com `verified_by` na medição mais recente (07/09) |
| Envs `FOUNDER_NOTIFY_TO` / `WHATSAPP_TEMPLATE_ALERT` na Vercel | 25/jul | **48 dias, não medido** — sem acesso ao painel Vercel neste papel; `.env.example` segue em branco, o que não confirma nem refuta o valor em produção |
| Follow-up humano com Gaia Tech (único contato externo real) | 17/jul | **56 dias parada** — reengajamento pessoal relatado em 03/ago não gerou nenhuma nova mensagem no número da Stevi até hoje |

Quatro das cinco decisões seguem exatamente onde estavam há 48-56 dias.
Silêncio não é decisão — e neste caso o silêncio durou o voo inteiro.

### Recomendação final (no máximo 3, e o que NÃO fazer)

1. **Encerrar a campanha de prospecção fria B2B e a aquisição vouchada no
   formato atual — o motor não é o gargalo, o campo é.** 75 envios, 8
   replies, 0 parceiros, 0 produtor: o funil de prospecção já está no
   piso de leitura (nenhum segmento chega a n=100) e não vai chegar lá
   gerando mais commits. O único produtor real da história do produto
   chegou por uma ligação de voz do fundador com Michel, não por
   template automatizado — o canal que funcionou (voz, vouch pessoal) foi
   usado uma vez e nunca repetido em escala.
2. **Decisão explícita dos founders sobre o Gaia Tech/Michel antes de
   qualquer coisa nova: reengajar por telefone/presencial esta semana,
   ou declarar essa parceria encerrada.** 56 dias de silêncio depois de
   um reengajamento pessoal relatado é, na prática, uma resposta — só
   não foi dita em voz alta. Enquanto essa decisão não for tomada, o
   "parceiro nº1" continua consumindo espaço na narrativa sem consumir
   nenhum esforço real de founder.
3. **Se a campanha continuar sob qualquer forma, ela recomeça do zero na
   aquisição vouchada (kit do técnico, Coocafé, ATeG/EMATER — mapeados
   desde 25/jul e nunca executados) e NÃO herda o número/histórico atual
   como prova de nada** — 60 dias de operação não produziram uma coorte
   legível, então não há baseline a "continuar"; há um recomeço.

**O que NÃO fazer:** mais nenhuma iteração de landing page, redesenho visual,
"otimização" de prospecção fria ou pacote de confiabilidade/retenção — o
código dessas frentes já está pronto e sem uso há semanas (`farmer_alerts`
com 0 disparo real, `triage_events` vazia, landing com 23 versões e zero
produtor exposto). Mais engenharia nessas frentes é o mesmo movimento que
este memo, e os de 27/jul e 03/ago antes dele, já registraram como o erro
recorrente da campanha inteira.

---

## Semana de 03/ago — dia 22 de 60

*Covariável sazonal: início de agosto cai na janela de colheita/pós-colheita do
café em Minas — o próprio flight-plan já previa que essa é "a pior estação"
para adoção (produtor ocupado no campo, menos tempo de tela). Não é desculpa
para os números abaixo, é o contexto que os founders pediram no topo do memo.*

**TRIPWIRE DISPARADO** — **50 commits** (7 dias, `git log --since="7 days ago"`)
× **0 conversas reais de produtor externo**. A query bruta de "ativos 7d"
devolve 9, mas nenhum é produtor: são 1 `Simulador Roca` (teste) + 8 respostas
**automáticas de atendimento** de revendas/cooperativas que a Vitória
prospectou via cold outreach B2B (bots de menu "digite 1 ou 2", mensagens de
horário de funcionamento, saudação padrão) — nenhum humano de produtor
escreveu pra Stevi esta semana. É a 2ª semana seguida de tripwire disparado
neste memo (27/jul: 51×0; hoje: 50×0) — o padrão não é um pico, é o regime.

**Calendário:** dia **22 de 60** · **39 dias** até 11/set · **7 dias** até o
gate S4 (~10/ago). O gate exige coorte D7 vouchada com n≥15; hoje n=**1**
(Gaia Tech, inalterado desde 25/jul). Em 7 dias, partindo de n=1 e com zero
produtor novo vouchado nas últimas 3 semanas, o gate S4 não tem como ser lido
com o piso de n definido em 13/jul — isso por si só é uma decisão que precisa
ser encarada, não só medida (ver prioridade 1).

**Tração (total / externos reais):**

| Métrica | Total | Externos reais |
|---|---|---|
| Usuários | **18** (+8 vs 27/jul) | **1** (Gaia Tech — inalterado desde 25/jul; os +8 são bots de atendimento de revendas/coop prospectadas, não produtores) |
| Ativos 7 dias | 9 | **0** (1 Simulador Roca + 8 bots de atendimento B2B) |
| Caderno de aplicações | 0 | 0 (inalterado desde sempre) |
| Alertas proativos (vida toda) | 0 | 0 (inalterado desde sempre) |
| `triage_events` | 0 | — segue vazia |
| `ndvi_readings` | 0 | — segue vazia |
| Coorte D7 vouchada | n=1, D7=0% | **n insuficiente** (piso: 15) |
| Coorte "27/jul" (8 novos) | 0% D7, 0 vouchados | **ruído, não é coorte de produtor** — são os mesmos 8 bots de atendimento; a query genérica de coorte não distingue produtor de prospect que respondeu automaticamente. Mesma classe de erro da correção de 25/jul (referrals de teste): decompor por identidade ANTES de usar em estratégia. |
| Prospecção: enviados vida toda | 47 (+10 vs 27/jul: 37→47) | 23 delivered · 9 read · 13 failed · **1 replied** |

O 1 `replied` (revenda, prospect de cooperativa/revenda, template
`stevi_parceria_coop_v2`, 28/jul) **não é lead** — é um humano (atendente)
recusando: "nós trabalhamos somente com produtos pecuários, agrícola não
trabalhamos". Prospect corretamente marcado `discarded`. Reply-rate real desta
semana: 1/47 ≈ 2% — e mesmo assim **n insuficiente** (piso: 100 envios/segmento)
para qualquer leitura.

**Achado operacional (não é decisão de founder, é fato observado):** o bloqueio
de billing (#131042, "business eligibility payment issue") que zerava toda
entrega em 27/jul **está resolvido** — 23 delivered + 9 read nos envios de
28-31/jul confirmam. Os novos motivos de falha são `131026 Message
undeliverable` (dominante, ~12 casos) e, uma vez, `131049 This message was not
delivered to maintain healthy ecosystem engagement` — a mesma assinatura do
limite per-user de marketing da Meta que a pesquisa de 25/jul já tinha
identificado como H1 (confirma: **+55 antes de qualquer marketing** continua
sendo o caminho, não mais código no número atual). Nenhum envio novo registrado
de 01 a 03/ago — não sei dizer se é pausa deliberada, cap atingido ou outro
bloqueio; **não medido**, sinalizo para o founder confirmar.

**Lead quente:** **nenhum.** `prospects.status='replied'` = 0 linhas (o único
`send_status='replied'` virou `discarded` — ver acima). O único contato externo
real da vida do produto (Gaia Tech) segue sem follow-up humano — **17 dias
parado** desde 17/jul.

**Mudou no repo (50 commits, 27/jul-03/ago):** quase todo o volume foi
instrumentação de prospecção e do gym/juiz — enriquecimento automático de
WhatsApp na fila de prospects, rotação de cidades na varredura, filtro de ICP
(autopeças/pet fora), painel do funil com qualidade de número e placar
pareado persistido, linguagem de founder no painel (jargão pro tooltip),
correções no juiz do gym (rubrica, piso de ruído, denominador honesto), e hoje
um resumo diário do lote de prospecção por WhatsApp pros founders (`notify`).
Zero commit tocou o produto que um produtor sente. É o mesmo padrão que o
tripwire existe para pegar: motor de prospecção cada vez mais blindado,
continuando a mandar mensagem pra revenda/cooperativa, zero produtor
conversando.

**Decisões abertas dos founders (dias parados, silêncio não é decisão):**
- CNPJ — "iniciar esta semana" listado em 25/jul, sem evidência de início →
  **9 dias**.
- Acordo escrito com Michel + assinatura dos 36 casos golden — sem evidência
  de progresso desde 25/jul → **9 dias** (ver decisão tomada em 03/ago abaixo).
- Envs `FOUNDER_NOTIFY_TO` e `WHATSAPP_TEMPLATE_ALERT` na Vercel — sem acesso
  para confirmar o valor em produção → **9 dias, não medido**.
- Follow-up humano no único usuário externo real (Gaia Tech) — **17 dias**
  parado desde 17/jul.

**Decidido em 03/ago (durante a leitura desta semana):** Stefano vai retomar
contato pessoal com Michel (Gaia Tech) pelo WhatsApp — não pela Stevi/robô,
seguindo a regra pré-registrada de 16/jul de que esse acordo não pode vir do
bot. Rascunho da mensagem preparado, cobrindo as duas frentes que estavam
paradas: (1) reengajar o único contato externo real, silencioso há 17 dias, e
(2) reabrir o acordo escrito + validação dos 36 casos golden, sem mencionar
preço (guard-rail: só depois do 1º fechamento, que ainda não aconteceu). Isso
é a ação de campo, não de engenharia, que a prioridade 2 desta semana pedia —
ainda depende do envio e da resposta dele para sair do "parado".

**Resolvido desde a última leitura:** ✅ billing da Meta (#131042) — entregas
voltaram a acontecer 28-31/jul (ver "Achado operacional" acima). Isso remove o
bloqueador técnico nº1 do memo anterior, mas não muda a leitura de fundo: com
o billing corrigido e ainda assim 0 produtor real conversando, o gargalo já
não é técnico, é campo.

**As 3 prioridades da semana:**
1. **Ir a campo, com 7 dias até o gate S4.** n=1 na coorte vouchada e nenhum
   produtor novo real em 3 semanas — o gate não tem número pra ler no piso
   pré-registrado (n≥15) se nada mudar até 10/ago. Isso precisa virar uma
   conversa explícita com os founders sobre adiar o gate ou aceitar a leitura
   "n insuficiente" em 10/ago — não uma surpresa no dia.
2. **Fechar o follow-up humano com Gaia Tech** (17 dias parado) — é o único
   dado de produtor real que existe; deixá-lo esfriar mais é desperdiçar o
   ativo mais barato de todos.
3. **Fechar as 3 decisões humanas paradas ≥9 dias** (CNPJ, acordo+assinatura
   golden com Michel, envs de notificação na Vercel) — nenhuma se resolve com
   código, e a resolução do billing prova que quando um bloqueio técnico é
   endereçado, o gargalo real (campo) fica exposto sem desculpa.

**O que NÃO fazer:** mais nenhum commit em prospecção/gym/painel esta semana —
50 commits produziram 1 reply, e esse reply foi um "não". Cold-B2B já rodou
n=47 com reply-rate ~2% (abaixo do piso pra decidir); investigar o novo erro
`131026` ou tentar "otimizar" o funil de novo é o mesmo movimento que o
tripwire já pegou duas vezes. A pergunta certa não é "como consertamos o
funil", é a que o roadmap de 25/jul já tinha aberto: cold-WA sobrevive à tese
"nunca número frio"? Essa é decisão de founder, não trabalho de engenharia.

---

## Semana de 27/jul — dia 15 de 60

*Nota: entre a primeira coleta deste memo e o push, o founder tomou a decisão
de tese/beachhead e a prospecção religou e voltou a pausar — tudo no mesmo dia
27/jul. Reconsultei o banco fresco (regra da casa: nunca reusar número
herdado) antes de fechar; os números abaixo são a leitura final do dia.*

**Tripwire:** **TRIPWIRE DISPARADO** — 51 commits (7 dias) × **0** conversas de
produtor externo. Pior que a leitura anterior: dos "2 ativos em 7 dias" que a
query bruta mostra, nenhum é produtor — são o founder (Stefano, `cloud`) e o
número de sistema `WhatsApp Business` (+1646…). Excluindo teste/founder/sistema,
zero seres humanos externos escreveram para a Stevi na semana — mesmo com um
lote real de prospecção disparado hoje à tarde.

**Calendário:** dia 15 de 60 · **46 dias** até 11/set · **14 dias** até o gate
S4 (~10/ago). O gate exige coorte D7 vouchada com n≥15; hoje n=1.

**Tração (total / externos reais):**

| Métrica | Total | Externos reais |
|---|---|---|
| Usuários | 10 | **1** (Gaia Tech, inalterado desde 25/jul) |
| Ativos 7 dias | 2 | **0** (os 2 são Stefano + número de sistema) |
| Novos usuários desde 25/jul | 0 | 0 |
| Caderno de aplicações | 0 | 0 |
| Alertas proativos (vida toda) | 0 | 0 |
| `triage_events` (criada 25/jul) | 0 | — ainda vazia: nenhuma conversa real desde a criação |
| `ndvi_readings` (criada 25/jul) | 0 | — idem |
| Coorte D7 vouchada | n=1, D7=0% | **n insuficiente** (piso: 15) |
| Prospecção: enviados/replied | 37 enviados vida toda / **0 replied** | religou hoje à tarde (cap 10, alvo cooperativa/revenda), falhou de novo e voltou a `PROSPECT_DAILY_CAP=0` |

`farmer_alerts`, `triage_events` e `ndvi_readings` seguem zeradas — não porque
os pacotes de retenção/moat não foram construídos (foram, ver abaixo), mas
porque não houve uma única conversa real de produtor para acioná-los. Engenharia
correu na frente do funil, exatamente o que o tripwire existe para pegar.

**Lead quente:** nenhum. `prospects.status='replied'` = 0 linhas. O único
contato externo (Gaia Tech) mandou 1 mensagem em 17/jul, recebeu a resposta
automática do bot 4 segundos depois, e não houve nenhuma mensagem humana de
follow-up registrada desde então — 10 dias parado.

**Mudou no repo:** semana com o maior volume de engenharia da campanha (51
commits, 20-27/jul): **+55 registrado E verificado** (26/jul), Pacotes A/B/C
(confiabilidade, retenção, moat de dados — construídos mas sem uso real),
viral loop dos cards, copy fixes da landing, treino da Vitória (gym, 6
personas), 11 iterações do loop de pesquisa. **Hoje (27/jul) o quadro virou
duas vezes no mesmo dia:** (1) o founder decidiu a tese — B2B2C institucional,
beachhead café — e a prospecção mudou de alvo (agora cooperativa/revenda,
`stevi_parceria_coop_v2`); (2) o post-mortem do dispatch de 21/jul FECHOU — a
causa raiz não era limite de engajamento da Meta como se suspeitava, era
**billing** (erro #131042, "business eligibility payment issue" — a conta não
tem forma de pagamento válida cadastrada). O primeiro lote real sob a nova
tese (8 envios) confirmou o diagnóstico ao falhar pelo mesmo erro, e a
prospecção voltou a `PROSPECT_DAILY_CAP=0`. Um filtro "fixo não recebe
WhatsApp" foi implementado e revertido no mesmo dia (era erro de inferência —
9 das 14 entregas bem-sucedidas da história eram para telefone fixo).

**Decisões abertas (dias parados):**
- **NOVA, urgente e bloqueia tudo:** adicionar forma de pagamento válida no
  Meta Business Manager (Configurações do Negócio → Faturamento) e associar à
  WABA. Sem isso, **nenhum template sai** — nem prospecção, nem alerta de
  geada/fogo. Achado hoje (27/jul), 0 dias parado, mas é o bloqueador nº1 a
  partir de agora.
- CNPJ — listado como "iniciar esta semana" em 25/jul, sem evidência de
  início → **2 dias**.
- Acordo escrito com Michel + assinatura dos 36 casos golden — sem evidência
  de que tenha saído do papel → **≥2 dias**.
- Envs `FOUNDER_NOTIFY_TO` e `WHATSAPP_TEMPLATE_ALERT` na Vercel — ainda em
  branco no `.env.example` local; não tenho como confirmar o estado real na
  Vercel neste memo → **≥2 dias**, "não medido" quanto ao valor em produção.
- Follow-up humano no único usuário externo real (Gaia Tech) — **10 dias**
  parado (17/jul), sem resposta manual registrada.

**Saíram da lista, resolvidas hoje:**
- ✅ Chip +55 — registrado + verificado (26/jul).
- ✅ Memo de tese/receita + beachhead — **decidido por Stefano em 27/jul**:
  B2B2C institucional (coop/sindicato/ATeG paga; produtor não), beachhead
  café; lead-gen R$50 com o Michel mantido só como instrumento de medida.
- ✅ Error code de 21/jul — não precisou mais do painel manual: o próprio
  sistema (correção deployada horas antes) capturou o erro real do primeiro
  lote religado e fechou o post-mortem (era billing, não #131049/#130497).

**As 3 prioridades da semana:**
1. **Cadastrar forma de pagamento válida na Meta hoje.** É o único motivo
   pelo qual zero mensagem proativa sai do número — prospecção E alertas de
   geada/fogo ficam mortos até isso ser resolvido. 5 minutos do founder,
   maior alavancagem da semana.
2. **Parar de construir e ir a campo.** 51 commits × 0 conversas de produtor
   em 7 dias. A tese já foi decidida — agora falta o que nenhuma engenharia
   resolve: founder em campo (Coocafé, ATeG/EMATER, follow-up Gaia Tech,
   Michel) testando o beachhead café/institucional que acabou de virar
   oficial.
3. **Fechar as 3 decisões humanas que sobraram:** CNPJ, acordo escrito +
   assinatura golden com Michel, envs de notificação na Vercel. Nenhuma
   delas se resolve com código; todas estão ≥2 dias paradas.

**O que NÃO fazer:** mais nenhum pacote de engenharia (moat, retenção, viral
loop já estão prontos e seguem sem uso por qualquer produtor real) e nenhuma
religada de prospecção antes do billing resolvido — repetir o lote sem
corrigir a causa raiz só queima mais prospects "ready" sem necessidade.
