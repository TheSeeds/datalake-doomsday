# Seja um apoiador do datalake-doomsday

> **O que é:** um data lake resiliente, 100% software livre (Apache 2.0), que
> instala **sem internet** em hardware modesto (16 GB de RAM, ~500 GB de disco)
> e cresce por adição de nó. O dado bruto é o ativo: `raw/` imutável,
> idempotente por `sha256`; catálogo com proveniência obrigatória; **conversa
> com os próprios dados** via SQL read-only; backup **provado** por restore
> drill.
>
> **Como ele existe:** o código e a arquitetura já estão públicos (v1.0.0).
> O que falta é **infraestrutura física de homologação** — para provar `rf=3`,
> restaurar um backup de verdade e medir o consumo de um nó sempre-ligado.
> É isso que este programa financia.

**Visão completa e regras:** [`docs/financiamento.md`](../docs/financiamento.md) ·
**Hardware desejável e cotações:** [`docs/hardware-desejavel.md`](../docs/hardware-desejavel.md) ·
**ADR:** [`docs/adr-021-financiamento-aberto-e-transparencia.md`](../docs/adr-021-financiamento-aberto-e-transparencia.md)

---

## Meta corrente — M1: Nó 01 (16 GB)

| | |
|---|---|
| **Meta** | **R$ 1.650** |
| **Arrecadado (2026-12-28)** | **R$ 0** |
| **Falta** | R$ 1.650 |
| **O que compra** | 1 mini PC usado de 6ª/7ª geração (i5 8 GB, SSD 240 GB, Gigabit) + 1 pente de 8 GB DDR4 SO-DIMM para chegar a 16 GB |
| **O que destrava** | Primeiro nó físico sempre-ligado: mede consumo real (Watts), roda `install.sh`/`verify.sh`, exercita backup e restore |

> **O hardware financiado é o alvo; a máquina local é só base de referência.**
> Se o host de desenvolvimento sumir, o lake instalado no hardware comprado
> continua funcionando. Modelos, preços e links: [`docs/hardware-desejavel.md`](../docs/hardware-desejavel.md).

> Esta página é atualizada a cada aporte, com recibo no livro-caixa abaixo.
> **Os canais de pagamento (fiscal host) estão em definição em janeiro/2027**
> — ver decisão A1 em `docs/financiamento.md`. Enquanto isso, para reservar o
> seu nome ou doar equipamento, abra uma issue com o título
> **"Quero apoiar"**.

---

## Formas de apoiar

### 1. Doar equipamento (o caminho mais barato e mais rápido)

**Procuramos:** mini PC / desktop pequeno corporativo de **6ª ou 7ª geração**
(Dell OptiPlex 3050/5050/7050, HP EliteDesk 800 G2/G3, Lenovo ThinkCentre
M900/M910) — e, se houver, de 8ª geração. É a faixa que as empresas estão
aposentando em 2026 por não rodar Windows 11 oficialmente.

**Requisitos mínimos:**

- x86_64, **Core i5 de 6ª geração ou superior**, **Ethernet Gigabit** (Wi-Fi não basta para nó)
- **16 GB de RAM** ou 1 slot livre para chegar lá (DDR4 — SO-DIMM nos Mini/Micro/Tiny, DIMM nos SFF)
- SSD de **≥ 240 GB** incluso (equipamento sem disco só é aceito se houver SSD compatível no mesmo lote)
- **fonte de alimentação inclusa**, equipamento ligando e sem defeito conhecido
- compatível com **Ubuntu Server 24.04 LTS** (nosso Tier 1 de homologação)

**Como doar:** abra uma issue `Doação de equipamento` com modelo, geração,
RAM, disco, cidade e fotos. Respondemos com endereço e termo simples de
doação (com recibo de entrada). Não prometemos recibo de dedução fiscal — não
temos entidade brasileira que permita isso hoje.

### 2. Doar tempo

- Testar o `install.sh`/`verify.sh` em máquina limpa (Ubuntu 24.04) e relatar.
- Revisar ADRs, documentação e tradução para inglês.
- Escrever um módulo de extração (`extract-text`, `maps`, …) conforme o
  registro de módulos da [arquitetura v2](../docs/arquitetura-v2.md).
- Divulgar: um post sobre o projeto, um talk em meetup/universidade já vale.

### 3. Doar dinheiro

| Cota | Valor | O que paga |
|---|---|---|
| **Café** | R$ 10–25/mês | energia de um nó por alguns dias |
| **Luz de um nó** | R$ 25/mês | energia de 1 nó 24/7 |
| **Meia máquina** | R$ 750 | metade de um nó 16 GB |
| **Um nó** | R$ 1.650 | o Nó 01 inteiro (mini PC 8 GB + pente 8 GB SO-DIMM → 16 GB) |
| **Cluster `rf=3`** | R$ 5.200 | 3 nós 16 GB + switch Gigabit + cabos + proteção elétrica |
| **Empresa apoiadora** | R$ 500–3.000/ano | cota simbólica; menção pública opcional |

**Nenhuma contrapartida compra licença, exclusividade ou prioridade de
roadmap.** O que oferecemos a todo apoiador: nome na lista (se quiser),
relatório mensal de uso e gastos, convite para a demo e crédito público.

---

## Para onde vai cada real

| Marco | Meta | O que destrava | Estado |
|---|---|---|---|
| **M0** | R$ 0 | CI pública com k3d de 3 nós + `verify.sh`; VM Oracle Always Free; demo pública | em andamento |
| **M1 — Nó 01** | R$ 1.650 | 1 mini PC i5 6ª/7ª gen 8 GB + pente 8 GB SO-DIMM (16 GB), SSD 240 GB | **aberto** |
| **M2 — Cluster `rf=3`** | R$ 5.200 | 3 nós + switch Gigabit + cabos + proteção elétrica | aberto |
| **M3 — Operação e 3-2-1** | R$ 1.750 | 2 HDs externos 1 TB + reserva de 12 meses de energia | aberto |

Regras: **meta fechada** (não se compra meia máquina), **livro-caixa
público**, **três cotações** em toda compra, **nenhuma fonte > 25%** do
orçamento anual, **zero dinheiro em código fechado**.

---

## Livro-caixa

> Formato: data · origem · valor · destino · recibo · saldo.
> Atualizado no mínimo mensalmente. Dados pessoais ficam tarjados; o valor
> sempre é público.

| Data | Origem | Valor (R$) | Destino | Recibo | Saldo — caixa `equipamento` | Saldo — caixa `operação` |
|---|---|---|---|---|---|---|
| 2026-12-28 | abertura | 0,00 | — | — | 0,00 | 0,00 |

> **Previsão de gastos do M1 (cotação 2026-12-28, Mercado Livre — detalhes em
> [`docs/hardware-desejavel.md`](../docs/hardware-desejavel.md)):** mini PC
> HP EliteDesk 800 G2 Mini i5-6500, 8 GB DDR4, SSD 240 GB — **R$ 1.285**;
> pente de 8 GB DDR4-2666 **SO-DIMM** (Kingston Fury Impact) — **R$ 312,11**;
> subtotal **R$ 1.597,11** + folga de frete/variação ~R$ 53 → meta **R$ 1.650**.
> Alternativas já com 16 GB: Dell OptiPlex 3040 Micro — R$ 1.901; Lenovo
> ThinkCentre M900 Tiny — R$ 2.133; HP EliteDesk 800 G4 Mini i5-8500T
> 16 GB/NVMe — R$ 2.279.

---

## O que não fazemos

- Não fechamos código, não vendemos licença nem prioridade de feature.
- Não usamos o nome ONNI para captar neste programa — o ONNI é produto
  comercial separado, consumidor do projeto aberto, e tem caixa próprio.
- Não aceitamos dado real de terceiro para dentro de laboratório de
  homologação.
- Não pedimos dinheiro para marketing, brinde ou evento.

---

## Por que o `datalake-doomsday` importa

- **Preserva antes de processar:** qualquer arquivo entra, o original nunca é
  substituído.
- **Funciona sem internet:** instalador offline homologado em Ubuntu 24.04 sem
  rede.
- **Prova o que promete:** backup com restore drill que compara contagem e
  md5; `verify.sh` com 12 verificações que exercitam o caminho real.
- **É para hardware modesto:** alvo de 16 GB de RAM; cresce adicionando nós.
- **É aberto de verdade:** Apache 2.0, auditorável, sem lock-in.

Apoiar é tornar possível a próxima prova.
