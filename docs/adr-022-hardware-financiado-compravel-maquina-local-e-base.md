# ADR-022 — Hardware financiado é comprável; a máquina local é base de referência

**Status:** aceito

**Data:** 2026-12-28

---

## Contexto

O projeto roda hoje sobre duas máquinas que não são infraestrutura do projeto:
o host de desenvolvimento (`zoio`, Fedora, 16 threads, 31 GB, microk8s + KVM) e
um notebook de teste (`bacteria`). Elas serviram para desenhar, rodar KVM e
validar ideias.

Dois problemas:

1. **Disponibilidade.** Quando o financiamento (ADR-021) terminar, essas
   máquinas podem não estar mais disponíveis. O lake não pode depender delas
   para existir.
2. **Alvo errado.** O hardware-alvo do lake é 16 GB de RAM e ~500 GB de disco
   ([`arquitetura-v2.md` §9](arquitetura-v2.md)), comprável e substituível. As
   máquinas atuais não são esse alvo e não devem entrar no orçamento como se
   fossem.

Ao mesmo tempo, o financiamento precisa de **números concretos**: quanto custa
um nó, quanto custa um cluster `rf=3`, e de quais fornecedores e modelos. Sem
isso, a campanha vira um pedido vago.

## Decisão

1. **A máquina atual é base, não alvo.** O host de desenvolvimento e o notebook
   de teste são base de referência para o M0 (protótipo, KVM, CI, medição). O
   lake instalado e homologado roda no hardware financiado, sem depender deles.

2. **O hardware financiado é comprável e padronizado.** O alvo é linha
   corporativa recondicionada à venda no Mercado Livre (Dell OptiPlex, HP
   EliteDesk, Lenovo ThinkCentre), com critérios mínimos: x86_64 Core i5 de
   **6ª geração ou superior**, **16 GB DDR4** (ou 8 GB + slot livre para
   chegar lá), **SSD ≥ 240 GB**, **Ethernet Gigabit**, fonte inclusa,
   compatível com **Ubuntu Server 24.04** (Tier 1, ADR-002).

3. **Os preços-alvo moram em [`hardware-desejavel.md`](hardware-desejavel.md).**
   A página lista modelos, configuração, preço e link do anúncio com data de
   cotação, além do orçamento fechado por marco:
   - **M1 — Nó 01 (16 GB): R$ 1.650**
   - **M2 — Cluster `rf=3` (3 nós + switch + proteção): R$ 5.200**
   - **M3 — Operação e 3-2-1 (2 HDs externos + reserva de energia): R$ 1.750**

4. **A cotação é perecível.** Preço e estoque do Mercado Livre mudam; antes de
   cada compra valem as regras do ADR-021: **três cotações**, link e nota no
   livro-caixa, e atualização do histórico de cotações.

5. **Não se compra sucata de geração 1–3.** Desktops DDR3 de 2ª/3ª geração
   (ex.: ThinkCentre M91p a R$ 349, OptiPlex 7010 i5-3470 a R$ 690–729) só
   servem como laboratório descartável: não chegam a 16 GB com memória atual,
   consomem 2–3× mais energia e não têm AVX2.

## Alternativas rejeitadas

- **Nomear a máquina atual como "a máquina do projeto".** Rejeitada: cria
  dependência de um bem pessoal/de desenvolvimento que pode sumir, e mistura
  o que é base de teste com o que é infraestrutura financiada.
- **Deixar o hardware em aberto (só "doação de servidor").** Rejeitada: doação
  genérica não dá preço, não orienta o apoiador e atrai equipamento fora dos
  critérios (geração antiga, sem Gigabit, sem fonte).
- **Usar nuvem gratuita como hardware-alvo.** Rejeitada: não há `rf=3` físico,
  não há medição de consumo nem restore drill físico; e o free tier muda sem
  aviso (a Oracle cortou o Ampere A1 pela metade em jun/2026). A nuvem grátis
  fica no M0, como protótipo.
- **Comprar o mais barato disponível (geração 2/3).** Rejeitada: a diferença
  inicial é engolida por consumo elétrico, falta de AVX2 e limite de 16 GB em
  DDR3 antiga — além do risco de operar 24/7 em máquina de 2011.

## Consequências

- O financiamento passa a ter **catálogo fechado de compra** (modelo, preço,
  link, critério) e **metas atualizadas** (M1 R$ 1.650, M2 R$ 5.200, M3
  R$ 1.750), refletindo preços reais do Mercado Livre em 2026-12-28.
- Se a máquina base não estiver disponível, o lake continua funcionando: o
  hardware comprado é o mesmo modelo que qualquer apoiador pode comprar e
  doar.
- O M1 tem duas rotas equivalentes: **mini PC 8 GB + pente de 8 GB**
  (R$ 1.597, preferível pois garante 16 GB em dois módulos) ou **mini PC já
  com 16 GB** (R$ 1.901–2.133).
- `docs/financiamento.md` e `seja-um-apoiador/README.md` passam a apontar para
  `docs/hardware-desejavel.md` como fonte única de preços.
