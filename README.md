# data

Esta pasta organiza a base de dados da frente. O git guarda o que é leve e precisa de histórico: documentação, manifestos com sha256, dicionários e tabelas pequenas. Os arquivos de dados, que somam gigabytes, ficam fora do git, como anexos de versões de dados publicadas na página [Releases](https://github.com/projeto-ifes-incra-dd/frente-pesquisa-ted-incra/releases) deste repositório. Esta página explica como uma versão é publicada e como ela é consumida.

## Estrutura

| Pasta | O que guarda | No git |
| --- | --- | --- |
| `raw/` | Dados brutos, um subdiretório por base, com o catálogo em `raw/README.md`, os manifestos `MANIFESTO.tsv` e `MANIFESTO_PARQUET.tsv` e a lista de versões `VERSOES.tsv` | Só o README, os manifestos e a lista de versões. Os arquivos chegam pelas versões de dados |
| `intermediate/` | Bases em tratamento, sempre geradas por script a partir de `raw/` | Sim |
| `processed/` | Bases tratadas e validadas, versionadas conforme o `CHANGELOG.md` | Sim |
| `dicionario/` | Um dicionário de dados por base | Sim |

## Versões de dados

Uma versão de dados é uma release do GitHub com etiqueta no padrão `vX.Y-dados`. Ela reúne arquivos de `raw/` como anexos e fica com a mesma visibilidade privada do repositório, de modo que só membros da organização a acessam. As versões são incrementais: cada uma traz só as bases que acrescenta ou substitui, e a base completa de uma versão é a soma dela com as anteriores, na ordem de `raw/VERSOES.tsv`. Assim nenhuma versão precisa reenviar gigabytes já publicados. Três regras dão ao conjunto o papel de cópia de referência:

- os anexos têm o nome achatado `<pasta>__<arquivo>`, porque uma release não tem pastas, e o script de download devolve cada um à sua pasta
- o sha256 de cada arquivo está nos manifestos versionados no git, e o download confere todos
- uma versão publicada não é alterada. Correção ou base nova sai numa versão seguinte, registrada no `CHANGELOG.md`

| Versão | O que acrescenta | Situação |
| --- | --- | --- |
| [`v0.1-dados`](https://github.com/projeto-ifes-incra-dd/frente-pesquisa-ted-incra/releases/tag/v0.1-dados) | Base pública nacional: perímetros dos assentamentos e relação do SIPRA (INCRA), Censo 2022 por setor, malha de setores e CNEFE (IBGE), Censo Agropecuário 2017 (SIDRA), Sistema Nacional de Viação (DNIT), OpenStreetMap e Cadastro Único por unidade da federação (MDS). 353 arquivos, cerca de 5,4 GB | Publicada |
| [`v0.2-dados`](https://github.com/projeto-ifes-incra-dd/frente-pesquisa-ted-incra/releases/tag/v0.2-dados) | Malha municipal 2024 (IBGE) e Base de Dados Geográfica da Distribuidora da ANEEL, com a rede de energia de 104 distribuidoras em 43 camadas. 55 arquivos, cerca de 25,1 GB | Publicada |
| [`v0.3-dados`](https://github.com/projeto-ifes-incra-dd/frente-pesquisa-ted-incra/releases/tag/v0.3-dados) | Cadastro Único por município, nos 2.680 municípios com assentamento, na referência de agosto de 2026, uma tabela por consulta. 5 arquivos, menos de 1 MB | Publicada |
| [`v0.4-dados`](https://github.com/projeto-ifes-incra-dd/frente-pesquisa-ted-incra/releases/tag/v0.4-dados) | Espelhos de acórdãos do STJ, da Primeira Turma, da Segunda Turma e da Primeira Seção, 298.432 acórdãos, um Parquet por pacote. 3 arquivos, cerca de 213 MB | Publicada |
