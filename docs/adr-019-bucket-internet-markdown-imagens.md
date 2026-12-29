# ADR-019 — Bucket "internet": snapshot de web como Markdown + imagens comprimidas

**Status:** aceito

**Data:** 2026-11-29

---

## Contexto

O lake vai guardar conteúdo da web ("páginas inteiras de docs como Wikipedia").
Em vez de capturar HTML cru (pesado, com JS/CSS, frágil), a decisão é reduzir o
conteúdo ao seu valor semântico mínimo, preservável e LLM-friendly.

**Premissa mantida:** texto **no mínimo em Markdown** + imagens **comprimidas ao
extremo**. Com uma LLM ao lado do lake, podemos pedir que ela renderize/formate o
conteúdo como quisermos — não precisamos guardar layout. Guardar layout pronto
(HTML/CSS/JS) é peso morto para um objeto que será consumido por texto/LLM.

## Decisão

1. **Novo bucket/`origem` no lake:** `origem=/internet/`, com `tipo` por fonte
   (`wikipedia`, `docs`, `manual`, `blog`, ...) — seguindo o schema
   `{origem}/{tipo}/{YYYY}/{MM}/{DD}/{sha256}` (ADR-004).
2. **Formato de conteúdo em disco:** **Markdown** (ou plain-text mínimo quando
   não houver estrutura) + **imagens otimizadas/comprimidas** (WebP/AVIF).
   HTML, CSS e JS **não** são preservados como fonte — só o que vale para texto
   e imagem.
3. **Preservabilidade e segurança:** o conteúdo é imutável, endereçado por
   `sha256` (idempotência da ingestão), armazenado em XFS nos discos do lake
   (ADR-018), com cópia de backup (3-2-1).
4. **Renderização por LLM:** o lake guarda o dado mínimo; a apresentação
   (layout, formatação, resumo) fica a cargo da LLM (ADR-014/015) sob demanda.

## Emenda (2026-12-29) — HTML cru entra no `raw/`; Markdown vira derivado

**Motivação:** a crítica externa (2026-12-29) achou uma contradição real: o
`raw/` imutável, que nunca guarda dado interpretado, estava guardando
**Markdown — que É uma interpretação da página** (escolha de extrator, de
formato, do dia). Se a página sai do ar, não temos o original, temos a nossa
leitura dela de 2026. Isso fere o princípio da Onda 1: **dado bruto nunca é
editado; derivado se refaz**.

**Decisão corrigida:**

1. **`raw/` guarda o original:** **HTML cru da resposta HTTP** (o corpo que o
   servidor devolveu, sem extrair nada) + **metadados da captura** (URL, data,
   status, headers essenciais). É o que é insubstituível. Também se aplica a
   dumps XML/ZIM: o arquivo que veio da rede é o que entra no `raw/`.
2. **`derived/` guarda a interpretação:** o **Markdown** (e WebP de imagens)
   passa a ser derivado — regenerável do HTML a qualquer momento, com
   extrator diferente, nova heurística, ou a LLM que vier.
3. **Custo:** HTML é ~3-5× o Markdown (aceitável: 2 artigos = 9 KB de MD vs
   ~120 KB de HTML). O `raw/` cresce, mas o `derived/` continua regenerável.
4. **Catálogo:** continua 1 objeto (o HTML) no `raw/`; o Markdown derivado
   aponta pro sha256 do original via `metadados.derivado_de`.

**Prova do porquê:** sem o HTML, uma mudança de extrator daqui a 5 anos não
pode ser validada contra o original — a "interpretação de 2026" virou o único
dado, e a promessa do `raw/` imutável quebra exatamente na porta onde o
conteúdo muda mais rápido.

## Alternativas rejeitadas (revisadas)

- **Guardar HTML/CSS/JS cru.** ~~Rejeitado~~ → **ACEITO nesta emenda** como
  fonte primária no `raw/` (acima). Rejeitada continua sendo a alternativa de
  guardar APENAS HTML e nunca derivar Markdown — o texto limpo é o que serve
  o chat e a LLM.
- **Guardar PDFs/screenshots das páginas.** Ocupam muito, não são texto
  pesquisável nem LLM-friendly, e perdem o dado semântico extraível.
- **Só metadados, sem conteúdo.** Inutilizável offline (missão do lake é
  preservar, inclusive sem internet).

## Ferramentas de referência (não reinventar a roda)

| Necessidade | Ferramenta | Papel |
|---|---|---|
| Empacotar Markdown+imagens+LaTeX em offline pesquisável | **`zimzipper`** (Python, libzim) | folder/.zip `.md/.txt` + imagens → `.zim` full-text-searchable |
| Snapshot de qualquer MediaWiki/Wikipedia | **`mwoffliner`** (openzim) | scrape MediaWiki → ZIM, com otimização/WebP de imagem |
| Leitor offline ZIM | **Kiwix** | abrir/navegar `.zim` |
| Conversão web→Markdown sob demanda | `trafilatura`/`readability`/`httrack` | extrair texto limpo + imagens |

> Nível de relevância: ZIM é o formato compacto, offline, imutável — alinha com
> compression + preservabilidade. O conte�údo que entra como `internet/` vira
> Markdown + imagens, podendo inclusive ser embalado em ZIM para leitura róstica.

## Consequência

1. A camada `internet/` produz apenas **texto (Markdown) + imagens comprimidas**.
2. Ingestão é idempotente (`sha256`).
3. Uma LLM vizinha pode renderizar/formatar o conteúdo sob demanda; o lake não
   guarda apresentação.
4. Custo de armazenamento baixo (texto é barato; imagens já comprimidas).

---

## Emenda (2026-11-29) — Camadas de fontes offline ("o que podemos ter")

**Padrões a usar:** **ZIM** é o formato canônico de "biblioteca offline" (compacto,
imutável, busca full-text, LLM-friendly: texto+páginas em Markdown+imagens).
**WARC** fica reservado a **evidência** (bytes literais da resposta HTTP, fidelidade
exata) — não entra na biblioteca de leitura por padrão. Dumps XML (MediaWiki,
Stack Exchange) e PBF (OSM) são formatos estruturados para casos específicos.

**Tier 1 — Conhecimento geral (cabe num único disco):**

| Fonte | Formato | Tamanho | Refresco |
|---|---|---|---|
| Wikipedia EN (com imagem) | ZIM `maxi` | ~100–127 GB | Trimestral |
| Wikipedia EN (texto puro) | ZIM `nopic` | ~53–60 GB | Trimestral |
| Wiktionary + Wikivoyage (EN) | ZIM | ~5–8 GB | Semestral |
| Project Gutenberg (livros, texto) | ZIM | ~15–221 GB (variante) | Estático |
| Stack Overflow (todo o site) | ZIM | ~40–115 GB | Trimestral |
| 10–15 sites Stack Exchange menores | ZIM | ~10–20 GB | Trimestral |
| DevDocs (API/linguagens/frameworks) | ZIM | ~2–5 GB | Sob demanda |
| iFixit / Wikipedia Medicina / MDWiki | ZIM | ~3–11 GB | — |

**Tier 2 — Dados estruturados (especializados):**

| Fonte | Formato | Tamanho | Observação |
|---|---|---|---|
| OpenStreetMap (extract por região) | PBF (Geofabrik) | MB–GB por região | dados geo, outro tipo |
| Stack Exchange dumps (por site) | XML / nuevo export | GB | Q&A estruturado |
| The Pile (corpus LLM, 800 GB) | texto | 800 GB | **pesado demais** p/ HW atual |

**Tier 3 — Arquivo/evidência (WARC):**

| Fonte | Formato | Tamanho | Observação |
|---|---|---|---|
| Captura de páginas com fidelidade exata | WARC (`browsertrix-crawler`/`pywb`) | variável | para prova/evidência, não leitura |

**Plano realista para o HW (~1,3 TB de discos):** priorizar uma combinação Tier 1
que caiba em ~200–220 GB (wiki `nopic` + wiktionary/wikivoyage + gutenberg texto +
stackoverflow + devdocs + médicas). WARC apenas para capturas pontuais de
evidência. OMP/Dumps estruturados sob demanda (ex.: extract de Brasil).

**Estado atual (2026-11-29):** `doomsday-0` (sda1, XFS) montado em
`/run/media/cflb/doomsday-0`, com backup restaurado (38 G usados, ~429 G livres)
→ **há espaço para hospedar a camada `internet/` no próprio disco-0** ou dedicar
um disco/multi-disco a ela. `sdc`/`sdd` ausentes (podem voltar como fontes).
`sdb` 0B (não inicializa).

## Referências

- ADR-004 (schema/endereçamento), ADR-018 (discos/lake), ADR-014/015 (LLM/chat).
- Ferramentas: openzim/mwoffliner, zimzipper, Kiwix, trafilatura.
- Fontes/tamanhos: Kiwix catalog, Toswo Offline Kit, Meta-Wiki dumps, Geofabrik
  (referências consultadas em 2026-11).