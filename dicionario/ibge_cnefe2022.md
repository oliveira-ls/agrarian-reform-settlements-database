# Cadastro Nacional de Endereços para Fins Estatísticos 2022 (IBGE)

Descrições e categorias do dicionário oficial do CNEFE. Um arquivo por unidade da federação, mesmo esquema.

### `ibge_cnefe2022/11_RO.parquet`

965.370 linhas. 34 colunas.

Esquema comum aos 27 arquivos por unidade da federação. Linhas por arquivo:

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `COD_UNICO_ENDERECO` | string | Código único do endereço | 1189440 |
| `COD_UF` | string | Código da UF | 11 |
| `COD_MUNICIPIO` | string | Código do município | 1100015 |
| `COD_DISTRITO` | string | Código do distrito | 110001505 |
| `COD_SUBDISTRITO` | string | Código do subdistrito | 11000150500 |
| `COD_SETOR` | string | Código do setor | 110001505000008P |
| `NUM_QUADRA` | string | Número da quadra ¹ | 1 |
| `NUM_FACE` | string | Número da face | 5 |
| `CEP` | string | Código de Endereçamento Postal | 76954000 |
| `DSC_LOCALIDADE` | string | Localidade | TUCANO |
| `NOM_TIPO_SEGLOGR` | string | Tipo do logradouro | AVENIDA |
| `NOM_TITULO_SEGLOGR` | string | Título do logradouro | PRESIDENTE |
| `NOM_SEGLOGR` | string | Nome do logradouro | BRASIL |
| `NUM_ENDERECO` | string | Número no logradouro | 2338 |
| `DSC_MODIFICADOR` | string | Modificador do número | SN |
| `NOM_COMP_ELEM1` | string | Complemento: Elemento 1 | LADO |
| `VAL_COMP_ELEM1` | string | Complemento: Valor 1 | 1 |
| `NOM_COMP_ELEM2` | string | Complemento: Elemento 2 | LAJE |
| `VAL_COMP_ELEM2` | string | Complemento: Valor 2 | 1 |
| `NOM_COMP_ELEM3` | string | Complemento: Elemento 3 | GLEBA |
| `VAL_COMP_ELEM3` | string | Complemento: Valor 3 | 48 |
| `NOM_COMP_ELEM4` | string | Complemento: Elemento 4 | BARRACAO |
| `VAL_COMP_ELEM4` | string | Complemento: Valor 4 | 3 |
| `NOM_COMP_ELEM5` | string | Complemento: Elemento 5 | APARTAMENTO |
| `VAL_COMP_ELEM5` | string | Complemento: Valor 5 | 1 |
| `LATITUDE` | string | Latitude do Endereço | -11.929664 |
| `LONGITUDE` | string | Longitude do Endereço | -62.008948 |
| `NV_GEO_COORD` | string | Nível de geocodificação Categorias: 1=Endereço - coordenada original do Censo 2022, 2=Endereço - coordenada modificada (apartamentos em um mesmo número no logradouro) ², 3=Endereço - coordenada estimada (endereços originalmente sem coordenadas ou coordenadas inválidas) ³, 4=Face de quadra, 5=Localidade, 6=Setor censitário. | 1 |
| `COD_ESPECIE` | string | Espécie de endereço Categorias: 1=Domicílio particular, 2=Domicílio coletivo, 3=Estabelecimento agropecuário, 4=Estabelecimento de ensino, 5=Estabelecimento de saúde, 6=Estabelecimento de outras finalidades, 7=Edificação em construção ou reforma, 8=Estabelecimento religioso. | 1 |
| `DSC_ESTABELECIMENTO` | string | Identificação do estabelecimento | CEREALISTA ESPIGA DE OURO |
| `COD_INDICADOR_ESTAB_ENDERECO` | string | Indicador de estabelecimento Categorias: 1=Único, 2=Múltiplo, com até 10 estabelecimentos no endereço, 3=Múltiplo, com mais de 10 estabelecimentos no endereço, 4=Múltiplo, com quantidade de estabelecimentos desconhecida no endereço. | 1 |
| `COD_INDICADOR_CONST_ENDERECO` | string | Indicador de construção ou reforma Categorias: 1=Único, 2=Múltiplo, com até 10 unidades no endereço, 3=Múltiplo, com mais de 10 unidades no endereço, 4=Múltiplo, com quantidade de unidades desconhecida no endereço. | 1 |
| `COD_INDICADOR_FINALIDADE_CONST` | string | Indicador de finalidade de construção Categorias: 1=Residencial, 2=Não residencial, 3=Misto, 4=Indeterminado. | 1 |
| `COD_TIPO_ESPECI` | string | sem descrição no dicionário oficial | 101 |


| Arquivo | Linhas |
| --- | --- |
| `11_RO.parquet` | 965.370 |
| `12_AC.parquet` | 410.524 |
| `13_AM.parquet` | 1.658.970 |
| `14_RR.parquet` | 260.515 |
| `15_PA.parquet` | 3.911.170 |
| `16_AP.parquet` | 312.665 |
| `17_TO.parquet` | 848.437 |
| `21_MA.parquet` | 3.257.843 |
| `22_PI.parquet` | 1.891.421 |
| `23_CE.parquet` | 4.750.642 |
| `24_RN.parquet` | 1.845.003 |
| `25_PB.parquet` | 2.228.886 |
| `26_PE.parquet` | 5.120.482 |
| `27_AL.parquet` | 1.626.565 |
| `28_SE.parquet` | 1.258.755 |
| `29_BA.parquet` | 9.047.296 |
| `31_MG.parquet` | 12.038.190 |
| `32_ES.parquet` | 2.221.348 |
| `33_RJ.parquet` | 8.962.200 |
| `35_SP.parquet` | 22.953.725 |
| `41_PR.parquet` | 6.122.025 |
| `42_SC.parquet` | 4.181.139 |
| `43_RS.parquet` | 6.456.747 |
| `50_MS.parquet` | 1.507.819 |
| `51_MT.parquet` | 1.985.314 |
| `52_GO.parquet` | 3.960.937 |
| `53_DF.parquet` | 1.318.887 |

Dicionários oficiais convertidos (uma tabela por aba, células como texto): `dicionario_cnefe__CNEFE_2022.parquet`.
