# Instalação do datalake-doomsday no notebook HP (nó do lake)

Este documento guia a instalação do lake num **notebook HP mais modesto** — a
máquina que será o **nó do lake** (não o dev-env). Os discos do lake já estão
**formatados e prontos** (ver `inventario-discos.md`); basta plugá-los.

> O dev-env (este PC, `zoio`) é só preparação. Os dados vivem nos discos. O
> notebook HP torna-se dono do armazenamento quando recebe os discos por UUID.

## 1. Pré-requisitos do notebook HP

| Requisito | Valor | Observação |
|---|---|---|
| SO | Ubuntu Server 24.04 (Tier 1, ADR-002) | homologado offline/online |
| RAM | mín. 8 GB (`--engine micro`) / 16 GB (`standard`) | engine `micro` para máquina modesta |
| Disco do SO | mín. 30 GB livres | p/ sistema + microk8s + Garage meta |
| Internet | opcional (bundle offline ou online) | `install.sh --fonte offline` sem rede |

## 2. Preparar os discos (plug-and-play)

1. Plugue os discos XFS `doomsday-0/1/2` e o `drop` (exFAT) no notebook.
2. Crie os pontos de montagem e adicione ao `/etc/fstab` **por UUID** (nunca
   `/dev/sdX`, pois a letra muda entre máquinas):

```bash
sudo mkdir -p /mnt/lake/disc0 /mnt/lake/disc1 /mnt/lake/disc2 /mnt/lake/drop
```

Adicione ao `/etc/fstab`:
```fstab
UUID=c4a5007c-e64b-442d-970d-7204587c4d53  /mnt/lake/disc0  xfs   defaults,noatime,nofail 0 2
UUID=770647a6-4838-4c1b-bfb6-56245f859352  /mnt/lake/disc1  xfs   defaults,noatime,nofail 0 2
UUID=4be61d55-acfa-43f4-bbc4-fb22e68ee789  /mnt/lake/disc2  xfs   defaults,noatime,nofail 0 2
UUID=6BCE-3703                             /mnt/lake/drop   exfat defaults,noatime,nofail 0 2
```

Monte e confirme:
```bash
sudo mount -a
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINT
```

## 3. Instalar o lake (repo env)

```bash
git clone https://github.com/TheSeeds/datalake-doomsday-env  # ou bundle offline
cd datalake-doomsday-env

# online (máquina com internet):
sudo bash install.sh --engine micro

# offline (sem internet — monte o bundle antes):
sudo bash install.sh --fonte offline --engine micro
```

Depois:
```bash
sudo bash verify.sh          # verificação completa
sudo bash verify.sh --rapido # sem teste de disco do Garage
```

## 4. Apontar o Garage para os discos

Os discos `doomsday-0/1/2` são o armazenamento do Garage (ADR-003/018):
- `doomsday-0` → `data/` do Garage (blocos de objeto, raw)
- `doomsday-1` → espelho/backup (3-2-1)
- `doomsday-2` → derivados/ferramentas
- `drop` → zona de chegada (exFAT, interop)

Configure no Garage:
```bash
sudo bash scripts/garage-layout.sh   # layout assign + apply
```

## 5. Flags de segurança (ADR-018)

- `nofail` no fstab → o lake sobe mesmo sem um disco.
- Nunca `/dev/sdX` em scripts/fstab.
- Disco com erro de leitura → **sai** do lake para quarentena (não formatar).
- USB: discos em porta USB-A direta (480M+), nunca hub MW7211 (12M).

## Referências
- `docs/inventario-discos.md` — UUIDs e papéis de cada disco.
- ADR-018, ADR-019, `docs/instalacao.md` e `install.sh` do repo env.
---

## Emenda (2026-11-29) — versão escolhida: Ubuntu 26.04

O notebook HP receberá **Ubuntu Server 26.04 LTS "Resolute" (Tier 2)** a partir
do pendrive disponível. Aceito pelo operador (não há pendrive 24.04).

**Ressalva operacional:** o projeto homologa 24.04 como Tier 1 (ADR-002). Ao
instalar o lake no 26.04, validar com `verify.sh`; se quebrar, o caminho é
instalar 24.04 (o que quebra no Tier 2 é desvio, não bug — regra ADR-002).
