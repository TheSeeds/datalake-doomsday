# ADR-020 — Lake como repositório de arquivos brutos com camada de conversão sob demanda

**Status:** aceito

**Data:** 2026-12-28

---

## Contexto

O ADR-019 definiu o bucket `internet/` com conteúdo já convertido (Markdown +
imagens). A decisão agora é mais ampla e responde a uma pergunta anterior, que
não estava respondida: **o lake aceita qualquer arquivo?**

A resposta que este ADR propõe:

> **Sim. O lake aceita qualquer coisa. O arquivo original é o ativo; a
> conversão é derivada e opcional.**

O que motivou a revisão: a visão de "só o que é LLM-friendly entra" restringia
o lake a um catálogo de formatos. A visão correta, alinhada ao princípio 4
(*preservar antes de processar*), é que o `raw/` guarda **qualquer** arquivo
bruto — `.doc`, `.xls`, `.mp3`, `.mp4`, `.zip`, `.exe`, o que for — e o lake
oferece, ao lado, uma **camada de conversão** que gera derivadas (texto,
metadados, transcrição) quando úteis.

A pergunta prática que este ADR fecha: **quanto custa isso?** — respondida por
medição real em 2026-12-28 (ver "Evidências medidas").

## Decisão

1. **`raw/` aceita qualquer arquivo.** Imutável, endereçado por `sha256`
   (idempotência da ingestão), em XFS (ADR-018), com backup 3-2-1. O original
   **nunca** é substituído, convertido no lugar nem apagado — ele é o que não
   pode ser reconstruído.

2. **Derivadas ficam ao lado do original, nunca dentro.** Cada conversão gera
   um arquivo derivado + uma linha no catálogo ligando:
   `original → derivada → ferramenta+versão → timestamp`.
   A derivada é reconstruível; se corromper, roda de novo.

3. **Executar preservado.** O índice do catálogo mantém o caminho do original:
   "quero ouvir o mp3" é atendido porque o mp3 está no `raw/`, não porque
   existe transcricao. A transcrição responde "o que ele diz" — são perguntas
   diferentes e o lake responde as duas.

4. **Duas camadas de conversão, escolhidas por medição:**
   - **Camada 1 (padrão):** ferramentas leves por formato —
     `python-docx`/`openpyxl` (Office moderno), `pdftotext` (PDF),
     `unzip` (compactados), `ffprobe`+`sha256sum`+`file` (metadados
     universais), `faster-whisper` (áudio → texto).
   - **Camada 2 (fallback):** LibreOffice headless **só** para formatos
     antigos (`.doc`, `.xls`, `.ppt`, `.odt`) ou quando a camada 1 falha,
     sempre com `-env:UserInstallation=/tmp/lo-$PID` (perfil único por
     processo — sem isso, execuções concorrentes travam no lock).

5. **Apache Tika: não adotado nesta versão.** Decisão registrada, não
   implementada. Reavaliar se o catálogo de formatos não cobertos pela
   camada 1 crescer (Tika = JRE 199 MB + jar ~80 MB; vantagem: 1000+ tipos
   numa API só; custo: JVM residente).

6. **Transcrição de áudio é job em lote, não pipeline em tempo real.**
   Medido: 0,13× tempo real em CPU (ver evidências). Escala como CronJob.
   Via API (STT pago/gratuito) fica como camada opcional acelerada para
   quando houver rede — **nunca** como caminho único (viola a premissa
   offline do lake, ADR-019/instalação sem internet).

## Evidências medidas (experimento 2026-12-28)

Experimento completo em `experimentos/extracao/` (máquina: i7-11800H, CPU,
sem GPU). Fonte: `RESULTADOS.md`.

| Extração | Ferramenta | Tempo | RAM | Veredito |
|---|---|---|---|---|
| PDF → texto | pdftotext | 0,05 s | 16 MB | baratíssimo |
| ZIP → listagem | unzip | 0,00 s | 3,5 MB | baratíssimo |
| Áudio → metadados | ffprobe | < 0,8 s | — | barato |
| DOCX → texto | python-docx | **0,52 s** | 36 MB | **padrão** |
| DOCX → texto | libreoffice | 4,41 s | 74 MB | fallback (8,5× mais lento) |
| XLSX → CSV | openpyxl | **0,80 s** | 43 MB | **padrão** |
| XLSX → CSV | libreoffice | 5,19 s | 206 MB | fallback (6,5× mais lento) |
| Áudio 308 s → texto | faster-whisper `base` int8 | **40,8 s** (0,13× tempo real) | 552 MB | job em lote viável |
| Qualidade transcrição | voz humana, pt | — | — | boa; idioma detectado pt (0,95) |

**Extrapolado:** 100 h de áudio ≈ 13 h de CPU num notebook. Transcrever tudo
num lote noturno é viável; streaming em tempo real, não.

**Custo de instalação das camadas:**
- Camada 1: ~50 MB (pip) + ~150 MB (whisper `base`) = **~200 MB**
- Camada 2 (LibreOffice, opcional): 416 MB
- Tika (não adotado): ~280 MB (JRE + jar)

**Bloqueios contornados durante o experimento (registrados como lições):**
- HuggingFace devolve 429 (rate limit) — modelo baixado via mirror
  `hf-mirror.com` com `curl` (3 arquivos, 145 MB) e carregado como caminho
  local; o lake não dependerá do Hub em operação.
- `faster-whisper 1.2.1` exige `av==13.1.0` (o `av 19.1.0` quebra com
  `TypeError: open() got an unexpected keyword argument 'metadata_errors'`).
  **Pino de versão obrigatório** no bundle.
- Voz sintetizada (espeak-ng) transcreve mal — esperado, Whisper não foi
  treinado nela. A prova de qualidade é voz humana.

## Alternativas rejeitadas

- **Só o formato LLM-friendly entra (leitura restritiva do ADR-019).**
  Rejeitada: o lake vira catálogo de formatos permitidos em vez de
  repositório; o original é o ativo e o princípio 4 manda preservá-lo
  independente de formato.
- **Converter tudo na ingestão (original substituído pela derivada).**
  Rejeitada: o HTML convertido em Markdown perde a evidência original; se a
  conversão melhorar no futuro, o dado já foi perdido. Conversão é derivada,
  nunca substituição.
- **LibreOffice como camada única.** Rejeitada por medição: 416 MB de
  instalação, 4-5 s e 206 MB RAM por arquivo, lock de perfil único —
  gargalo de lote (evidência acima).
- **Apache Tika como camada única.** Rejeitada nesta versão: JVM residente
  para um workload que as libs Python cobrem no caminho feliz. Reavaliar
  sob o critério do §Decisão 5.
- **STT via API como caminho único de transcrição.** Rejeitada: exige
  rede (viola o modo offline) e envia áudio para fora do lake.

## Consequência

1. O lake vira destino universal de ingestão — qualquer arquivo entra no
   `raw/` com sha256; nada é recusado por formato.
2. O catálogo ganha o vínculo `original → derivada` como cidadão de primeira
   classe: é ele que responde "o que este arquivo diz" sem tocar no original.
3. O bundle offline deve incluir: camada 1 (pip, ~200 MB com whisper),
   pino `av==13.1.0`, modelo whisper `base` no bundle (145 MB — baixado uma
   vez, versionado por checksum, nunca baixado do Hub na instalação).
4. LibreOffice fica **fora** do bundle padrão (416 MB); é dependência
   opcional para o módulo de formatos antigos.
5. A transcrição entra como CronJob do lake (lote), não como serviço
   síncrono do ingest.

## Referências

- Experimento: `experimentos/extracao/RESULTADOS.md` (medidas, amostras,
  bloqueios contornados).
- ADR-019 (bucket internet — o anterior, sobre formato de conteúdo da web),
  ADR-018 (discos/lake), princípio 4 (preservar antes de processar).
- Avaliação de dependências: `docs/avaliacao-dependencias-extracao.md`
  (matriz completa por categoria: docs, áudio/vídeo, compactados, apps).
