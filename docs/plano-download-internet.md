# Plano de download do bucket `internet/` (ADR-019)

Objetivo: popular `internet/` com **snapshots de web** (texto Markdown + imagens
comprimidas) nas máquinas do lake. Download feito **no notebook HP** (nó do lake)
ou no dev-env com internet, depositando nos discos.

Ferramenta recomendada: **aria2c** para arquivos grandes (retomável, multi-conexão).
```bash
sudo apt-get install -y aria2   # ubuntu
```

## Fontes (Tier 1 — conhecimento geral, ~150-220 GB total)

Ordem sugerida por custo/benefício. Destino: `internet/{fonte}/` no disco escolhido.

| Fonte | Formato | Tamanho | Disco sugerido | Refresco |
|---|---|---|---|---|
| Wikipédia EN (texto) | ZIM `nopic` | ~53-60 GB | doomsday-1 | Trimestral |
| Wikcionário + Wikivoyage | ZIM | ~6-8 GB | doomsday-1 | Semestral |
| DevDocs (API/linguagens) | ZIM | ~3-5 GB | doomsday-1 | Sob demanda |
| Project Gutenberg (texto) | ZIM | ~15 GB (sem imagens) | doomsday-1 | Estático |
| Stack Overflow + Stack Exchange | ZIM | ~40-60 GB | doomsday-2 | Trimestral |
| iFixit / Medicina / MDWiki | ZIM | ~3-11 GB | doomsday-2 | — |

**Total Tier 1:** ~120-200 GB → cabe nos discos 1 e 2 (881G livres somados).

## Baixando (exemplo Wikipedia EN texto)

```bash
cd /run/media/cflb/doomsday-1/internet/wikipedia/
# ZIM nopic (texto, sem imagens) — lista em https://download.kiwix.org/zim/wikipedia/
aria2c -x4 -s4 -c https://download.kiwix.org/zim/wikipedia/wikipedia_en_all_nopic_2026-11.zim
# verificar integridade (SHA-256 do site):
shasum -a 256 wikipedia_en_all_nopic_2026-11.zim
```

## Conversão para Markdown + imagens (premissa ADR-019)

O ZIM é o formato de arquivo; para ingestão semântica (catálogo/LLM):
- Extrair conteúdo: `kiwix-tools` (`kiwix-export`/`zimwriterfs`) ou abrir com Kiwix
- Converter para Markdown: `trafilatura`, `pandoc` ou extração sob demanda
- Comprimir imagens: `cwebp -q 70` (WebP)

O `scripts/ingest-internet.sh` (repo env) automatiza esse fluxo contra o lakecore
(sha256 + catálogo).

## Regras (ADR-019 + ADR-018)

1. **ZIM = formato canônico** da biblioteca offline (compacto, imutável, busca).
2. **WARC** reservado a evidência (bytes exatos) — não para a biblioteca de leitura.
3. **DNS/URL de captura**: usar `/internet/{fonte}/{tipo}/{YYYY}/{MM}/{DD}/{sha256}`.
4. **Deduplicação natural**: ingerir a mesma página 2x grava a mesma chave sha256.
5. **LLM renderiza** o conteúdo sob demanda; guardamos texto+imagem, não layout.

## Orçamento de disco (total livrE)
- doomsday-1 (596G): ~585G livre → wikipedia, wikcionário, gutenberg, devdocs
- doomsday-2 (298G): ~293G livre → stackoverflow, médicas
- doomsday-0 (466G): ~446G livre → reserva/raw (não poluir com internet se for o nó raw)

## Próximo passo concreto
1. Instalar `aria2` no notebook HP.
2. Baixar **Wikipédia EN `nopic`** primeiro (maior valor/custo).
3. Rodar `ingest-internet.sh wikipedia` para catalogar no lake.