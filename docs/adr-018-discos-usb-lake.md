# ADR-018 — Disco externo USB como nó de armazenamento: padrões e caso de uso real

**Status:** proposta (não aprovada) — **adiada por decisão explícita em 2026-12-29**

> **Emenda de status (2026-12-29):** decisão do maintainer: **adiar a aprovação
> até que exista a máquina física do lake**. Racional: os *padrões* deste ADR
> (XFS, label + UUID + `nofail`, USB-A direta, gate `smartctl`, organização por
> tipo) já estão cumpridos no disco real em uso (`doomsday-0` montado em
> `/srv/lake/raw`); o que *pendia* era a premissa de topologia (lake em VM/máquina
> própria com USB passthrough) — e essa mudança só faz sentido quando o hardware
> alvo existir. Enquanto lá: o lake segue no `zoio` (dev-env), `rf=1`, com este
> ADR como desenho-alvo. Aprovar sem o hardware seria aprovar uma topologia não
> exercitada. Reavaliar na chegada da máquina física — aí o ADR vira especificação
> de instalação, não mais proposta.

**Data:** 2026-11-28

---

## Contexto

O datalake-doomsday nasceu com a arquitetura v2 assumindo "nós de 16–32 GB de RAM
e ~500 GB de disco". No mundo real porém o hardware disponível para este projeto é
diferente: **quatro discos de notebook (2,5") reaproveitados em cases USB**, somando
quase 2 TB.

Uma premissa corrigida neste ADR: **o `zoio` (a máquina onde este documento foi
escrito) é o *dev-env*, não o nó do lake.** O lake roda em outra máquina física,
ou, **por enquanto**, em uma **VM dentro do `zoio`** — o `zoio` tem KVM disponível
(`/dev/kvm` acessível), 16 threads (i7-11800H, `vmx` presente) e 31 GB de RAM, o
que comporta uma VM de lake confortável. Os discos USB são o armazenamento do
lake, não do dev-env.

Este ADR documenta, com medições reais feitas em 2026-11-28, o que funciona e o que
não funciona nesse hardware, e fixa os padrões de filesystem, montagem e
organização dos discos para o lake. Ele **não** substitui a arquitetura v2 — ele a
aterrissa no caso de uso real de hardware de baixo custo.

---

## Inventário real medido

| disco | modelo | tamanho real | case (bridge) | via | velocidade negociada | estado |
|---|---|---|---|---|---|---|
| `sda` | Samsung HM500JI | 465,8 GB | Super Top M6116 (`14cd:6116`) | USB-A direta | 480 Mbit/s | ⚠️ erros de leitura (setores) |
| `sdc` | Seagate ST9250410AS | 232,9 GB | Initio INIC-1618L (`13fd:0840`) | USB-A direta | 480 Mbit/s | ⚠️ timeout de leitura; partição sem FS |
| — | Samsung S2 Portable (HM641JX) | 596,2 GB | case Samsung | hub → USB-C | **12 Mbit/s** | ❌ lento via hub |
| — | microSD (leitor SY-T18 `14cd:1212`) | variável | embutido no hub Super Top | hub USB-C | 480 Mbit/s | ✅ leitor funcional |
| `nvme0n1` | IM2P33F8A-001TD | 953,9 GB | interno | NVMe | — | ✅ sistema/estado |

**Total de armazenamento externo disponível: ~1,3 TB confirmados + Samsung S2 (596 GB)
resgatável de um link lento.**

---

## Medições e fatos do hardware (2026-11-28)

### Descoberta 1: os hubs "USB 2.0" MW7211 (`0a05:7211`) são full-speed de 12 Mbit/s

- O chip é um **Micov MW7211** — hub USB 2.0 *full-speed* (12 Mbit/s), não
  *high-speed* (480 Mbit/s). O descritor se anuncia como "USB2.0 HUB", mas o
  protocolo é 12 Mbit/s.
- **Consequência:** qualquer disco Plugado atrás dele negocia **12 Mbit/s
  (~1 MB/s)**. Medido: o Samsung S2 atrás do hub ficou em `speed=12M`.
- **Padrão fixado:** os hubs MW7211 servem **somente para periféricos de baixa
  velocidade** (teclado, mouse, receptor wireless, pendrive). **Nunca** para disco
  do lake. Exige-se hub high-speed (480M) ou USB 3.x (5G) para qualquer disco.

### Descoberta 2: a porta USB-C do `zoio` é `usb_capability: [usb2]`

- O sysfs do Type-C (`/sys/class/typec/port0/`) mostra:
  `usb_capability: [usb2]`, `power_role: source`, `data_role: host`,
  `usb_power_delivery_revision: 2.0`.
- **Consequência:** a porta USB-C **não oferece** modo USB 3.x. Ela entrega no
  máximo 480 Mbit/s — e, medido na prática, **não sustenta hub + HD de 2,5"**:
  cada tentativa de enumerar um disco atrás do hub entra em loop de reset
  (`new high-speed USB device number N` a cada segundo, contador estourando 127 e
  reiniciando).
- **Padrão fixado:** a USB-C é reservada para **leitores de cartão e periféricos
  leves**; discos do lake vão **sempre na USB-A direta**. Para mais portas de
  disco, o único caminho aceito é **hub com fonte própria** (energia externa).

### Descoberta 3: disco direto na porta USB-A = 480 Mbit/s garantido

- O case Super Top M6116 (`sda`) e o Initio INIC-1618L (`sdc`), ambos plugados
  direto na USB-A, negociam **480 Mbit/s** (~30–35 MB/s reais), que é o teto de
  qualquer case USB 2.0.
- **Padrão fixado:** disco do lake, quando conectado, fica em **porta USB-A
  direta** — nunca atrás de hub sem fonte.

### Descoberta 4: saúde dos discos é o fator decisivo

- `sda` apresentou `critical medium error` em setores variados (ex.: setores
  668869912, 666225920, 510072066) — **indício de bad blocks em evolução**.
- `sdc` apresentou `DID_TIME_OUT` (30 s) e `DID_ABORT` (96 s) na mesma LBA
  (`0x1d1c5880`), repetidos — **indício de setor/trilha com problema**, e a
  partição `sdc1` não expõe filesystem reconhecível.
- **Padrão fixado:** **nenhum disco entra no lake sem `smartctl` saudável**.
  Exige-se `Reallocated_Sector_Ct` estável, `Current_Pending_Sector = 0` e
  nenhum `Medium Error` recente no `journalctl`. Disco com erro de leitura em
  produção é **candidato a backup imediato, não a formatura**.

---

## Padrões adotados (a parte que precisava ser documentada)

### Filesystem

| volume | papel | filesystem | por quê |
|---|---|---|---|
| `data/` (blocos do Garage) | armazenamento de objetos S3 | **XFS** | recomendação do próprio Garage (docs/arquitetura-v2.md §4.1): "EXT4 tem limites que o Garage não contorna". XFS escala em milhões de objetos, extents grandes, escrita paralela. |
| `meta/` (LMDB do Garage) | metadados quentes | XFS em SSD/NVMe | recomendação oficial do Garage; 5–10 GiB |
| catálogo PostgreSQL | metadados do catálogo | ext4 (padrão do PG) | sem requisito especial; ext4 é suficiente e testado |
| `drop/` (ingestão) | zona de chegada | exFAT (se removível) ou XFS (se fixo) | interop com máquinas sem Linux; para cartão/pendrive, exFAT é o formato mais portável. |

### Montagem (imune a bagunça de letra de device)

**No nó do lake** (máquina física ou VM), todo disco do lake ganha **label**
fixo e montagem por **UUID**:

- `mkfs.xfs -L doomsday-data-0 /dev/sdX1`
- `/etc/fstab` com `UUID=... /mnt/lake/disc0 xfs defaults,noatime,nofail 0 2`
- O namespace de montagem é **estável e declarado**:

```text
/mnt/lake/disc0   → doomsday-data-0
/mnt/lake/disc1   → doomsday-data-1
/mnt/lake/disc2   → doomsday-data-2
/mnt/lake/disc3   → doomsday-data-3
```

- `nofail` é obrigatório: o lake sobe com disco ausente, sem travar o boot.
- Nunca usar `/dev/sdX` em fstab/scripts (muda a cada boot).
- **No dev-env (`zoio`) os discos do lake não são montados** — passam por USB
  passthrough para a VM, ou ficam em `/mnt/lake/discN` apenas como ponte de
  desenvolvimento (nunca como home dos dados).

### Organização do disco (papel no lake)

A arquitetura v2 define três buckets (`raw`, `derived`, `backup`) no Garage, e o
3-2-1 mínimo (`raw/` no Garage + cópia em disco externo + backup do catálogo).
Neste hardware, o papel de cada disco é:

| disco (label) | papel no lake | conteúdo |
|---|---|---|
| `doomsday-data-0` | **nó de dados** (Garage `data/`) | blocos de objeto S3, XFS |
| `doomsday-data-1` | **espelho/backup externo** | cópia periódica do `raw/` (3-2-1: a "cópia em disco externo") |
| `doomsday-data-2` | **derivados + ferramentas** | Parquet, extrações, índices (regenerável) |
| `doomsday-data-3` | **reserva/quarentena** | pendências de `drop/`, quarentena de disco suspeito, staging |

> Regra do projeto (arquitetura-v2.md §4.1): com `rf=1` (um nó), `raw/` **não**
> recebe nada insubstituível. Este arranjo de discos é honesto com isso: o disco 1
> é o que permite subir o `rf` para 2 sem esperar o terceiro nó físico.

---

## Caso de uso especificado (com esses 4 discos)

**Cenário:** o `zoio` é o **dev-env** (não o lake). O nó do lake é outra máquina
física ou, enquanto ela não chega, uma **VM KVM dentro do `zoio`** com os discos
USB passados por *USB passthrough* (ou montados no host e servidos como volumes).
Quatro discos de notebook em cases USB são o armazenamento externo do lake. Sem
internet garantida, sem cluster, orçamento ~zero.

**Fluxo de uso:**
1. `drop/` recebe arquivos (pendrive, cartão, notebook velho, máquina sem rede) —
   zona de chegada naquele disco ou cartão reservado.
2. Ingestão leva de `drop/` → Garage (`raw/{origem}/{tipo}/{YYYY}/{MM}/{DD}/{sha256}`),
   com metadados no PostgreSQL.
3. O `raw/` vive no `doomsday-data-0` (XFS). O `backup/` do catálogo vai diariamente para o
   `doomsday-data-1`. Derivados (Parquet) ficam no `doomsday-data-2`.
4. O `doomsday-data-3` é reserva: recebe quarentena (disco suspeito), staging de migração e
   crescimento do `raw/` quando o `doomsday-data-0` encher.

**Modo VM (enquanto não há máquina física):**
- `virt-install` cria a VM do lake com o tamanho que o `zoio` aguenta
  (ex.: 8–12 vCPU, 16–24 GB de RAM) — o `zoio` tem folga (31 GB, 16 threads).
- Os discos USB entram na VM por **USB passthrough** (o case USB inteiro passa
  para a VM; o host dev-env não monta esses discos) — garante que o lake tem
  domínio exclusivo sobre o armazenamento, como teria numa máquina física.
- Alternativa aceita: disco montado no host em `/mnt/lake/discN` e servido à VM
  como virtio-blk. Menos fiel (o host enxerga o dado), aceito só em dev.

**Restrições operacionais (medidas, não teóricas):**
- velocidade de cada disco: ~30–35 MB/s (480 Mbit/s). Uma cópia de 100 GB = ~50 min.
- 4 discos em paralelo = ~120–140 MB/s agregado.
- disco com erro de leitura **sai** do lake para quarentena (`doomsday-data-3`) e recebe
  `smartctl` antes de qualquer uso.
- a USB-C e os hubs MW7211 **não** participam do caminho de dados do lake
  (ver medições acima).

---

## Alternativas rejeitadas

- **ext4 para `data/` do Garage.** O próprio projeto (arquitetura-v2.md §4.1)
  documenta que "EXT4 tem limites que o Garage não contorna" — beirando-se nessa
  recomendação, `data/` fica XFS.
- **ZFS/Btrfs como filesystem único dos discos.** Em hardware de 2,5" USB 2.0,
  o overhead de checksum/CoW desperdiça o pouco de I/O que o link dá; XFS é mais
  barato e suficiente para o papel de blobs (o Garage já faz integridade).
- **RAID (mdadm) sobre os 4 discos USB.** RAID por USB é frágil (o link cai, o
  array degrada; um disco que some vira evento). O projeto valoriza simplicidade e
  o 3-2-1 via cópia é mais honesto que RAID sobre USB.
- **Usar a porta USB-C com hub para discos.** Medido: a porta não fornece corrente
  para hub + HD e entra em loop de enumeração. Rejeitada por evidência.
- **Hubs MW7211 ("USB2.0 HUB") para discos.** Medido: 12 Mbit/s. Rejeitados por
  evidência — ficam para periféricos.

---

## Consequências

1. Todo disco novo do lake passa pelo **gate de saúde**: `smartctl -a`, sem
   `Current_Pending_Sector`, sem erros `Medium Error` recentes.
2. Todo disco do lake é formatado **XFS** (ou exFAT em zona `drop/` removível)
   com **label** estável e **montagem por UUID** em `/mnt/lake/discN` com
   `nofail`.
3. O inventário de discos e a atribuição de papéis (`doomsday-data-0`…`3`) ficam
   versionados neste documento, atualizados a cada alta/baixa de disco.
4. Enquanto o lake for single-node (`rf=1`), o `doomsday-data-1` (espelho) é o que
   sustenta a promessa 3-2-1 da arquitetura; o aterrissamento em `rf=3` continua
   sendo o alvo, mas agora com um caminho de armazenamento real e testado.
5. **Dev-env ≠ lake.** O `zoio` serve para desenvolver e validar; o armazenamento
   do lake vive no nó do lake (máquina física ou VM via USB passthrough). O
   dev-env não é dono do dado, e os discos do lake não são home de dados no dev-env.

---

## Referências

- `docs/arquitetura-v2.md` — §2 (eixos), §4.1 (Garage: meta/data, XFS), §4.2
  (buckets), §11 (operação e 3-2-1), §12 (crescimento 1→N).
- `docs/decisoes.md` — ADR-003 (Garage), ADR-005 (rf antes do dado), ADR-013
  (ingestão), ADR-017 (ambiente de execução).
- Medições de hardware de 2026-11-28 (sysfs USB, `lsusb -t`, `journalctl -k`,
  `lsblk`, `blkid`).

---

## Emenda (2026-11-29) — Organização por tipo de conteúdo no disco

Após recuperar e formatar o `doomsday-0`, a estrutura de pastas foi reorganizada
da herança de "home de sistema" (Desktop, Documentos, Pictures...) para **pastas
por tipo de conteúdo**, na raiz de cada disco do lake:

```
/mnt/lake/discN/
├── texto/      # documentos, livros, manuais, pdfs, odts
├── imagem/     # fotos, imagens, wallpapers
├── video/      # filmes, vídeos, câmeras
├── audio/      # músicas, áudios
├── codigo/     # projetos, apps, fontes
├── binarios/   # instaladores, zips, executáveis
└── internet/   # snapshot de web (Markdown+imagem, ADR-019)
```

**Regras:**
- Conteúdo de backups/outros sistemas que foi "varrido" mantém **prefixo de
  origem** dentro da categoria (ex.: `texto/bacteria-Documentos/`) para preservar
  a procedência.
- A reorganização é por **movimentação** (não apaga nada); é reversível.
- A captura de dados permanece por UUID; o layout **humano** é por tipo; o
  catálogo (PostgreSQL) é a fonte de verdade semântica (ADR-004/014).
