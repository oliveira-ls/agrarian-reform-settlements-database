# Cadastro Único, famílias assentadas da reforma agrária (MDS, TabCad)

Tabulações públicas do TabCad, que não exigem login porque os dados não são identificados, com o filtro de grupo populacional Família Assentada da Reforma Agrária (código 301), na referência de agosto de 2026. As tabelas da página ficam em formato longo, uma célula por linha, com todas as células como texto, inclusive os números no formato da ferramenta (ponto como separador de milhar).

## Nível de unidade da federação

Pasta `mds_cadunico`, arquivos `tabcad_<UF>_<variável>.parquet`, uma variável por consulta, com a linha da unidade da federação. Os títulos da página, com unidade geográfica, referência e filtros, ficam no metadado titulo_pagina.

Exemplo de titulo_pagina: AC-Acre | Referência: Agosto 2026 | Filtros aplicados: Grupos Populacionais Tradicionais e Especificos = Familia Assentada da Reforma Agraria | TABULACAO PARA FAMÍLIA | AC-Acre | Referência: Agosto 2026 | Filtros aplicados: Grupos Populacionais Tradicionais e Especificos = Familia Assentada da Reforma Agraria | TABULACAO PARA PESSOA

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `tabela` | int16 | Ordem da tabela na página, a partir de 0 |
| `linha` | int16 | Ordem da linha na tabela, a partir de 0, com as linhas de cabeçalho incluídas |
| `coluna` | int16 | Ordem da célula na linha, a partir de 0 |
| `texto` | string | Conteúdo da célula como exibido pela ferramenta |

| Variável (sufixo do arquivo) | Rótulo na ferramenta | Arquivos |
| --- | --- | --- |
| `cod_abaste_agua_domic_fam` | Forma de abastecimento de água | 28 |
| `cod_agua_canalizada_fam` | Água canalizada no domicílio | 27 |
| `cod_banheiro_domic_fam` | Existência de banheiro | 27 |
| `cod_calcamento_domic_fam` | Calçamento em frente ao seu domicílio | 27 |
| `cod_destino_lixo_domic_fam` | Forma de coleta do lixo | 27 |
| `cod_escoa_sanitario_domic_fam` | Forma de escoamento sanitário | 28 |
| `cod_iluminacao_domic_fam` | Tipo de iluminação | 27 |
| `cod_material_domic_fam` | Material predominante nas paredes externas do domicílio | 27 |
| `cod_material_piso_fam` | Material predominante no piso do domicílio | 27 |
| `ilum` | Tipo de iluminação | 2 |

## Nível de município

Pasta `mds_cadunico_municipio`, um arquivo por consulta, com as tabelas de 2.680 municípios com assentamento empilhadas. Para caber no número de consultas, as variáveis vêm cruzadas duas a duas: o arquivo `<a>_x_<b>.parquet` traz a tabela de `a` nas colunas por `b` nas linhas. Na tabela cruzada de cada município, a linha 0 traz os nomes das duas variáveis e o total, a linha 1 as categorias de `a`, e cada linha seguinte uma categoria de `b`, com as contagens de famílias e o total à direita. A soma de cada variável no município sai das margens da tabela.

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `uf` | string | Sigla da unidade da federação |
| `cod_municipio` | string | Código IBGE do município, 7 dígitos |
| `titulo_pagina` | string | Títulos da página da consulta, com município, referência e filtros |
| `tabela` | int16 | Ordem da tabela na página, a partir de 0 |
| `linha` | int16 | Ordem da linha na tabela, a partir de 0, com as linhas de cabeçalho incluídas |
| `coluna` | int16 | Ordem da célula na linha, a partir de 0 |
| `texto` | string | Conteúdo da célula como exibido pela ferramenta |

| Arquivo | Rótulo na ferramenta | Linhas |
| --- | --- | --- |
| `cod_agua_canalizada_fam_x_cod_escoa_sanitario_domic_fam.parquet` | Água canalizada no domicílio (colunas) por Forma de escoamento sanitário (linhas) | 246.560 |
| `cod_banheiro_domic_fam_x_cod_destino_lixo_domic_fam.parquet` | Existência de banheiro (colunas) por Forma de coleta do lixo (linhas) | 246.560 |
| `cod_calcamento_domic_fam.parquet` | Calçamento em frente ao seu domicílio | 101.840 |
| `cod_iluminacao_domic_fam_x_cod_abaste_agua_domic_fam.parquet` | Tipo de iluminação (colunas) por Forma de abastecimento de água (linhas) | 343.040 |
| `cod_material_domic_fam_x_cod_material_piso_fam.parquet` | Material predominante nas paredes externas do domicílio (colunas) por Material predominante no piso do domicílio (linhas) | 594.960 |
