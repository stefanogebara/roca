# Intel — Stevi (repo: roca)

> Atualizado por `/intel`. Config em `intel.config.json`, rubrica em
> `.claude/skills/intel/references/rubric.md`.
> Índice de dedup: `docs/intel/seen.jsonl`. Estado do repo: `docs/intel/STATE.md`.
>
> **Primeira passada (2026-08-24), com o repositório aberto.** O feed do resumo matinal
> veio **vazio** para este projeto, então tudo abaixo saiu de busca própria: cinco scouts,
> ~55 candidatos brutos, seis lidos a fundo por um analista cada.
>
> **Nada virou spike.** Zero PROTOTIPAR, zero IMPLEMENTAR. Isso não é falha da varredura —
> é a `verdict_note` funcionando: este projeto está sob flight plan com tripwire, e item
> que só adiciona capacidade tem teto em DISCUTIR. Restam **18 dias** até 11/set.
>
> **Segunda passada (2026-08-31).** Feed veio vazio de novo (`roca: candidates: []`,
> gerado em 22/08 — mais um sinal de que o feed republicado não está atualizado pra este
> projeto); cinco scouts, oito candidatos lidos a fundo. **De novo zero PROTOTIPAR/IMPLEMENTAR**
> — quatro DISCUTIR, quatro REGISTRAR. O achado mais forte não veio da busca: a **CNA lançou
> nacionalmente um concorrente direto (JoIA)** em 25/08. E o `STATE.md` desta rodada registra
> que os 15 commits da semana inteira nasceram do `/intel` anterior — achado virou PR no
> mesmo dia, inclusive um recurso de 2.552 linhas que ninguém pediu. Restam **11 dias**.
>
> **Fechamento de ciclo (2026-09-01).** Não é varredura nova: zero scout, zero candidato
> novo. O Stefano decidiu os QUATRO itens de 31/08 no mesmo dia e todos viraram código
> mesclado (#13, #14, #15) — foram movidos para o Arquivo com o que aconteceu em cada um.
> Um deles saiu com **correção factual**: o registro de 31/08 dizia que o estudo da FDC
> "nomeia, com dirigente e faturamento", e o PDF mostra que ele anonimiza — a diferença
> mudava o que a Vitória pode dizer, então virou trava no prompt. Restam **10 dias**.
>
> **Quarta passada (2026-09-07) — restam 4 dias.** Feed veio vazio de novo (mesmo JSON
> de 22/08, `roca: candidates: []`); cinco scouts, ~35 candidatos brutos, seis lidos a
> fundo. **Três DISCUTIR, quatro REGISTRAR, dezenove DESCARTAR** — nenhum PROTOTIPAR,
> nenhum IMPLEMENTAR, sexta semana seguida sem spike. O achado mais forte não veio da
> busca: o `STATE.md` desta rodada mede a semana de **58 commits** (a mais commitada da
> campanha) contra **zero mensagens do único produtor da base** — e 25 desses commits são
> vinte e três iterações visuais da mesma landing page (v9→v30). O tripwire dispara pela
> quarta rodada seguida, agora na forma mais literal do "conserto nunca é mais código": o
> excesso não é nem feature, é design. A pergunta da Fecon (aberta 24/08) fechou sozinha —
> a feira aconteceu 1–3/09 e gerou zero cadastros via `#fecon`/`#fecon-cartaz` — e foi
> movida pro Arquivo como resultado, não como decisão.
>
> **Quinta passada (2026-11-30) — 80 dias depois do fechamento do voo.** Primeira rodada
> desde que o voo de 60 dias fechou (11/set, veredito qualitativo MATAR/PIVOTAR). O
> repositório está dormente: 61 dias sem uma mensagem no banco, zero commit de engenharia
> em 12 semanas, só memos semanais do PM do Scorecard registrando o mesmo silêncio — ver
> `docs/intel/STATE.md`. Feed do resumo matinal veio vazio de novo (mesmo JSON de 22/08);
> cinco scouts, ~45 candidatos brutos depois de dedup contra `seen.jsonl` e contra pesquisa
> própria em `.claude/plans/`; 21 lidos a fundo. **Três DISCUTIR, nove REGISTRAR, nove
> DESCARTAR** — zero PROTOTIPAR, zero IMPLEMENTAR, sétima rodada seguida sem spike (a
> `verdict_note` segue travando capacidade pura em DISCUTIR, e com o projeto pausado não
> há produtor pra testar nada mesmo que a trava não existisse). O achado mais urgente não
> é de mercado: a API pública do Gemini (`aistudio.google.com/docs/deprecations`) passou a
> listar `gemini-2.5-flash`/`gemini-2.5-pro` como desligando **01/12/2026 — amanhã** — a
> data que o `known_gaps` registrava como inexistente. Não quebra nada (a Google reroteia
> em silêncio, o canário só checa resposta não-vazia), mas fecha um hiato que sustentava
> uma decisão de setembro. Os cinco itens "Em aberto" das rodadas de agosto/setembro
> envelheceram (>21 dias, a maioria 80-98 dias) sem decisão do Stefano e foram movidos pro
> Arquivo nesta passada — um deles (preço do WhatsApp) se resolveu por fato (entrou em
> vigor em 01/10 como previsto, sem mudança de custo pro alerta). Lead para a próxima
> rodada, não avaliado ainda: a IMBR Agro (dona do NAOKI, descartado nesta rodada) também
> tem um produto chamado **"Beto"** — assistente gratuito de clima/safra via WhatsApp,
> lançado em 2025 — que ocupa o mesmo espaço do `bets[0]` do Stevi; a fonte primária
> bloqueou leitura automatizada (403) nesta rodada, vale tentar de novo.
>
> **Sexta passada (2026-12-07) — 87 dias depois do fechamento do voo.** Zero mudou no
> banco ou no produto desde 30/11 (ver `docs/intel/STATE.md`) — mesmos números, byte a
> byte, sete dias depois. Feed do resumo matinal veio vazio de novo (mesmo JSON de
> 22/08); cinco scouts, ~30 candidatos brutos; quatro lidos a fundo por analista (um
> quinto, SoilGrids, verificado por teste direto, não por analista). **Três DISCUTIR, três
> REGISTRAR, o resto DESCARTAR** — zero PROTOTIPAR, zero IMPLEMENTAR, oitava rodada
> seguida sem spike. O lead de 30/11 (Beto/IMBR Agro) foi lido: a fonte do NAOKI
> continua bloqueada (403, três tentativas, duas coberturas alternativas também
> bloqueadas), mas o site oficial da IMBR Agro abriu e confirma o Beto ativo desde
> jul/2025 — o NAOKI parece ser produto B2B derivado (risco de crédito/seguro), não o
> Beto evoluindo. Achado técnico verificado nesta rodada, não vindo de busca: a API
> dinâmica do SoilGrids (`rest.isric.org/soilgrids/v2.0/properties/query`, a MESMA URL
> que `api/_lib/tools/soil.ts` e o canário usam) segue fora do ar — testei direto, dois
> timeouts (20s e 45s) — quase um mês depois do primeiro sinal (09/11). **O achado mais
> importante da rodada não é de mercado nem de infra: são 11 pull requests semanais de
> `/intel` abertas desde 14/set, nenhuma revisada ou mesclada** — confirmado via
> `gh api .../pulls?state=open`. Esta é a quarta rodada consecutiva a registrar esse
> número crescendo (30 itens em 02/11, 56 em 19/10, 13 PRs em 16/11) sem que nenhuma
> tenha sido revisada desde então.

## Em aberto — precisa de decisão do Stefano

### [DISCUTIR 10/15] A API pública do Gemini agora tem data de desligar o 2.5-flash/pro — e é amanhã
**Data:** 2026-11-30 · **Eixos:** P3 A2 D2 E2 L1
**Fonte primária:** [Gemini API — Deprecations](https://aistudio.google.com/docs/deprecations)

**O que é:** a página oficial de deprecations da API pública do Gemini (AI Studio —
diferente do Vertex) passou a listar `gemini-2.5-flash` e `gemini-2.5-pro` com
**"Shutdown: December 1, 2026"** — amanhã. Antes dizia "no shutdown date announced", que
é a premissa escrita em `api/_lib/env.ts`, `README.md`, `docs/architecture/README.md` e
`intel.config.json`. A partir de amanhã a própria Google substitui a chamada em silêncio:
`gemini-2.5-flash` → `gemini-3.5-flash-lite`, `gemini-2.5-pro` → `gemini-3.8-flash`, pela
tarifa do modelo novo, sem erro e sem aviso.

**Por que toca este projeto:** em 01/09/2026 o projeto decidiu pinar o provider
`google-ai-studio` (`ROCA_TRANSCRIBE_PROVIDER`) especificamente **porque** a API pública
ainda não tinha data de desligamento (só o Vertex, 16/10) — ver Arquivo, entrada de
01/09. Esse hiato fecha agora. O pin de provider é uma camada ortogonal ao roteamento de
modelo que a Google faz dentro do próprio endpoint — não previne nem detecta a troca. O
canário (`api/_lib/canary.ts`, `modelChecks()`) só confirma que a resposta não é vazia,
não qual modelo respondeu — vai continuar verde depois da troca, sem alarme falso e sem
alarme verdadeiro. Ninguém mediu a qualidade de transcrição de voz PT-BR no modelo novo
(mesma lacuna que a decisão de 01/09 já deixou aberta para o `gemini-2.5-flash-lite`,
nunca testado).

**Por que isso não vira PROTOTIPAR:** não há produtor ativo rodando (zero mensagem desde
30/09, projeto pausado desde 11/09) para sentir se a transcrição piorar — a `verdict_note`
trava capacidade pura de infraestrutura em DISCUTIR quando não há CONVERSAR ou ALERTAR
real em jogo.

**A pergunta:** quer só que eu atualize os 4 comentários agora desatualizados (`env.ts`,
`README.md`, `docs/architecture/README.md`, `intel.config.json`) deixando a troca correr
no automático da Google, ou vale um spike de ~2h comparando a transcrição do fixture de
áudio existente no modelo novo antes disso — mesmo sem ninguém pra notar se piorar?

**Atualização de 07/12:** a página oficial agora rotula 01/12 como "earliest possible
date" (não confirma categoricamente que já aconteceu), mas dois threads do fórum oficial
do Google AI (174 e 320+ respostas) relatam que `gemini-2.5-pro` e `gemini-2.5-flash` já
desapareceram do seletor do AI Studio — indício de transição silenciosa em curso, não
confirmação. Achado novo e separado: a página de pricing do AI Studio mostra que os
modelos-destino do reroteamento (`gemini-3.8-flash`, `gemini-3.6-flash`) **dobram de
preço em 01/01/2027**. Isso não muda a pergunta acima nem o veredito — só soma pressão de
custo futura ao mesmo hiato, caso a troca realmente já tenha começado.

---

### [DISCUTIR 10/15] Um paper bengali resolve exatamente o modo de falha silenciosa que `reason.ts` tem hoje
**Data:** 2026-11-30 · **Eixos:** P2 A2 D2 E2 L2
**Fonte primária:** [KrishokTech — arXiv](https://arxiv.org/abs/2610.32817)

**O que é:** sistema de aconselhamento agrícola em bengali que impõe uma fronteira de
autorização **antes** da geração — regras bloqueiam pedido de alto risco (REFER), pedem a
cultura quando a intenção está subespecificada (ASK), e **pausam quando texto e imagem
indicam culturas diferentes (CONFIRM)** — só então a recuperação é vinculada a uma única
cultura confirmada. Depois da geração, um verificador remove afirmações de dose que a
evidência não sustenta. Números: violação de recuperação cross-cultura caiu de 36,5% para
0%; detecção de conflito texto-imagem acertou 453/454 (99,8% recall); o verificador de
dose pegou 114/118 erros inseridos (96,6% recall). Sem código/sistema publicamente
confirmado.

**Por que toca este projeto:** `api/_lib/reason.ts:356` hoje deixa a cultura vista pela
VISÃO vencer em silêncio sobre a cultura que o produtor já informou — comentário no
próprio código: *"Vision's crop wins when it saw one"*. O KrishokTech resolve exatamente
esse caso com um passo CONFIRM explícito em vez de override silencioso. É um modo de
falha real que o Stevi tem hoje, não hipotético — mas a filosofia do verificador de dose
do paper (permitir dose SE evidenciada) contradiz o `settled` "nunca prescrever" da Stevi,
então não é importável 1:1.

**Por que isso não vira PROTOTIPAR:** é adição pura de capacidade de compliance, sem
produtor ativo pra testar — mesma trava da `verdict_note`.

**A pergunta:** vale abrir esse spike (trocar o override silencioso de `reason.ts:356` por
um CONFIRM explícito) quando/se o produto voltar a ter produtor ativo — ou é precisão que
não importa com n=1 e o projeto pausado?

---

### [DISCUTIR 9/15] O estudo que a `audience` do config cita pra "conectividade intermitente" mede a coisa errada
**Data:** 2026-11-30 · **Eixos:** P2 A1 D2 E2 L2
**Fonte primária:** [MobileTime — ConectarAGRO/UFV](https://www.mobiletime.com.br/dow-jones/12/09/2025/69-das-areas-cafe-4g-5g/)

**O que é:** índice de conectividade rural (ConectarAGRO + UFV) cruza polígonos de
lavoura do SICAR com grades de cobertura da Anatel — **cobertura de antena, não uso real
pelo celular do produtor**. Resultado: 69% das áreas de café no Brasil têm sinal 4G/5G,
com variação grande por estado (Paraná 81,8%, Minas Gerais 67,8% — abaixo da média
nacional —, Bahia 40,7%) e por município dentro de MG (Monte Carmelo 81,9%, Serra do
Salitre 23%). **O estudo é de setembro/2025**, recirculado por imprensa em outubro/2026
sem metodologia nova — mesmo padrão do item DigiFarmz/Daz já catalogado nesta série. Não
há recorte específico para o Sul de Minas/Caparaó.

**Por que toca este projeto:** a `audience` do `intel.config.json` descreve o
produtor-alvo como tendo "conectividade intermitente", e um `known_gap` registra que a
Stevi investiu em degradação do lado do SERVIDOR (`api/_lib/alertDelivery.ts`,
`fallbackReply.ts`, `retry.ts`) mas nada do lado do produtor (sem fila de retentativa, sem
detecção de celular sem sinal). Esse dado é evidência de campo — fraca, porque mede sinal
de antena, não intermitência de uso — para calibrar se essa premissa é mesmo o atrito
central ou se o problema real é outro (plano de dados, aparelho, confiança, hábito).

**A pergunta:** antes de investir (ou decidir não investir) em fila de retentativa do
lado do produtor, vale gastar uma conversa real pra saber qual é o atrito de fato —
sinal ausente, ou outra coisa?

---

### [DISCUTIR 10/15] A API do SoilGrids está fora do ar há quase um mês — verificado direto, não por notícia
**Data:** 2026-12-07 · **Eixos:** P3 A1 D2 E2 L2
**Fonte primária:** teste direto contra `rest.isric.org` (não há release ou post oficial
confirmando a causa ou previsão de volta)

**O que é:** chamei a URL exata que `api/_lib/tools/soil.ts:12` e o canário
(`api/_lib/canary.ts:125`) usam —
`https://rest.isric.org/soilgrids/v2.0/properties/query?lon=...&lat=...&property=phh2o&depth=0-5cm&value=mean`
— e recebi timeout em duas tentativas (20s e 45s). A página estática raiz
(`rest.isric.org/`) responde normalmente e não mostra nenhum banner de indisponibilidade;
o FAQ do ISRIC menciona "pausa do serviço REST" sem prazo. A rodada de 09/11 já tinha
sinalizado isso por leitura de notícia; esta rodada confirma por teste direto contra o
endpoint real, quase um mês depois, sem sinal de melhora.

**Por que toca este projeto:** SoilGrids é uma das cinco fontes externas que compõem a
"montagem" que é o produto (ver posicionamento no flight plan) — dado de solo real
entrando no prompt em vez de o LLM alucinar. É também um dos sete probes do canário; se
o canário roda de verdade, está reportando esse check como falho há um mês, silenciosamente,
porque não há alerta configurado para probe individual (só agregado) e ninguém está
olhando o canário com o projeto dormente.

**Por que isso não vira PROTOTIPAR:** trocar a fonte de dado de solo é uma decisão de
arquitetura (qual fonte, qual contrato, qual custo), não um spike de 2 semanas, e não há
produtor usando o recurso de solo agora para sentir a falta. Capacidade pura — mesma trava
da `verdict_note`.

**A pergunta:** vale um e-mail pro suporte do ISRIC perguntando prazo de volta (5 minutos,
zero código), ou isso só importa de verdade quando/se o produto reabrir — e até lá o
canário continua reportando vermelho por um canal que ninguém está lendo?

---

### [DISCUTIR 11/15] Pipeline de pós-processamento de voz agrícola bate direto no known_gap de transcrição nunca medida
**Data:** 2026-12-07 · **Eixos:** P2 A2 D2 E3 L2
**Fonte primária:** [arXiv 2609.20504 — FarmerChat voice pipeline](https://arxiv.org/abs/2609.20504)

**O que é:** pipeline modular de **pós-processamento** sobre qualquer ASR pronto (testado
sobre 3 ASRs em nuvem e 1 on-device), usado pelo FarmerChat (Digital Green) em
hindi/telugu/odia: realce de áudio, diarização com seleção de falante-alvo, correção por
léxico agrícola ponderado (18 mil termos, casamento fonético específico de escritas
indicas) e um gate final de confiança. Resultado em ~2.700 clipes revisados por humano:
-16% a -23% de WER nos ASRs em nuvem, -5% no on-device, -32% a -42% em gravações
multi-falante. **Código aberto e verificado** (`github.com/aakashdg/agri-voice-pipeline`,
MIT) com léxico/corretor/métrica reais, não só anúncio.

**Por que toca este projeto:** o `intel.config.json` já documenta que ninguém mediu a
qualidade de transcrição de voz PT-BR de produtor rural em nenhum modelo — nem no atual
(`gemini-2.5-flash` via `api/_lib/transcribe.ts`), nem em alternativas mais baratas. É um
known_gap real, não hipotético. O mecanismo do paper (pós-processamento sem retreinar o
ASR base) é portável em princípio, mas o motor fonético é desenhado para escritas
indicas — não é plug-and-play em português, e não existe corpus de ÁUDIO PT-BR de roça
pra testar (`knowledge/goldenset/goldenset.jsonl` é texto, não voz).

**Por que isso não vira PROTOTIPAR:** o score bruto (11/15) bateria PROTOTIPAR, mas não
há produtor ativo gerando voz nem corpus de áudio pra medir antes/depois — mesma trava
que travou o item do Gemini shutdown. Sem produtor, o spike não teria contra o que medir.

**A pergunta:** quando o produto reabrir com voz real de produtor de novo, vale parar um
ciclo pra montar um golden de ÁUDIO PT-BR de roça (hoje só existe em texto) antes de
decidir se vale portar a ideia pra `api/_lib/transcribe.ts` — ou isso é esforço
prematuro sem volume de voz real que justifique construir um léxico do zero?

---

### [DISCUTIR 8/15] O Beto da IMBR Agro confirmado ativo desde jul/2025 — e agora alimenta um produto B2B de risco de crédito/seguro
**Data:** 2026-12-07 · **Eixos:** P2 A1 D2 E1 L2
**Fonte primária:** [IMBR Agro](https://www.imbragro.com.br) · fonte secundária (bloqueada,
só resumo de busca): [PwC Agtech Innovation News — NAOKI](https://www.pwc.com.br/pt/consultoria/agtech-innovation/agtech-innovation-news/materias/2026/IMBR-Agro-lanca-NAOKI-agente-de-IA-para-analise-de-risco-agricola.html)

**O que é:** o "Beto" (lead da rodada de 30/11) é confirmado, pelo site oficial da IMBR
Agro, como assistente gratuito por WhatsApp desde jul/2025 — sem login, sem app, devolve
janela de plantio (ZARC), chuva acumulada e estimativa de safra em ~1 minuto. A empresa
lançou em jun/2026 o "NAOKI", camada B2B que cruza ERA5/CHIRPS/ZARC/IBGE para risco de
crédito/seguro rural — a fonte que descreve o NAOKI (PwC) bloqueou leitura automatizada em
três tentativas, incluindo duas coberturas alternativas; os números específicos do NAOKI
(25 milhões de hectares avaliados) vêm só de resumo de busca, não de leitura direta. A
própria página da IMBR Agro hoje só expõe o Beto ao produtor — nenhuma página pública para
o NAOKI, o que sugere produto B2B separado, não o Beto "evoluindo".

**Por que toca este projeto:** Beto ocupa exatamente o espaço do `bets[0]` (WhatsApp
grátis, sem app, dado climático/safra pro produtor) — concorrente estabelecido, rodando
há mais de um ano, não notícia de ciclo. E o movimento Beto→NAOKI (grátis no topo,
monetização B2B em crédito/seguro) é o mesmo que a Fase C (gated) do plano PRONAF do
próprio Stevi (`.claude/plans/2026-07-16-pronaf-report/README.md`) cogitava para
cooperativa/banco — um incumbente já está executando esse movimento; o Stevi tinha só um
plano guardado, sem código correspondente.

**Por que isso não vira PROTOTIPAR:** é leitura de mercado/posicionamento, não um
mecanismo replicável em spike de 2 semanas, e o projeto está sem ciclo de build ativo.

**A pergunta:** com o Stevi dormente há 87 dias e o flight plan fechado em MATAR/PIVOTAR
qualitativo, o Beto/NAOKI muda alguma coisa prática na decisão sobre o que vem depois —
ou é só mais um data point pro Arquivo porque a decisão de dormência já está tomada?

---

## Fila de trabalho

_vazio — nada passou de PROTOTIPAR/IMPLEMENTAR nesta rodada. Oitava rodada seguida (24/08,
31/08, 07/09, 30/11, 07/12) sem spike na campanha._

A `verdict_note` deste projeto exige que PROTOTIPAR e IMPLEMENTAR ajudem a **conversar com
produtor** ou a **disparar alerta**. Nesta rodada, o item de maior score bruto (pipeline de
voz agrícola, 11/15) bateria PROTOTIPAR — mas trava em DISCUTIR pela mesma razão de sempre:
sem produtor ativo gerando voz, não há contra o que medir um spike. O voo fechou há 87 dias
com veredito MATAR/PIVOTAR qualitativo, e o repositório está dormente (zero mensagem há 68
dias, zero commit de engenharia há 13 semanas) — não é hora de abrir spike nenhum, é hora de
decisão de founder sobre o que vem depois. E essa decisão, nesta rodada, pesa mais sobre o
próprio processo do que sobre o produto: há 11 PRs de `/intel` abertas sem revisão desde
14/set — o gargalo não é falta de achado, é falta de revisão humana do que já foi achado.

**Adendo de 01/09:** os quatro itens de 31/08 foram decididos pelo Stefano no mesmo dia e
viraram código — três PRs mesclados (#13, #14, #15). Estão no Arquivo, cada um com o que
aconteceu. Isso NÃO contradiz a `verdict_note`: ela trava a PROMOÇÃO automática de item que
só adiciona capacidade; nenhum destes subiu sozinho de DISCUTIR. Quem decidiu foi o
fundador, que é exatamente o que a seção "Em aberto" existe para provocar. O registro fica
aqui porque a alternativa — apagar a pergunta depois de respondida — perderia o rastro de
por que o código existe.

## Radar

- `2026-12-07` **RCT do J-PAL/OCP Kenya testa chatbot WhatsApp para pequenos produtores — desenho de estudo, zero resultado ainda.** J-PAL/UJALA, OCP Nutricrops e a Cereal Growers Association rodam piloto randomizado (fev/2026–jan/2027) com braços "advisory" e "coordination" testando conselho agronômico + coordenação via WhatsApp para agripreneurs quenianos. Página de registro de estudo, sem N, sem resultado preliminar, sem detalhe de arquitetura (LLM puro vs. grounding) — mesmo mecanismo geral do Stevi, mas nada pra comparar ainda. Vale reler quando o piloto terminar (jan/2027). [J-PAL](https://www.povertyactionlab.org/initiative-project/llm-powered-digital-advisory-services-agripreneurs-and-smallholders) · 5/15
- `2026-12-07` **Reforma tributária ameaça o regime das cooperativas — janela de decisão em 15/12.** A OCB se posicionou contra o Decreto 13.194/2026 (bitributação do ato cooperativo, ~29 milhões de cooperados afetados); o prazo para cooperativas optarem pelo regime específico do IBS/CBS foi fixado em 15/12/2026 por decisão judicial. Toca a cooperativa de café como canal B2B de prospecção da Vitória — mas a prospecção fria está parada há meses, então a exposição prática é só de contexto. [CNN Brasil](https://cnnbrasil.com.br/agro/reforma-tributaria-pode-inviabilizar-modelo-cooperativista-diz-ocb) · [Legisweb](https://www.legisweb.com.br/noticia/?id=35069) · 6/15
- `2026-12-07` **Relato técnico do AIEP (Quênia/Bihar) nomeia ASR/tradução em idioma de baixo recurso como gap aberto em assessoria agrícola por IA — mesmo gap que a Stevi já documenta para PT-BR.** 5 pilotos (WhatsApp, IVR, app), 800+ produtores, NPS~60, mas os autores citam cobertura de ASR e latência como os problemas não resolvidos — eco direto do known_gap de transcrição PT-BR nunca medida (ver item DISCUTIR do pipeline de voz acima). [arXiv](https://arxiv.org/abs/2601.11537) · 6/15
- `2026-12-07` **Dois papers de timing de intervenção proativa (PRISM v2, "sem LLM" v2) relêem a pergunta já arquivada sobre horário único de alerta — sem produtor pra aplicar nenhum dos dois.** PRISM troca horário fixo por limiar calibrado de aceitação do usuário (-22,78% falso alarme, +20,14% F1 no ProactiveBench); o segundo paper mostra que um controlador leve sem LLM decide timing tão bem quanto um LLM, mais rápido. Ambos são v2 de set/out 2026, mesma técnica geral já adjacente ao item arquivado "horário único às 08h" — sem produtor ativo e com `farmer_alerts` parado em 2 linhas desde agosto, não há onde aplicar nenhum dos dois agora. [PRISM](https://arxiv.org/abs/2602.01532) · [sem LLM](https://arxiv.org/abs/2605.30152) · 7/15
- `2026-11-30` **AlphaEarth bate NDVI dentro da região, mas perde força entre continentes — reforço por analogia da mesma aposta já feita em texto.** Embeddings de satélite do Google DeepMind vencem features NDVI/harmônicas dentro do domínio de treino (macro F1 0,82 vs 0,37-0,45), mas retêm só 16-28% da acurácia em transferência cross-continental contra 60-93% retidos pelo NDVI determinístico. O Stevi não tenta classificar cultura por satélite (cultura é texto autodeclarado em `crops.ts`), mas o padrão — feature determinística generaliza melhor fora do domínio — é o mesmo já decidido pro grounding de texto em 24/08. [arXiv](https://arxiv.org/abs/2610.36857) · 7/15
- `2026-11-30` **LLM genérico erra carbono do solo sem grounding, mesmo com dado medido — confirma a escolha de ancorar em fonte determinística.** Benchmark australiano (308 lotes reais, CSIRO) mostra 7 LLMs de fronteira perdendo pro random forest supervisionado em estimar carbono orgânico do solo, degradando 21-45 pontos ao reexpressar a mesma grandeza em unidade equivalente, e acertando só 59-71% em pares de carbono parecido. O Stevi não mede carbono do solo, mas é evidência de contexto pro porquê de injetar Agrofit/SoilGrids no prompt em vez de confiar no LLM cru. [arXiv](https://arxiv.org/abs/2610.18201) · 7/15
- `2026-11-30` **OCB: 59,7-60,9% das cooperativas brasileiras já usam IA (3ª Pesquisa de Inovação, 1.340 coops).** Dado agregado novo sobre adoção setorial — a parte do artigo sobre CooperRita/iUai é repetição do item já registrado em 31/08. Munição adicional pro bloco "MERCADO" de `api/_lib/prospect/agent.ts`, que já cita o estudo da FDC pra prospecção de cooperativa. [Itatiaia](https://www.itatiaia.com.br/agro/ia-avanca-no-cooperativismo-mineiro-e-impulsiona-inovacao-no-agronegocio/) · 6/15
- `2026-11-30` **OpenRouter admite que 8 provedores upstream violaram política de dados — segundo provedores usados pela Stevi não estão entre eles.** MiniMax, DeepSeek (via Prime Intellect), Together e outros perderam elegibilidade de Zero Data Retention em 125 endpoints; a OpenRouter desconectou 3 provedores não nomeados. Confirmado em `api/_lib/llm.ts`: a Stevi roteia Claude via slug `anthropic/*` e Gemini via pin `google-ai-studio` — nenhum dos 8 provedores citados toca esse tráfego. Reforça (sem resolver) a pergunta de governança já arquivada sobre prompt logging da própria OpenRouter. [OpenRouter](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) · 6/15
- `2026-11-30` **A aquisição Stripe-OpenRouter fechou em 10/11, sem mudança de produto — fecha o loop da decisão de setembro.** A diversificação em duas camadas (fallback direto + chave reserva, decidida em 01/09) já cobria esse cenário; closing não traz nada que precise de ajuste. [Stripe](https://stripe.com/newsroom/news/openrouter-and-stripe) · [OpenRouter](https://openrouter.ai/blog/announcements/openrouter-is-joining-stripe/) · 5/15
- `2026-11-30` **Gran Mestre (GRAN Soluções Agrícolas, PR/SC) opera há 2 anos um bot de WhatsApp pra cotação de insumo e crédito Bradesco/E-Agro.** Categoria comercial/crédito, não conselho agronômico; produtor de 200+ha de grão, sem overlap de cultura/região com o beachhead café Sul de Minas/Caparaó. Mesmo padrão já visto em Agro Amazônia e Farmtech. [UAI](https://www.uai.com.br/?p=189966) · 5/15
- `2026-11-30` **SeedAI (Petrovina Sementes): consultor de praga via WhatsApp, mas fonte bloqueou leitura automatizada e data não confirmada.** Mecanismo (texto vs. foto), escala e até o ano de publicação ficaram incertos — indício fraco aponta pra notícia de ~mar/2025 recirculando, mesmo padrão do DigiFarmz/Daz já catalogado. Vale tentar de novo com leitura manual se reaparecer. [comprerural](https://comprerural.com/ia-seedai-expert-em-sementes-ajuda-produtor-com-pragas-da-lavoura/) · 5/15
- `2026-11-30` **John Deere lança "JD", mas só lê telemetria da própria máquina conectada — não é conselho agronômico genérico.** Perguntas fora da operação do cliente são explicitamente fora de escopo; América Latina prevista só "até fim de 2026", sem Brasil confirmado. Público (fazenda com Operations Center) estruturalmente diferente do beachhead do Stevi (5-50ha, pouca mecanização). Fonte primária bloqueou leitura automatizada (403). [DTN](https://www.dtnpf.com/agriculture/web/AG/equipment/article/2026/09/01/john-deere-launches-jd-ai-assistant) · 5/15
- `2026-09-07` **DigiFarmz relançou "Daz" — mas é feature dentro de SaaS B2B de soja/trigo, não concorrente direto.** A data original parecia 22/09/2026 (futura); confirmada no HTML: é notícia de **set/2025**, republicada. O Daz é a camada WhatsApp de uma plataforma paga (Cropper/Linkage) de uma agtech de Champaign-IL com operação BR/EUA/Paraguai, focada em manejo fitossanitário de soja/trigo em fazendas comerciais grandes — sem café, sem gratuidade, sem sobreposição de segmento com o beachhead. Valida que "alerta proativo por WhatsApp" é padrão de indústria, não ensina mecanismo novo. [Global Crop Protection](https://globalcropprotection.com/noticias/novas-tecnologias/digifarmz-apresenta-daz-assistente-virtual-que-leva-inteligencia-artificial-ao-dia-a-dia-do-produtor-rural/) · 7/15
- `2026-09-07` **Agro Amazônia triplica conversas com o Meta Business Agent (via Zenvia) em uma semana.** Distribuidora de insumos (subsidiária Sumitomo) roda piloto do agente nativo da Meta no WhatsApp — de 420 para 1.400+ conversas/semana. É SDR de vendas, não conselho agronômico, mas mostra a velocidade com que fornecedores de insumo estão automatizando o mesmo canal — e que a Meta já oferece agente nativo, baixando a barreira para qualquer revenda/cooperativa montar o próprio bot. [RBTV](https://rbtv.com.br/noticia/7058/agroamazonia-triplica-conversas-com-agente-de-ia) · 5/15
- `2026-09-07` **FAIRY: motor agentic orientado a evento para soja full-season, implantado numa fazenda real.** Orquestra maquinário/drone/sensor/clima sob paradigma "tudo é evento", avaliado com 9 controladores sobre 100 safras simuladas (SIGSPATIAL 2026). Não fala de timing de notificação a humano (não duplica o item já aberto sobre horário de alerta) e exige hardware que o Stevi não tem e não vai ter neste voo. [arXiv](https://arxiv.org/abs/2609.00106) · 6/15
- `2026-09-07` **EGT-KG: grafo de conhecimento tipado melhora QA científico em modelo pequeno — mas em domínio distante e sem transferência clara.** +12-15% sobre RAG denso em corpus de 30 papers de materiais de construção (não agronomia), ganho inconsistente entre modelos, sem código liberado. O grounding do Stevi (`api/_lib/tools/agrofit.ts`) não tem o problema que este paper resolve — é lookup determinístico sobre registro estruturado, não retrieval fragmentado. O gap real de cobertura (`reason.ts:253`, só 5 culturas) fecha com curadoria de dados, não arquitetura de retrieval. [arXiv](https://arxiv.org/abs/2609.00479) · 5/15
- `2026-08-31` **CooperRita já tem vendor de IA (Crawly) — e é prospect nomeado do ICP do Stevi.** O iUai, lançado em jan/2026, é chatbot de marca sobre café e queijo regional, não conselho agronômico — mas mostra que uma cooperativa de café do Sul de Minas, dentro do beachhead, já assinou com um fornecedor de IA. Gancho de prospecção, não ameaça de produto. [Itatiaia](https://www.itatiaia.com.br/agro/ia-mineira-cooperativa-lanca-ferramenta-que-entende-de-queijo-e-cafe) · 6/15
- `2026-08-31` **Preço do Claude Sonnet 5 não sobe.** A Anthropic tornou permanente o preço introdutório ($2/$10 por MTok) e cancelou o aumento pra $3/$15 que estava marcado pra 01/09 — custo do modelo de raciocínio da Stevi via OpenRouter fica igual. [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) · 6/15
- `2026-08-31` **AgriRegion confirma a tese, mas o Stevi já resolveu melhor.** Paper de RAG geoespacial (Carolina do Norte, sem código liberado) valida "conselho agrícola precisa ser regional" — mas o vazio sanitário de SP, o bug real da semana, foi fechado com lookup determinístico de município (`vazioRegiao.ts`), não com retrieval. Generalizar pro método do paper seria trocar solução exata por probabilística sem necessidade. [arXiv](https://arxiv.org/abs/2512.10114) · 5/15
- `2026-08-31` **Farmtech contrata crédito agrícola dentro do WhatsApp da revenda.** "Jornada ao Produtor" formaliza CPR-f digital na mesma conversa que já existe entre revenda e produtor; projeção de R$500-700mi na safra 26/27. Categoria diferente (crédito, não conselho), mas valida de leve a aposta de canal. [AgFeed](https://agfeed.com.br/grande-slam-do-agro/andav/farmtech-aposta-no-whatsapp-para-destravar-a-ultima-milha-do-credito-agro/) · 5/15
- `2026-08-24` **RAG denso desaba em fala de produtor — e a Stevi não usa RAG denso.** Recuperação densa cai a R@10 = 0,093 em pergunta coloquial contra 0,970 em pergunta formal (bengali, 1.000 consultas, 2.882 nós de 284 publicações oficiais); BM25 híbrido lidera com 0,539. A Stevi já busca por **chave**: `extractPestTarget` normaliza a fala em `{cultura, praga}` canônico com o tier barato antes da busca, e `lookupPest` casa por token — zero embeddings no repo inteiro. Fica registrado como razão documentada para **não** trocar o grounding por embeddings. E o goldenset já está em linguagem de roça ("manchas alaranjadas na parte de baixo, tipo um pó"), então não há o que reescrever. [arXiv](https://arxiv.org/abs/2608.14886) · 7/15
- `2026-08-24` **RAImundo (Embrapa/MAPA/MDA/AZap.AI) segue sem sinal público desde out/2025.** Versão definitiva prometida para o 2º semestre de 2025 nunca teve lançamento evidenciado, nenhum número além de 2.900 interações em beta, nenhuma página oficial em embrapa.br ou gov.br. **Descartado pelo gate G3** — o repo já registrou a mesma leitura em 25/jul (`.claude/plans/2026-07-25-curadoria-loop/README.md`), com a ação já decidida (monitorar trimestralmente, não tratar como bloqueador de GTM). A varredura de hoje reforça a conclusão sem alterá-la. · 8/15, descartado por dedup

## Arquivo

- `2026-11-30` **[era DISCUTIR 11/15, aberto 07/09] Prompt logging na OpenRouter — envelheceu sem decisão (84 dias).** A pergunta ("as duas contas OpenRouter têm prompt logging desligado?") nunca foi respondida pelo Stefano. Nesta rodada apareceu um achado adjacente mas não-resolutivo: a OpenRouter admitiu incidente de dados em 8 provedores UPSTREAM (ver Radar) — nenhum deles é usado pela Stevi, então não responde a pergunta original sobre a configuração das próprias duas contas. Fica arquivada; reabrir exige checar o dashboard, não mais pesquisa.
- `2026-09-07` **[era DISCUTIR 9/15, aberto 07/09] App do Cacau (UESC) — envelheceu sem decisão (84 dias).** A pergunta sobre se Embrapa/EPAMIG tem movimento equivalente nascendo para café segue sem resposta; nenhum scout desta rodada achou novidade sobre esse projeto específico. Arquivado por idade, não por resolução.
- `2026-09-07` **[era DISCUTIR 8/15, aberto 07/09] Café 360 Premium — envelheceu sem decisão (84 dias).** A pergunta sobre citar ou não o app no README de posicionamento segue sem resposta do Stefano. Arquivado por idade.
- `2026-08-24` **[era DISCUTIR 10/15, aberto 24/08] Horário único de alerta às 08:00 — envelheceu sem decisão (98 dias).** A pergunta sobre horário argumentado por tipo de alerta vs. horário único segue sem resposta — e ficou ainda mais hipotética: com zero mensagem de produtor desde 30/09 e o loop proativo nunca tendo disparado pra produtor real, não há "este produtor" pra aprender horário de ninguém. Arquivado por idade; se o produto retomar, a pergunta original ainda vale.
- `2026-08-24` **[era DISCUTIR 10/15, aberto 24/08] Cobrança de non-template messages no WhatsApp a partir de 01/10 — resolvido por fato, não por decisão.** Confirmado nesta rodada (scouts de plataforma e funding, 30/11): a cobrança entrou em vigor em 01/10/2026 como previsto na doc da Meta. O cálculo original se mantém — o alerta proativo sempre cai em `template`, que já era pago, delta zero; o que encarece é o caminho conversacional, ~R$0,75/produtor/mês, irrelevante como custo. A pergunta real (billing da WABA com pagamento válido, checado semanalmente) não foi respondida, mas com zero mensagem de produtor há 61 dias e o projeto pausado, a exposição prática caiu a zero também. Arquivado como resultado conhecido.
- `2026-09-07` **[era DISCUTIR 10/15] A Fecon aconteceu 1–3/09 — e gerou zero cadastros, apesar do kit pronto.** O kit (`64152d6`) e a regra de vouch (`527120b`, token `#fecon` vs. `#fecon-cartaz`) foram shipados dias antes da feira. Medição de 07/09 no banco: `users.source ilike '%fecon%'` retorna **zero linhas**; só 1 usuário novo entrou no banco desde 31/08 (`kind='empresa'`, não produtor). O repositório não registra se o Stefano foi e não usou o kit, ou não foi — mas o resultado é o mesmo: a única janela de campo dentro do voo de 60 dias não converteu ninguém. Movido pro Arquivo como resultado, não como decisão pendente — a pergunta original ("você vai?") não faz mais sentido perguntar, a janela fechou.
- `2026-09-01` **[era DISCUTIR 10/15] A OpenRouter virou parte da Stripe — decidido: diversificar em duas camadas, sem esperar mudança de termos.** O Stefano mandou ir fundo e liberou trocar modelo. Confirmado com as fontes primárias que a aquisição foi anunciada pelas DUAS partes em 19/08 ("same product, same roadmap", closing pendente) — promessa, não contrato. Entraram: fallback direto por chave (`api/_lib/llmDirect.ts`, Anthropic Messages API e endpoint OpenAI-compat do Google AI Studio) em #13, e chave RESERVA do OpenRouter — conta separada, a do projeto twin-me — como camada 1 em #14, já configurada em produção (`OPENROUTER_FALLBACK_API_KEY`) com redeploy feito. O gateway deixou de ser ponto único. [Stripe](https://stripe.com/newsroom/news/stripe-agrees-to-acquire-openrouter) · [OpenRouter](https://openrouter.ai/blog/announcements/openrouter-is-joining-stripe/)
- `2026-09-01` **[era DISCUTIR 10/15] O Google já tem data pra desligar o Gemini 2.5 — decidido: pinar `google-ai-studio` agora, sem esperar a data oficial.** A checagem nas páginas do Google fechou a dúvida das duas datas: 16/10/2026 está confirmado nos release notes do **Vertex**; a página de model-versions cita 20/10 e o Google não resolveu a contradição (planejamos pelo 16). O que decide é outra coisa: a **API pública segue "no shutdown date announced"**, então o pin desacopla a transcrição do prazo do Vertex inteiro. Implementado em #13 (`ROCA_TRANSCRIBE_PROVIDER`, default `google-ai-studio`, `any` desliga), com o canário pingando o tier de transcrição pelo MESMO pin — senão validaria caminho que o produtor não usa. Modelo mantido: `gemini-2.5-flash-lite` seria mais barato em áudio (US$0,30/M vs 1,00) mas ninguém mediu transcrição PT-BR de voz de roça nele; trocar default sem golden de transcrição fica em aberto. [Vertex release notes](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/release-notes) · [deprecations da API pública](https://ai.google.dev/gemini-api/docs/deprecations)
- `2026-09-01` **[era DISCUTIR 8/15] O JoIA da CNA — decidido: citar a base pública, e ela ancora uma resposta que saía rasa.** A leitura a fundo confirmou o desenho do concorrente (WhatsApp, gratuito, número (61) 99844-8367, lançado 25/08, rollout na Expointer) e, mais útil, o **status legal da base**: os boletins mensais do Campo Futuro (CNA/Senar; café elaborado pelo CIM/UFLA) trazem impresso "Reprodução permitida desde que citada a fonte". Não é território deles — é fonte pública. Implementado em #13: `api/_lib/tools/custos.ts` detecta pergunta de custo (que não é cotação e caía no caminho `general` sem base nenhuma) e injeta estrutura COE/COT, a citação, e a honestidade de que o número público é da propriedade MODAL da região, não da lavoura dele — com o gancho pro caderno, que é o dado que só a Stevi tem. Nenhum número embutido no código: boletim é mensal. Caso novo no goldenset (`custo-producao-cafe`). Confirmado também que o JoIA é **só reativo** — nenhuma fonte menciona alerta proativo, o que mantém a `bets[1]` de pé. [CNA](https://cnabrasil.org.br/noticias/sistema-cna-senar-leva-joia-projeto-comprador-e-produtos-artesanais-a-expointer) · [boletim Ativos Café](https://www.cnabrasil.org.br/storage/arquivos/icones/Ativos-Cafe-Campo-futuro-Agosto-2024-CNA.pdf)
- `2026-09-01` **[era DISCUTIR 8/15] O estudo da FDC — decidido: citar na CONVERSA, não no template. E o registro de 31/08 estava errado num ponto que mudava a ação.** O título daquele item dizia que o estudo "nomeia, com dirigente e faturamento". Abrindo o PDF: ele **anonimiza** — a Tabela 1 traz perfis (fundação, cidade, nº de associados, faturamento 2024) e o cargo do entrevistado, sem nome de cooperativa nem de dirigente. Dá pra inferir que o perfil de Guaxupé com R$10,7 bi é a Cooxupé, mas isso é inferência nossa, não citação; atribuir número do estudo a uma cooperativa nominal seria inventar fonte. Implementado em #13 com essa trava explícita no prompt da Vitória (`prospect/agent.ts`), junto da munição citável (15 dirigentes de MG, 22 barreiras, recomendação de parceria com startups e IA na interação com o cooperado) e da resposta pronta à objeção de propriedade de dados, que o estudo documenta na voz do cooperado ("eu não vou passar não, porque eu não sei para onde que vai isso"): consentimento LGPD + exclusão a pedido, caso técnico devolvido aos agrônomos da cooperativa, sem venda de dados, contrato escala pro Stefano. O template aprovado `stevi_parceria_coop_v1` **não muda** — bloco de texto em template frio morre no porteiro-robô (medição de 05/ago) e corpo aprovado exige re-submissão à Meta; a citação vive onde há humano lendo. [Zenodo (DOI 10.5281/zenodo.17604355)](https://zenodo.org/records/17604355)
- `2026-09-01` **[achado colateral, virou #15] A rede de resgate era silenciosa — e o alerta de crédito não cobria o caso.** Simulando a queda da chave principal contra a API real (não mock), o OpenRouter devolveu `401 "User not found"`, que **não** é `isCreditError`: a reserva seguraria todo o tráfego sem nenhum alerta, só `log.error` na Vercel, enquanto o saldo do outro projeto escoava. Chave revogada é justamente o cenário de aquisição que motivou a reserva existir. #15 faz as duas camadas de resgate avisarem os fundadores (cooldown de 10 min, `fireAndForget`, texto nomeando camada/modelo/motivo). Não é item de intel — é o que a verificação achou, e fica aqui porque nasceu desta rodada.
- `2026-08-31` **[era DISCUTIR 9/15] Em 30/08 o cron tenta o alerta de vazio de MT sozinho — resolvido por código, não por decisão do Stefano.** No mesmo dia em que o item foi aberto (24/08), `def021c` filtrou `listSojaFarmersByUf`/`listFarmsWithCoords` por `kind='produtor'`, e `7e891f5` completou a cobertura de UF. Medição de 31/08 no banco confirma: a única farm com soja em MT é `kind='teste'` e o filtro a exclui — o cron de 30/08 não vai contaminar `farmer_alerts`. Movido pra cá porque a pergunta original (disparar pra teste ou filtrar antes?) já tem resposta no código, não porque o Stefano decidiu.
