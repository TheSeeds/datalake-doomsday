# ADR-021 — Financiamento aberto e transparência

**Status:** aceito

**Data:** 2026-12-28

---

## Contexto

O datalake-doomsday está público na v1.0.0, 100% software livre (Apache 2.0,
ADR-009), mas ainda não tem infraestrutura física de homologação: não há nó
sempre-ligado, nem cluster de 3 nós para provar `rf=3`, nem restore drill
físico. A arquitetura v2 assume 16 GB de RAM e ~500 GB por nó — e a homologação
real em hardware modesto é pendência declarada do próprio projeto.

O mantenedor não tem verba própria. Ao mesmo tempo, o ONNI (produto comercial)
está sendo desenhado como camada **sobre** este projeto, e precisa ficar claro
que o dinheiro do projeto aberto não pode financiar código fechado.

A pergunta é: **como conseguir equipamento e manutenção sem trocar a licença,
sem captura por um único doador e sem burocracia que mate o projeto antes do
primeiro real?**

## Decisão

Adotar um modelo explícito de **financiamento comunitário e transparente**,
documentado em [`financiamento.md`](financiamento.md) e operacionalizado em
[`../seja-um-apoiador/README.md`](../seja-um-apoiador/README.md):

1. **O projeto é o beneficiário, não o produto.** Financiamento não muda
   licença, escopo nem direção técnica; doador não compra feature nem
   exclusividade.
2. **Meta fechada.** A compra de cada nó só acontece quando a meta fecha;
   sobra vai para a próxima meta ou é devolvida; não se acumula dinheiro
   parado indefinidamente.
3. **Transparência radical.** Livro-caixa público, fechamento mensal e recibo
   (com dados pessoais tarjados) para todo gasto; relatório técnico do que o
   hardware permitiu provar.
4. **Ordem de prioridade das fontes:** doação de equipamento usado (6ª/7ª
   geração) → apoio recorrente de pessoas físicas (GitHub Sponsors/Open
   Collective) → apoios de pequenas empresas → editais nacionais (FAPESP +
   MCTI/MCom/CGI.br, FAPESP PIPE) → fundos internacionais (NLnet/NGI Zero,
   Sovereign Tech Agency, GitHub Secure Open Source Fund) → créditos em
   espécie (nuvem grátis, CI pública). Nenhuma fonte passa de **25% do
   orçamento anual**.
5. **Entidade:** prioridade para **fiscal host Open Collective** (Open Source
   Europe ou Open Source Collective) pela transparência nativa; abrir PJ
   brasileira (ME/Inova Simples) só quando houver edital nacional ou verde
   concreto.
6. **Separação do ONNI.** O ONNI é consumidor do upstream: importa o que tem
   de bom e devolve ao projeto aberto o que for genérico (bug, teste, doc,
   performance) sob Apache 2.0. Nenhum real deste financiamento custeia código
   fechado; se o ONNI virar empresa, tem caixa e contabilidade próprios.
7. **M0 primeiro.** O argumento para qualquer doador ou edital é evidência
   executada: CI pública com k3d de 3 nós rodando `verify.sh`, VM gratuita de
   demonstração e consumo medido — antes de pedir dinheiro.

## Alternativas rejeitadas

- **Investimento em equity / startup.** Transforma o projeto aberto em
  empresa antes de existir produto e cria dever fiduciário para com o
  investidor — vai contra P1/P7. O GitHub Fund (equity) fica explicitamente
  fora deste modelo.
- **Plataforma de crowdfunding com brindes/recompensas.** Cria expectativa de
  produto, consome energia em marketing e obriga a comprar brinde que não
  ajuda o projeto. Rejeitada: o retorno é transparência e relatório técnico.
- **Depender só de edital público.** Edital tem prazo, enquadramento e
  exige PJ ou instituição; enquanto isso o projeto para. Rejeitada: edital é
  fonte complementar, não fonte única.
- **Depender só de nuvem gratuita.** Free tier muda sem aviso — a Oracle
  cortou Ampere A1 pela metade em jun/2026 — e não fornece hardware físico
  para medir consumo, `rf=3` real nem restore drill. Rejeitada como
  substituta; aprovada como M0/protótipo.
- **Guardar dinheiro na conta pessoal sem livro-caixa.** Simples, mas sem
  prestação de contas não há confiança nem edital. Rejeitada para valores acima
  da ponte inicial.
- **Não financiar e esperar hardware.** Já é o estado atual: o projeto está
  lançado e a homologação física continua pendente.

## Consequências

- O projeto ganha um **documento de visão de financiamento** (`docs/financiamento.md`)
  e uma **página de entrada para apoiadores** (`seja-um-apoiador/README.md`),
  sem alterar licença nem arquitetura.
- O **livro-caixa** vira parte do repositório: qualquer aporte ou gasto é
  rastreável por PR.
- **Decisões abertas** ficam registradas em `financiamento.md §11` — fiscal
  host, data de abertura de campanha, parceiro institucional para a chamada
  FAPESP de Software Livre (prazo 22/02/2027) e eventual ME para o PIPE
  (pré-proposta 26/01/2027).
- O ONNI tem regra explícita de **contribuição de volta** e de caixa separado,
  alinhada ao ADR-001 do ONNI (camada de produto sobre a base TheSeed, não fork
  total).
