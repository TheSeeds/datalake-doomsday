# Avaliação de dependências para extração por tipo de arquivo

**Propósito:** listar, por categoria de arquivo, as melhores opções de software para extrair conteúdo/textos/metadados no lake doomsday, considerando custo operacional, manutenção e viabilidade offline.

**Princípio adotado:** o arquivo original entra no `raw/` (imutável, sha256, nunca apagado). Cada ferramenta gera apenas **derivadas** (texto, markdown, metadados, índices) ao lado do original. O catálogo registra a relação original → derivada → ferramenta usada → versão → timestamp.

---

## 1. Matriz de decisão geral

| Categoria | Recomendação principal | Alternativa leve | Alternativa pesada | Custo operacional | Manutenção |
|-----------|----------------------|------------------|--------------------|-------------------|------------|
| **docs / xls** | Apache Tika | LibreOffice headless + python libs | — | Médio | Média |
| **áudio / vídeo** | ffmpeg + faster-whisper | ffmpeg + Vosk | Whisper (OpenAI, modelo grande) | Alto (áudio/vídeo) | Média/Alta |
| **zip / compactados** | 7zip / tar / unzip | python zipfile/tarfile | — | Baixo | Baixa |
| **apps** (apk, exe, scripts, binários) | apktool / pefile / tree-sitter | strings / binwalk / exiftool | jadx / Ghidra (peso alto) | Médio/Alto | Alta |

---

## 2. Docs e planilhas (.doc, .docx, .xls, .xlsx, .pdf, .odt, .ods, .ppt, .rtf)

### 2.1 Opções avaliadas

| Ferramenta | Linguagem | Formatos cobertos | Tipo | Custo operacional | Manutenção | Observações |
|------------|-----------|-------------------|------|-------------------|------------|-------------|
| **Apache Tika** | Java | .doc, .docx, .xls, .xlsx, .pdf, .ppt, .rtf, .odt, .ods, .html, e mais de 1.000 tipos | Servidor ou biblioteca | Médio (precisa de Java JVM, consome RAM) | Média (atualizações de parsers, versões do Tika) | Padrão da indústria para extração de documentos. Pode ser executado como servidor `tika-server` ou biblioteca embutida. |
| **LibreOffice headless** | C++ | .doc, .docx, .xls, .xlsx, .ppt, .odt, .ods, .odp | Conversão via linha de comando | Médio (instalação grande, ~200-400 MB, depende de muitas bibliotecas) | Baixa (estável, atualizações lentas) | Útil como fallback quando o Tika falha em formatações complexas. Pode converter para PDF, markdown (via filtros), texto plano. |
| **python-docx / openpyxl / python-pptx** | Python | .docx, .xlsx, .pptx | Biblioteca | Baixo (leve, instala via pip) | Baixa (API estável, poucas mudanças quebradoras) | Só cobre formatos modernos do Office (OpenXML). Não lê .doc antigo nem .xls antigo. Boa para processamento em lote simples. |
| **pdfminer.six / pdfplumber** | Python | .pdf | Biblioteca | Baixo | Baixa | Boa extração de texto de PDF, incluindo coordenadas. Não lê PDFs escaneados (precisa de OCR separado). |
| **antiword** | C | .doc (antigo) | CLI | Baixo | Muito baixa | Só .doc antigo. Útil como fallback específico. |
| **unrtf** | C | .rtf | CLI | Baixo | Muito baixa | Só .rtf. |

### 2.2 Recomendação

**Primária:** Apache Tika como servidor (`tika-server`) rodando localmente no nó do lake ou na VM do `zoio`.  
**Secundária (fallback):** LibreOffice headless para casos onde o Tika não consegue extrair (documentos corrompidos, formatações proprietárias antigas).  
**Terciária (processamento em lote simples):** python-docx/openpyxl quando se sabe que os arquivos são .docx/.xlsx modernos e se quer evitar o peso do Tika.

### 2.3 Custo operacional

- **Instalação:** Tika requer Java (JRE 11+). O `tika-server` é um JAR único (~50-80 MB) que expõe uma API HTTP.  
- **Execução:** Cada extração consome memória JVM (recomendado 512 MB - 1 GB heap). Para arquivos grandes (PDFs com centenas de páginas), o consumo pode subir.  
- **Disco:** Pouco. O Tika não armazena nada; apenas lê o original e escreve a derivada.  
- **CPU:** Extrair texto de documentos é leve. O gargalo costuma ser I/O de disco, não CPU.

### 2.4 Manutenção

- Atualizar o JAR do Tika quando novas versões saem (suporte a novos formatos, correções de segurança).  
- Monitorar o `tika-server` (se usado como serviço) para não travar o nó com arquivos maliciosos ou corrompidos (timeout de extração é essencial).  
- Manter uma lista de formatos que o Tika **não** suporta, para rotear para o LibreOffice ou para "não suportado" no catálogo.

### 2.5 Exemplo de fluxo no lake

```
lake/raw/2026/12/relatorio.docx
  └─▶ Tika extrai texto → lake/derivada/2026/12/relatorio.md
  └─▶ Tika extrai metadados → lake/derivada/2026/12/relatorio.meta.json
  └─▶ Catálogo: caminho_original, sha256, caminho_derivada, ferramenta=tika:2.x, timestamp
```

Se o Tika falhar:
```
  └─▶ Fallback LibreOffice → lake/derivada/2026/12/relatorio.libreoffice.md
  └─▶ Catálogo registra ferramenta=libreoffice:7.x como fallback
```

---

## 3. Áudio e vídeo (.mp3, .wav, .ogg, .flac, .mp4, .avi, .mkv, .mov, .webm)

Esta é a categoria mais cara operacionalmente. Áudio e vídeo exigem processamento de sinal, não apenas leitura de bytes.

### 3.1 Opções avaliadas

#### 3.1.1 Metadados (sempre barato)

| Ferramenta | Tipo | Custo | Manutenção |
|------------|------|-------|------------|
| **ffprobe** (parte do ffmpeg) | CLI | Baixo | Baixa |
| **mediainfo** | CLI | Baixo | Baixa |
| **exiftool** | CLI | Baixo | Baixa |

Essas ferramentas extraem duração, codec, taxa de amostragem, resolução, artista, título, etc. Devem ser executadas **sempre**, para todo arquivo de áudio/vídeo.

#### 3.1.2 Transcrição de áudio (speech-to-text) — caro

| Ferramenta | Modelo | Precisão | Custo de execução | Requisitos de hardware | Manutenção |
|------------|--------|----------|-------------------|------------------------|------------|
| **faster-whisper** | Whisper (OpenAI) reimplementado em C++ | Boa a excelente | Médio/Alto | CPU razoável, GPU opcional (acelera muito) | Média (modelos precisam ser baixados; atualizações de modelo mudam precisão) |
| **Whisper oficial** (OpenAI, Python) | Whisper | Excelente | Alto | GPU recomendada; CPU muito lento | Média |
| **Vosk** | Modelo próprio (Kaldi) | Regular a boa | Baixo | CPU leve, roda em qualquer coisa | Baixa (modelos estáticos, pouca atualização) |
| **Whisper.cpp** | Whisper em C++ | Boa | Médio | CPU, otimizado para AVX2/NEON | Média |

#### 3.1.3 Extração de áudio de vídeo e frames

| Ferramenta | Tipo | Custo | Manutenção |
|------------|------|-------|------------|
| **ffmpeg** | CLI | Baixo | Baixa |
| **ffprobe** | CLI | Baixo | Baixa |

### 3.2 Recomendação

**Primária:** `ffmpeg` + `ffprobe` para metadados e extração de áudio de vídeo.  
**Transcrição:** `faster-whisper` com modelo `small` ou `medium` (trade-off entre precisão e custo). Usar `base` apenas se o hardware for muito limitado.  
**Vosk** como alternativa se o hardware for muito restrito (ex: VM com 2 GB RAM) e a precisão puder ser menor.

### 3.3 Custo operacional

- **Tempo de processamento:** Transcrever 1 hora de áudio com Whisper `small` em CPU pode levar 10-30 minutos. Com GPU, alguns minutos.  
- **Disco:** Um MP3 de 1 hora (~50 MB) gera uma transcrição de texto pequena (poucos KB), mas o processamento cria arquivos temporários de áudio WAV (descompactado, muito maior).  
- **RAM:** Whisper `small` precisa de ~1-2 GB RAM. `medium` precisa de ~4-5 GB.  
- **CPU/GPU:** Whisper em CPU é viável para volumes baixos (poucos arquivos por semana). Para volumes altos, GPU é quase obrigatória.

### 3.4 Manutenção

- Modelos do Whisper são arquivos grandes (dezenas de MB a GB). Precisam ser baixados uma vez e armazenados no lake (ou em cache local).  
- Atualizações de modelo podem mudar a qualidade da transcrição. O catálogo deve registrar qual modelo foi usado para cada derivada.  
- Arquivos de áudio corrompidos ou com codecs estranhos podem travar o Whisper. Timeout e tratamento de erro são obrigatórios.

### 3.5 Exemplo de fluxo no lake

```
lake/raw/2026/12/entrevista.mp3          ← original, imutável
  └─▶ ffprobe → lake/derivada/2026/12/entrevista.meta.json (duração, codec, bitrate)
  └─▶ faster-whisper → lake/derivada/2026/12/entrevista.transcricao.md
  └─▶ Catálogo: ferramenta=ffmpeg:6.0 + faster-whisper:1.0-small, timestamp
```

---

## 4. Arquivos compactados (.zip, .tar, .tar.gz, .tar.bz2, .7z, .rar)

### 4.1 Opções avaliadas

| Ferramenta | Tipo | Formatos | Custo operacional | Manutenção |
|------------|------|----------|-------------------|------------|
| **7zip (7z)** | CLI | .7z, .zip, .tar, .rar, .gz, .bz2, .xz, e muitos mais | Baixo | Baixa |
| **tar / unzip / unrar** | CLI | .tar, .zip, .rar | Baixo | Baixa (ferramentas padrão do sistema) |
| **python zipfile / tarfile** | Biblioteca | .zip, .tar, .gz, .bz2, .xz | Baixo | Baixa (padrão do Python) |
| **libarchive (python libarchive-c)** | Biblioteca | .7z, .rar, .zip, .tar, .iso | Baixo | Média |

### 4.2 Recomendação

**Primária:** `7zip` (CLI) ou as ferramentas nativas do sistema (`tar`, `unzip`). Cobrem 95% dos casos.  
**Secundária:** Python `zipfile`/`tarfile` quando se quer processar em lote dentro de um script Python existente (evita chamar subprocesso).  
**Não recomendado:** instalar algo pesado só para compactados.

### 4.3 Custo operacional

- **Baixo.** Descompactar é operação de I/O, não de CPU.  
- O maior custo é **disco**: descompactar um arquivo pode gerar muitos arquivos pequenos. O lake precisa de política para não encher o disco com derivadas de compactados.

### 4.4 Manutenção

- Quase nenhuma. Ferramentas CLI padrão raramente mudam.  
- Opcional: manter uma lista de formatos de compactação que o sistema não consegue abrir (ex: .rar com senha, formatos proprietários obscuros).

### 4.5 Exemplo de fluxo no lake

```
lake/raw/2026/12/arquivo.zip
  └─▶ 7z l arquivo.zip → lake/derivada/2026/12/arquivo.listagem.md (lista de arquivos internos)
  └─▶ opcional: descompactar para lake/derivada/2026/12/arquivo_conteudo/ (cada arquivo interno vira entrada no raw/ ou derivada)
  └─▶ Catálogo: tipo=compactado, conteudo_interno=[lista], ferramenta=7zip
```

---

## 5. Apps (.apk, .exe, .dll, .app, scripts .py/.sh/.js, binários)

"Apps" é a categoria mais heterogênea. Aqui se divide em: aplicativos móveis, executáveis de desktop, scripts, e binários genéricos.

### 5.1 Opções avaliadas por subcategoria

#### 5.1.1 Aplicativos Android (.apk)

| Ferramenta | Tipo | Custo operacional | Manutenção | Observações |
|------------|------|-------------------|------------|-------------|
| **apktool** | CLI (Java) | Médio (precisa de Java) | Média | Descompila APK em smali + recursos. Não recria o APK facilmente, mas extrai tudo. |
| **jadx** | CLI/GUI (Java) | Médio/Alto | Média | Decompila para código Java legível. Bom para análise de código. |
| **aapt2** | CLI (Android SDK) | Baixo | Baixa | Extraí metadados do AndroidManifest.xml (nome do app, versão, permissões). |
| **strings** | CLI | Baixo | Baixa | Extrai strings legíveis do binário. Útil como fallback rápido. |

#### 5.1.2 Executáveis Windows (.exe, .dll)

| Ferramenta | Tipo | Custo operacional | Manutenção | Observações |
|------------|------|-------------------|------------|-------------|
| **pefile** | Biblioteca Python | Baixo | Baixa | Lê cabeçalhos PE, seções, importações, exportações. |
| **strings** | CLI | Baixo | Baixa | Extrai strings legíveis. |
| **binwalk** | CLI | Baixo | Baixa | Análise de firmware, extrai arquivos embutidos. |
| **exiftool** | CLI | Baixo | Baixa | Alguns metadados de executáveis. |
| **Ghidra** | GUI (Java) | Alto | Alta | Reverse engineering profissional. Overkill para o lake, salvo casos excepcionais. |

#### 5.1.3 Aplicativos macOS (.app)

| Ferramenta | Tipo | Custo operacional | Manutenção |
|------------|------|-------------------|------------|
| **plutil** / **PlistBuddy** | CLI (macOS) | Baixo | Baixa | Lê Info.plist dentro do .app. |
| **codesign** | CLI (macOS) | Baixo | Baixa | Informações de assinatura. |

#### 5.1.4 Scripts e código-fonte (.py, .sh, .js, .java, .c, .html, .css, .json, .xml)

| Ferramenta | Tipo | Custo operacional | Manutenção |
|------------|------|-------------------|------------|
| **tree-sitter** | Biblioteca | Médio | Média | Análise sintática (estrutura de funções, classes). |
| **ripgrep (rg)** | CLI | Baixo | Baixa | Busca de padrões, contagem de linhas. |
| **Pygments** | Biblioteca Python | Baixo | Baixa | Destaque de sintaxe, identificação de linguagem. |
| **ctags** | CLI | Baixo | Baixa | Índice de símbolos (funções, classes). |

#### 5.1.5 Binários genéricos (qualquer arquivo desconhecido)

| Ferramenta | Tipo | Custo operacional | Manutenção |
|------------|------|-------------------|------------|
| **file** | CLI | Baixo | Baixa | Identifica tipo MIME e formato. |
| **binwalk** | CLI | Baixo | Baixa | Análise de firmware, extrai arquivos embutidos. |
| **exiftool** | CLI | Baixo | Baixa | Metadados de quase qualquer tipo. |
| **sha256sum** | CLI | Baixo | Baixa | Checksum para idempotência. |

### 5.2 Recomendação

**Para metadados gerais (todos os apps):** `file` + `exiftool` + `sha256sum`. Isso deve ser feito para **todo** arquivo que entrar no lake, não só apps.

**Para .apk:** `aapt2` (metadados do AndroidManifest) + `apktool` (descompilação se necessário).  
**Para .exe/.dll:** `pefile` (cabeçalhos PE) + `strings` (strings legíveis).  
**Para scripts/código:** `tree-sitter` se quiser estrutura de código; `ripgrep` se quiser apenas buscar padrões.  
**Para .app (macOS):** `PlistBuddy` + `codesign`.

### 5.3 Custo operacional

- **Baixo para metadados:** `file`, `exiftool`, `strings`, `strings` são comandos rápidos e leves.  
- **Alto para reverse engineering:** `jadx`, `apktool`, `Ghidra` exigem Java, tempo de processamento e conhecimento humano para interpretar resultados.  
- **Disco:** Descompilar um APK pode gerar centenas de arquivos pequenos. Política de retenção é importante.

### 5.4 Manutenção

- Ferramentas de reverse engineering (`apktool`, `jadx`) precisam de atualizações quando novos formatos de bytecode Android ou Windows aparecem.  
- Scripts de análise (Python) precisam de revisão quando APIs de bibliotecas mudam.  
- O catálogo deve registrar a versão da ferramenta usada, pois resultados de `jadx` v1.x podem diferir de v2.x.

### 5.5 Exemplo de fluxo no lake

```
lake/raw/2026/12/instalador.apk
  └─▶ aapt2 → lake/derivada/2026/12/instalador.meta.json (nome do app, versão, permissões)
  └─▶ apktool → lake/derivada/2026/12/instalador_descompilado/ (código smali, recursos)
  └─▶ strings → lake/derivada/2026/12/instalador.strings.txt
  └─▶ Catálogo: tipo=app/apk, ferramenta=aapt2+apktool, pode_executar=false (não é para rodar, é para analisar)
```

---

## 6. Stack mínimo recomendado (válidação inicial)

Para validar o conceito sem instalar tudo de uma vez:

| Camada | Ferramenta | Por quê |
|--------|-----------|---------|
| Metadados universais | `file` + `exiftool` + `sha256sum` | Todo arquivo passa por aqui. Barato e obrigatório. |
| Documentos | **Apache Tika** (servidor local) | Cobre DOC, XLS, PDF, PPT. |
| Áudio/Vídeo | **ffmpeg** + **faster-whisper** (modelo `small`) | Metadados + transcrição. |
| Compactados | **7zip** (ou `tar`/`unzip` nativo) | Listagem e descompactação. |
| Apps | `pefile` (exe/dll) + `aapt2` (apk) + `strings` | Metadados básicos. |
| Catálogo | SQLite ou JSON simples | Registra original → derivada → ferramenta → versão → timestamp. |

**Ferramentas a evitar por enquanto (custo alto, benefício incerto):**  
- Whisper modelo `large` (muito lento em CPU).  
- Ghidra (overkill para catálogo de lake).  
- JADX-GUI (interface gráfica não serve para pipeline automático).  
- Qualquer coisa que exija Windows ou macOS para rodar (o lake é Linux).

---

## 7. Checklist de validação (antes de adotar qualquer dependência)

Para cada nova ferramenta adicionada ao lake, responder:

- [ ] Roda offline (sem necessidade de internet para processar)?
- [ ] Tem versão estável disponível para Linux?
- [ ] Consome menos de 2 GB RAM em uso típico?
- [ ] Processa um arquivo de 10 MB em menos de 5 minutos?
- [ ] Gera saída em formato de texto/markdown/JSON (estruturado para o catálogo)?
- [ ] Possui timeout configurável (para não travar em arquivos corrompidos)?
- [ ] É possível registrar a versão usada no catálogo?
- [ ] O original nunca é modificado (apenas leitura)?

---

## 8. Conclusão

| Categoria | Ferramenta escolhida | Justificativa |
|-----------|---------------------|---------------|
| docs/xls | Apache Tika (+ LibreOffice fallback) | Cobertura mais ampla de formatos de documento. |
| áudio/vídeo | ffmpeg + faster-whisper (`small`) | Melhor custo/benefício para transcrição local offline. |
| zip/compactados | 7zip / tar / unzip | Ferramentas padrão, quase zero manutenção. |
| apps | pefile + aapt2 + strings + exiftool | Metadados essenciais sem reverse engineering pesado. |
| metadados gerais | exiftool + mediainfo + file + sha256sum | Obrigatório para todo arquivo do lake. |

**Próximo passo:** executar o experimento de validação com 3-4 arquivos reais (um .doc, um .mp3 curto, um .zip, um .exe) medindo tempo, espaço e qualidade antes de formalizar o ADR-020.
