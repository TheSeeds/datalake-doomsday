# Financiamento aberto — datalake-doomsday

> **Status:** vivo · **Última revisão:** 2026-12-28
>
> Este documento define **a visão de financiamento** do projeto. O lado prático
> — como apoiar, o que doar, meta corrente e prestação de contas — mora em
> [`../seja-um-apoiador/README.md`](../seja-um-apoiador/README.md).
> A decisão registrada em ADR está em
> [`adr-021-financiamento-aberto-e-transparencia.md`](adr-021-financiamento-aberto-e-transparencia.md).

---

## 1. Por que este documento existe

O datalake-doomsday nasceu **100% software livre, Apache 2.0**, e precisa de
infraestrutura física para sair do papel e provar o que promete: `rf=3` estável,
restore drill provado, homologação em hardware modesto real.

O projeto não tem verba própria, e a regra é simples: **o dinheiro serve ao
projeto, não o contrário.** Nenhum real muda a licença, o escopo ou a direção
técnica. O que buscamos é um modelo **comunitário e transparente** de
sustentação de uma infraestrutura digital aberta — não uma rodada de
crescimento.

## 2. A visão em uma frase

> **Uma base de memória digital que qualquer pessoa ou instituição consegue
> instalar sem internet é infraestrutura comum; quem a usa ajuda a mantê-la,
> com prestação de contas pública e sem captura por nenhum financiador.**

Três compromissos que saem daí:

1. **O núcleo nunca fecha.** Tudo que é financiado por este modelo sai em
   licença aberta (Apache 2.0 no núcleo; licença OSI equivalente em artefatos
   novos).
2. **Cada real tem rastro.** Entrada, saída, recibo, consumo medido — público.
3. **Não há dependência de um único doador.** Nenhuma fonte pode passar de
   25% do orçamento anual; se passar, o próximo aporte dela é recusado até
   reequilibrar.

## 3. Princípios

| # | Princípio | O que significa na prática |
|---|---|---|
| P1 | **Financiamento não compra licença nem direção** | Doador não escolhe feature, não recebe código fechado e não vota em roadmap. Decisão técnica continua em ADR e issue pública. |
| P2 | **Meta fechada, nunca coleta por jato** | Não se compra meia máquina. A meta só é executada quando fecha; sobra vai para a próxima meta ou é devolvida conforme §7. |
| P3 | **Transparência radical** | Livro-caixa público, fechamento mensal, nota/recibo anexado (com dados pessoais tarjados). |
| P4 | **Apoio em espécie vale igual a dinheiro** | Máquina doada, banda, crédito de nuvem, horas de teste e revisão entram no balanço com o mesmo peso. |
| P5 | **Zero dinheiro de fundo aberto em código fechado** | O que for pago com dinheiro do projeto aberto é aberto. O ONNI se relaciona com o upstream por importação e contribuição de volta (§9). |
| P6 | **Nenhuma fonte > 25% do orçamento anual** | Independência contra patrocínio único e contra captura por edital. |
| P7 | **Sem fins de crescimento** | Gastamos em hardware de teste, operação e tempo de manutenção — não em marketing, brindes ou prêmios. |

## 4. O que precisa ser financiado

A meta de hardware da arquitetura v2 é **16–32 GB de RAM e ~500 GB de disco
por nó**, com `micro` = 16 GB; o mínimo citado para laboratório é 8 GB
([`arquitetura-v2.md` §9](arquitetura-v2.md), [`instalacao-notebook-hp.md`](instalacao-notebook-hp.md)).

**O hardware financiado é comprável, não a máquina local.** O host de
desenvolvimento e o notebook de teste são base de referência (M0) e podem não
estar disponíveis quando o financiamento terminar — o lake precisa rodar no
hardware comprado (ADR-022). Catálogo fechado de modelos, preços, links e
checklist de compra: [`hardware-desejavel.md`](hardware-desejavel.md).

| Horizonte | Necessidade | Valor de referência (dez/2026) | Para que serve |
|---|---|---|---|
| **1. Nó de homologação** | 1 mini PC **i5 6ª/7ª gen, 16 GB DDR4, SSD ≥ 240 GB, Gigabit** (ex.: HP EliteDesk 800 G2 Mini i5-6500 8 GB/SSD 240 GB + pente 8 GB SO-DIMM) | **≈ R$ 1.650** (R$ 1.285 + R$ 312) | Primeiro nó físico da homologação; mede consumo real, `install.sh`/`verify.sh`, backup e restore |
| **2. Cluster `rf=3`** | 3 × mini PC como acima + switch Gigabit + cabos + proteção elétrica | **≈ R$ 5.200** | Primeira prova física de `rf=3`, drenagem de nó e rebalanceamento do Garage |
| **3. Operação** | Energia de 1–3 nós 24/7 (15–25 W cada, a ~R$ 0,90/kWh) | **≈ R$ 20–25/mês por nó**; ~R$ 60–75/mês no cluster | Manter o laboratório vivo |
| **4. Backup 3-2-1** | 2 × HD externo USB (≥ 1 TB) | **≈ R$ 626 cada** | Cópia externa do `raw/` e do catálogo — sem ela o lake não é "doomsday" |
| **5. Tempo** | Homologação, manutenção e documentação | definido **só depois** do hardware | Bolsa ou contrato futuro; não é gasto fundacional |

**Máquinas que evitamos** (e por quê):

- **Desktop de 2ª/3ª geração** (ex.: ThinkCentre M91p a R$ 349; OptiPlex 7010 SFF i5-3470 a R$ 690–729): baratos, mas só chegam a 16 GB com DDR3 antiga, consomem 2–3× mais energia e não têm AVX2. Só valem como laboratório descartável — a diferença de luz paga um mini PC mais novo em poucos anos.
- **PC "novo" de marca desconhecida sem NF/fonte crível**: risco de procedência e de operação 24/7.
- **ThinkCentre SFF de 1ª geração a R$ 402**: sucata moderna; não serve para nó de cluster.

Critérios mínimos para equipamento (doado ou comprado): x86_64, **Core i5 de 6ª
geração ou superior**, **16 GB de RAM ou 1 slot livre para chegar lá**, SSD ≥ 240 GB, **Ethernet Gigabit**, fonte
incluída, suporte ao Ubuntu Server 24.04 (Tier 1). Não recebemos equipamento
sem fonte, com defeito conhecido ou sem possibilidade de teste.
Checklist completo de compra em [`hardware-desejavel.md`](hardware-desejavel.md).

## 5. Fontes de receita (em ordem de prioridade)

| # | Fonte | O que rende | Esforço / prazo | Observações |
|---|---|---|---|---|
| F1 | **Doação de equipamento usado** | 1 mini PC 6ª/7ª gen com 8–16 GB | imediato | Empresas renovam parque em 2026 porque máquinas de 6ª/7ª geração não rodam Windows 11 oficialmente. Termo simples de doação + recibo; **não prometer dedução fiscal** (no Brasil, doação a projeto sem CNPJ/MB não gera recibo dedutível automático). |
| F2 | **Apoio recorrente de pessoas físicas** | R$ 10–50/mês | baixo; canal em até 2 semanas | **GitHub Sponsors** já aceita receber no Brasil ([docs](https://docs.github.com/en/sponsors/getting-started-with-github-sponsors/about-github-sponsors)). Requer decidir a titularidade (§7). |
| F3 | **Apoio de pequenas empresas e cooperativas** | R$ 500–3.000/ano | médio; após o nó 1 funcionando | Cotas simbólicas ("apoiador", "mantenedor de luz", "doador de nó"). Sem contrapartida de licença, exclusividade ou roadmap. |
| F4 | **Editais públicos — Brasil** | R$ 50 mil a R$ 500 mil | alto; exige PJ ou instituição | **FAPESP + MCTI/MCom/CGI.br — Plataformas Digitais baseadas em Software Livre e Protocolos Abertos**: R$ 21 mi no total, prazo **22/02/2027**, encaixe direto em infraestrutura digital aberta e federada; exige pesquisador com vínculo em instituição de ensino/pesquisa sediada no Brasil ([chamada](https://fapesp.br/18444/chamada-de-propostas-fapespmctimcomcgibr-2026-para-auxilio-a-pesquisa-regular-apr-e-projeto-tematico)). **FAPESP PIPE Fase 1 — Jornada Tecnológica (2ª rodada 2026)**: até R$ 500 mil, 12 meses, pré-proposta até **26/01/2027**; exige pequena empresa sediada em SP (Inova Simples permitido), projeto com desafio tecnológico e equipe ([edital](https://fapesp.br/18515/chamada-de-propostas-para-o-programa-pipe-jornada-tecnologica-2a-rodada-2026-fase-1)). |
| F5 | **Fundos internacionais de infraestrutura aberta** | € 5–50 mil ou mais | alto; médio prazo | **NLnet / NGI Zero**: chamadas contínuas, prazo **3 de janeiro de 2027, 12h CET** e depois a cada dois meses ([funding](https://nlnet.nl/funding/)); exige licença aberta, **proposta escrita por humanos** (não por IA) e, nos fundos financiados pela UE, **dimensão europeia forte** — o caminho no Brasil é em parceria com pessoa/instituição europeia. Atenção: o **NGI Zero Commons Fund encerrou a última chamada em 01/06/2026**; seguem ativos Restack, Open Social, NREN; GeoCommons abre em 03/01/2027. **Sovereign Tech Agency** (Alemanha, ex-Fund): investe globalmente em componentes críticos de infraestrutura aberta ([site](https://www.sovereigntechfund.de/)) — alvo para quando houver adoção real. **GitHub Secure Open Source Fund**: grants de segurança (auditorias, treinamento, créditos) — encaixa no `verify.sh`/auditoria do `raw/`; **GitHub Fund** é investimento *em equity*, fora deste modelo. |
| F6 | **Créditos e infraestrutura em espécie** | R$ 0, mas viabiliza o protótipo | imediato | **Oracle Cloud Always Free**: 2 OCPUs + 12 GB RAM arm64 (era 4/24 até jun/2026) + 200 GB disco ([docs](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)). **Google Cloud**: 1 `e2-micro` para sempre + US$ 300 por 90 dias ([free](https://cloud.google.com/free)). **AWS**: até US$ 200 em 6 meses ([free](https://aws.amazon.com/free/)). **Azure for Students**: US$ 100/ano se houver vínculo estudantil. **GitHub Actions**: runners padrão **ilimitados e grátis em repositório público** ([docs](https://docs.github.com/en/actions/concepts/billing-and-usage)) — lugar natural para o teste de `rf=3` com 3 nós em CI. **Codespaces**: 120 core-horas/mês para conta pessoal Free ([docs](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces)). **Hugging Face Spaces**: em 2026 conta grátis tem Static + até 2 Spaces ZeroGPU; `cpu-basic` para Docker/Gradio exige plano pago — não contar com ele. |

### O que não fazemos

- Vender licença, exclusividade, prioridade de roadmap ou acesso antecipado.
- Crowdfunding com brinde, sorteio ou "produto" que não existe.
- Aceitar verba pública para financiar código que não será liberado.
- Vender ou compartilhar dado de usuário; receber dado real de terceiro.
- Prometer recibo de doação dedutível sem entidade no Brasil que dê isso.
- Abrir captação de equity enquanto o projeto for de código aberto sem empresa separada.

## 6. O que cada real compra (marcos)

| Marco | Meta (R$) | O que destrava | Estado (2026-12-28) |
|---|---|---|---|
| **M0 — R$ 0** | 0 | CI pública com k3d de 3 nós + `verify.sh`; VM Oracle Always Free; KVM no host de desenvolvimento (base de referência, não hardware-alvo); demo via túnel | iniciado (a fazer) |
| **M1 — Nó 01** | **1.650** | 1 mini PC i5 6ª/7ª gen 8 GB + pente 8 GB SO-DIMM = 16 GB, SSD 240 GB, Gigabit — primeiro nó físico; medição de consumo real | aberto |
| **M2 — Cluster de homologação** | **5.200** | 3 nós iguais + switch Gigabit + cabos + proteção elétrica; primeira prova física de `rf=3` e restore drill | aberto |
| **M3 — Operação e 3-2-1** | **1.750** | 2 HDs externos de 1 TB + reserva de 12 meses de energia | aberto |

> **Por que o M1 é R$ 1.650 e não R$ 1.500** — é preço real de Mercado Livre em
> 2026-12-28: mini PC R$ 1.285 + pente de 8 GB **SO-DIMM** R$ 312 (não R$ 145).
> Valores fechados e links em [`hardware-desejavel.md`](hardware-desejavel.md).
>
> **M0 não custa nada e é o melhor argumento.** Edital, doador e empresa
> reagem a evidência executada: `verify.sh` verde em CI pública, consumo medido
> em Watts, e uma demo pública. Sem M0, o resto é pedido.

## 7. Onde o dinheiro fica e como é gasto

### 7.1. Escolha da entidade (decisão aberta — ver §11)

Enquanto não houver PJ do projeto, três caminhos estão sobre a mesa:

| Opção | Como funciona | Prós | Contras |
|---|---|---|---|
| **A — GitHub Sponsors em conta pessoal (PF)** | A conta do mantenedor recebe; tudo anotado e publicado | zero burocracia; Brasil é país de recebimento suportado | é renda da PF (tributável), não tem personalidade jurídica, não atende edital; limite de credibilidade para valores altos |
| **B — Open Collective com fiscal host** | Uma entidade sem fins lucrativos hospeda o coletivo; página pública mostra entradas, saldo e reembolsos | transparência nativa; contratos e notas em nome do host; **Open Source Europe** (Bélgica) pode assinar convênio para receber verba pública; taxa de 8% + taxas de pagamento em contribuições online, 10% para transferência bancária e para grants/doações dedutíveis ([página](https://opencollective.com/europe)); **Open Source Collective** (EUA, 501(c)(6)), mais de 3 mil projetos hospedados — conferir taxa vigente ([página](https://opencollective.com/opensource)) | taxa; não é entidade brasileira (pode complicar nota fiscal local e edital nacional) |
| **C — PJ no Brasil** | ME/Inova Simples (SP) ou associação sem fins lucrativos | permite edital FAPESP PIPE e nota fiscal local; mantém controle | custo contábil mensal; exige governança e reserva; decidir **só** se houver verba concreta à vista |

**Regra:** até a primeira meta de hardware, a opção **B** é a preferida para
transparência; se a prioridade virar edital brasileiro, abrir **C** com
contabilidade separada. **A** só como ponte de curto prazo.

### 7.2. Regras de caixa

1. **Duas caixas separadas**: `equipamento` (só compra de nó, SSD, RAM, disco,
   rede, proteção elétrica) e `operação` (energia, internet, domínio, eventuais
   serviços).
2. **Só se gasta com meta fechada** (P2). Compra exige: issue pública com
   justificativa, **três cotações** quando for possível, nota/recibo anexado e
   baixa no livro-caixa.
3. **Reserva mínima**: 3 meses de energia em caixa antes de comprar o próximo
   nó além do M1.
4. **Sobra de campanha**: se a meta fechar e sobrar, o excedente vai para a
   próxima meta em ordem (M2, M3). Se o projeto parar, o saldo vai para projeto
   de arquivo aberto equivalente escolhido publicamente, ou é devolvido
   proporcionalmente se o meio de pagamento permitir.
5. **Conflito de interesse**: quem decide a compra não compra de si mesmo; se
   houver fornecedor ligado a mantenedor, cotação tripla e registro público.
6. **Devolução individual**: pedido de devolução de doação pontual feito até
   30 dias após o aporte, enquanto a meta ainda não foi executada.

## 8. Prestação de contas

- **Livro-caixa público** em [`../seja-um-apoiador/README.md`](../seja-um-apoiador/README.md)
  (atualizado no mínimo mensalmente): data, valor, origem, destino, recibo,
  saldo por caixa.
- **Fechamento mensal** publicado em issue/atualização do repositório; anual
  consolidado com balanço, consumo elétrico medido e depreciação do parque.
- **Uso de fundos** documentado no §6 deste arquivo; qualquer gasto muda uma
  linha desse livro por PR com recibo.
- **Relatório técnico** do que o hardware permitiu provar (ex.: "com 3 nós,
  `rf=3` sobreviveu à morte do nó 2; restore drill levou X min") — o retorno
  para o apoiador é evidência, não brinde.
- **Anonimato**: apoiador pode pedir para aparecer como "anônimo"; o valor
  continua publicado sem nome.

## 9. Relação com o ONNI (produto comercial)

O ONNI é **consumidor** do datalake-doomsday, não o contrário:

- o ONNI importa o que o upstream tem de bom (núcleo `lakecore`, catálogo por
  `sha256`, ingestão idempotente, `verify.sh`, charts) e transforma em feature
  sua;
- o que for **genérico e corrigido** no upstream (bug, teste, doc, performance)
  volta sob Apache 2.0 — contribuição de volta, com `NOTICE` declarando a
  relação;
- o que for **camada de produto** (C-LLM, política por cargo, tela,
  orquestração) é do ONNI e não entra neste financiamento;
- **nenhum real** arrecadado aqui paga código que ficará fechado, e a marca
  ONNI não é usada como isca em campanha do projeto aberto;
- se o ONNI virar empresa, abre contabilidade e caixa próprios **antes** do
  primeiro real e assina contrato de contribuição com o projeto aberto.

## 10. Risco e limites deste modelo

- **Doação é irregular.** Por isso a prioridade de M0/M1 e a meta fechada: não
  se constrói operação que dependa de doação mensal antes de existir.
- **Edital tem prazo e enquadramento.** FAPESP exige parceiro institucional ou
  empresa em SP; NLnet exige dimensão europeia e proposta humana. Nenhum deles
  deve entrar no plano de caixa como receita garantida.
- **Nuvem grátis não é receita.** Pode mudar sem aviso (a Oracle cortou a
  oferta Ampere A1 pela metade em jun/2026). Serve para validar, não para
  hospedar o lake.
- **Energia não aparece no orçamento "zero".** Um nó ligado 24/7 custa
  ~R$ 20–25/mês; três custam o triplo. Quem doa hardware precisa saber que o
  projeto também participa da conta de luz.
- **Concentração.** Se uma única fonte passa de 25% do orçamento anual, aporte
  seguinte é recusado até reequilibrar (P6).

## 11. Decisões tomadas e decisões abertas

**Tomadas:**

| # | Decisão | Base |
|---|---|---|
| D1 | Financiamento não muda licença nem direção técnica | P1 |
| D2 | Meta fechada; não compra equipamento com campanha aberta | P2 |
| D3 | Livro-caixa público e fechamento mensal | P3 |
| D4 | Hardware antes de tempo/bolsa | §4, §6 |
| D5 | Zero dinheiro do projeto aberto em código fechado | P5 |
| D6 | Apoio em espécie entra no balanço | P4 |
| D7 | Doação de equipamento de 6ª/7ª geração é o caminho mais barato para chegar a 3 nós | §4, §5 |
| D8 | ONNI é consumidor; contribui de volta o genérico | §9 |
| D9 | Hardware financiado é comprável e padronizado; a máquina local é base de referência, não hardware-alvo | ADR-022, [`hardware-desejavel.md`](hardware-desejavel.md) |
| D10 | Metas refletem a cotação real do ML: M1 R$ 1.650, M2 R$ 5.200, M3 R$ 1.750 | [`hardware-desejavel.md`](hardware-desejavel.md) |

**Abertas (precisam de decisão):**

| # | Questão | Recomendação | Quando decidir |
|---|---|---|---|
| A1 | Entidade/fiscal host: PF via GitHub Sponsors, Open Collective (Open Source Europe) ou PJ no Brasil? | B (Open Source Europe) para transparência; abrir **C** só se edital exigir | **jan/2027** |
| A2 | Abrir campanha pública quando? | após M0 pronto (CI pública + demo) | fev/2027 |
| A3 | Parceiro institucional para a chamada FAPESP de Software Livre (22/02/2027) | articular com laboratório/universidade agora | **jan/2027** |
| A4 | Entrar no PIPE via ME/Inova Simples em SP? | só se houver intenção de tocar o ONNI como empresa | até **26/01/2027** |
| A5 | Regra de devolução na paralisação | saldo para projeto de arquivo aberto equivalente, após 12 meses | na abertura da campanha |
| A6 | Aceitar patrocínio de empresa que vende produto concorrente? | sim, se não exigir exclusividade nem fechamento | na abertura da campanha |
