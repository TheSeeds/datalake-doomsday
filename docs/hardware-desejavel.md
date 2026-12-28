# Hardware desejável — cotações de referência (Mercado Livre)

> **Status:** referência de compra · **Cotação:** 2026-12-28 · **Moeda:** BRL
>
> Preços do Mercado Livre mudam de um dia para o outro e estoque de
> recondicionado é finito. O que está aqui é **referência de orçamento**, não
> reserva de preço: antes de cada compra rodamos **três cotações** e anexamos o
> link e a nota ao livro-caixa.
>
> Regras de gasto: [`financiamento.md`](financiamento.md) · Página do apoiador:
> [`../seja-um-apoiador/README.md`](../seja-um-apoiador/README.md)

---

## 1. A máquina atual é base, não alvo

A máquina de desenvolvimento atual (host `zoio`, 16 threads, 31 GB, microk8s +
KVM) e o notebook de teste (`bacteria`) são **base de referência**:

- servem para escrever charts, subir VMs/KVM, rodar CI e medir — o **M0**;
- **não são** o hardware-alvo do lake e **não são necessárias** para o lake
  funcionar;
- quando o financiamento terminar, elas podem não estar mais disponíveis — e
  isso não pode derrubar nada. O hardware comprado com o financiamento precisa
  ser **autossuficiente**.

Por isso o alvo de compra é **comprável, padronizado e substituível**: linha
corporativa recondicionada (Dell OptiPlex, HP EliteDesk, Lenovo ThinkCentre),
à venda em quantidade no Mercado Livre por revendedores profissionais, com
peças de reposição padronizadas (SO-DIMM DDR4, SSD SATA/M.2, fonte da marca).

> **O critério não é o mais barato; é o mais barato que entrega 16 GB, SSD,
> Gigabit, fonte e Ubuntu 24.04.** Preço de máquina de 2011 não é economia:
> vira conta de luz e falta de AVX2.

---

## 2. Critérios mínimos (desejável)

| Critério | Desejável | Por quê |
|---|---|---|
| Arquitetura | **x86_64, Intel Core i5 de 6ª geração ou superior** (i5-6500 / i5-7500 / i5-8500T) | 4 núcleos, AVX2, suporte a Ubuntu 24.04, baixo consumo |
| RAM | **16 GB DDR4** ou 8 GB + **1 slot livre** (SO-DIMM nos Mini/Micro/Tiny; DIMM nos SFF) | engine `micro` = 16 GB ([`arquitetura-v2.md` §9](arquitetura-v2.md)) |
| Disco | **SSD ≥ 240 GB** (SATA ou M.2/NVMe) | SO + microk8s + imagens + metadados do Garage |
| Rede | **Ethernet Gigabit** (RJ-45 10/100/1000) | nó de cluster não pode depender de Wi-Fi/DHCP instável |
| Energia | Fonte inclusa; consumo típico **10–25 W** em idle | operação 24/7; conta de luz faz parte do custo |
| Sistema | compatível com **Ubuntu Server 24.04 LTS** (Tier 1 do ADR-002) | homologação |
| Procedência | vendedor com reputação, **nota fiscal** e garantia (mín. 3 meses) | recondicionado de revendedor, não de sucata avulsa |

**Não comprar / não aceitar:** geração 1–3 (DDR3), HD mecânico como disco de
sistema, equipamento sem fonte, sem Ethernet Gigabit, com defeito conhecido ou
sem possibilidade de teste.

---

## 3. Opções de nó — cotação de 2026-12-28

Todos são recondicionados de linha corporativa, vendidos no Mercado Livre.
Preços em reais, sem frete.

### 3.1. Mini/Micro/Tiny (preferidos: 1L, baixo consumo)

| Modelo | CPU | RAM | SSD | Preço | Link | Veredito |
|---|---|---|---|---|---|---|
| **HP EliteDesk 800 G2 Mini** (Bom) | i5-6500 (6ª) | 8 GB DDR4 | 240 GB | **R$ 1.285** | [anúncio](https://www.mercadolivre.com.br/mini-pc-hp-elitedesk-mini-800-g2-i5-6-ger-8gb-ddr4-ssd240-bom-recondicionado/p/MLB2020829973) | **Escolha M1.** +1 pente 8 GB → 16 GB; 4.3★, +50 vendidos |
| HP EliteDesk 800 G2 Mini (Excelente) | i5-6500 (6ª) | 8 GB DDR4 | 240 GB | R$ 1.299,99 | [anúncio](https://www.mercadolivre.com.br/mini-pc-hp-elitedesk-mini-800-g2-i5-6-ger-8gb-ddr4-ssd240-excelente-recondicionado/p/MLB2020829971) | mesmo nó, estado melhor; confirmar estoque |
| Lenovo ThinkCentre M910 Tiny | i5-6600T (6ª) | 8 GB DDR4 | 240 GB | R$ 1.499,99 | [anúncio](https://www.mercadolivre.com.br/mini-pc-lenovo-m-tiny-m910-intel-core-i5-8gb-de-ram-240gb-excelente-recondicionado/p/MLB2020830199) | alternativa; 2 slots SODIMM |
| Dell OptiPlex 3040 Micro | i5-6500T (6ª) | **16 GB** DDR4 | 256 GB | R$ 1.901 | [anúncio](https://www.mercadolivre.com.br/mini-pc-dell-optiplex-3040-micro-intel-core-i5-6500t-16-gb-de-ram-256-gb-/p/MLB44126045) | já vem com 16 GB; 4.6★ (57 avaliações); mais caro que comprar 8+8 |
| Dell OptiPlex 3060 Mini | i5-8500T (8ª) | **16 GB** | 240 GB | R$ 2.024 | [anúncio](https://www.mercadolivre.com.br/mini-pc-dell-optiplex-3060-intel-core-i5-240gb-excelente-recondicionado/p/MLB2020830405) | 8ª geração, 6 núcleos; melhor CPU |
| Lenovo ThinkCentre M900 Tiny | i5-6500T (6ª) | **16 GB** | 240 GB | R$ 2.133 | [anúncio](https://www.mercadolivre.com.br/mini-pc-lenovo-thinkcentre-m900-intel-core-i5-16gb-de-ram-240gb-excelente-recondicionado/p/MLB2040334953) | já 16 GB; 5.0★; +5 vendidos |
| **HP EliteDesk 800 G4 Mini** | **i5-8500T (8ª)** | **16 GB** | NVMe 256 GB | **R$ 2.279** | [anúncio](https://www.mercadolivre.com.br/cpu-mini-pc-hp-elitedesk-800-g4-core-i5-8ag-16gb-nvme-256gb/up/MLBU4121087263) | topo da lista: 6 núcleos, 16 GB, NVMe; dura mais anos |
| Lenovo ThinkCentre M910q Tiny | i5-7500T (7ª) | **16 GB** | 240 GB | R$ 2.299,99 | [anúncio](https://www.mercadolivre.com.br/mini-pc-lenovo-i5-7a-ger-m910q-16gb-ssd-240-win10-pro-excelente-recondicionado/p/MLB2020828669) | 7ª geração pronta para uso |
| Lenovo ThinkCentre M720q | i5-8500T (8ª) | **16 GB** | 240 GB M.2 | R$ 2.303,99 | [anúncio](https://www.mercadolivre.com.br/lenovo-thinkcentre-m720q-i58th-16gb-ssd-m2-240gb/up/MLBU4360639651) | 8ª geração; alternativa ao G4 |

### 3.2. SFF (gabinete pequeno, mais espaço interno)

| Modelo | CPU | RAM | SSD | Preço | Link | Veredito |
|---|---|---|---|---|---|---|
| **Dell OptiPlex 3050 SFF** (Bom) | **i5-7500 (7ª)** | 8 GB DDR4 DIMM | 240 GB | **R$ 1.499** | [anúncio](https://www.mercadolivre.com.br/cpu-dell-optiplex-3050-intel-core-i5-7500-8gb-ssd-240gb-w11-bom-recondicionado/p/MLB2045686442) | alternativa ao mini: aceita HD 3.5" e mais RAM; + numeroso no ML. Precisa de 1 pente DIMM de 8 GB (não SO-DIMM) |
| Dell OptiPlex 3050 SFF (Excelente) | i5-7500 (7ª) | 8 GB DDR4 | 240 GB | R$ 1.633 | [anúncio](https://www.mercadolivre.com.br/cpu-dell-optiplex-3050-intel-core-i5-7500-8gb-ssd-240gb-w11-excelente-recondicionado/p/MLB2045686438) | mesmo nó, estado melhor |
| HP EliteDesk 800 G3 Mini | i5 6ª | 8 GB | 240 GB | R$ 1.535 | [anúncio](https://www.mercadolivre.com.br/mini-pc-hp-elitedesk-800-g3-intel-i5-6-8gb-ram-240gb-ssd-1/p/MLB74556134) | meio de caminho; confirmar CPU exata no anúncio |

### 3.3. O que evitamos (conferência de preço)

| Item | Preço | Por que não |
|---|---|---|
| [Dell OptiPlex 7010 SFF i5-3470, 8 GB DDR3, SSD 120 GB](https://www.mercadolivre.com.br/computador-dell-optiplex-7010-intel-core-i5-3470-8gb-ddr3-ssd-120gb-windows-11-excelente-recondicionado/p/MLB2095444269) | R$ 729 (Excelente) / R$ 690 (Bom) | 3ª geração, DDR3; só chega a 16 GB com memória antiga; consome 2–3× mais; sem AVX2. Só como laboratório descartável |
| [Lenovo ThinkCentre SFF i5 1ª geração, 8 GB, SSD 240 GB](https://www.mercadolivre.com.br/pc-lenovo-thinkcentre-sff-i5-8gb-ssd-240-recondicionado/up/MLBU5577399465) | R$ 402 | 1ª geração (2009/2010); não serve para nó de cluster |
| PC "novo" de marca desconhecida sem NF/fonte de marca | R$ 846–1.086 | procedência e operação 24/7 duvidosas; só com NF, garantia e fonte identificada |
| Desktop 2ª geração (ex.: ThinkCentre M91p 8 GB/HD 320 GB) | R$ 349 | HD mecânico, DDR3, sem 16 GB; custo de luz e upgrade anula a economia |

---

## 4. Componentes e infraestrutura de apoio (cotação 2026-12-28)

| Item | Preço | Link | Quando usar |
|---|---|---|---|
| **RAM 8 GB DDR4-2666 SODIMM** — Kingston Fury Impact | **R$ 312,11** | [anúncio](https://www.mercadolivre.com.br/memoria-ram-para-notebook-kingston-fury-impact-kf426s15ib-8r-ddr4-sodimm-8gb-2666mhz/p/MLB28059499) | 2º pente para Mini/Micro/Tiny com 8 GB |
| RAM 8 GB DDR4-2666 SODIMM — Kingston ValueRAM | R$ 399,99 | [anúncio](https://www.mercadolivre.com.br/memoria-ram-kingston-8gb-2666mhz-notebook-kvr26s19s88-valueram/p/MLB18914708) | alternativa se Fury faltar |
| SSD 240 GB SATA — GBT S240 | R$ 246,39 | [anúncio](https://www.mercadolivre.com.br/ssd-gbt-s240-de-240-gb-sata-iii-interno-de-25/p/MLB47011844) | troca de HD/SSD pequeno |
| SSD 240 GB SATA — Kingston A400 (novo) | R$ 339,99 | [anúncio](https://www.mercadolivre.com.br/hd-ssd-240gb-sata-30-kingston-a400-500mbs-gravacao-350mbs/p/MLB23352211) | alternativa de marca conhecida |
| HD externo 1 TB USB 3.0 — Seagate Expansion | R$ 626 | [anúncio](https://www.mercadolivre.com.br/hd-externo-portatil-seagate-expansion-1tb-usb-30-preto/p/MLB51881747) | backup 3-2-1 (M3) |
| HD externo 1 TB USB 3.0 — Toshiba Canvio Basics | R$ 699 | [anúncio](https://www.mercadolivre.com.br/hd-externo-toshiba-canvio-basics-1-tb-portatil-usb-30-para-pc-e-notebook/p/MLB22636418) | alternativa de backup |
| Switch Gigabit 5 portas — TP-Link LS1005G | R$ 78,22 | [anúncio](https://www.mercadolivre.com.br/switch-tp-link-ls1005g-litewave-5-portas-gigabit-101001000mbps/p/MLB22256194) | cluster `rf=3` (M2) |
| Switch Gigabit gerenciável — TP-Link TL-SG105 | R$ 158 | [anúncio](https://www.mercadolivre.com.br/switch-de-mesa-tp-link-tl-sg105-5-portas-gigabit-101001000mbps/p/MLB12474488) | alternativa metálica com QoS/VLAN |
| Filtro de linha 6 tomadas com DPS — Clamper iClamper | R$ 87,99 | [anúncio](https://www.mercadolivre.com.br/iclamper-energia-6-tomadas-lcf-preto-filtro-de-linha-e-protetor-eletrico-dps-bivolt/p/MLB53979443) | proteção elétrica dos nós |

**Memória por máquina:** os Mini/Micro/Tiny usam **SO-DIMM** (notebook); os SFF
(i5-7500) usam **DIMM** (desktop). Não são intercambiáveis — confirmar no
manual do modelo antes de comprar o pente extra.

---

## 5. Orçamento fechado por marco (com a cotação de 2026-12-28)

### M1 — Nó 01 · meta **R$ 1.650**

| Item | Valor |
|---|---|
| HP EliteDesk 800 G2 Mini i5-6500, 8 GB, SSD 240 GB (Bom) | R$ 1.285,00 |
| Kingston Fury 8 GB DDR4-2666 SO-DIMM | R$ 312,11 |
| **Subtotal** | **R$ 1.597,11** |
| Folga para frete / variação de SKU | ~R$ 53 |
| **Meta M1** | **R$ 1.650** |

Alternativa sem upgrade: **Dell OptiPlex 3040 Micro 16 GB** (R$ 1.901) ou
**ThinkCentre M900 Tiny 16 GB** (R$ 2.133) — chega pronto, custa R$ 300–500 a
mais.

### M2 — Cluster de homologação `rf=3` · meta **R$ 5.200**

| Item | Valor |
|---|---|
| 3 × (HP EliteDesk 800 G2 Mini + 8 GB SO-DIMM) = 3 × R$ 1.597,11 | R$ 4.791,33 |
| Switch TP-Link LS1005G 5 portas Gigabit | R$ 78,22 |
| Filtro de linha Clamper 6 tomadas DPS | R$ 87,99 |
| 3 cabos Ethernet (estimativa) | ~R$ 60,00 |
| **Subtotal** | **R$ 5.017,54** |
| Folga (~4%) | ~R$ 180 |
| **Meta M2** | **R$ 5.200** |

### M3 — Operação e 3-2-1 · meta **R$ 1.750**

| Item | Valor |
|---|---|
| 2 × HD externo 1 TB USB 3.0 (Seagate Expansion) | R$ 1.252,00 |
| Reserva de 12 meses de energia do cluster (≈ 45 kWh/mês × R$ 0,90/kWh) | ~R$ 470,00 |
| **Meta M3** | **R$ 1.750** |

---

## 6. Checklist antes de comprar

- [ ] **Três cotações** anexadas à issue da compra (link + preço + data).
- [ ] Confirmar com o vendedor: **CPU exata**, geração, **RAM em 1 ou 2
      pentes** (1×8 GB deixa slot livre — preferível), saúde do SSD (SMART),
      **fonte inclusa**, **NF**, garantia e prazo de devolução.
- [ ] Confirmar que é **Ethernet Gigabit** (não 100 Mbps).
- [ ] Preferir `Bom`/`Excelente` (selo recondicionado) a `Aceitável`.
- [ ] Registrar no livro-caixa (`seja-um-apoiador/README.md`) com link do
      anúncio, valor pago e recibo; atualizar o saldo.
- [ ] Na chegada: foto, número de série, SMART do SSD, teste de `memtest`
      rápido, `install.sh` + `verify.sh` em Ubuntu 24.04 e medição de consumo
      em Watts com medidor de tomada.
- [ ] Atualizar esta página com o preço efetivamente pago e a data.

---

## 7. Histórico de cotações

| Data | M1 (meta) | M2 (meta) | M3 (meta) | Observação |
|---|---|---|---|---|
| 2026-12-28 | R$ 1.650 | R$ 5.200 | R$ 1.750 | primeira cotação; fonte: anúncios ML listados acima |
