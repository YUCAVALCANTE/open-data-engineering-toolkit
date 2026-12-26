# Open Data Engineering Toolkit

**Dez pacotes Python pequenos e independentes para problemas reais de dados, software e IA.**

Cada pacote resolve um caso de uso específico com uma API simples, testes, dados reais quando
fazem sentido e publicação no PyPI. A contribuição não está em recriar ferramentas que já
existem, e sim em reduzir a fricção de um problema concreto e mostrar, com testes comparáveis,
em que condições a solução é útil. Uma interface simples deve ocultar complexidade, não erros.

> **Status:** em execução. O Alfa está no PyPI ([`ode-alfa` 0.3.0](https://pypi.org/project/ode-alfa/),
> 05/12/2026: validação, lote CSV/Parquet, scanner de código e auditoria de migração) e o Delta
> em alpha ([`deltadiff` 0.1.0a3](https://pypi.org/project/deltadiff/), 09/12/2026); os outros
> oito pacotes são especificações.

## Os pacotes

| # | Pacote | O que resolve | Distribuição | Ciclo da v0.1 | Status |
|---|---|---|---|---|---|
| 01 | **Alfa** · Brazilian CPF & CNPJ Integrity Toolkit | Validação offline de CPF e CNPJ, inclusive o alfanumérico, sem perder zeros nem letras | [`ode-alfa`](https://github.com/YUCAVALCANTE/ode-alfa) | 07/12/2026 → 20/12/2026 | **0.3.0 no PyPI** (05/12/2026) |
| 02 | **ParqLens** · Parquet Schema & Integrity Analyzer | Detecta incompatibilidades de schema entre partições Parquet antes de quebrar o pipeline | [`parqlens`](https://github.com/YUCAVALCANTE/parqlens) | 04/01/2027 → 10/01/2027 | implementado, em validação |
| 03 | **Delta** · Dataset Reconciliation & Version Comparison | Compara duas versões de uma base por chave: inseridos, removidos e alterados | [`deltadiff`](https://github.com/YUCAVALCANTE/deltadiff) | 11/01/2027 → 17/01/2027 | **0.1.0a3 no PyPI** (09/12/2026) |
| 04 | **[CNPJMatch](https://github.com/YUCAVALCANTE/cnpjmatch)** · Brazilian Business Entity Resolution Toolkit | Vincula estabelecimentos entre cadastros quando o CNPJ falta ou não confere, com evidência | `cnpjmatch` | 18/01/2027 → 31/01/2027 | em validação |
| 05 | **Taxon** · Semantic Economic Activity Classification Toolkit | Sugere subclasses CNAE a partir de descrições reais de atividade, com versão da taxonomia | `taxon-cnae` | 01/02/2027 → 14/02/2027 | especificado |
| 06 | **Aegis** · Data Quality & Pipeline Testing Toolkit | Contratos de qualidade versionados que bloqueiam uma publicação inconsistente | `aegis-quality` | 15/02/2027 → 21/02/2027 | especificado |
| 07 | **Chronos** · Time Series Leakage & Validation Toolkit | Audita vazamento temporal e gera validação walk-forward sem informação do futuro | `chronos-guard` | 22/02/2027 → 28/02/2027 | especificado |
| 08 | **Atlas** · Brazilian Open Data Connector SDK | Interface Python uniforme para dados públicos brasileiros, com cache e proveniência | `atlas-br` | 01/03/2027 → 07/03/2027 | especificado |
| 09 | **Mnemosyne** · Context Engineering & Memory Evaluation Toolkit | Mede quando recuperação e memória preservam a qualidade de LLMs com contexto longo | `mnemosyne-eval` | 08/03/2027 → 21/03/2027 | especificado |
| 10 | **VectorScope** · Vector Search Benchmark & Geometry Analyzer | Benchmark de índices vetoriais: recall, latência e memória em coleções reais | `vectorscope-bench` | 22/03/2027 → 04/04/2027 | especificado |

Cada pacote tem um ciclo de **1 semana** (ParqLens, Delta, Aegis, Chronos, Atlas) ou **2 semanas**
(CNPJMatch, Taxon, Mnemosyne, VectorScope, que dependem de ML, benchmark ou dados externos) até a v0.1,
com pausa de 21/12/2026 a 03/01/2027. O Alfa saiu antes do prazo: v0.3.0 no PyPI em 05/12/2026.
Calendário revisado em 06/12/2026; a coleção termina em 04/04/2027.
As datas são metas, não compromissos: se um gate falha, a publicação é adiada ou o escopo é
reduzido, nunca a qualidade. Detalhes em [ROADMAP.md](ROADMAP.md).

## Princípios

- **Independência.** Cada pacote tem repositório, `pyproject.toml`, testes, versão e release
  próprios. Reutilização entre eles é opcional (extras ou adaptadores), sem dependência circular
  e sem obrigar a instalar a coleção inteira.
- **Simplicidade com exatidão.** Uma operação comum cabe em poucas linhas; erros nunca são
  silenciosos; a entrada nunca é alterada sem autorização.
- **Evidência antes de alegação.** Comparações com ferramentas existentes no mesmo ambiente,
  com hardware, versões e volume registrados. Se a alternativa atender melhor, o pacote vira
  adaptador ou reduz o escopo.
- **Dados reais com proveniência.** Versão, origem, checksum e restrições de uso de toda base.
  Dados pessoais (como CPF) nunca em logs, testes ou exemplos.

## Como os pacotes são feitos

Todos partem do [`ode-template`](https://github.com/YUCAVALCANTE/ode-template): layout `src/`, tipagem estrita, `ruff`,
`mypy`, `pytest` em Linux, Windows e macOS com Python 3.11–3.14, build verificado com instalação
limpa e publicação no TestPyPI e no PyPI por **Trusted Publishing** (sem tokens), com aprovação
do mantenedor. O padrão completo está em [PADROES.md](PADROES.md).

## Relação com os projetos maiores

Os projetos de pesquisa [Daedalus](https://github.com/YUCAVALCANTE/project-daedalus), [Veritas](https://github.com/YUCAVALCANTE/project-veritas),
[Horizon](https://github.com/YUCAVALCANTE/project-horizon), [Argus](https://github.com/YUCAVALCANTE/project-argus) e [Gaia](https://github.com/YUCAVALCANTE/project-gaia) ficam
fora desta coleção, mas podem usar seus pacotes: CNPJMatch e Taxon tocam nos problemas do Argus,
Chronos na disciplina temporal do Gaia e do Daedalus, Aegis, ParqLens e Delta nas camadas de
dados de todos eles.

## Documentos

- [ROADMAP.md](ROADMAP.md): calendário, MVP de cada ciclo e gates.
- [PADROES.md](PADROES.md): definição de pronto, critérios de aceite, métricas e publicação.
- [research/proposta](research/proposta): documento fundador (v0.2, 05/12/2026).
- [research/infraestrutura](research/infraestrutura): guia de publicação, execução, armazenamento e
  custos para os 25 projetos (pesquisa, Toolkit e Technology for Human Autonomy), v0.1.

Licença: Apache-2.0 nos pacotes. Autor: [Yury Cavalcante](https://yucavalcante.com).

---

*English:* ten small, independent Python packages for real data, software and AI problems.
Each has its own repository, tests, release cycle and PyPI distribution; this repository is the
index, roadmap and shared standards.
