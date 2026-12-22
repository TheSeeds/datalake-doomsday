# Inventário de discos do datalake-doomsday (2026-11-29 · atualizado)

Padrão ADR-018: formatação com partição única, label estável, montagem por UUID.
Este documento é a **fonte de verdade** dos discos. O lake (nó) será instalado
num **notebook HP mais modesto** — este PC é só o dev-env de preparação.

## Discos formatados (estado final)

| Label | Modelo | Tamanho | Filesystem | UUID | Papel | Conteúdo |
|---|---|---|---|---|---|---|
| `doomsday-0` | SAMSUNG HM500JI | 465,8G | XFS | `c4a5007c-e64b-442d-970d-7204587c4d53` | base/nó de dados (raw) | **dados organizados por tipo** (texto/imagem/video/codigo/...) + internet/ vazio |
| `doomsday-1` | SAMSUNG HM641JX | 596,2G | XFS | `770647a6-4838-4c1b-bfb6-56245f859352` | armazenamento do lake | **estrutura por tipo criada** (vazio) |
| `doomsday-2` | WDC WD3200BEVT | 298,1G | XFS | `4be61d55-acfa-43f4-bbc4-fb22e68ee789` | armazenamento do lake | **estrutura por tipo criada** (vazio) |
| `doomsday-drop` | ST9250410AS | 232,9G | exFAT | `6BCE-3703` | zona de troca/chegada | exFAT (legível por qualquer SO); FS label=`drop` |

> Nota: o `doomsday-0` é a base já populada (backup do coisinhas restaurado + organização por tipo).
> Os discos 1, 2 e drop foram formatados em 2026-11-29 e receberam a mesma estrutura por tipo
> (texto/ imagem/ video/ audio/ codigo/ binarios/ internet/).

## Estrutura por tipo (aplicada em todos os discos do lake)

```
/mnt/lake/discN/
├── texto/      # documentos, livros, manuais, pdfs, odts
├── imagem/     # fotos, imagens
├── video/      # filmes, vídeos
├── audio/      # músicas
├── codigo/     # projetos, fontes
├── binarios/   # instaladores, executáveis
└── internet/   # snapshot web (Markdown+imagem, ADR-019)
```

## fstab para o NÓ DO LAKE (notebook HP — montagem por UUID, nunca /dev/sdX)

```fstab
UUID=c4a5007c-e64b-442d-970d-7204587c4d53  /mnt/lake/disc0  xfs   defaults,noatime,nofail 0 2
UUID=770647a6-4838-4c1b-bfb6-56245f859352  /mnt/lake/disc1  xfs   defaults,noatime,nofail 0 2
UUID=4be61d55-acfa-43f4-bbc4-fb22e68ee789  /mnt/lake/disc2  xfs   defaults,noatime,nofail 0 2
UUID=6BCE-3703                             /mnt/lake/drop   exfat defaults,noatime,nofail 0 2
```

## Notas operacionais
- `noatime` (menos escrita), `nofail` (lake sobe sem disco ausente). Nunca `/dev/sdX` no fstab.
- Serviços/dados do lake vivem nesses discos. O dev-env (este PC) não é dono dos dados.
- `sdb`/`sde` (0B, "Storage Device"/"External"): não inicializam — hardware inútil/quarentena.
- exFAT (drop): label de filesystem limitado a 11 chars → FS label=`drop`, PARTLABEL=`doomsday-drop`.
- Discos 1 e 2 montados aqui pelo udisks e com `chown cflb:cflb` para acesso do usuário.

## Fluxo de uso (ADR-018)
1. `drop/` recebe arquivos de qualquer fonte (pendrive, cartão, download, disco suspeito).
2. Ingestão leva `drop/` → Garage `raw/` (doomsday-0), metadados no PostgreSQL.
3. Backup do catálogo → `doomsday-1`; derivados → `doomsday-2`.
4. `doomsday-0` (maior dos XFS com dados) é o nó principal; com rf≥2, espelhar.