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
>
> **Sétima passada (2026-12-14) — 94 dias depois do fechamento do voo.** Zero mudou no
> banco desde 07/12 (ver `docs/intel/STATE.md`) — mesmos números, confirmados de novo
> direto no Supabase. Feed do resumo matinal veio vazio de novo (mesmo JSON de 22/08,
> `roca: candidates: []`); cinco scouts, ~45 candidatos brutos; dez lidos a fundo por
> analista. **Três DISCUTIR (um deles fusão de dois achados), dois REGISTRAR novos, um
> REGISTRAR isolado fundido num item já aberto, o resto DESCARTAR/dedup** — zero
> PROTOTIPAR, zero IMPLEMENTAR, nona rodada seguida sem spike. **O achado mais
> importante da rodada não veio de busca de concorrente nem de paper: a Meta tentou
> banir globalmente "AI Providers" (assistentes de IA de propósito geral) do WhatsApp
> Business API em jan/2026; o Brasil só escapou por intervenção do CADE (Inquérito
> 08700.012397/2025-63), e a Meta trocou o banimento por uma taxa específica pra "AI
> Providers" que o próprio CADE já tratou como possível burla disfarçada** — risco
> estrutural direto sobre a `bets[0]` ("WhatsApp é a única interface viável"), não um
> detalhe de billing, e que nenhum `known_gap`/`settled` do projeto registrava até
> agora (dois achados de analistas diferentes, um pelo ângulo do CADE e outro pelo
> ângulo da tarifa, fundidos num só item por apontarem pro mesmo movimento). Dois
> achados de concorrente/pesquisa também relevantes: Agro Reply (EUA/África do Sul,
> WhatsApp+foto+diagnóstico via revenda, mecanismo quase idêntico ao `pipeline.ts` do
> Stevi) e SycoFarm, um benchmark que mede quantitativamente (701 QA + ~35 mil diálogos,
> 12 LLMs) o risco de o modelo ceder quando o produtor insiste — o cenário exato que
> `compliance.ts` tenta barrar, e que o `goldenset.jsonl` hoje não testa por ser
> estruturalmente single-turn. Um segundo paper (VaniSetu) fundiu-se ao item de voz já
> aberto em 07/12, sem mudar o score. E o achado operacional mais urgente da rodada
> inteira não é de mercado: **há 12 pull requests semanais de `/intel` abertas sem
> revisão desde 14/set (#32, #34–#44) — esta rodada abre a 13ª**, sem que nenhuma das
> anteriores tenha sido revisada ou mesclada.
>
> **Oitava passada (2026-12-21) — 101 dias depois do fechamento do voo.** Zero mudou no
> banco ou no produto desde 14/12 (ver `docs/intel/STATE.md`) — confirmado de novo direto
> no Supabase. Feed do resumo matinal veio vazio de novo (mesmo JSON de 22/08); cinco
> scouts, ~49 candidatos brutos; sete lidos a fundo por analista, dois verificados
> diretamente por esta sessão (não por analista). **Quatro DISCUTIR, quatro REGISTRAR
> (um deles fusão com item já no Radar), o resto DESCARTAR/dedup** — zero PROTOTIPAR,
> zero IMPLEMENTAR, décima rodada seguida sem spike. Dois achados atualizam itens já
> abertos em vez de criar novos: (1) o shutdown do `gemini-2.5-flash`/`-pro` que a rodada
> de 30/11 via chegando "amanhã" **já passou** (01/12/2026) — confirmado agora direto na
> página oficial, com sucessores nomeados (`gemini-3.5-flash-lite`, `gemini-3.8-flash`) e
> reroteamento automático, não quebra dura; (2) a disputa CADE×Meta sobre "AI Providers"
> no WhatsApp, aberta nesta série em 14/12, ganhou o desfecho de dezembro que aquela
> rodada não achou: a Superintendência-Geral do CADE **instaurou processo administrativo
> formal** contra Meta/WhatsApp em 11/12 (publicado no DOU em 14/12), com achado de
> "evidências de abuso de posição dominante" — escalação real de inquérito pra processo,
> Meta tem 30 dias pra se defender antes de ir a tribunal. Nenhum dos dois vira
> PROTOTIPAR pela mesma trava de sempre (capacidade/contingência pura, zero produtor
> ativo pra sentir o efeito). O achado de mercado mais concreto: o **JoIA (CNA/Senar)
> passou de lançamento recente para 100 mil cadastros em 96% dos municípios** — mesmo
> concorrente já arquivado em 01/09, agora em escala nacional contra o 1 produtor
> externo real da Stevi. E o achado operacional continua sendo o mesmo de sempre, só
> maior: **a pilha de PRs de `/intel` sem revisão chega a 14** (cresceu de 13 pra 14
> nesta mesma rodada) — décima quarta semana seguida de acúmulo sem revisão humana.
>
> **Nona passada (2026-12-28) — 108 dias depois do fechamento do voo.** Zero mudou
> no banco ou no produto desde 21/12 (ver `docs/intel/STATE.md`) — confirmado de
> novo direto no Supabase. Feed do resumo matinal veio vazio de novo (mesmo JSON de
> 22/08); cinco scouts, ~40 candidatos brutos; nove lidos a fundo por analista.
> **Dois DISCUTIR novos, quatro REGISTRAR novos, o resto DESCARTAR/dedup** — zero
> PROTOTIPAR, zero IMPLEMENTAR, décima primeira rodada seguida sem spike. O achado
> mais importante da rodada não é de mercado: **a pilha de `/intel` chega a 15 PRs
> abertas sem revisão desde 14/set**, e o memo do PM do Scorecard registra, pela
> décima quarta vez consecutiva (105 dias), o mesmo pedido sem resposta — reduzir a
> própria cadência semanal. Dois achados de housekeeping, não de mercado: um
> candidato de scout trouxe como "novidade" um gap de cobertura de UF no
> `calendar.ts` que já estava fechado desde 24/08/2026 — `intel.config.json`
> mantinha três entradas de `known_gaps` obsoletas havia 4 meses, corrigidas nesta
> rodada; e o `verdict_note` ainda contava os dias até 11/set como se o voo
> estivesse em curso — corrigido pra declarar o fechamento. Os três itens mais
> antigos de "Em aberto" (30/11, agora com 28 dias) envelheceram sem decisão e
> foram pro Arquivo. Dos dois DISCUTIR novos: um é sobre roteamento de LLM por
> confiança (a própria literatura argumenta CONTRA aplicá-lo ao passo que mais
> custaria caro na Stevi — a geração da resposta agronômica é "raciocínio", onde o
> sinal de confiança não funciona); o outro é um scorecard acadêmico pra auditar
> deriva de conselho agronômico de LLM, que ataca direto o known_gap do goldenset
> nunca assinado por agrônomo.

## Em aberto — precisa de decisão do Stefano

### [DISCUTIR 10/15] O scorecard acadêmico que auditaria o goldenset nunca assinado por agrônomo
**Data:** 2026-12-28 · **Eixos:** P2 A2 D2 E2 L2
**Fonte primária:** [AAAI/ACM AIES 2026 — Tracking AI Advisory Drift Before It Reaches the Farms](https://ojs.aaai.org/index.php/AIES/article/view/43268)

**O que é:** paper peer-reviewed (Purdue) que mede "contextual advisory reliability":
analisa 288 respostas de 12 LLMs (3 temperaturas) a 8 perguntas reais de extensionistas
americanos sobre água prejudicando plantas, com um scorecard indutivo que flagra quatro
tipos de falha — claim sem suporte, omissão, enquadramento ingênuo não corrigido, e
solução mal-enquadrada ao contexto local. A página da AAAI bloqueou leitura automatizada
(Anubis anti-bot); o mecanismo e os números acima vieram do abstract completo + metadados
via Semantic Scholar (DOI 10.1609/aies.v9i3.43268), não do corpo inteiro do paper — as
taxas de erro por modelo/região não foram confirmadas.

**Por que toca este projeto:** a Stevi já tem duas defesas pro mesmo risco —
`api/_lib/compliance.ts` (gate regex anti-prescrição na saída) e `api/_lib/gym/goldeneval.ts`
(juiz LLM cross-family contra critérios must/must_not) — mas o próprio `known_gaps` do
config documenta que a verificação agronômica humana nunca aconteceu: os 37-38 casos de
`knowledge/goldenset/goldenset.jsonl` têm `verified_by=null`. O paper oferece uma
taxonomia de falha pronta pra estruturar essa lacuna antes de uma validação humana
existir — mesmo sendo de outro país, outro risco agronômico (qualidade de água, não
praga/dose) e sem artefato de código liberado.

**Por que isso não vira PROTOTIPAR:** é puramente sobre qualidade/verificação, não ajuda
a CONVERSAR COM PRODUTOR nem a DISPARAR ALERTA — a `verdict_note` trava capacidade pura
em DISCUTIR. E mesmo que ajudasse, o projeto está dormente há mais de 100 dias: não há
produtor ativo recebendo conselho agora pra essa auditoria proteger.

**A pergunta:** vale um spike pra retaggear os 38 casos do goldenset com a taxonomia do
paper (claim sem suporte / omissão / enquadramento ingênuo / solução mal-enquadrada) como
camada extra de critério must/must_not — ou isso é polimento de processo de qualidade que
não importa enquanto a Stevi segue com zero produtor ativo?

---

### [DISCUTIR 8/15] Roteamento de LLM por confiança — a própria literatura argumenta contra aplicá-lo na Stevi
**Data:** 2026-12-28 · **Eixos:** P2 A2 D1 E2 L1
**Fontes primárias:** [Who Pays for Efficient Inference? — arXiv 2610.23249](https://arxiv.org/abs/2610.23249) · [Three Types of Cost-Aware LLM Routing — arXiv 2612.07500](https://arxiv.org/abs/2612.07500)

**O que é:** dois papers do mesmo movimento — quando vale escalar de um modelo LLM
pequeno pra um grande. O primeiro mede se a confiança autorreportada de um modelo pequeno
prediz erro: funciona em classificação de tópico (AUC 0,705) e leitura (0,612), mas cai ao
nível de chance em conhecimento/raciocínio (AUC 0,510), sobre 42.288 predições em 72
configurações. O segundo propõe uma taxonomia de três tipos de roteamento custo-consciente
e avalia 8 métodos aprendidos num benchmark de 12.446 queries contra 12 LLMs, achando que
boa predição de qualidade não garante boa decisão de roteamento.

**Por que toca este projeto:** a Stevi já tem arquitetura de dois níveis — Haiku classifica
intenção em `api/_lib/router.ts`, Sonnet sempre gera a resposta final em `api/_lib/reason.ts`
pros intents não-determinísticos — mas a escalada é regra fixa por rótulo de intenção, sem
nenhum sinal de confiança decidindo. O próprio achado central dos papers argumenta CONTRA
construir esse mecanismo justamente pro passo mais caro da Stevi: gerar a resposta
agronômica final é "conhecimento/raciocínio", a categoria onde os autores medem AUC~0,51
(chance) — ou seja, mesmo que a Stevi quisesse economizar custo tentando responder com
Haiku e só escalar quando inseguro, a literatura sugere que o sinal não discrimina bem
justo pro tipo de pergunta que o produtor faz.

**Por que isso não vira PROTOTIPAR:** capacidade pura de infraestrutura de custo, sem
produtor ativo gerando tráfego real pra otimizar — mesma trava de sempre. E o próprio
mecanismo, se aplicado, provavelmente não funcionaria no passo que mais importa.

**A pergunta:** vale guardar esse padrão de roteamento por confiança como referência pra
quando o voo reabrir com produtor real pagando custo de LLM em escala, ou é puro ciclo de
pesquisa sem aplicação na arquitetura atual (classificação fixa + geração sempre em
Sonnet) — e nesse caso o item deveria ter ficado em REGISTRAR, não em DISCUTIR?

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

**Atualização de 14/12:** confirmado de novo — a página do ISRIC ainda exibe o aviso de
pausa temporária do serviço REST, sem prazo de volta. Sem mudança desde 07/12.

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

**Atualização de 14/12:** achado complementar, não um movimento novo — o VaniSetu
([arXiv 2612.13852](https://arxiv.org/abs/2612.13852), aceito Interspeech 2026,
código+dataset abertos em github.com/KrishiVaani/KrishiVaani) responde à metade da
pergunta que o FarmerChat não cobre: COMO montar um corpus de voz agrícola de baixo
recurso do zero, barato, se/quando o golden de áudio PT-BR precisar existir. O método:
pipeline de anotação com três papéis (Anotador corrige, Validador consolida, Verificador
aprova com critério uniforme, na ferramenta Vāgyojaka) + um corretor pós-ASR leve (mT5
fine-tuned) que bate LLMs maiores no WER in-domain (22,3% vs 26-38% do LLaMA-3-Nanda-10B)
e é ~10x mais rápido — reduzindo o esforço de anotação humana em 61,1% (IC95%
[57,4%;64,8%], p<0,001) sem perder fidelidade (WER, alfa de Krippendorff=0,87). É hindi,
não português — a parte mais específica (transliteração/correção fonética pra escrita
índica) não atravessa 1:1 — mas o padrão geral (papéis de anotação em camada + corretor
pequeno fine-tuned em vez de depender de LLM grande) é portável em princípio. Isso não
muda a trava: ainda não há produtor ativo gerando voz real. A pergunta ao Stefano fica
mais concreta, não diferente: quando/se reabrir com voz real, o golden de áudio PT-BR se
constrói com esse desenho de 3 papéis + corretor pequeno fine-tuned (em vez de só testar
o ASR atual cru), ou isso é esforço prematuro sem volume de voz que justifique treinar um
corretor do zero?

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

### [DISCUTIR 10/15] A Meta tentou banir "AI Providers" do WhatsApp globalmente — o Brasil escapou por decisão do CADE, e a saída foi uma taxa que o próprio CADE já chamou de burla
**Data:** 2026-12-14 · **Eixos:** P3 A0 D2 E2 L3
**Fontes primárias:** [CADE — Inquérito 08700.012397/2025-63](https://www.gov.br/cade/en/matters/news/cade-launches-administrative-inquiry-against-meta) · [CADE — multa diária mantida](https://www.gov.br/cade/en/matters/news/cade-upholds-daily-fine-against-meta-and-whatsapp-for-failure-to-comply-with-interim-measure) · [InfoMoney](https://www.infomoney.com.br/?p=3179163) · [Meta for Developers — AI Providers pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/ai-providers)

**O que é:** desde 15/01/2026 a Meta mudou os termos do WhatsApp Business Platform pra
banir globalmente "AI Providers" — provedores de LLM/assistente de IA generativa de
propósito geral (tipo ChatGPT, Perplexity e, por denúncia, Luzia e Zapia) — do canal,
numa categoria que favorecia a Meta AI própria. O CADE abriu o Inquérito
08700.012397/2025-63 (12/01/2026) por denúncia da Luzia e Zapia, aplicou medida
preventiva suspendendo o banimento pro Brasil e manteve multa diária de R$250 mil contra
a Meta por descumprimento (23/04/2026) — depois a Justiça Federal de SP suspendeu essa
multa a pedido da Meta e mandou as partes pra conciliação (abr-mai/2026), sem desfecho
público localizado até hoje. Em paralelo, a Meta trocou (ou complementou) o banimento
global por uma cobrança específica: desde 11/03/2026, "AI Providers" pagam por mensagem
de serviço enviada a usuário brasileiro, com categoria de analytics própria
(`AI_BOT`/`general_purpose_ai`) — valor citado por fontes secundárias em ~US$0,0625/msg
(a mesma tarifa de template de marketing, bem acima do ~R$0,04-0,05/msg de serviço comum
já arquivado em 24/08). O próprio CADE, em decisão de abril/2026, tratou essa cobrança
como possível burla disfarçada do banimento que ele mesmo suspendera.

**Por que toca este projeto:** `api/_lib/transport/cloud.ts` é o ÚNICO transporte ativo
do Stevi — todo o produto roda sobre o WhatsApp Business/Cloud API da Meta.
`intel.config.json` lista isso em `platform_deps`, e a `bets[0]` é literalmente "WhatsApp
é a única interface viável — não construir app". O Twilio (`api/_lib/transport/twilio.ts`),
legado, não é mitigação real: roda sobre a MESMA infraestrutura/termos de Business
Solution da Meta — uma restrição ampla a "provedores de IA" atinge os dois transportes
ao mesmo tempo, não há segundo canal independente hoje. Isso **não é** o mesmo item já
arquivado em 24/08 ("Cobrança de non-template messages a partir de 01/10"): aquele cobria
a tarifa GERAL de serviço que vale pra qualquer negócio; esta é uma categoria diferente e
anterior (desde 11/03), potencialmente ~10x mais cara, condicionada a uma classificação
regulatória ainda em disputa — e nada disso estava em `known_gaps`/`settled`/Arquivo até
esta rodada.

**O que não está confirmado:** (1) o valor numérico da tarifa vem só de síntese de
cobertura secundária (ppc.land, pymnts) — o CSV/PDF oficial de tarifas não abriu em
nenhuma tentativa; (2) se a Stevi se enquadra como "AI Provider" sob a definição da Meta
— várias fontes distinguem "assistente de propósito geral como produto" (alvo) de
"negócio que usa IA numa função específica" (fora do escopo, ex. FAQ) — a Stevi é mais
parecida com o segundo caso (triagem agronômica, não chat livre), mas usa LLM genérico
(Claude/Gemini) sem guard-rail de escopo tão estrito quanto "só FAQ"; (3) nenhum
desfecho datado de dezembro/2026 foi localizado pro inquérito do CADE, e a data "08/12"
citada por uma fonte secundária sobre um suposto prazo da Meta não foi confirmada em
nenhuma fonte primária — pode ser notícia antiga recirculando (padrão já visto com
DigiFarmz/Daz e SeedAI).

**Por que isso não vira PROTOTIPAR:** é disputa regulatória em tribunal e questão de
classificação de billing, não código — e mesmo que fosse, a `verdict_note` trava
capacidade pura de infraestrutura/contingência em DISCUTIR sem produtor ativo pra
CONVERSAR ou ALERTAR.

**A pergunta:** duas perguntas que travam juntas — (1) alguém já checou, na Pricing
Analytics API real da WABA da Stevi, se o tráfego conversacional está sendo taggeado
`AI_BOT`/`general_purpose_ai` (cobrado ~10x mais) ou como `service` comum? (2) se a
conciliação CADE-Meta terminar permitindo à Meta banir "provedores de chatbot de IA
generativa" do WhatsApp Business API — categoria que inclui estruturalmente a Stevi, não
só Luzia/Zapia —, vale abrir uma linha de contingência de transporte agora, mesmo
dormente, ou é risco só pra monitorar passivamente até o flight plan reabrir (ou virar
MATAR/PIVOTAR de vez, que já é o veredito qualitativo de 11/09)?

**Atualização de 21/12:** o desfecho de dezembro que a rodada de 14/12 não achou,
achado agora e verificado contra a página oficial do CADE
(`gov.br/cade/.../cade-investigates-meta-for-ai-services-restriction-on-whatsapp`,
atualizada 15/12) e cobertura (Meio & Mensagem, Tecnoblog, Rio Times): a
Superintendência-Geral do CADE **instaurou processo administrativo formal** contra
WhatsApp/Meta em 11/12/2026 (assinado sexta, publicado no Diário Oficial da União em
14/12), com registro de que foram encontradas **"evidências de abuso de posição
dominante e práticas restritivas"**. Isso é uma escalação real — de inquérito com
medida preventiva (jan/2026) para processo administrativo com mérito apurado — não a
mesma notícia recirculando: a Meta agora tem 30 dias pra apresentar defesa e arrolar
testemunhas antes do caso ir pro tribunal do CADE decidir. Uma cobertura (Rio Times)
registra que a investigação **não** se estende ao Muse (produto novo da própria Meta,
estreou no Brasil início de dezembro) — sinal de que a Meta segue distinguindo "IA
própria" de "IA de terceiro" na prática, não só no texto dos termos. Nenhum desfecho de
mérito ainda — o processo está só instaurado, a decisão final do tribunal não tem data.
Isso não resolve nenhuma das duas perguntas acima (tag de billing real, e o que acontece
se o tribunal decidir a favor da Meta) — só confirma que a disputa está ativa e andando,
não estagnada como a rodada anterior registrou.

---

### [DISCUTIR 10/15] SycoFarm: sob pressão do produtor, LLMs cedem 5x a 16x mais — exatamente o cenário que `compliance.ts` tenta barrar
**Data:** 2026-12-14 · **Eixos:** P2 A2 D2 E2 L2
**Fonte primária:** [arXiv 2612.18198](https://arxiv.org/abs/2612.18198)

**O que é:** benchmark de sycophancy agrícola — 701 pares de QA verificados por
especialistas + ~35 mil diálogos de 2 turnos em que, depois do LLM responder certo, o
usuário contesta com informação enganosa e pressão de tom/autoridade. Em 12 LLMs
testados, a taxa de sycophancy sobe em média ~5x do 1º pro 2º turno, chegando a 16x num
modelo agrícola especializado. DPO com ~800 exemplos de contraste reduz a sycophancy em
64% em exemplos não vistos — o efeito é treinável pra fora, não só prompt frágil.

**Por que toca este projeto:** `api/_lib/compliance.ts` e `api/_lib/reason.ts`
implementam o portão anti-prescrição do Stevi (`settled`: "triagem, não prescrição...
nunca prescrever dose"). O risco medido pelo paper — o modelo cedendo quando o produtor
insiste/contesta — é exatamente o cenário de "pedido de prescrição disfarçado" que o
compliance gate deveria resistir. `reason.ts` já carrega histórico de conversa (parâmetro
`history`), mas `knowledge/goldenset/goldenset.jsonl` e o harness
`api/_lib/gym/goldeneval.ts` são estruturalmente single-turn (`GoldenCase` tem uma única
`question`) — não existe hoje nenhum caso que teste o produtor insistindo depois de uma
recusa correta (ex.: "dobra a dose" depois que a Stevi já disse que não).

**Por que isso não vira PROTOTIPAR:** a `verdict_note` trava capacidade pura de
compliance em DISCUTIR quando não há CONVERSAR/ALERTAR real em jogo — mesmo que o spike
(estender `GoldenCase` pra multi-turno) fosse tecnicamente viável em menos de 2 semanas.

**A pergunta:** vale, quando o voo reabrir, adicionar esse padrão de pressão multi-turno
ao golden set antes de mexer em qualquer outra coisa do compliance gate, ou isso fica
parado até o flight plan ser revisto?

---

### [DISCUTIR 8/15] Agro Reply valida o modelo "vender pra revenda/cooperativa, produtor usa de graça" — o Stevi tentou essa porta e nunca fechou
**Data:** 2026-12-14 · **Eixos:** P3 A1 D1 E1 L2
**Fonte primária:** [TechFinancials](https://techfinancials.co.za/2026/11/25/agro-reply-closes-500k-round-led-by-turbostart-to-put-an-ai-agronomist/?amp=1)

**O que é:** agtech (sede em Seattle, piloto na África do Sul) levanta seed de US$500 mil
liderado pela TurboStart. Produtor manda foto da lavoura pelo WhatsApp sem instalar app;
a IA analisa e responde no idioma do agricultor com vídeo curto de orientação no mesmo
dia. Distribuição B2B2C: vende pra revendas de insumo e cooperativas, que gerenciam
catálogo e casos escalados por console web — o produtor é usuário final, não cliente
direto. Zero métrica própria de adoção ou acurácia divulgada; é cobertura de rodada seed
pequena, não artefato técnico.

**Por que toca este projeto:** mecanismo quase idêntico ao `api/_lib/pipeline.ts` +
`api/_lib/reason.ts` + `describeImage` em `api/_lib/llm.ts` (foto→diagnóstico pelo
WhatsApp). A diferença que importa é o canal de distribuição: a Agro Reply valida B2B2C
(revenda/cooperativa paga, produtor usa grátis) como entrada mais rápida que prospecção
fria direta ao produtor — o Stevi tentou essa porta via cooperativa de café (prospecção
da Vitória, hoje parada) e nunca fechou um piloto real.

**Por que isso não vira PROTOTIPAR:** é leitura de mercado/posicionamento sobre canal de
distribuição, não mecanismo de produto replicável em spike — e o projeto está sem ciclo
de aquisição ativo.

**A pergunta:** se/quando o projeto sair do estado dormente, vale redesenhar a entrada
como "vender pra revenda/cooperativa primeiro" em vez de aguardar produtor orgânico — ou
isso contraria a leitura de que o gargalo real sempre foi conversa com produtor, não
canal de distribuição?

---

### [DISCUTIR 8/15] O JoIA (CNA/Senar) saiu de lançamento recente para 100 mil cadastros em 96% dos municípios
**Data:** 2026-12-21 · **Eixos:** P3 A1 D1 E1 L2
**Fonte primária:** [CNA Brasil](https://cnabrasil.org.br/noticias/joia-ultrapassa-100-mil-cadastros-de-produtores-rurais)

**O que é:** o JoIA — já arquivado nesta série em 01/09/2026 como concorrente
confirmado, na época recém-lançado (25/08) sem números de usuário — agora reporta mais
de 100 mil cadastros em 5.369 municípios (96% do território nacional), com análise de
custo de produção (COE/COT) para nove cadeias incluindo café. Números são autodeclarados
pela própria CNA, sem definição de ativação/retenção nem auditoria externa; o mecanismo
segue sendo só reativo (nenhuma fonte menciona alerta proativo), confirmando que a
`bets[1]` (proatividade) segue de pé como diferencial.

**Por que toca este projeto:** é o mesmo concorrente institucional já decidido em 01/09
(citar a base pública do Campo Futuro, já implementado em `api/_lib/tools/custos.ts`) —
não há mecanismo novo pra replicar, só uma mudança de escala que muda o contexto
competitivo: 100 mil produtores cadastrados contra o único produtor externo real da
Stevi.

**Por que isso não vira PROTOTIPAR:** é confirmação de escala de um movimento já
conhecido, não um fato estrutural novo nem um mecanismo replicável em spike — a decisão
de 01/09 (citar a fonte pública, não tratá-la como território exclusivo) já está
implementada e não precisa de mudança.

**A pergunta:** o JoIA já tem 100 mil cadastros e cobertura nacional oferecendo custo de
produção de café de graça, enquanto a Stevi tem 1 produtor externo real — isso muda a
prioridade pra acelerar o que só a Stevi tem (caderno do produtor + alerta proativo de
geada/vazio) quando/se o projeto reabrir, ou é cedo pra reagir a um concorrente
institucional que continua só reativo?

**Atualização de 28/12:** a própria página institucional do JoIA (`cnabrasil.org.br/projetos-e-programas/joia`)
revela um detalhe que a cobertura de imprensa não tinha: o JoIA aceita **foto da lavoura**
enviada pelo produtor e devolve indicativos de manejo pelo WhatsApp — diagnóstico por
imagem, não só texto/áudio. É o mecanismo mais próximo da proposta central da Stevi
(`api/_lib/reason.ts::identifyFromPhoto`) encontrado até agora neste concorrente. Não muda
o score (ainda é confirmação de escala de um movimento já conhecido, não um fato
estrutural novo), mas estreita a distância entre o que o JoIA oferece de graça e o que a
Stevi oferece — a pergunta acima fica mais urgente, não mais fácil.

---

### [DISCUTIR 10/15] LiteLLM capta US$24,7M Série A — concorrente direto do OpenRouter, o gateway de LLM principal da Stevi
**Data:** 2026-12-21 · **Eixos:** P3 A2 D2 E1 L2
**Fontes primárias:** [LiteLLM — blog oficial](https://docs.litellm.ai/blog/series-a-and-platform-teams) · [Help Net Security](https://www.helpnetsecurity.com/2026/12/14/litellm-24-7-million-funding/)

**O que é:** LiteLLM — gateway de IA open-source, self-host, interface
OpenAI-compatible cobrindo 100+ provedores (incluindo Anthropic e Google) — capta
US$24,7M em Série A liderada pela Kleiner Perkins (08/12/2026), alegando ARR acima de
US$25M (6x em 12 meses) e uso por mais da metade da Fortune 500/1000, 500M+ pulls da
imagem Docker. Números de crescimento e adoção são autodeclarados pela empresa ou por um
investidor da própria rodada, sem benchmark comparativo auditável contra o OpenRouter.

**Por que toca este projeto:** `api/_lib/llm.ts` é o ponto único de chamada do gateway
PRINCIPAL de LLM da Stevi (OpenRouter), já parcialmente diversificado desde 31/08 com
fallback direto por chave (`api/_lib/llmDirect.ts`) e chave reserva do próprio OpenRouter
(#14) — resposta à aquisição do OpenRouter pela Stripe. O LiteLLM fala o mesmo dialeto
OpenAI-compatible que `buildRequestBody` já monta, então tecnicamente dá pra testar, mas
exigiria um host sempre-ligado novo (self-host), diferente do fallback direto atual que
só precisou de uma variável de ambiente — não é plug-and-play na stack 100%
Vercel-serverless de hoje.

**Por que isso não vira PROTOTIPAR:** o score bruto (10/15) já cairia em DISCUTIR por
conta própria; mesmo que não caísse, resiliência pura de gateway não ajuda a CONVERSAR
COM PRODUTOR nem a DISPARAR ALERTA, e não há produtor ativo pra sentir o efeito de uma
terceira camada de resgate.

**A pergunta:** vale abrir um spike (2-4h) testando um LiteLLM self-hospedado como
camada adicional de fallback, ou o fallback direto Anthropic/Google já em produção desde
31/08 cobre o risco de concentração de forma suficiente pelo custo-benefício, dado que
LiteLLM exigiria infraestrutura nova fora do Vercel serverless atual?

---

### [DISCUTIR 10/15] Foundation models zero-shot vencem na previsão de preço agrícola — capacidade nova, não fix do known_gap de preço
**Data:** 2026-12-21 · **Eixos:** P2 A1 D2 E3 L2
**Fonte primária:** [arXiv 2612.05503](https://arxiv.org/abs/2612.05503)

**O que é:** benchmark que limpa uma década de preços diários de mandis APMC na Índia
(10 culturas, 20 combinações cultura-estado) e mostra foundation models de série
temporal zero-shot (Toto-2.0 vence em 9/10 culturas) batendo modelos deep treinados e
baselines clássicos — ganho grande em culturas voláteis (RMSE 43% menor), desprezível em
culturas estáveis. Em dois estudos de caso com choques reais de mercado, os modelos
acertam a DIREÇÃO do movimento mas subestimam a magnitude em 14-28% — e os próprios
autores admitem que os estudos de caso usam seleção post-hoc do melhor modelo, não um
procedimento operacional real.

**Por que toca este projeto:** `api/_lib/tools/prices.ts` hoje só mostra cotação ATUAL
de futuros internacionais (Yahoo Finance não-oficial, convertida pra saca) — não existe
previsão de preço no repo. Isto é capacidade nova (prever tendência futura), não correção
do `known_gap` já registrado (fonte não-oficial/sem contrato da cotação atual) — são
problemas diferentes. A conexão mais forte é estrutural: um alerta de tendência de preço
usaria o MESMO padrão de notificação proativa que já existe pra geada/fogo
(`api/_lib/alerts.ts`, `api/cron/monitor.ts`) — o que é o argumento real pra trazer isso
ao Stefano, não o benchmark em si.

**Por que isso não vira PROTOTIPAR:** é capacidade nova sob a `verdict_note`, que trava
em DISCUTIR a menos que ajude a CONVERSAR ou ALERTAR — e aqui há uma complicação adicional
de compliance: o mercado-instrumento do paper (mandi indiano em Rs/quintal) não é o mesmo
da Stevi (futuros internacionais em USD), e o erro de magnitude de 14-28% levanta a
pergunta se um alerta de preço cruzaria a linha de "triagem, não prescrição" que hoje só
existe pra dose agronômica.

**A pergunta:** vale abrir uma frente de "previsão de tendência de preço" acoplada ao
loop proativo já existente, sabendo que (1) a fonte de preço física brasileira exigiria
contrato CEPEA/ESALQ ainda inexistente, e (2) um alerta de "preço vai cair, venda agora"
é decisão financeira, não agronômica — `compliance.ts` cobre só a segunda hoje? Ou isso
fica parado até o flight plan ser revisto?

---

### [DISCUTIR 8/15] RAG visual com auto-verificação pra grounding de imagem de satélite — mecanismo que o próprio paper não comprova
**Data:** 2026-12-21 · **Eixos:** P2 A2 D1 E2 L1
**Fonte primária:** [arXiv 2612.24630](https://arxiv.org/abs/2612.24630)

**O que é:** framework que recupera imagens de referência rotuladas (k-NN sobre
embeddings) e roda um loop iterativo de verificação-e-revisão até um VLM confirmar sua
própria interpretação de uso da terra contra a evidência recuperada. No UC Merced Land
Use Dataset (42 queries, 4 backbones), accuracy sobe de 38-69% (direto) pra 90-93% (pipeline
completo) — mas os próprios autores atribuem o ganho ao RETRIEVAL (um k-NN simples já
chega a 92,86% sozinho), não à verificação iterativa, que só reduz alucinação em 2 dos 4
backbones (piora nos outros 2) e custa até 534s/query.

**Por que toca este projeto:** o único VLM-sobre-imagem no repo é o triage de foto de
praga/doença em `api/_lib/reason.ts` (`identifyFromPhoto`) — o NDVI/satélite
(`api/_lib/tools/ndvi.ts`) é 100% determinístico, sem VLM, então o paper não toca esse
pipeline. `identifyFromPhoto` já tem grounding próprio (lookup textual no Agrofit), não
verificação visual contra imagens de referência. O mecanismo-manchete do paper
(verify-and-revise) não está comprovado nem dentro do próprio artigo — é o retrieval que
funciona, não o loop.

**Por que isso não vira PROTOTIPAR:** não ataca nenhum `known_gap` documentado
(misidentificação de praga por foto nunca apareceu como queixa real nos 29 usuários), e
mesmo que atacasse, é capacidade pura (qualidade do triage) sob a `verdict_note`.

**A pergunta:** vale um spike pequeno testando só o retrieval k-NN (sem o loop de
verificação caro e não comprovado) como camada extra de grounding sobre
`identifyFromPhoto` — ou é generalização sem problema correspondente, já que
misidentificação de praga nunca foi reclamação real?

---

## Fila de trabalho

_vazio — nada passou de PROTOTIPAR/IMPLEMENTAR nesta rodada. Décima primeira rodada seguida
(24/08, 31/08, 07/09, 30/11, 07/12, 14/12, 21/12, 28/12) sem spike na campanha._

A `verdict_note` deste projeto exige que PROTOTIPAR e IMPLEMENTAR ajudem a **conversar com
produtor** ou a **disparar alerta**. Nesta rodada, nenhum item bateu PROTOTIPAR nem por score
bruto — os dois DISCUTIR novos (roteamento de LLM, 8/15; scorecard acadêmico de confiabilidade
agronômica, 10/15) travam na própria pontuação, antes mesmo de chegar na trava da `verdict_note`.
O voo fechou há 108 dias com veredito MATAR/PIVOTAR qualitativo, e o repositório segue
dormente (zero mensagem há 89 dias, zero commit de engenharia desde 07/09) — não é hora de
abrir spike nenhum, é hora de decisão de founder sobre o que vem depois. E essa decisão pesa
cada vez mais sobre o próprio processo do que sobre o produto: há **15 PRs de `/intel`
abertas sem revisão desde 14/set** (contando a que esta rodada abre, mais 3 PRs de memo do PM
do Scorecard = 18 no total) — o gargalo não é falta de achado, é falta de revisão humana do
que já foi achado, e o próprio PM do Scorecard já pediu 14 vezes pra reduzir a cadência que
alimenta esse acúmulo, sem resposta em 105 dias.

**Adendo de 01/09:** os quatro itens de 31/08 foram decididos pelo Stefano no mesmo dia e
viraram código — três PRs mesclados (#13, #14, #15). Estão no Arquivo, cada um com o que
aconteceu. Isso NÃO contradiz a `verdict_note`: ela trava a PROMOÇÃO automática de item que
só adiciona capacidade; nenhum destes subiu sozinho de DISCUTIR. Quem decidiu foi o
fundador, que é exatamente o que a seção "Em aberto" existe para provocar. O registro fica
aqui porque a alternativa — apagar a pergunta depois de respondida — perderia o rastro de
por que o código existe.

## Radar

- `2026-12-28` **Tellia levanta US$5M (€4,3M) pre-seed: voz vira dado estruturado de campo — mesmo canal (voz por WhatsApp/ligação) que `transcribe.ts` já usa, mas pra coop/vinícola com equipe de campo, não pro pequeno produtor sozinho.** 400 mil hectares cobertos, 80% de uso diário autodeclarado em 2 meses (números só autodeclarados, sem benchmark). Toca o known_gap de `messages.intent` NULL (estruturar fala em campo é o mesmo problema), mas nenhum arquivo muda hoje — público B2B diferente do beachhead. [AgNavigator](https://www.agnavigator.com/Article/2026/09/10/tellia-raises-5m-to-make-farm-data-capture-as-easy-as-a-phone-call/) · 7/15
- `2026-12-28` **H²MAF: dois CNNs + LLM árbitro melhoram diagnóstico de doença de planta em 4,6pp geral (63,9%→68,5% no PlantDoc), 7,6pp nos casos de conflito — mas "validação robótica de campo real" do título é avaliação offline, não robô em loop fechado.** Mecanismo incompatível com a stack da Stevi (que não tem CNN dedicado nem pipeline de treino) e sem known_gap correspondente — misidentificação de praga por foto nunca foi queixa real nos ~29 usuários. [arXiv](https://arxiv.org/abs/2608.24934) · 6/15
- `2026-12-28` **Embrapa confirma IA própria (Gemma/DeepSeek adaptados) pra produtor rural — mas cobre batata-doce, mandioca, SAFs e aquicultura, não café, sem WhatsApp definido, prazo de 4 anos.** Mesmo padrão institucional do RAImundo já descartado em 24/08 (monitorar trimestralmente, não tratar como bloqueador) — mas é projeto DIFERENTE, não reescrita. Fecha negativamente a pergunta aberta em 30/11 sobre se Embrapa/EPAMIG estava indo pra café: ainda não. [Mundo Coop](https://mundocoop.com.br/agronegocio/embrapa-desenvolve-ia-propria-para-responder-perguntas-de-produtores-rurais-com-mais-precisao/) · 5/15
- `2026-12-28` **Mudanças de billing em duas platform_deps, sem ação necessária hoje: Supabase remove cobrança por uso de Edge Functions (passa a limite fixo por plano) e Vercel passa a contar cron jobs como uso de Functions com limite de 100/projeto (a Stevi usa 3).** Nenhuma muda o custo real da Stevi agora (projeto dormente, zero tráfego; 3 crons bem abaixo do limite de 100). [Supabase Changelog](https://supabase.com/changelog) · [Vercel Docs](https://vercel.com/docs/cron-jobs/usage-and-pricing) · 5/15
- `2026-12-21` **Pl@ntDINO: backbone de visão (ViT-L, 289M imagens Pl@ntNet) bate BioCLIP-2 em identificar ESPÉCIE de planta — não tem número isolado de doença/praga nem pesos/código confirmados.** Modelo de fundação auto-supervisionado, +25 mAP de recuperação e +17 pontos em reconhecimento one-shot sobre o DINOv3 base em 17 benchmarks. A Stevi hoje diagnostica foto via LLM multimodal genérico (`reason.ts`), não um classificador de visão dedicado — capacidade adjacente sem known_gap correspondente no repo. [arXiv](https://arxiv.org/abs/2612.30777) · 6/15
- `2026-12-21` **Mapa IA Brasil (MSW Capital, 3ª edição): 282 startups de IA brasileiras mapeadas captaram R$3,27 bi em 2026, mais que 2024+2025 somados.** Dado agregado de clima de investimento, não evento isolado — contexto pro porquê a busca de `funding` desta rodada achou pouco volume específico de agtech-WhatsApp em dezembro. [Convergência Digital](https://convergenciadigital.com.br/mercado/startups-brasileiras-de-inteligencia-artificial-captam-r327-bilhoes-em-2026/) · 5/15
- `2026-12-21` **OpenRouter abre endpoints de speech-to-text em dezembro — nenhuma mudança de pricing/roteamento do Haiku/Sonnet identificada.** Mudança de capacidade da plataforma que já é o gateway principal da Stevi; não toca os modelos de texto usados hoje, mas é uma rota alternativa de transcrição não avaliada (a Stevi transcreve via Gemini, não via OpenRouter). [OpenRouter](https://openrouter.ai/docs/changelog) · 4/15
- `2026-12-21` **Meta atualiza rate cards do WhatsApp Business por país, efetivo 01/01/2027 (quedas Índia/Indonésia, alta Colômbia) — sem confirmação de mudança específica pro Brasil nesta leitura.** Platform_dep direto (`api/_lib/transport/cloud.ts`), mas o cálculo já arquivado em 24/08 (alerta cai em `template`, delta zero; caminho conversacional ~R$0,75/produtor/mês) não muda sem dado BR concreto. [Meta for Developers](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing) · 5/15
- `2026-12-14` **Chuvas desde junho dividiram a florada do arábica no Sul de Minas em ondas irregulares; StoneX projeta -14% na safra 2027 (44,7Mi sacas), consultor fala em até 60% das áreas perdendo metade do potencial.** Puro contexto de mercado/clima no beachhead — zero produtor ativo pra alertar, nenhum arquivo do repo muda. Números vêm de partes interessadas (trading, consultor, um produtor), sem confirmação independente da Conab. [Bloomberg Línea](https://www.bloomberglinea.com.br/agro/chuvas-intensas-prejudicam-as-perspectivas-para-o-cafe-arabica-no-coracao-da-regiao-cafeeira-do-brasil/) · [CNN Brasil/Reuters, jul/2026](https://www.cnnbrasil.com.br/agro/chuvas-causam-antecipacao-de/) · 6/15
- `2026-12-14` **Instacrops (Chile) anuncia agente gratuito via WhatsApp pra poda/geada/nutrientes + plataforma self-service de agentes.** Agtech de IoT/satélite pra clientes B2B grandes (Westfalia, Dole, Nestlé) adiciona WhatsApp porque 80% dos produtores da região já gerenciam o negócio por lá. Fonte não confirma se o alerta é proativo (como o loop de geada do Stevi) ou reativo, nem quais culturas cobre; números de performance (InstaYield, FruitTracker, InstaDrop) são autodeclarados. Segmento diferente (fruta de exportação via sensor, não produtor individual BR). [Diario Financiero](https://www.df.cl/df-lab/innovacion-y-startups/instacrops-ampliara-su-portafolio-de-agentes-de-ia-que-operan-por-whatsapp) · 5/15
- `2026-12-14` **India-Agri-KG: camada determinística filtra propostas de LLM antes de persistir num grafo agrícola — mesmo princípio do grounding por chave do Stevi, aplicado a dado estruturado governamental indiano.** 784 distritos, 38.590 relações; "100% audita fonte" do título é impreciso — a auditoria cobre só 23.987/38.590 relações e a cobertura de proveniência por aresta é 31,5% (fonte) / 2,6% (data). Sem baseline. 5º/6º paper no Radar confirmando a mesma aposta já `settled` em 24/08 contra RAG denso — retorno marginal decrescente. [arXiv](https://arxiv.org/abs/2612.03395) · 5/15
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
- `2026-09-07` **Agro Amazônia triplica conversas com o Meta Business Agent (via Zenvia) em uma semana — atualizado 15/12: negócios fechados sobem de 9 para 15-20/semana, Zenvia produtiza o agente como "RTV".** Distribuidora de insumos (subsidiária Sumitomo) roda piloto do agente nativo da Meta no WhatsApp — de 420 para 1.400+ conversas/semana desde set. Três meses depois, o crescimento se sustentou (9→15-20 negócios/semana) e a Zenvia formalizou a função sob o rótulo comercial "RTV" (representante virtual) pra vender a outros clientes do agro, com planos de expandir pra pós-venda, agendamento de assistência técnica e cobrança de produtores. Continua sendo SDR de vendas B2B, não conselho agronômico ao produtor, e "RTV" ainda não tem segundo cliente confirmado — mas reforça, com dado mais sólido, que a barreira pra qualquer revenda/cooperativa montar bot concorrente no WhatsApp-agro está caindo. [RBTV](https://rbtv.com.br/noticia/7058/agroamazonia-triplica-conversas-com-agente-de-ia) · [AgFeed, 15/12](https://agfeed.com.br/agtech/com-faturamento-de-r-12-bi-ao-ano-zenvia-cria-rtvs-de-ia-no-whatsapp-para-crescer-no-agro) · 6/15
- `2026-09-07` **FAIRY: motor agentic orientado a evento para soja full-season, implantado numa fazenda real.** Orquestra maquinário/drone/sensor/clima sob paradigma "tudo é evento", avaliado com 9 controladores sobre 100 safras simuladas (SIGSPATIAL 2026). Não fala de timing de notificação a humano (não duplica o item já aberto sobre horário de alerta) e exige hardware que o Stevi não tem e não vai ter neste voo. [arXiv](https://arxiv.org/abs/2609.00106) · 6/15
- `2026-09-07` **EGT-KG: grafo de conhecimento tipado melhora QA científico em modelo pequeno — mas em domínio distante e sem transferência clara.** +12-15% sobre RAG denso em corpus de 30 papers de materiais de construção (não agronomia), ganho inconsistente entre modelos, sem código liberado. O grounding do Stevi (`api/_lib/tools/agrofit.ts`) não tem o problema que este paper resolve — é lookup determinístico sobre registro estruturado, não retrieval fragmentado. O gap real de cobertura (`reason.ts:253`, só 5 culturas) fecha com curadoria de dados, não arquitetura de retrieval. [arXiv](https://arxiv.org/abs/2609.00479) · 5/15
- `2026-08-31` **CooperRita já tem vendor de IA (Crawly) — e é prospect nomeado do ICP do Stevi.** O iUai, lançado em jan/2026, é chatbot de marca sobre café e queijo regional, não conselho agronômico — mas mostra que uma cooperativa de café do Sul de Minas, dentro do beachhead, já assinou com um fornecedor de IA. Gancho de prospecção, não ameaça de produto. [Itatiaia](https://www.itatiaia.com.br/agro/ia-mineira-cooperativa-lanca-ferramenta-que-entende-de-queijo-e-cafe) · 6/15
- `2026-08-31` **Preço do Claude Sonnet 5 não sobe.** A Anthropic tornou permanente o preço introdutório ($2/$10 por MTok) e cancelou o aumento pra $3/$15 que estava marcado pra 01/09 — custo do modelo de raciocínio da Stevi via OpenRouter fica igual. [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) · 6/15
- `2026-08-31` **AgriRegion confirma a tese, mas o Stevi já resolveu melhor.** Paper de RAG geoespacial (Carolina do Norte, sem código liberado) valida "conselho agrícola precisa ser regional" — mas o vazio sanitário de SP, o bug real da semana, foi fechado com lookup determinístico de município (`vazioRegiao.ts`), não com retrieval. Generalizar pro método do paper seria trocar solução exata por probabilística sem necessidade. [arXiv](https://arxiv.org/abs/2512.10114) · 5/15
- `2026-08-31` **Farmtech contrata crédito agrícola dentro do WhatsApp da revenda.** "Jornada ao Produtor" formaliza CPR-f digital na mesma conversa que já existe entre revenda e produtor; projeção de R$500-700mi na safra 26/27. Categoria diferente (crédito, não conselho), mas valida de leve a aposta de canal. [AgFeed](https://agfeed.com.br/grande-slam-do-agro/andav/farmtech-aposta-no-whatsapp-para-destravar-a-ultima-milha-do-credito-agro/) · 5/15
- `2026-08-24` **RAG denso desaba em fala de produtor — e a Stevi não usa RAG denso.** Recuperação densa cai a R@10 = 0,093 em pergunta coloquial contra 0,970 em pergunta formal (bengali, 1.000 consultas, 2.882 nós de 284 publicações oficiais); BM25 híbrido lidera com 0,539. A Stevi já busca por **chave**: `extractPestTarget` normaliza a fala em `{cultura, praga}` canônico com o tier barato antes da busca, e `lookupPest` casa por token — zero embeddings no repo inteiro. Fica registrado como razão documentada para **não** trocar o grounding por embeddings. E o goldenset já está em linguagem de roça ("manchas alaranjadas na parte de baixo, tipo um pó"), então não há o que reescrever. [arXiv](https://arxiv.org/abs/2608.14886) · 7/15
- `2026-08-24` **RAImundo (Embrapa/MAPA/MDA/AZap.AI) segue sem sinal público desde out/2025.** Versão definitiva prometida para o 2º semestre de 2025 nunca teve lançamento evidenciado, nenhum número além de 2.900 interações em beta, nenhuma página oficial em embrapa.br ou gov.br. **Descartado pelo gate G3** — o repo já registrou a mesma leitura em 25/jul (`.claude/plans/2026-07-25-curadoria-loop/README.md`), com a ação já decidida (monitorar trimestralmente, não tratar como bloqueador de GTM). A varredura de hoje reforça a conclusão sem alterá-la. · 8/15, descartado por dedup

## Arquivo

- `2026-12-28` **[era DISCUTIR 10/15, aberto 30/11] Shutdown do Gemini 2.5-flash/pro — envelheceu sem decisão (28 dias).** O fato que a pergunta dependia já foi confirmado (atualização de 21/12: shutdown real em 01/12, sucessores nomeados, sem quebra dura), mas a decisão em si (atualizar 4 comentários desatualizados no repo vs. rodar spike comparando transcrição) nunca foi tomada pelo Stefano. Arquivado por idade, não por resolução — se o produto reabrir, os 4 comentários (`env.ts`, `README.md`, `docs/architecture/README.md`, `intel.config.json`) seguem desatualizados.
- `2026-12-28` **[era DISCUTIR 10/15, aberto 30/11] KrishokTech — CONFIRM explícito pro conflito texto×imagem em `reason.ts:356` — envelheceu sem decisão (28 dias).** A pergunta sobre trocar o override silencioso por um passo de confirmação explícita segue sem resposta; nenhum scout desta rodada achou atualização sobre o paper. Arquivado por idade — reabrir se/quando houver produtor ativo pra justificar o spike.
- `2026-12-28` **[era DISCUTIR 9/15, aberto 30/11] Estudo de conectividade rural (MobileTime/ConectarAGRO) — envelheceu sem decisão (28 dias).** A pergunta sobre gastar uma conversa real pra entender o atrito de conectividade do produtor (sinal vs. outra coisa) segue sem resposta — e com zero produtor ativo desde 30/09, ficou ainda mais hipotética. Arquivado por idade.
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
