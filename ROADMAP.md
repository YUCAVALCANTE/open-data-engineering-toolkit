# Roadmap

Execução sequencial, um pacote por quinzena (14 dias corridos, cerca de 10 dias úteis e 16 a 24
horas de trabalho por ciclo). Pausa de fim de ano de 21/12/2026 a 03/01/2027, que pode ser usada
para ajustes do Alfa sem compromisso de nova release. Os ciclos correm em paralelo aos projetos de
pesquisa maiores.

Cada ciclo termina num **gate de v0.1**. O marco correspondente está em
[Milestones](../../milestones), com uma issue por pacote; o andamento aparece também no board
[Roadmap 2027–2031](https://github.com/users/YUCAVALCANTE/projects/2).

## Ciclo padrão

| Dia | Atividade | Evidência |
|---|---|---|
| D1 | Definir contrato, fontes, comparável e aceite | ADR e backlog mínimo |
| D2–D5 | Núcleo e testes unitários incrementais | API funcionando localmente |
| D6–D7 | CLI, saída, erros e exemplo real | Execução ponta a ponta |
| D8 | Resultados, riscos, desempenho e documentação | Relatório com limitações |
| D9 | Empacotar e instalar em ambiente limpo | Wheel/sdist + CI |
| D10 | Licença, README, changelog e gate | Candidato a publicação |

## Pacotes

### 01 · Alfa — Brazilian CPF & CNPJ Integrity Toolkit

**Ciclo:** 07/12/2026 a 20/12/2026 · **Distribuição:** `ode-alfa`

Validação offline de CPF e CNPJ, inclusive o alfanumérico, sem perder zeros nem letras.

**MVP da quinzena:** Cálculo e validação CPF/CNPJ, normalização, formatação, motivos de falha, CLI e wheel local.

### 02 · ParquetGuard — Parquet Schema & Integrity Analyzer

**Ciclo:** 04/01/2027 a 17/01/2027 · **Distribuição:** `ode-parquetguard`

Detecta incompatibilidades de schema entre partições Parquet antes de quebrar o pipeline.

**MVP da quinzena:** Inspecionar footer de diretório local, comparar dois manifestos ou um contrato JSON, emitir diferenças e relatório JSON.

### 03 · Delta — Dataset Reconciliation & Version Comparison

**Ciclo:** 18/01/2027 a 31/01/2027 · **Distribuição:** `ode-delta`

Compara duas versões de uma base por chave: inseridos, removidos e alterados.

**MVP da quinzena:** Comparar dois Parquets ou CSVs, exigir chave única, classificar inseridos/removidos/alterados e exportar Parquet/JSON.

### 04 · Nexus — Brazilian Business Entity Resolution Toolkit

**Ciclo:** 01/02/2027 a 14/02/2027 · **Distribuição:** `ode-nexus`

Vincula estabelecimentos entre cadastros quando o CNPJ falta ou não confere, com evidência.

**MVP da quinzena:** Parear dois arquivos de estabelecimentos: igualdade por CNPJ textual, blocking por município e nome, score textual e fila de revisão.

### 05 · Taxon — Semantic Economic Activity Classification Toolkit

**Ciclo:** 15/02/2027 a 28/02/2027 · **Distribuição:** `ode-taxon`

Sugere subclasses CNAE a partir de descrições reais de atividade, com versão da taxonomia.

**MVP da quinzena:** Importar catálogo oficial versionado de uma edição, buscar por TF-IDF e retornar top-k com código, descrição e referência.

### 06 · Aegis — Data Quality & Pipeline Testing Toolkit

**Ciclo:** 01/03/2027 a 14/03/2027 · **Distribuição:** `ode-aegis`

Contratos de qualidade versionados que bloqueiam uma publicação inconsistente.

**MVP da quinzena:** Contrato YAML com colunas, nulidade, domínio, faixa e unicidade; ler CSV/Parquet; devolver JSON e erros por regra.

### 07 · Chronos — Time Series Leakage & Validation Toolkit

**Ciclo:** 15/03/2027 a 28/03/2027 · **Distribuição:** `ode-chronos`

Audita vazamento temporal e gera validação walk-forward sem informação do futuro.

**MVP da quinzena:** Auditar timestamps de disponibilidade versus cutoff; marcar ausências; gerar splits walk-forward com gap e relatório.

### 08 · Atlas — Brazilian Open Data Connector SDK

**Ciclo:** 29/03/2027 a 11/04/2027 · **Distribuição:** `ode-atlas`

Interface Python uniforme para dados públicos brasileiros, com cache e proveniência.

**MVP da quinzena:** Um conector BCB SGS, cache local, metadados da consulta, controle de erros e exportação CSV.

### 09 · Mnemosyne — Context Engineering & Memory Evaluation Toolkit

**Ciclo:** 12/04/2027 a 25/04/2027 · **Distribuição:** `ode-mnemosyne`

Mede quando recuperação e memória preservam a qualidade de LLMs com contexto longo.

**MVP da quinzena:** Harness para um modelo local via Ollama, corpus público versionado, comparação full-context vs recuperação lexical sob orçamento, métricas em JSON/CSV.

### 10 · VectorScope — Vector Search Benchmark & Geometry Analyzer

**Ciclo:** 26/04/2027 a 09/05/2027 · **Distribuição:** `ode-vectorscope`

Benchmark de índices vetoriais: recall, latência e memória em coleções reais.

**MVP da quinzena:** Benchmark local NumPy/FAISS Flat vs HNSW sobre um dataset real, dimensão nativa até 512, ground truth exato, recall@k e latência.

## Depois da v0.1

Cada pacote segue seu próprio roadmap no repositório (por exemplo, o Alfa planeja adaptadores
de lote na v0.2 e scanner de código na v0.3). O sucesso da coleção não depende de lançar dez
pacotes em datas fixas, e sim de releases pequenas, confiáveis e mantidas.
