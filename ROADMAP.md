# Roadmap

Execução sequencial, um pacote por ciclo de **1 ou 2 semanas** (revisão de 06/12/2026: o Alfa,
planejado para duas semanas, chegou à v0.3.0 em um dia). Pacotes com ML, benchmark ou dados
externos (Nexus, Taxon, Mnemosyne, VectorScope) ficam com 2 semanas; os demais, com 1. Pausa de fim de ano de 21/12/2026 a 03/01/2027, que pode ser usada
para ajustes do Alfa sem compromisso de nova release. Os ciclos correm em paralelo aos projetos de
pesquisa maiores.

Cada ciclo termina num **gate de v0.1**. O marco correspondente está em
[Milestones](../../milestones), com uma issue por pacote; o andamento aparece também no board
[Roadmap 2026–2031](https://github.com/users/YUCAVALCANTE/projects/2).

## Ciclo padrão

| Dia | Atividade | Evidência |
|---|---|---|
| D1 | Definir contrato, fontes, comparável e aceite | ADR e backlog mínimo |
| D2–D5 | Núcleo e testes unitários incrementais | API funcionando localmente |
| D6–D7 | CLI, saída, erros e exemplo real | Execução ponta a ponta |
| D8 | Resultados, riscos, desempenho e documentação | Relatório com limitações |
| D9 | Empacotar e instalar em ambiente limpo | Wheel/sdist + CI |
| D10 | Licença, README, changelog e gate | Candidato a publicação |

Esta é a sequência de um ciclo de 2 semanas. No ciclo de 1 semana as mesmas etapas cabem em
5 dias úteis, porque o `ode-template` já traz CI, empacotamento e publicação prontos: D1 contrato,
D2–D3 núcleo e testes, D4 CLI e exemplo real, D5 documentação, build e gate.

## Pacotes

### 01 · Alfa — Brazilian CPF & CNPJ Integrity Toolkit

**Ciclo:** 07/12/2026 a 20/12/2026 (publicado em 05/12/2026) · **Distribuição:** `ode-alfa`

Validação offline de CPF e CNPJ, inclusive o alfanumérico, sem perder zeros nem letras.

**MVP do ciclo:** Cálculo e validação CPF/CNPJ, normalização, formatação, motivos de falha, CLI e wheel local.

### 02 · ParquetGuard — Parquet Schema & Integrity Analyzer

**Ciclo:** 04/01/2027 a 10/01/2027 (1 semana) · **Distribuição:** `parquetguard`

Detecta incompatibilidades de schema entre partições Parquet antes de quebrar o pipeline.

**MVP do ciclo:** Inspecionar footer de diretório local, comparar dois manifestos ou um contrato JSON, emitir diferenças e relatório JSON.

### 03 · Delta — Dataset Reconciliation & Version Comparison

**Ciclo:** 11/01/2027 a 17/01/2027 (1 semana) · **Distribuição:** `deltadiff`

Compara duas versões de uma base por chave: inseridos, removidos e alterados.

**MVP do ciclo:** Comparar dois Parquets ou CSVs, exigir chave única, classificar inseridos/removidos/alterados e exportar Parquet/JSON.

**Andamento (09/12/2026):** [repositório independente](https://github.com/YUCAVALCANTE/deltadiff)
criado a partir do ode-template; [alpha 0.1.0a1 em revisão](https://github.com/YUCAVALCANTE/deltadiff/pull/1),
com API/CLI, testes, exemplo real rastreável, benchmark e build. Publicação em índices
pendente de configuração e aprovação; a issue permanece aberta até o gate de liberação.

### 04 · Nexus — Brazilian Business Entity Resolution Toolkit

**Ciclo:** 18/01/2027 a 31/01/2027 (2 semanas) · **Distribuição:** `nexus-cnpj`

Vincula estabelecimentos entre cadastros quando o CNPJ falta ou não confere, com evidência.

**MVP do ciclo:** Parear dois arquivos de estabelecimentos: igualdade por CNPJ textual, blocking por município e nome, score textual e fila de revisão.

### 05 · Taxon — Semantic Economic Activity Classification Toolkit

**Ciclo:** 01/02/2027 a 14/02/2027 (2 semanas) · **Distribuição:** `taxon-cnae`

Sugere subclasses CNAE a partir de descrições reais de atividade, com versão da taxonomia.

**MVP do ciclo:** Importar catálogo oficial versionado de uma edição, buscar por TF-IDF e retornar top-k com código, descrição e referência.

### 06 · Aegis — Data Quality & Pipeline Testing Toolkit

**Ciclo:** 15/02/2027 a 21/02/2027 (1 semana) · **Distribuição:** `aegis-quality`

Contratos de qualidade versionados que bloqueiam uma publicação inconsistente.

**MVP do ciclo:** Contrato YAML com colunas, nulidade, domínio, faixa e unicidade; ler CSV/Parquet; devolver JSON e erros por regra.

### 07 · Chronos — Time Series Leakage & Validation Toolkit

**Ciclo:** 22/02/2027 a 28/02/2027 (1 semana) · **Distribuição:** `chronos-guard`

Audita vazamento temporal e gera validação walk-forward sem informação do futuro.

**MVP do ciclo:** Auditar timestamps de disponibilidade versus cutoff; marcar ausências; gerar splits walk-forward com gap e relatório.

### 08 · Atlas — Brazilian Open Data Connector SDK

**Ciclo:** 01/03/2027 a 07/03/2027 (1 semana) · **Distribuição:** `atlas-br`

Interface Python uniforme para dados públicos brasileiros, com cache e proveniência.

**MVP do ciclo:** Um conector BCB SGS, cache local, metadados da consulta, controle de erros e exportação CSV.

### 09 · Mnemosyne — Context Engineering & Memory Evaluation Toolkit

**Ciclo:** 08/03/2027 a 21/03/2027 (2 semanas) · **Distribuição:** `mnemosyne-eval`

Mede quando recuperação e memória preservam a qualidade de LLMs com contexto longo.

**MVP do ciclo:** Harness para um modelo local via Ollama, corpus público versionado, comparação full-context vs recuperação lexical sob orçamento, métricas em JSON/CSV.

### 10 · VectorScope — Vector Search Benchmark & Geometry Analyzer

**Ciclo:** 22/03/2027 a 04/04/2027 (2 semanas) · **Distribuição:** `vectorscope-bench`

Benchmark de índices vetoriais: recall, latência e memória em coleções reais.

**MVP do ciclo:** Benchmark local NumPy/FAISS Flat vs HNSW sobre um dataset real, dimensão nativa até 512, ground truth exato, recall@k e latência.

## Depois da v0.1

Cada pacote segue seu próprio roadmap no repositório (por exemplo, o Alfa planeja adaptadores
de lote na v0.2 e scanner de código na v0.3). O sucesso da coleção não depende de lançar dez
pacotes em datas fixas, e sim de releases pequenas, confiáveis e mantidas.
