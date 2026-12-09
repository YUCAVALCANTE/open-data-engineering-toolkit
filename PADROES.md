# Padrões comuns

Valem para os dez pacotes. O [`ode-template`](https://github.com/YUCAVALCANTE/ode-template)
já implementa a parte técnica.

## Definição de pronto (gate da v0.1)

A versão candidata deve:

- instalar em ambiente limpo e executar a chamada mínima documentada;
- não alterar a entrada sem autorização e reportar erros sem perda silenciosa;
- ter testes automatizados, licença compatível e instruções reproduzíveis;
- referenciar dados reais com versão, origem, checksum e restrições de uso.

## Métricas de utilidade

Tempo de instalação e até a primeira execução bem-sucedida, dependências instaladas,
latência/throughput quando relevante, memória, qualidade dos resultados e complexidade de
configuração. Registrar hardware, versões e volume. Comparar com implementação direta ou
ferramenta existente no mesmo ambiente; não atribuir vantagem sem evidência.

## Estrutura e qualidade

| Item | Padrão |
|---|---|
| Python | 3.11+ (CI em 3.11–3.14, Linux, Windows e macOS) |
| Layout | `src/<modulo>/`, `tests/`, `docs/adr/`, `benchmarks/` quando houver |
| Tipos | `mypy --strict`, `py.typed` publicado |
| Estilo | `ruff check` e `ruff format` |
| Versões | SemVer; `0.x` até a API estabilizar; `CHANGELOG.md` em Keep a Changelog |
| Licença | Apache-2.0; dados e dependências mantêm as suas |
| Segurança | `SECURITY.md` com relato privado, Dependabot, CodeQL, sem telemetria |

## Publicação

Nome de distribuição próprio e descritivo, sem prefixo de coleção: o nome do projeto seguido
do que ele faz (`deltadiff`, `nexus-cnpj`, `aegis-quality`). Conferir no PyPI se o nome está
livre antes do primeiro release: o PyPI não permite renomear um pacote depois. O Alfa
(`ode-alfa`) é anterior a esta regra e mantém o nome já publicado.

1. CI verde em `main`: lint, tipos, testes na matriz, build, `twine check` e instalação do wheel
   num ambiente vazio.
2. `__version__` e `CHANGELOG.md` atualizados.
3. Release no GitHub com tag `v<versão>`.
4. O workflow **Publicar** confere versão × tag, gera wheel e sdist, publica no **TestPyPI** e
   espera a aprovação do mantenedor no ambiente `pypi` para publicar no **PyPI**. O ambiente
   exige revisor, aceita só tags `v*` e não permite que administradores pulem a regra.
5. Autenticação por **Trusted Publishing (OIDC)**: nenhum token fica guardado no repositório.

Uma versão publicada no PyPI não pode ser substituída. Erros se corrigem com uma versão nova
(ou `yank` da versão com problema).

## Manutenção

Triagem de issues, calendário de patches e resposta a vulnerabilidades. Pacotes que não
passarem no gate podem ser arquivados; isso é um resultado válido, não uma falha da coleção.
