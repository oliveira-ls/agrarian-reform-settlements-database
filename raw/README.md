# data/raw

Dados brutos não entram no git. Esta página lista cada base bruta, onde está guardada, quem a guarda e a caixa de acesso (1 licença aberta, 2 acesso público sem licença aberta, 3 restrita).

## Base pública da frente

A base pública reúne o que é preciso para estimar a carência de infraestrutura (acesso, energia elétrica, água, saneamento e habitação) de cada projeto de assentamento sem depender de dado restrito: os perímetros dos assentamentos, as características dos domicílios por setor censitário, os endereços georreferenciados, as condições das famílias assentadas e dos estabelecimentos agropecuários e a malha viária. A cobertura é nacional. Nenhuma base traz nome de pessoa: o CNEFE traz endereço, coordenada e espécie do endereço, e a única coluna de nome é a de estabelecimento. A BDGD descreve cada unidade consumidora de energia, sem nome, mas com CEP, bairro e consumo, e por isso as camadas de consumidor só podem ser usadas em contagens agregadas.

Os arquivos ficam como anexos das versões de dados deste repositório, com a mesma visibilidade privada dele, em Parquet, e não no git. As versões são incrementais: cada uma traz só as bases que acrescenta, listadas em `VERSOES.tsv`. O repositório guarda esta página, os manifestos com o sha256 de cada arquivo, a lista de versões, os dicionários em `data/dicionario/` e os scripts em `scripts/import/`.

| Base | Origem | Onde está | Guardião | Acesso |
| --- | --- | --- | --- | --- |
| Perímetros dos projetos de assentamento, 8.215 polígonos, 8.090 dos 9.964 projetos da relação do SIPRA (81,2%) | INCRA, certificacao.incra.gov.br, arquivo `Assentamento Brasil.zip`, camada gerada em 06/10/2026 | Versão `v0.1-dados`, pasta `incra_perimetros` | Pedro Carvalho Brom | 2 |
| Relação de projetos de reforma agrária, relatório 0227 do SIPRA, 9.964 projetos | INCRA, gov.br, relatório de 06/03/2026 | Versão `v0.1-dados`, pasta `incra_sipra` | Pedro Carvalho Brom | 2 |
| Censo Demográfico 2022, agregados por setor censitário (básico e domicílio 1 a 3) | IBGE, ftp.ibge.gov.br | Versão `v0.1-dados`, pasta `ibge_censo2022_setores` | Pedro Carvalho Brom | 2 |
| Malha de setores censitários 2022 (Brasil, ES e MG) | IBGE, geoftp.ibge.gov.br | Versão `v0.1-dados`, pasta `ibge_malha_setores_2022` | Pedro Carvalho Brom | 2 |
| Cadastro Nacional de Endereços para Fins Estatísticos (CNEFE) 2022, 27 unidades da federação, 111.102.875 endereços | IBGE, ftp.ibge.gov.br | Versão `v0.1-dados`, pasta `ibge_cnefe2022` | Pedro Carvalho Brom | 2 |
| Censo Agropecuário 2017, tabelas 6778 (energia) e 6860 (recursos hídricos), por município | IBGE, API do SIDRA | Versão `v0.1-dados`, pasta `ibge_censo_agro2017` | Pedro Carvalho Brom | 2 |
| Sistema Nacional de Viação, malha federal e estadual, julho de 2026 | DNIT, arquivo `202607A.zip` | Versão `v0.1-dados`, pasta `dnit_snv` | Pedro Carvalho Brom | 2 |
| OpenStreetMap, extrato do Brasil, dados até 05/10/2026 | Geofabrik | Versão `v0.1-dados`, pasta `osm`, no formato PBF original | Pedro Carvalho Brom | 1 |
| Malha municipal 2024, 5.573 municípios | IBGE, geoftp.ibge.gov.br | Versão `v0.2-dados`, pasta `ibge_malha_municipal_2024` | Pedro Carvalho Brom | 2 |
| Base de Dados Geográfica da Distribuidora (BDGD), rede de distribuição de energia e cadastro técnico de 104 distribuidoras, 43 camadas, cerca de 500 milhões de linhas | ANEEL, portal de dados abertos, versão mais recente de cada distribuidora de 2022 a 2025 | Versão `v0.2-dados`, pasta `aneel_bdgd` | Pedro Carvalho Brom | 1 |
| Cadastro Único, famílias assentadas da reforma agrária, 27 unidades da federação, 210.051 famílias, referência de agosto de 2026 | MDS, TabCad (cecad.cidadania.gov.br), tabulações públicas sem login | Versão `v0.1-dados`, pasta `mds_cadunico` | Pedro Carvalho Brom | 2 |
| Cadastro Único, famílias assentadas da reforma agrária, 2.680 municípios com assentamento, 13.400 tabulações empilhadas em uma tabela por consulta, referência de agosto de 2026 | MDS, TabCad (cecad.cidadania.gov.br), tabulações públicas sem login | Versão `v0.3-dados`, pasta `mds_cadunico_municipio` | Pedro Carvalho Brom | 2 |
| Espelhos de acórdãos do Superior Tribunal de Justiça, Primeira Turma, Segunda Turma e Primeira Seção, 298.432 acórdãos da base histórica e dos arquivos mensais até setembro de 2026 | STJ, portal de dados abertos (dadosabertos.web.stj.jus.br), licença CC BY | Versão `v0.4-dados`, pasta `stj_espelhos` | Pedro Carvalho Brom | 1 |

## Bases fora das versões de dados

Três fontes usadas pelo Artigo 3 não estão nas versões de dados. Cada uma é obtida na origem por script, e o motivo de ficar fora vai junto.

| Base | Origem | Como obter | Por que fica fora das versões |
| --- | --- | --- | --- |
| Diário Oficial da União, Seção 1, de 2002 a 2026, 298 arquivos XML compactados, cerca de 25,4 GB | Imprensa Nacional, in.gov.br, coleção aberta | `bash scripts/import/baixar_dou.sh`, que baixa cada arquivo da origem e confere tamanho e sha256 contra `MANIFESTO_DOU.tsv` | A coleção fica disponível na origem, conferida arquivo a arquivo pelo manifesto. Parte dos atos traz listas de pessoas com CPF, e o texto extraído dos atos não entra no repositório. Só entram as leituras gravadas, com CPF, RG, Siape e matrícula mascarados, como descreve o `README.md` de `articles/artigo_03_tipologia_indice_modelagem/analise/dou/` |
| Cópia pública do SIGEF, do SNCI e dos perímetros de assentamento, em blocos de 1 grau em FlatGeobuf | GeoOne/incra-brasil, Hugging Face, commit `29b840210b124e0d5294c8d7024bedcd956a83b2` | `bash scripts/import/baixar_sigef_geoone.sh data/raw/sigef_geoone 29b840210b124e0d5294c8d7024bedcd956a83b2 CAMADA ...`, que confere o sha256 contra o índice de camadas | As camadas do SIGEF, do SNCI e das parcelas sem titulação trazem nome de pessoa. Ficam em `data/raw/`, fora do git, e só são lidas pelos scripts de análise, que descartam as colunas de nome e produzem agregado por assentamento |
| DataJud, metadados de processos judiciais | CNJ, API pública (api-publica.datajud.cnj.jus.br) | consulta feita dentro da análise, por `scripts/analysis/artigo_03/judicializacao/datajud.py` e `panorama_datajud.py`. A chave pública, divulgada pelo CNJ, é lida de um arquivo local passado por argumento e nunca entra no repositório | Não há base baixada. Só os agregados da consulta entram, em `data/processed/artigo_03/judicializacao/datajud_panorama.json` |

## Como baixar

O esquema de publicação e consumo das versões de dados está em `data/README.md`. Com o `gh` instalado e autenticado numa conta que é membro da organização, a partir da raiz do repositório:

```bash
bash scripts/import/baixar_versao_dados.sh                # versão mais recente, com as anteriores
bash scripts/import/baixar_versao_dados.sh v0.1-dados     # só até a v0.1-dados
bash scripts/import/baixar_versao_dados.sh v0.2-dados 'aneel_bdgd__SS*'   # só parte
```

O script baixa os anexos, cujos nomes seguem o padrão `<pasta>__<arquivo>`, devolve cada um à pasta `data/raw/<pasta>/` e confere o sha256 de cada arquivo contra `MANIFESTO_PARQUET.tsv`, para os Parquet, e `MANIFESTO.tsv`, para os arquivos mantidos no formato original. A saída esperada é `divergentes ou fora do manifesto: 0`. A `v0.1-dados` ocupa cerca de 5,4 GB, a `v0.2-dados` acrescenta cerca de 25,1 GB a `v0.3-dados` menos de 1 MB e a `v0.4-dados` cerca de 213 MB.

## Como ler

```python
import duckdb, geopandas as gpd

con = duckdb.connect()
con.execute("INSTALL spatial; LOAD spatial;")

# CNEFE: endereços de domicílio particular de um estado, com coordenada
con.sql("""SELECT COD_SETOR, LATITUDE, LONGITUDE
           FROM 'data/raw/ibge_cnefe2022/32_ES.parquet'
           WHERE COD_ESPECIE = '1'""")

# Setores censitários: toda coluna é texto, a conversão é feita no processamento
con.sql("""SELECT setor, TRY_CAST(V00111 AS INTEGER) AS v00111
           FROM 'data/raw/ibge_censo2022_setores/Agregados_por_setores_caracteristicas_domicilio2_BR_20250417.parquet'""")

# Perímetros dos assentamentos como GeoDataFrame
pa = gpd.read_parquet("data/raw/incra_perimetros/Assentamento_Brasil.parquet")

# Vias do OpenStreetMap direto do PBF
con.sql("""SELECT id, tags['highway'] AS highway
           FROM ST_ReadOSM('data/raw/osm/brazil-latest.osm.pbf')
           WHERE kind = 'way' AND tags['highway'] IS NOT NULL""")
```

## Como os arquivos foram gerados

Os originais foram convertidos para Parquet com compressão zstd por `scripts/import/converter_dados_parquet.py`, sem perda de conteúdo:

- texto delimitado com todas as colunas como texto, para preservar o valor X que o IBGE usa em célula sigilosa e os zeros à esquerda dos códigos
- camadas vetoriais com atributos e geometria idênticos aos de origem
- respostas da API do SIDRA com a linha de rótulos guardada no metadado `sidra_rotulos` de cada arquivo
- planilhas com todas as células, uma tabela por aba
- relatório do SIPRA linha a linha, porque mistura cabeçalhos, linhas de projeto e totais por Superintendência
- BDGD com uma tabela por camada, com todas as distribuidoras identificadas pela coluna `bdgd_arquivo`, conferida por distribuidora contra uma leitura independente dos geodatabases pelo número de linhas, pelo hash de todos os atributos e pela geometria em WKB, em partes `_parteNN` quando passa de cerca de 1,7 GB
- tabulações do Cadastro Único célula a célula como texto, porque a ferramenta usa ponto como separador de milhar e uma leitura numérica direta trocaria 1.943 por 1,943. No nível de município as variáveis vêm cruzadas duas a duas, e as 2.680 tabelas de cada consulta foram empilhadas num único arquivo, com a UF, o código IBGE e o título da página em colunas, conferido município a município contra os arquivos de origem. A leitura das tabelas cruzadas está no dicionário
- espelhos de acórdãos do STJ com um Parquet por pacote e um acórdão por linha, com o registro JSON original inteiro na coluna `registro` e cinco colunas de conveniência, conferidos pela contagem dos registros lidos dos JSON e do ZIP de origem contra as linhas gravadas. Os originais ficam em subpastas por pacote e não são anexados à versão, só o sha256 deles em `MANIFESTO.tsv`

Cada conversão foi conferida contra uma leitura independente da fonte, e todas passaram, com o resultado de cada uma em `MANIFESTO_PARQUET.tsv`. O OpenStreetMap ficou no PBF original, que ocupa cerca de 2,4 vezes menos que o Parquet e é lido direto pelo DuckDB, e a relação do SIPRA ficou também no PDF, que é o documento citável.

Para refazer a base a partir das fontes:

1. `bash scripts/import/baixar_dados_publicos.sh` baixa os originais e registra URL, tamanho, sha256 e data em `MANIFESTO.tsv`, `python3 scripts/import/baixar_bdgd.py` baixa a BDGD da ANEEL e `python3 scripts/import/baixar_stj_espelhos.py` baixa os espelhos de acórdãos do STJ.
2. `python3 scripts/import/extrair_tabcad_assentados.py` extrai as tabulações do Cadastro Único.
3. `python3 scripts/import/converter_dados_parquet.py` converte e confere, e `--apagar --manter osm/` apaga os originais conferidos, mantendo o OpenStreetMap. A BDGD usa `python3 scripts/import/converter_bdgd_parquet.py`, com `--apagar` para os geodatabases, e `python3 scripts/import/consolidar_cadunico_municipio.py` empilha as tabelas municipais do Cadastro Único. Os espelhos do STJ usam `python3 scripts/import/converter_stj_espelhos_parquet.py`.
4. `python3 scripts/import/gerar_dicionarios_dados.py` refaz os dicionários em `data/dicionario/`.

Algumas fontes mudam com o tempo: o extrato `latest` do OpenStreetMap, a camada de perímetros gerada no dia, as respostas da API do SIDRA o mês de referência do Cadastro Único e os arquivos mensais dos espelhos do STJ. Um download novo traz a versão do dia. Por isso a versão publicada é a cópia de referência da frente, identificada pelo sha256 e pela data nos manifestos.

## Limitações conhecidas

- O Cadastro Único cobre só as famílias inscritas, por autodeclaração, e pode incluir assentados de projetos estaduais. A lista de municípios une os que têm perímetro de assentamento aos municípios sede da relação do SIPRA, e 60 projetos cujo município sede não casou com o código do IBGE ficaram de fora, listados em `data/processed/sipra_municipio_sem_casamento.csv`.
- A camada de perímetros cobre 81,2% dos projetos da relação do SIPRA. Os demais não podem ser cruzados espacialmente.
- No CSV da relação do SIPRA, os rótulos das colunas de capacidade e de famílias assentadas estão trocados em relação ao PDF, e há projetos com mais famílias assentadas que a capacidade.
- O Censo 2022 não publica energia elétrica por setor censitário. Essa dimensão entra pelo Censo Agropecuário, por município, e pelo Cadastro Único.
- O setor censitário mistura domicílios de dentro e de fora do assentamento, e o CNEFE conta também domicílios vagos e de uso ocasional.
- As bases têm datas de referência de 2017 a 2026.
- O SNV não cobre estradas vicinais, e no OpenStreetMap a superfície das vias quase sempre falta.
- A tabela 6860 de Minas Gerais vem dividida em oito arquivos, por condição do produtor, porque a consulta inteira excede o limite da API.
- A BDGD descreve a rede como a distribuidora a declara à ANEEL. Dez distribuidoras cuja última versão é de 2016 a 2018 ficaram de fora como séries descontinuadas, e cinco entram com versão de 2022 ou 2023.
- Os espelhos do STJ cobrem só os acórdãos dos três órgãos baixados e resumem as teses, sem o inteiro teor. O campo `siglaClasse` traz às vezes quebra de linha ao final do valor, e a leitura deve aparar o texto.
