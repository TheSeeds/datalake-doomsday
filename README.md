# datalake-doomsday

Data lake resiliente, de baixo custo e modular, para preservar e organizar tudo
que puder ser capturado em ambientes com infraestrutura mínima — e que **instala
sem internet**, em hardware de 16–32 GB de RAM, crescendo por adição de nó.

> **Status: projeto lançado e público (v1.0.0, 2026-11-26).** Este repositório é o
> **conceito**; o ambiente de execução vive em `datalake-doomsday-env`. Veja
> ["Dois repositórios, um projeto"](#dois-repositórios-um-projeto).
>
> **Quer apoiar?** O projeto busca infraestrutura física de homologação (16 GB,
> `rf=3`) de forma transparente — veja [`seja-um-apoiador/`](seja-um-apoiador/README.md)
> e a visão em [`docs/financiamento.md`](docs/financiamento.md).

---

## Visão geral

O datalake-doomsday é uma proposta de data lake resiliente, de baixo custo e
modular, pensado para preservar e organizar tudo que puder ser capturado em
ambientes com infraestrutura mínima, pouca sofisticação operacional e
necessidade de continuidade.

A ideia central é construir uma **base de memória digital** que sobreviva a
limitações técnicas, falhas locais e restrições de recursos — mantendo o valor
do dado mesmo quando a infraestrutura é simples ou degradada.

## Compromisso de software livre

Projeto **100% software livre e open source**. Todos os componentes, módulos,
scripts, documentação e padrões de desenvolvimento priorizam:

- código aberto
- transparência
- reuso comunitário
- ausência de lock-in de fornecedor
- compatibilidade com infraestrutura livre e acessível

Licença **Apache 2.0**. Ver [`LICENSE`](LICENSE).

## O que o projeto deve permitir

O sistema deve ser capaz de receber e organizar:

- textos e documentos
- registros e logs
- imagens e arquivos multimídia
- dados tabulares
- arquivos binários e outras fontes legíveis
- informações provenientes de sensores, máquinas e ambientes locais

## O que o projeto não é

Não é um cluster Hadoop completo, nem uma solução de alto custo e alta
complexidade, nem um banco de dados rígido com schema obrigatório, nem um sistema
que depende de grande infraestrutura para funcionar.

## Declaração resumida

Um data lake de baixo custo, resiliente e modular para preservar e organizar
dados heterogêneos em infraestruturas mínimas — armazenamento bruto idempotente
por `sha256`, catalogação com proveniência obrigatória, conversa com os próprios
dados e uso como base de conhecimento para análise e IA.

---

## Dois repositórios, um projeto

O datalake-doomsday é dividido em **dois repositórios** (ADR-008), com finalidades
distintas, de propósito:

| repositório | contém | mudanças quando |
|---|---|---|
| **`datalake-doomsday`** (este) | visão, arquitetura, decisões (ADR), compromisso de licença | o desenho muda |
| **[`datalake-doomsday-env`](https://github.com/TheSeeds/datalake-doomsday-env)** | charts, código `lakecore`, scripts, bundle, plano executável | o código muda, e precisa de tag/digest/release |

Este repositório guarda o **conceito**: `docs/arquitetura-v2.md` (o alvo) e
`docs/decisoes.md` (os ADRs). O **ambiente de execução** real — instalável,
testável, versionado — vive no `datalake-doomsday-env`.

> **Ponteiro, não cópia.** O `docs/plano-atividades.md` daqui é um link para o
> plano no repo do ambiente. Dois arquivos idênticos divergem na primeira edição;
> um ponteiro não.

### Como se relacionam (grafia técnica)

```
[datalake-doomsday]  conceito →  arquitetura-v2 + ADRs
        │
        │  decisão vira chart/código (ADR-001..016)
        ▼
[datalake-doomsday-env]  execução →  lakecore + charts + bundle offline + verify.sh
```

O **estado real** do que já está construído (onda por onda, com a prova executável)
não se registra aqui — está no
[`plano-atividades.md` do env](https://github.com/TheSeeds/datalake-doomsday-env/blob/main/docs/plano-atividades.md).
Os ADRs registram **decisão** (com a alternativa rejeitada); o plano registra
**andamento** (com o comando que prova). Misturar os dois faz um ADR virar diário.

---

## Estado atual do projeto

Projeto **lançado e público** na **v1.0.0** (2026-11-26), após as **Ondas 0–7**
concluídas. O lake está **instalável por dois caminhos** no mesmo `install.sh`:

| caminho | quem usa | fonte |
|---|---|---|
| `--fonte online` | máquina com internet | microk8s do store + imagens GHCR + registries públicos |
| `--fonte offline` | máquina **sem** internet | bundle (snaps + imagens + charts, verificados por checksum) |

- **Offline homologado**: `install.sh && verify.sh` verdes (12/12) numa VM Ubuntu
  24.04 sem rede (2026-11-25).
- **Online**: mesmo `install.sh`, sem a etapa do bundle.
- Migração do catálogo roda no próprio install (P1 da Onda 7 corrigido).
- Ambiente na **v1.1.0** (2026-12-28): restore drill provado, bundle 8,5 G,
  `raw/` em disco externo e acervo real de **33.000 objetos (11,4 GB, 9 origens)**;
  o painel é público em **[`lake.iamcflb.cc`](https://lake.iamcflb.cc/)**
  (basic-auth no Ingress — infra do `iamcflb`).

Detalhes e comandos: [ambiente (README)](https://github.com/TheSeeds/datalake-doomsday-env),
[release](https://github.com/TheSeeds/datalake-doomsday-env/blob/main/docs/release.md).

O que isso significa concretamente hoje:

- um arquivo entra, o objeto vai para o **Garage** e a linha aparece no **catálogo**,
  idempotente por `sha256`;
- o `raw/` é imutável; `derived/` é regenerável; `backup/` tem retenção definida;
- backup **provado** (restore drill compara contagem + md5 — não só "o job rodou");
- você **conversa com seus dados** via MCP e no painel da API (público em
  `lake.iamcflb.cc`), com SQL read-only e quatro camadas de defesa contra escrita;
- a **web entra como Markdown** pela porta `internet/` (ADR-019), com o artigo
  convertido antes da ingestão — HTML cru não é preservado;
- decisões recentes: **ADR-020** (lake aceita qualquer arquivo, conversão sob
  demanda), **ADR-021** (financiamento aberto), **ADR-022** (hardware financiado
  é comprável; a máquina local é base de referência) e **ADR-018** (discos USB —
  adiado até a máquina física do lake existir; os padrões de filesystem e
  montagem já valem para o disco em produção).

O **futuro** (fora do v1, sem promessa de data) está registrado nos ADRs e no plano:
busca semântica sobre GPU, mais módulos (`extract`, `maps`), 3+ nós para `rf=3`.

---

## Estrutura deste repositório (conceito)

- `docs/` — arquitetura, decisões, guardrails, escopo
- `seja-um-apoiador/` — como apoiar, metas e livro-caixa público
  ([`docs/financiamento.md`](docs/financiamento.md) define a visão e as regras;
  [`docs/hardware-desejavel.md`](docs/hardware-desejavel.md) traz modelos, preços
  e links de compra no Mercado Livre)
- `src/`, `infra/`, `sandbox/`, `examples/` — registros históricos do laboratório
  original (3 VMs), substituídos pela arquitetura v2
- `.github/workflows/` — validações automáticas

> **Nota histórica:** os arquivos que descrevem o modelo **antigo** de 3 VMs
> (Vagrant + MinIO + vLLM) permanecem como registro — a migração para a
> arquitetura v2 (microk8s + Garage + um único instalador) está **concluída**.
> A fonte de verdade é a [arquitetura v2](docs/arquitetura-v2.md) e o
> [plano do env](https://github.com/TheSeeds/datalake-doomsday-env/blob/main/docs/plano-atividades.md).

---

## Política de operação

- o conceito evolui quando o pensamento evolui; o ambiente evolui quando o código
  evolui (e recebe tag/digest/release);
- não versionar segredos, tokens, chaves privadas, certificados nem dados
  sensíveis reais;
- manter valores de laboratório em placeholders ou variáveis de ambiente fora do
  repositório;
- usar apenas redes e endpoints de laboratório em ambiente controlado.