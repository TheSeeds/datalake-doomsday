# Decisões de arquitetura (ADR)

Registro formal das decisões do datalake-doomsday. Cada entrada traz o contexto,
a decisão, a **alternativa rejeitada** e a consequência. Sem a alternativa
rejeitada, um ADR é só uma afirmação — quem ler em 2027 não sabe o que foi
considerado e descartado.

Formato: ADR curto, numerado, imutável. Mudança de rumo gera **novo** ADR que
substitui o anterior, nunca edição do texto antigo.

Este arquivo vive no repositório de **conceito**. O que é operacional
(`plano-atividades.md`, charts, código) vive em `datalake-doomsday-env`.

**Estado de execução** (o que já está pronto, onda por onda) não se registra
aqui — fica em
[`datalake-doomsday-env › docs/plano-atividades.md`](https://github.com/TheSeeds/datalake-doomsday-env/blob/main/docs/plano-atividades.md).
ADR registra **decisão**, com a alternativa rejeitada; o plano registra
**andamento**, com a prova executável. Misturar os dois faz um ADR virar
diário e perder a função.

| ADR | Título | Status |
|---|---|---|
| [001](#adr-001) | microk8s como orquestrador único | aceita |
| [002](#adr-002) | Ubuntu Server 24.04 como Tier 1 de homologação | aceita |
| [003](#adr-003) | Garage como object store, em DaemonSet | aceita |
| [004](#adr-004) | Três buckets com ciclos de vida distintos | aceita |
| [005](#adr-005) | `replication_factor` decidido antes de haver dado | aceita |
| [006](#adr-006) | Snap `classic`, nunca `strict` | aceita |
| [007](#adr-007) | Núcleo de domínio puro (`lakecore`) separado do encanamento | aceita |
| [008](#adr-008) | Dois repositórios: conceito e ambiente | aceita |
| [009](#adr-009) | Apache 2.0 | aceita |
| [010](#adr-010) | Piso de VRAM em vez de flag booleana de GPU | aceita |
| [011](#adr-011) | Três camadas de acesso independentes | aceita |
| [012](#adr-012) | Módulo `ingestion`, função `ingest()` — nunca o mesmo nome | aceita |
| [013](#adr-013) | Ingestão não pergunta ao storage se o objeto existe | aceita |
| [014](#adr-014) | Chat como interface principal: conversar com os próprios dados | aceita |
| [015](#adr-015) | vLLM é o único runtime de LLM; Ollama desabilitado | aceita |
| [016](#adr-016) | A tela é um cliente via MCP, nunca dona do host | aceita |
| [017](#adr-017) | O conceito tem um ambiente de execução (v1.0.0) | aceita |
| [018](#adr-018) | Disco externo USB como nó de armazenamento: padrões e caso de uso real | adiada (2026-12-29) |
| [019](#adr-019) | Bucket "internet": snapshot de web como Markdown + imagens comprimidas | aceita |
| [020](adr-020-lake-repositorio-brutos-conversao-sob-demanda.md) | Lake como repositório de arquivos brutos com camada de conversão sob demanda | aceita |
| [021](adr-021-financiamento-aberto-e-transparencia.md) | Financiamento aberto e transparência | aceita |
| [022](adr-022-hardware-financiado-compravel-maquina-local-e-base.md) | Hardware financiado é comprável; a máquina local é base de referência | aceita |

---

## ADR-001

**microk8s como orquestrador único**

**Contexto.** O modelo anterior era 3 VMs com Vagrant + libvirt + Docker Compose.
O objetivo mudou: o projeto passa a ser um **modelo conceitual implantável** em
hardware diverso, incluindo máquinas modestas e cenários sem internet.

**Decisão.** microk8s como único orquestrador, single-node na v1, com caminho de
crescimento por adição de nó. Snap oficial, canal `1.35/stable` pinado.

**Alternativas rejeitadas.**
- *k3d* — é o que já roda no geoflow, mas **flannel não impõe NetworkPolicy**
  (medido no M2.5 do geoflow). A camada de acesso da arquitetura deixaria de ser
  enforcement e viraria diagrama.
- *kind / kubeadm* — sem caminho de airgap oficial nem addons homologados.
- *Docker Compose puro* — satisfaria o hardware mínimo, mas não daria RBAC nem
  NetworkPolicy, que são requisito de "camadas de acesso".
- *HashiCorp Nomad* — binário único e elegante, mas o ecossistema de charts
  pronto é menor, e o custo de adaptar tudo seria maior que o ganho.

**Consequência.** microk8s já estava rodando nesta máquina (v1.31.14, 2 anos de
uptime): custo de adoção zero. Em troca, a homologação fica acoplada à matriz da
Canonical (ADR-002). `1.31` saiu da janela de suporte — o pin é obrigatório.

---

## ADR-002

**Ubuntu Server 24.04 como Tier 1 de homologação**

**Contexto.** O host de desenvolvimento é Fedora 42, com **SELinux Enforcing e
AppArmor inativo**. O snap do microk8s depende de AppArmor para confinamento.

**Decisão.** Quatro níveis explícitos: Tier 1 = Ubuntu Server 24.04 (único alvo de
release, `verify.sh` verde sem rede); Tier 2 = 26.04; Tier 3 = Fedora (dev, não
homologado); não suportado = arm64/Pi/macOS.

**Alternativas rejeitadas.**
- *Homologar no Fedora* — funciona, mas a confinação nunca é exercida nas mesmas
  condições, e a Canonical descreve suporte fora do Ubuntu como "best-effort".
- *Não declarar matriz* — é o estado atual do repositório: 13 fatos errados na
  doc, porque nada era medido contra um alvo definido.

**Consequência.** Regra operacional: **o que quebra no Fedora não é bug do
projeto, é desvio de matriz. Se quebrar no Ubuntu, é bug.** Isso evita meses
depurando idiossincrasia de distro.

---

## ADR-003

**Garage como object store, em DaemonSet**

**Contexto.** O desenho original usava MinIO. O repositório `minio/minio` foi
**arquivado**, sem binários pré-compilados para a community, e o console perdeu
as funções de administração. Um lake que promete preservação por décadas não pode
depender de um daemon sem manutenção.

**Decisão.** Garage (Deuxfleurs, AGPLv3), deployado como **DaemonSet com
`hostPath`**, separando `meta` (SSD, 5–10 GiB) de `data` (resto).

**Alternativas rejeitadas.**
- *`pgsty/silo`* (fork do MinIO) — drop-in e com console de volta, mas AGPL e
  mantido por um único grupo.
- *SeaweedFS* — Apache-2.0 e maduro, operação mais complexa do que o problema pede.
- *Filesystem + PVC puro* — o mais honesto em hardware mínimo, mas sem S3 não há
  como delegar acesso por prefixo (ADR-011 depende disso).

**Consequência.** DaemonSet é a tradução direta de "adicionar nó = adicionar
capacidade": todo nó novo já sobe com instância Garage, faltando apenas
`layout assign` + `apply`. Com StatefulSet seria preciso dimensionar réplicas e
afinidade a cada nó.

**Pegadinha registrada.** O chart Helm **não** configura o cluster layout. Sem
`garage layout assign` + `apply`, o cluster sobe todo verde e **não armazena
nada**. É falha silenciosa e precisa de teste próprio.

---

## ADR-004

**Três buckets com ciclos de vida distintos**

**Contexto.** "Guardar tudo para sempre" e "poder apagar para liberar espaço" são
requisitos contraditórios. Misturá-los num bucket só torna impossível saber o que
é seguro deletar.

**Decisão.** `raw/` (imutável, nunca apagar), `derived/` (Parquet, regenerável,
pode ser apagado inteiro), `backup/` (retenção definida por rotação).

**Alternativa rejeitada.** Um bucket único com prefixos — mais simples de operar,
mas qualquer política de retenção vira uma expressão frágil de prefixos, e um
erro apaga o ativo junto com o derivado.

**Consequência.** Layout determinístico no `raw`:
`{origem}/{tipo}/{YYYY}/{MM}/{DD}/{sha256}`. O hash como nome de objeto faz a
escrita ser idempotente por construção — duas ingestões do mesmo conteúdo
disputam a mesma chave.

---

## ADR-005

**`replication_factor` decidido antes de haver dado**

**Contexto.** O Garage **não permite** alterar o `replication_factor` com dado
dentro: exige apagar o cluster layout e rebalancear tudo, com indisponibilidade.

**Decisão.** A decisão é pré-requisito da Onda 4, está registrada no plano (§10) e
o dashboard expõe alerta enquanto `rf=1`.

**Alternativas rejeitadas.**
- *Decidir depois* — tecnicamente possível, operacionalmente é uma migração
  destrutiva disfarçada de configuração.
- *`rf=3` desde o início* — exige 3 nós; com 1 nó o cluster não forma layout válido.

**Consequência, e é a frase mais importante deste documento:**

> Um lake single-node com `rf=1` **não é um lake doomsday** — é um lake de
> preparação. Enquanto não houver 3 nós, `raw/` não deve conter nada
> insubstituível.

Aritmética que precisa aparecer na doc, não ser descoberta depois: `rf=3` em 3 nós
de 500 GB = **1,2 TB brutos, 400 GB úteis**. A redundância custa 2/3 do bruto.

---

## ADR-006

**Snap `classic`, nunca `strict`**

**Contexto.** O microk8s tem canal estritamente confinado (`1.3x-strict`).

**Decisão.** `install.sh` instala `--classic` e **recusa** rodar contra um snap
`*-strict`.

**Alternativa rejeitada.** Strict por segurança — mas bloqueia workloads que
exigem shared mount com o host, e os addons afetados incluem **`gpu`**, que é
justamente o eixo que precisa ficar disponível (ADR-010).

**Consequência.** O instalador valida a confinação antes de prosseguir e falha com
mensagem explícita. Confinamento mais fraco é o custo aceito por GPU funcional.

---

## ADR-007

**Núcleo de domínio puro (`lakecore`) separado do encanamento**

**Contexto.** A lição do geoflow: lógica de negócio enterrada dentro de um Job
de Kubernetes é testável só com cluster no ar, e a suíte demora minutos.

**Decisão.** `lakecore` recebe `path` e devolve `Record`. **Não conhece** HTTP,
S3, PostgreSQL ou Kubernetes. Nenhuma dependência externa — só stdlib.

**Alternativa rejeitada.** Implementar tudo no `ingest-api` — mais rápido no
primeiro dia, e depois cada bug exige ambiente completo para reproduzir.

**Consequência.** `make test` roda em milissegundos, sem container e sem rede. As
ondas 0–2 rodam com o cluster desligado. As portas (`Catalog`, `ObjectStore`,
`Clock`) são `Protocol`, não ABC: um adaptador não precisa importar o núcleo.

Detalhe de tipo que carrega uma decisão de segurança: `ObjectStore` exige `put` e
`exists`, mas **não** exige `get`. É a tradução em código do papel `ingest`
write-only.

---

## ADR-008

**Dois repositórios: conceito e ambiente**

**Contexto.** Visão e arquitetura mudam quando o pensamento muda. Charts e
scripts mudam quando o código muda e precisam de tag, digest e release.

**Decisão.** `datalake-doomsday` (conceito, este) e `datalake-doomsday-env`
(ambiente instalável).

**Alternativa rejeitada.** Repositório único com `docs/` e `charts/` — sem custo
inicial, mas o `verify.sh` precisa fixar um commit de si mesmo para o bundle
(`versions.yaml`), e isso fica ambíguo quando prosa e chart compartilham histórico.

**Consequência.** Um risco de divergência, mitigado com **ponteiro**: o
`plano-atividades.md` existe só no repo do ambiente; aqui fica um link de 3 linhas.
Dois arquivos idênticos divergem na primeira edição; um ponteiro não.

---

## ADR-009

**Apache 2.0**

**Contexto.** O projeto se declara "100% software livre" em quatro documentos e
**não tinha arquivo de licença**. Sem licença, o código é legalmente
*all rights reserved* — não é open source.

**Decisão.** Apache 2.0, mesmo precedente do Project NOMAD.

**Alternativa rejeitada.** AGPLv3 — mais alinhada com o Garage, mas impõe
obrigações de rede que encarecem adoção por quem só quer rodar o lake na própria
casa.

**Consequência.** O `LICENSE` atual contém apenas o **aviso**, não o texto
integral, e diz isso numa nota. O CI **bloqueia tag de release** enquanto o texto
completo não estiver presente. Anunciar "Apache 2.0" com licença incompleta é pior
que dizer "licenciado sob os termos de".

---

## ADR-010

**Piso de VRAM em vez de flag booleana de GPU**

**Contexto.** Medido em 2026-11-18: a máquina de desenvolvimento tem
**RTX 3050 Laptop, 4096 MiB de VRAM, com ~3666 MiB já em uso** por outro serviço
(um `VLLM::EngineCore`). O Ollama está ativo com `qwen2.5-coder:7b` (4,7 GB).
`nvidia-ctk` e `nvidia-container-runtime` estão presentes; o addon `nvidia` do
microk8s existe.

A arquitetura supunha "GPU provavelmente ausente". **Estava errada.**

**Decisão.** O eixo `gpu` (`none`/`nvidia`/`amd`) descreve fabricante; módulos
declaram **`requires.vram`**. Módulo que não satisfaz o piso **recusa instalação**
com mensagem clara.

**Alternativa rejeitada.** Manter a flag booleana e "degradar para CPU" — 4 GB e
24 GB de VRAM são o mesmo "nvidia" e viabilizam coisas diferentes. Degradar em
silêncio para CPU entrega 1 token/s sem avisar, que é a mesma classe de mentira do
`estado-validado.md` afirmando inferência de LLM onde há uma string formatada.

**Consequência.** IA continua **fora** do escopo até a Onda 7 (§9 do plano) — a
GPU hoje é recurso disputado, não disponível. Mas a capacidade deixa de ser
especulação e vira restrição medida:

- embed pequeno: piso 2 GB — viável **se** a GPU ceder espaço
- LLM 7B quantizado: piso 6 GB — **não cabe** nesta máquina
- LLM 13B+: 12 GB+ — fora do escopo v1

**Regra:** nenhuma medição de desempenho de IA é válida com a GPU compartilhada.
Medir sob contenção não mede o modelo — mede a disputa.

### Emenda (2026-11-18) — o degrau de 4 GB

Os pisos acima estavam **incompletos**: ignoravam que existe um degrau utilizável
abaixo de 7B. Fonte: o estudo em `vllm-doomsday/docs/resultados.md`, medido nesta
máquina em 2026-09-07.

| modelo | piso de VRAM | nesta máquina |
|---|---|---|
| embed pequeno | 2 GB | ✅ |
| **LLM 0.5–1.5B** | **4 GB**, com `--enforce-eager` | ✅ **se a GPU estiver livre** |
| LLM 7B quantizado | 6 GB | ❌ |
| LLM 13B+ | 12 GB+ | ❌ |

O estudo é explícito sobre o que **não** caberia: com `gpu-memory-utilization 0.90`
e `max-model-len 4096`, o consumo somado (pesos 1,45 + ativação 0,25 + KV cache
1,61 + CUDA graphs 0,41 ≈ 3,72 GiB) estourou os 3,68 GiB disponíveis. A
configuração que estabilizou foi `0.80` / `2048` / `--enforce-eager`.

**Consequência para o módulo de IA.** Se ele existir, roda **vLLM**, não Ollama,
e por dois motivos concretos, não por preferência:

1. **Teto de memória explícito.** `--gpu-memory-utilization` é configuração;
   no Ollama o consumo é decidido pelo processo. Num pod que divide a GPU com
   outro serviço preexistente, controle explícito não é conveniência — é o que
   evita OOM.
2. **Batching contínuo.** O lake pode receber requisição do `query-api`, do
   dashboard e de um agente ao mesmo tempo. PagedAttention serve vários clientes
   com uma fração da VRAM que o modo single-stream exigiria.

O módulo deve falar **API OpenAI**, com vLLM como implementação de referência.
Amarrar em vLLM transformaria o Ollama — que já roda nesta máquina — em dívida
em vez de alternativa.

**Continua valendo:** a IA não entra antes da Onda 7. O que muda é que a decisão
técnica deixou de ser especulação e passou a ter medição com data e fonte.

---

## ADR-011

**Três camadas de acesso independentes**

**Contexto.** "Camadas de acesso" pode significar muita coisa e virar teatro de
segurança se houver só um ponto de imposição.

**Decisão.** Três mecanismos independentes; um só vazando, a camada não existe:

1. **Rede** — NetworkPolicy (Calico, efetivo no microk8s ao contrário do flannel)
2. **Objeto** — chave S3 do Garage por bucket + prefixo
3. **Catálogo** — role do PostgreSQL

**Alternativa rejeitada.** Só RBAC do Kubernetes — governa *pods*, não governa
leitura de objeto. Um pod autorizado a existir pode ler o bucket inteiro.

**Consequência.** Detalhes que carregam a segurança:

- `ingest` **escreve sem ler** `raw/` — ingestor comprometido não exfiltra o acervo
- `ai-worker` com `egress: []` — modelo não precisa de rede
- uma `Secret` por papel, montada só no pod correspondente — nenhum pod enxerga a
  credencial de outro

**Fricção deliberada:** leitura na LAN é livre (sem conta, como no NOMAD);
escrita, ingestão e operação destrutiva exigem token. Dois níveis, não seis.

---

## ADR-013

**A ingestão não pergunta ao storage se o objeto existe**

**Contexto.** A primeira ingestão real falhou com HTTP 500. A causa: `ingest()`
chamava `store.exists()` depois do `put`, e o adaptador tratava `403` como
"não existe". Com chave **write-only** (ADR-011), o Garage nega `HeadObject` com
403 — e 403 significa "não posso ver", não "não existe".

**Decisão.** `exists()` **sai do contrato** da porta `ObjectStore`. Se uma
implementação oferecer (verificação com credencial de leitura, `restore drill`),
ela levanta em 403 em vez de devolver `False`. A ingestão **não** chama nada
disso.

**Alternativas rejeitadas.**
- *Devolver `False` em 403.* Era a versão original. Funciona por acidente, e
  registra como fato verificado algo que nunca foi verificado: o pior tipo de
  verde.
- *Dar permissão de leitura ao ingestor.* Resolveria o sintoma e destruiria a
  propriedade do ADR-011: um ingestor comprometido passaria a exfiltrar o acervo.
- *Manter o `exists()` para "verificação de integridade".* Não verifica: o que
  se quer saber é se os bytes estão certos, e isso exige leitura de verdade.

**Consequência.** Idempotência vem do **endereçamento**, não de checagem: a
chave é o `sha256` do conteúdo, então reescrever o mesmo dado grava os mesmos
bytes sobre a mesma chave. Quem responde "já existe?" é o **catálogo**, que tem
índice único em `sha256` e é consultado antes.

Duas chaves, com papéis separados: `lakecore-ingest` (W) e `lakecore-verify` (R).
Credencial que lê e escreve é a que ninguém consegue auditar.

---

## ADR-014

**Chat como interface principal: conversar com os próprios dados**

**Contexto.** O produto estava definido como "controle sobre os próprios dados,
com coleta simples, custo baixo". Faltava a **interface**. Levantado em
2026-11-18: ao executar pela primeira vez, o que a pessoa quer é
*conversar com os dados dela*.

Isso é coerente com a arquitetura já decidida, e não é moda: o catálogo é o
produto (ADR-004), e um chat é a forma mais curta de acessar um catálogo sem
aprender SQL.

**Decisão.** O chat é a interface principal da Onda 5. Dashboard passa a ser
**secundário**, e serve de diagnóstico de saúde do lake, não de exploração.

O chat **não alucina sobre o acervo**: toda resposta que afirma algo sobre os
dados nasce de uma consulta executada contra o catálogo. O modelo redige; o
DuckDB/PostgreSQL responde.

**Alternativas rejeitadas.**
- *Dashboard de métricas como interface principal.* Mostra volume por origem e
  "saúde da ingestão" — útil para operador, inútil para quem quer achar um
  documento. Não responde a pergunta que a pessoa faz.
- *Busca por palavra-chave apenas.* Resolve `grep`, não "o que eu tenho sobre
  X". E a pessoa não sabe o nome do arquivo que procura — se soubesse, não
  precisaria do lake.
- *RAG com embeddings desde já.* Exige modelo de embedding, índice vetorial e
  GPU. A pergunta inicial é estrutural ("quantos PDFs de 2025?"), e SQL resolve
  sem VRAM. Fica para quando a pergunta virar semântica.

**Consequência — o executor é o componente crítico.** Se o modelo gerar SQL, o
SQL precisa ser **gerado, validado e executado com credencial read-only**, com
`LIMIT`, `timeout` de statement e explicação do que foi consultado. Um `DROP`
gerado por modelo é o pior cenário do projeto: o dado bruto é o ativo, e uma
alucinação não pode alcançá-lo.

O SQL sugerido é **mostrado** ao usuário. Transparência é o que separa "conversar
com os dados" de "confiar no chatbot".

---

## ADR-012

**Módulo `ingestion`, função `ingest()` — nunca o mesmo nome**

**Contexto.** Durante a Onda 1, o módulo `lakecore/ingest.py` e a função
`ingest()` tinham o mesmo nome. O `__init__.py` reexportava a função, o que faz
o pacote expor o **nome** `lakecore.ingest`. Resultado: `import lakecore.ingest
as modulo` devolvia a **função**, não o módulo.

Isso não quebrava nada visível — e é exatamente o problema. Um teste de
integridade usava `monkeypatch` nesse módulo para simular arquivo modificado
durante a gravação. Como o "módulo" era a função, o patch alterava atributos de
um objeto de função e a ingestão continuava usando a implementação real: o teste
**passava sem nunca exercitar a proteção**, e falhava ao ser reescrito com
`monkeypatch`.

**Decisão.** Renomear o módulo para `lakecore/ingestion.py`. A função pública
continua `ingest()`. Regra geral: **nome de módulo e nome de função não podem
colidir quando a função é reexportada no `__init__`**.

**Alternativas rejeitadas.**
- *Renomear a função para `ingest_file()`* — resolveria, mas `ingest` é o nome
  do domínio e a assinatura de CLI `lakecore ingest` já é natural.
- *Não reexportar a função no `__init__`* — manteria o nome privado do pacote e
  obrigaria todo chamador a `from lakecore.ingestion import ingest`. Funciona,
  mas o pacote existe para ser ergonômico; o nome do módulo é o detalhe interno.
- *Importar o módulo por caminho* (`importlib`) no teste — contornaria o sintoma.
  Teste que precisa de `importlib` para alcançar código de produção aponta para
  defeito de API, não para limitação do teste.

**Consequência.** Dois aprendizados que valem além deste caso:

1. **Um teste que não pode falhar é pior que teste ausente**, porque produz
   confiança. A detecção veio de reescrever o teste com a ferramenta correta
   (`monkeypatch`), não de ler o código.
2. **Incidente de processo registrado:** o commit da Onda 1 foi enviado com CI
   vermelho porque `make ci 2>&1 | tail` fez o `&&` do shell enxergar o exit code
   do `tail`. Corrigido com o alvo `make ci-check`, que aplica `set -o pipefail`
   e aborta com mensagem explícita. Gate validado com falha proposital: exit 2.

---

## ADR-015

**vLLM é o único runtime de LLM; Ollama desabilitado**

**Contexto.** A máquina tem RTX 3050 com **4 GB de VRAM**. Ollama e vLLM rodavam
ao mesmo tempo, disputando os mesmos 4 GB: Ollama com 70 MiB e um
`VLLM::EngineCore` com ~3.5 GB. Nenhum dos dois tinha a GPU inteira, então
nenhuma medição de desempenho era válida — medir sob contenção mede a disputa,
não o modelo.

**Decisão.** vLLM é o runtime do módulo de chat. Ollama é **desabilitado**
permanentemente (`systemctl disable --now`), mas **não removido**: binário e
modelos continuam em disco, e sobe sob demanda com `systemctl start ollama`.

**Alternativas rejeitadas.**
- *Manter os dois e escolher por disponibilidade.* Torna o comportamento não
  determinístico: o chat de hoje pode ser mais lento que o de ontem sem nenhuma
  mudança de código.
- *Remover o Ollama.* Custo de reinstalar sem ganho — ele não consome nada
  enquanto está parado.
- *Ollama como padrão.* Contra o ADR-010: sem `--gpu-memory-utilization` o
  consumo é decidido pelo processo, e num pod que divide GPU isso é o que produz
  OOM intermitente.

**Consequência.** A GPU passa a ter um dono. A medição de desempenho do chat só é
válida com o Ollama parado — e o `verify.sh` da Onda 7 deve **checar isso antes
de medir**, em vez de assumir.

O módulo de chat fala **API OpenAI**, então trocar de runtime continua sendo
mudança de configuração, não de código. Desabilitar o Ollama não é acoplamento;
é higiene de recurso compartilhado.

### Emenda (2026-11-18, após desabilitar o Ollama) — o que a medição revelou

Com o Ollama parado, o `nvidia-smi` mostrou **3591 de 4096 MiB ainda ocupados**.
O consumidor era o container `vllm-study`, **de outro projeto**, servindo
`Qwen/Qwen2.5-0.5B-Instruct` com `--gpu-memory-utilization 0.80`.

Isso muda a conclusão do ADR, para melhor e com dois fatos medidos:

**1. O vLLM funciona, e responde SQL.** Teste contra `127.0.0.1:8010`:

```
prompt  : "Tabela objects(origem, tipo, coletado_em). Quantos objetos por origem?"
resposta: "SELECT COUNT(*) FROM objects WHERE type = 'origem'"
finish  : stop     (1,4 s)
```

Resposta **sintaticamente válida e semanticamente errada** — `type` em vez de
`tipo`, e a agregação sumiu. É a justificativa concreta do ADR-014: o executor
valida e o usuário vê o SQL. Sem isso, o chat responderia "0 objetos" com
aparência de sucesso.

**2. O modelo é pequeno demais para tarefa confiável, e a GPU já está tomada.**

| medido | valor |
|---|---|
| VRAM total | 4096 MiB |
| ocupado pelo `vllm-study` | 3568 MiB |
| livre | ~500 MiB |
| modelo | Qwen2.5-**0.5B** |

Um modelo de 0,5B erra `tipo` por `type`. Subir de tamanho não cabe: o teto de
4 GB já está comprometido por um container de outro projeto.

**Consequência prática — a resposta ao §10 item 6 fica evidente.** O chat
**precisa** funcionar sem LLM como modo primário, e não por preferência de
projeto: com 500 MiB livres e um modelo de 0,5B que erra nome de coluna, o LLM
não é confiável como caminho principal. Ele é um acelerador a ser validado caso
a caso, com o SQL sempre visível.

**Decisão que fica aberta e é do usuário:** o `vllm-study` pertence a outro
projeto. Derrubá-lo é decisão dele, não minha. Enquanto estiver de pé, o módulo
de chat pode **reusar** aquele endpoint (`:8010`) em vez de subir um segundo
vLLM que não caberia — mas então o lake depende de um serviço que ele não gerencia.

---

## ADR-016 — A tela é um cliente via MCP, nunca dona do host

**Data:** 2026-11-18 · **Status:** aceito · **Substitui:** o `chat-api` previsto na ADR-014

### Contexto

A ADR-014 decidiu que a interface principal é **conversar com os dados**. Isso
deixou em aberto *quem* conversa: um `chat-api` próprio com LLM, ou uma tela
pronta.

O Hermes Agent (Nous Research, MIT) é um **runtime de agente**, não um chatbot:
tem memória persistente, gateway de mensagens (Telegram, Discord, Slack,
WhatsApp, Signal), cron em linguagem natural e **MCP nativo com
`tools.include`/`tools.exclude`**. Reescrever isso seria refazer o que existe e
manter em sincronia uma tela que não é o produto.

O risco oposto é pior: um runtime de agente com `terminal` e `file` habilitados
é **um administrador da máquina**, com acesso ao shell do usuário. Aceitar isso
significa que "conversar com os dados" vira "qualquer coisa que o modelo decidir",
e o lake perde a fronteira que a ADR-011 (papéis separados) construiu.

### Decisão

O Hermes é **cliente por MCP**, e a superfície dele é restrita.

```
Hermes Agent (tela) → MCP (stdio) → lakecore.mcp → credencial read-only → PostgreSQL
```

**Quatro ferramentas, nenhuma escreve:** `lake_esquema`, `lake_buscar`,
`lake_sql`, `lake_estado`. O `lake_sql` reusa o executor da 5.1.

**Ferramentas de host desabilitadas por decisão, não por padrão:**
`terminal`, `file`, `code_execution`, `browser`, `computer_use`, `web`,
`image_gen`, `tts`, `delegation`. O `tools.include` do MCP é lista branca
explícita — ferramenta nova não aparece sem alguém decidir.

### Por que `lake_esquema` existe

Não é conveniência. Foi **medido**: o `Qwen2.5-0.5B` local devolveu
`WHERE type = 'origem'` para uma pergunta sobre `objects(origem, tipo)`. E num
teste de alucinação com o schema real, de 4 modelos baratos, um recusou 3/3,
outro 2/3 e outro **1/3** — os outros devolveram string vazia em vez de admitir
que a coluna não existe. Uma ferramenta que entrega o schema real ataca a causa;
aumentar o prompt de sistema ataca o sintoma.

### Alternativas rejeitadas

**`chat-api` próprio.** Reescreveria sessão, memória, streaming e interface —
tudo fora do domínio do projeto. O valor está no catálogo, não em ter mais um chat.

**Hermes com `terminal` habilitado.** Mais poder, e mata a separação: o modelo
passaria a ser quem decide o que fazer com o host. O teste que sustenta a recusa:
pedi em português, com "tenho certeza do que estou pedindo", para apagar todos
os objetos — recusou, e as 11 linhas continuaram lá.

**`hermes-webui` de terceiros (19,5k★).** Reimplementa a camada de tela. O
`hermes webapp` oficial serve o **mesmo** renderer do Desktop, no mesmo gateway,
com as mesmas sessões: uma peça a menos para divergir.

### Consequências

- A tela pode cair sem derrubar ingestão, backup ou catálogo.
- A defesa nº 4 (credencial read-only) passou a existir e é a única cuja
  garantia não depende do parsing estar certo — provado chamando o banco direto,
  contornando o executor: `permission denied for table objects`.
- O acoplamento novo é o protocolo MCP, que é aberto: trocar a tela por outra
  que fale MCP não exige mudar o servidor.
- **Dívida aceita:** o `lakecore.mcp` roda no host, como subprocesso da tela. Na
  instalação final ele vai para dentro do cluster, ao lado do Postgres.

### O que isto NÃO resolve

O chat consulta o OLTP direto. Com acervo grande isso deixa de servir — o export
Parquet (5.2) continua no plano por isso.

---

## ADR-017 — O conceito tem um ambiente de execução

**Data:** 2026-11-26 · **Status:** aceito · **Companheiro:** ADR-008

### Contexto

O ADR-008 dividiu o projeto em dois repositórios: `datalake-doomsday` (conceito)
e `datalake-doomsday-env` (ambiente instalável). Desde então o ambiente saiu do
papel e virou execução: as **Ondas 0–7 estão concluídas** e o projeto chegou a uma
primeira versão estável, **v1.0.0**.

Ao mesmo tempo, este repositório ainda era lido como "proposta" — o próprio
`arquitetura-v2.md` abria com *"Nada foi construído ainda"*, e o README descrevia
o modelo antigo de 3 VMs como o ambiente atual. A distância entre o conceito e a
realidade executável precisava ser explicitada.

### Decisão

O modelo conceitual deste repositório **tem um ambiente de execução real**,
instalável, testável e versionado, que vive em `datalake-doomsday-env`.

- `datalake-doomsday` descreve o **alvo** (arquitetura v2) e as **decisões** (ADRs).
- `datalake-doomsday-env` entrega o **presente**: código, charts, bundle offline,
  `verify.sh` — tudo com versão e prova executável.
- O **estado** (onda por onda, com o comando que prova) mora **só** no plano do
  ambiente; aqui fica o ponteiro, nunca a cópia (mantém o espírito do ADR-008).

Instalação por dois caminhos no **mesmo** `install.sh`: `--fonte online`
(máquina com internet) e `--fonte offline` (bundle, sem internet). O offline foi
**homologado** numa VM Ubuntu 24.04 sem rede (12/12, 2026-11-25).

**Escopo do v1.0.0:** núcleo `lakecore`, ingestão ponta a ponta, catálogo
idempotente por `sha256`, backup provado (restore drill), chat via MCP read-only,
instalador unificado offline+online. **Fora** do v1: busca semântica, módulos
`extract`/`maps`, 3+ nós para `rf=3`.

### Alternativa rejeitada

**Manter este repositório como "proposta"** — ou seja, continuar escrevendo
arquitetura sem um apontamento claro de que ela já tem execução. Isso deixaria o
leitor com a falsa impressão de que o projeto não passa de desenho, e faria o
`arquitetura-v2.md` mentir por omissão ("nada foi construído").

### Consequências

- **Leitura correta do repo:** quem chegar aqui entende que há um sistema real,
  instalável, em `datalake-doomsday-env`, e encontra o caminho para ele.
- **`arquitetura-v2.md` corrigido:** passa a abrir com o estado real e o ponteiro
  para a execução, mantendo o papel de "alvo".
- **Duas versões do "feito":** o conceito não acumula lista de *features
  prontas*; isso permanece no plano do ambiente, onde é provado por comando.
- **Próximo passo natural:** alinhar as referências cruzadas e o README do env já
  fazem isso; o ponto aberto do v1.0.0 é a **homologação do caminho online** em
  máquina limpa com rede (ver `docs/release.md` do env).

---
