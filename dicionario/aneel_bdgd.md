# Base de Dados Geográfica da Distribuidora (ANEEL, BDGD)

Rede de distribuição de energia elétrica e cadastro técnico de 104 distribuidoras, na versão mais recente de cada uma a partir de 2022, publicada pela ANEEL sob a licença ODbL. Cada camada do modelo da BDGD vira uma tabela com todas as distribuidoras, identificadas pela coluna `bdgd_arquivo` (nome do geodatabase de origem). Camadas com geometria estão em GeoParquet, EPSG:4674. Tabelas maiores que cerca de 1,7 GB estão divididas em partes `_parteNN`, com o mesmo esquema.

As descrições oficiais das camadas e dos campos estão no Manual de Instruções da BDGD (https://dadosabertos-aneel.opendata.arcgis.com/documents/f0d5c43ac67d4f5eb2ddffa4589501b2/explore) e no Módulo 10 do PRODIST (https://dadosabertos-aneel.opendata.arcgis.com/documents/d1c5d3c76780476f972cd864d930f5fa/explore), da ANEEL, indicados no pacote da BDGD no portal de dados abertos da agência, que não trazem tabela de dados convertível. Por isso as colunas abaixo aparecem sem descrição. As camadas de unidade consumidora (`UCBT_tab`, `UCMT_tab`, `UCAT_tab`) e de ramal de ligação descrevem cada consumidor individualmente, sem nome, e só devem ser usadas em contagens agregadas. Por isso, nessas camadas e nas de ramal de ligação, geração distribuída e ponto de conexão, a coluna de exemplo é omitida.

| Camada | Linhas | Arquivos |
| --- | --- | --- |
| `ARAT` | 104 | 1 |
| `BAR` | 42.065 | 1 |
| `BASE` | 104 | 1 |
| `BAY` | 55.767 | 1 |
| `BE` | 1.202 | 1 |
| `CONJ` | 3.163 | 1 |
| `CRVCRG` | 12.496 | 1 |
| `CTAT` | 7.487 | 1 |
| `CTMT` | 27.986 | 1 |
| `EP` | 427 | 1 |
| `EQCR` | 43.749 | 1 |
| `EQME` | 105.488.351 | 4 |
| `EQRE` | 49.749 | 1 |
| `EQSE` | 10.782.529 | 1 |
| `EQTRAT` | 7.763 | 1 |
| `EQTRM` | 752.770 | 1 |
| `EQTRMT` | 6.328.539 | 1 |
| `PIP` | 21.280.308 | 1 |
| `PNT` | 211 | 1 |
| `PONNOT` | 62.403.961 | 1 |
| `PT` | 865 | 1 |
| `RAMLIG` | 84.819.775 | 2 |
| `SEGCON` | 48.680 | 1 |
| `SSDAT` | 663.938 | 1 |
| `SSDBT` | 41.220.816 | 2 |
| `SSDMT` | 42.774.494 | 2 |
| `SUB` | 7.811 | 1 |
| `UCAT_tab` | 2.175 | 1 |
| `UCBT_tab` | 104.898.936 | 6 |
| `UCMT_tab` | 349.700 | 1 |
| `UGAT_tab` | 732 | 1 |
| `UGBT_tab` | 3.926.391 | 1 |
| `UGMT_tab` | 63.781 | 1 |
| `UNCRAT` | 473 | 1 |
| `UNCRBT` | 34 | 1 |
| `UNCRMT` | 29.170 | 1 |
| `UNREAT` | 42 | 1 |
| `UNREMT` | 17.811 | 1 |
| `UNSEAT` | 59.881 | 1 |
| `UNSEBT` | 156.855 | 1 |
| `UNSEMT` | 5.272.726 | 1 |
| `UNTRAT` | 7.635 | 1 |
| `UNTRMT` | 6.235.162 | 1 |

### `aneel_bdgd/ARAT.parquet`

104 linhas. 10 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | C.085.AM.2019 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `FUN_PR` | int32 | sem descrição no dicionário oficial | 962 |
| `FUN_TE` | int32 | sem descrição no dicionário oficial | 3443 |
| `DESCR` | string | sem descrição no dicionário oficial | AME |
| `Shape_Length` | double | sem descrição no dicionário oficial | 73.88995455402453 |
| `Shape_Area` | double | sem descrição no dicionário oficial | 127.2100125303973 |
| `Shape` | binary | sem descrição no dicionário oficial | <79158 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/BAR.parquet`

42.065 linhas. 24 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | CGBR2-04 |
| `SUB` | string | sem descrição no dicionário oficial | 5003160 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `TIP_INST` | string | sem descrição no dicionário oficial | SE_AT |
| `TEN_NOM` | string | sem descrição no dicionário oficial | 49 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `PAC` | string | sem descrição no dicionário oficial | 6376083 |
| `ODI` | string | sem descrição no dicionário oficial | 22032 |
| `TI` | string | sem descrição no dicionário oficial | 33 |
| `CM` | string | sem descrição no dicionário oficial | 002 |
| `TUC` | string | sem descrição no dicionário oficial | 135 |
| `A1` | string | sem descrição no dicionário oficial | 02 |
| `A2` | string | sem descrição no dicionário oficial | 15 |
| `A3` | string | sem descrição no dicionário oficial | 01 |
| `A4` | string | sem descrição no dicionário oficial | 03 |
| `A5` | string | sem descrição no dicionário oficial | 50 |
| `A6` | string | sem descrição no dicionário oficial | 00 |
| `UAR` | string | sem descrição no dicionário oficial | 135-01 |
| `IDUC` | string | sem descrição no dicionário oficial | 467 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `DAT_IMO` | string | sem descrição no dicionário oficial | 01/09/2018 |
| `DESCR` | string | sem descrição no dicionário oficial | 1019570453 |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/BASE.parquet`

104 linhas. 7 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `DAT_INC` | string | sem descrição no dicionário oficial | 01/01/2025 |
| `DAT_FNL` | string | sem descrição no dicionário oficial | 31/12/2025 |
| `DAT_EXT` | string | sem descrição no dicionário oficial | 15/08/2026 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/BAY.parquet`

55.767 linhas. 9 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 5003139_1 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `SUB_GRP` | string | sem descrição no dicionário oficial | A3 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `SUB` | string | sem descrição no dicionário oficial | 5003139 |
| `TIP_BAY` | int32 | sem descrição no dicionário oficial | 3 |
| `DESCR` | string | sem descrição no dicionário oficial | APARECIDA |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/BE.parquet`

1.202 linhas. 19 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | A3-FMC |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `SUB_GRP` | string | sem descrição no dicionário oficial | A3 |
| `ORG_ENER` | string | sem descrição no dicionário oficial | FMC |
| `ENE_01` | double | sem descrição no dicionário oficial | 2118.878 |
| `ENE_02` | double | sem descrição no dicionário oficial | 1964.156 |
| `ENE_03` | double | sem descrição no dicionário oficial | 2329.83 |
| `ENE_04` | double | sem descrição no dicionário oficial | 2211.31 |
| `ENE_05` | double | sem descrição no dicionário oficial | 1840.916 |
| `ENE_06` | double | sem descrição no dicionário oficial | 1625.47 |
| `ENE_07` | double | sem descrição no dicionário oficial | 1707.504 |
| `ENE_08` | double | sem descrição no dicionário oficial | 1841.812 |
| `ENE_09` | double | sem descrição no dicionário oficial | 1846.66 |
| `ENE_10` | double | sem descrição no dicionário oficial | 1778.37 |
| `ENE_11` | double | sem descrição no dicionário oficial | 2178.926 |
| `ENE_12` | double | sem descrição no dicionário oficial | 2517.854 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/CONJ.parquet`

3.163 linhas. 11 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | int32 | sem descrição no dicionário oficial | 17378 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `NOME` | string | sem descrição no dicionário oficial | MARAPATA |
| `SIST_INTE` | int32 | sem descrição no dicionário oficial | 1 |
| `SIST_SUBT` | int32 | sem descrição no dicionário oficial | 0 |
| `DESCR` | string | sem descrição no dicionário oficial | AJUSTADO |
| `Shape_Length` | double | sem descrição no dicionário oficial | 0.24286530313304205 |
| `Shape_Area` | double | sem descrição no dicionário oficial | 0.0017871748728282239 |
| `Shape` | binary | sem descrição no dicionário oficial | <1446 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/CRVCRG.parquet`

12.496 linhas. 103 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | RUR-Tipo10 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `TIP_DIA` | string | sem descrição no dicionário oficial | DU |
| `POT_01` | double | sem descrição no dicionário oficial | 0.40327043 |
| `POT_02` | double | sem descrição no dicionário oficial | 0.45062855 |
| `POT_03` | double | sem descrição no dicionário oficial | 0.41796012 |
| `POT_04` | double | sem descrição no dicionário oficial | 0.41933085 |
| `POT_05` | double | sem descrição no dicionário oficial | 0.42358334 |
| `POT_06` | double | sem descrição no dicionário oficial | 0.41402232 |
| `POT_07` | double | sem descrição no dicionário oficial | 0.43269727 |
| `POT_08` | double | sem descrição no dicionário oficial | 0.40004518 |
| `POT_09` | double | sem descrição no dicionário oficial | 0.39782522 |
| `POT_10` | double | sem descrição no dicionário oficial | 0.4286136 |
| `POT_11` | double | sem descrição no dicionário oficial | 0.39242281 |
| `POT_12` | double | sem descrição no dicionário oficial | 0.41810038 |
| `POT_13` | double | sem descrição no dicionário oficial | 0.4118666 |
| `POT_14` | double | sem descrição no dicionário oficial | 0.43256663 |
| `POT_15` | double | sem descrição no dicionário oficial | 0.41965667 |
| `POT_16` | double | sem descrição no dicionário oficial | 0.40036145 |
| `POT_17` | double | sem descrição no dicionário oficial | 0.40489071 |
| `POT_18` | double | sem descrição no dicionário oficial | 0.37490305 |
| `POT_19` | double | sem descrição no dicionário oficial | 0.41220836 |
| `POT_20` | double | sem descrição no dicionário oficial | 0.41733497 |
| `POT_21` | double | sem descrição no dicionário oficial | 0.3958768 |
| `POT_22` | double | sem descrição no dicionário oficial | 0.37344985 |
| `POT_23` | double | sem descrição no dicionário oficial | 0.36861669 |
| `POT_24` | double | sem descrição no dicionário oficial | 0.43972601 |
| `POT_25` | double | sem descrição no dicionário oficial | 0.40744655 |
| `POT_26` | double | sem descrição no dicionário oficial | 0.39432933 |
| `POT_27` | double | sem descrição no dicionário oficial | 0.30554715 |
| `POT_28` | double | sem descrição no dicionário oficial | 0.33145419 |
| `POT_29` | double | sem descrição no dicionário oficial | 0.33635245 |
| `POT_30` | double | sem descrição no dicionário oficial | 0.33904559 |
| `POT_31` | double | sem descrição no dicionário oficial | 0.32194431 |
| `POT_32` | double | sem descrição no dicionário oficial | 0.36170517 |
| `POT_33` | double | sem descrição no dicionário oficial | 0.37005017 |
| `POT_34` | double | sem descrição no dicionário oficial | 0.30245822 |
| `POT_35` | double | sem descrição no dicionário oficial | 0.32879809 |
| `POT_36` | double | sem descrição no dicionário oficial | 0.38136372 |
| `POT_37` | double | sem descrição no dicionário oficial | 0.38872072 |
| `POT_38` | double | sem descrição no dicionário oficial | 0.35021471 |
| `POT_39` | double | sem descrição no dicionário oficial | 0.38020532 |
| `POT_40` | double | sem descrição no dicionário oficial | 0.42740151 |
| `POT_41` | double | sem descrição no dicionário oficial | 0.43722511 |
| `POT_42` | double | sem descrição no dicionário oficial | 0.41304559 |
| `POT_43` | double | sem descrição no dicionário oficial | 0.40398779 |
| `POT_44` | double | sem descrição no dicionário oficial | 0.41068614 |
| `POT_45` | double | sem descrição no dicionário oficial | 0.40604178 |
| `POT_46` | double | sem descrição no dicionário oficial | 0.40661999 |
| `POT_47` | double | sem descrição no dicionário oficial | 0.41257501 |
| `POT_48` | double | sem descrição no dicionário oficial | 0.41316413 |
| `POT_49` | double | sem descrição no dicionário oficial | 0.40357017 |
| `POT_50` | double | sem descrição no dicionário oficial | 0.40894696 |
| `POT_51` | double | sem descrição no dicionário oficial | 0.41090963 |
| `POT_52` | double | sem descrição no dicionário oficial | 0.44115923 |
| `POT_53` | double | sem descrição no dicionário oficial | 0.46229528 |
| `POT_54` | double | sem descrição no dicionário oficial | 0.47096707 |
| `POT_55` | double | sem descrição no dicionário oficial | 0.48568546 |
| `POT_56` | double | sem descrição no dicionário oficial | 0.50376539 |
| `POT_57` | double | sem descrição no dicionário oficial | 0.45763533 |
| `POT_58` | double | sem descrição no dicionário oficial | 0.44635682 |
| `POT_59` | double | sem descrição no dicionário oficial | 0.46474334 |
| `POT_60` | double | sem descrição no dicionário oficial | 0.45051467 |
| `POT_61` | double | sem descrição no dicionário oficial | 0.43801229 |
| `POT_62` | double | sem descrição no dicionário oficial | 0.4432501 |
| `POT_63` | double | sem descrição no dicionário oficial | 0.45023481 |
| `POT_64` | double | sem descrição no dicionário oficial | 0.4424977 |
| `POT_65` | double | sem descrição no dicionário oficial | 0.46056725 |
| `POT_66` | double | sem descrição no dicionário oficial | 0.4910088 |
| `POT_67` | double | sem descrição no dicionário oficial | 0.50018553 |
| `POT_68` | double | sem descrição no dicionário oficial | 0.49260155 |
| `POT_69` | double | sem descrição no dicionário oficial | 0.49571178 |
| `POT_70` | double | sem descrição no dicionário oficial | 0.5348243 |
| `POT_71` | double | sem descrição no dicionário oficial | 0.55800245 |
| `POT_72` | double | sem descrição no dicionário oficial | 0.57509042 |
| `POT_73` | double | sem descrição no dicionário oficial | 0.55495911 |
| `POT_74` | double | sem descrição no dicionário oficial | 0.53858477 |
| `POT_75` | double | sem descrição no dicionário oficial | 0.52202888 |
| `POT_76` | double | sem descrição no dicionário oficial | 0.55294437 |
| `POT_77` | double | sem descrição no dicionário oficial | 0.55659594 |
| `POT_78` | double | sem descrição no dicionário oficial | 0.55792203 |
| `POT_79` | double | sem descrição no dicionário oficial | 0.57059477 |
| `POT_80` | double | sem descrição no dicionário oficial | 0.57317955 |
| `POT_81` | double | sem descrição no dicionário oficial | 0.57482666 |
| `POT_82` | double | sem descrição no dicionário oficial | 0.57129679 |
| `POT_83` | double | sem descrição no dicionário oficial | 0.53756232 |
| `POT_84` | double | sem descrição no dicionário oficial | 0.56364157 |
| `POT_85` | double | sem descrição no dicionário oficial | 0.54638747 |
| `POT_86` | double | sem descrição no dicionário oficial | 0.51631901 |
| `POT_87` | double | sem descrição no dicionário oficial | 0.5176902 |
| `POT_88` | double | sem descrição no dicionário oficial | 0.51793341 |
| `POT_89` | double | sem descrição no dicionário oficial | 0.4777832 |
| `POT_90` | double | sem descrição no dicionário oficial | 0.46839003 |
| `POT_91` | double | sem descrição no dicionário oficial | 0.52537679 |
| `POT_92` | double | sem descrição no dicionário oficial | 0.5174346 |
| `POT_93` | double | sem descrição no dicionário oficial | 0.49514471 |
| `POT_94` | double | sem descrição no dicionário oficial | 0.4717549 |
| `POT_95` | double | sem descrição no dicionário oficial | 0.45057509 |
| `POT_96` | double | sem descrição no dicionário oficial | 0.45954219 |
| `GRU_TEN` | string | sem descrição no dicionário oficial | BT |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/CTAT.parquet`

7.487 linhas. 8 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | CGCP-LT5-01 |
| `NOME` | string | sem descrição no dicionário oficial | LT CACHOEIRA GRANDE / COMPENSA 138 KV - 01 |
| `TEN_NOM` | string | sem descrição no dicionário oficial | 94 |
| `PAC_INI` | string | sem descrição no dicionário oficial | 5750422 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `DESCR` | string | sem descrição no dicionário oficial | 1019293117 |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/CTMT.parquet`

27.986 linhas. 60 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | AD-03 |
| `NOME` | string | sem descrição no dicionário oficial | APARECIDA-03 |
| `BARR` | string | sem descrição no dicionário oficial | ADBR2-01 |
| `SUB` | string | sem descrição no dicionário oficial | 5003139 |
| `PAC_INI` | string | sem descrição no dicionário oficial | 690327 |
| `TEN_NOM` | string | sem descrição no dicionário oficial | 49 |
| `TEN_OPE` | double | sem descrição no dicionário oficial | 1.0 |
| `ATIP` | int32 | sem descrição no dicionário oficial | 0 |
| `RECONFIG` | int32 | sem descrição no dicionário oficial | 0 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | ADTF4-01 |
| `ENE_01` | double | sem descrição no dicionário oficial | 1232645.519 |
| `ENE_02` | double | sem descrição no dicionário oficial | 1132700.225 |
| `ENE_03` | double | sem descrição no dicionário oficial | 1215833.98 |
| `ENE_04` | double | sem descrição no dicionário oficial | 1278616.243 |
| `ENE_05` | double | sem descrição no dicionário oficial | 1235695.583 |
| `ENE_06` | double | sem descrição no dicionário oficial | 1522319.183 |
| `ENE_07` | double | sem descrição no dicionário oficial | 1960550.481 |
| `ENE_08` | double | sem descrição no dicionário oficial | 1856006.144 |
| `ENE_09` | double | sem descrição no dicionário oficial | 2424079.001 |
| `ENE_10` | double | sem descrição no dicionário oficial | 2336832.276 |
| `ENE_11` | double | sem descrição no dicionário oficial | 2273185.805 |
| `ENE_12` | double | sem descrição no dicionário oficial | 2227999.136 |
| `PERD_A3a` | double | sem descrição no dicionário oficial | 0.0 |
| `PERD_A4` | double | sem descrição no dicionário oficial | 126165.0 |
| `PERD_B` | double | sem descrição no dicionário oficial | 366065.0 |
| `PERD_MED` | double | sem descrição no dicionário oficial | 15141.66 |
| `PERD_A3aA4` | double | sem descrição no dicionário oficial | 0.0 |
| `PERD_A3a_B` | double | sem descrição no dicionário oficial | 0.0 |
| `PERD_A4A3a` | double | sem descrição no dicionário oficial | 0.0 |
| `PERD_A4_B` | double | sem descrição no dicionário oficial | 378382.0 |
| `PERD_B_A3a` | double | sem descrição no dicionário oficial | 0.0 |
| `PERD_B_A4` | double | sem descrição no dicionário oficial | 0.0 |
| `PNTMT_01` | double | sem descrição no dicionário oficial | 104405.0 |
| `PNTMT_02` | double | sem descrição no dicionário oficial | 118820.2536025 |
| `PNTMT_03` | double | sem descrição no dicionário oficial | 121948.148194 |
| `PNTMT_04` | double | sem descrição no dicionário oficial | 132336.7811505 |
| `PNTMT_05` | double | sem descrição no dicionário oficial | 132342.9969393 |
| `PNTMT_06` | double | sem descrição no dicionário oficial | 117264.0 |
| `PNTMT_07` | double | sem descrição no dicionário oficial | 257420.2781553 |
| `PNTMT_08` | double | sem descrição no dicionário oficial | 262439.2687616 |
| `PNTMT_09` | double | sem descrição no dicionário oficial | 284829.2826175 |
| `PNTMT_10` | double | sem descrição no dicionário oficial | 326689.1521848 |
| `PNTMT_11` | double | sem descrição no dicionário oficial | 418565.0 |
| `PNTMT_12` | double | sem descrição no dicionário oficial | 410194.0 |
| `PNTBT_01` | double | sem descrição no dicionário oficial | 52488.0 |
| `PNTBT_02` | double | sem descrição no dicionário oficial | 280343.3056875 |
| `PNTBT_03` | double | sem descrição no dicionário oficial | 251434.467064 |
| `PNTBT_04` | double | sem descrição no dicionário oficial | 276564.6933609 |
| `PNTBT_05` | double | sem descrição no dicionário oficial | 249734.0773243 |
| `PNTBT_06` | double | sem descrição no dicionário oficial | 59526.0 |
| `PNTBT_07` | double | sem descrição no dicionário oficial | 477786.1522197 |
| `PNTBT_08` | double | sem descrição no dicionário oficial | 401082.9277184 |
| `PNTBT_09` | double | sem descrição no dicionário oficial | 486997.4713009 |
| `PNTBT_10` | double | sem descrição no dicionário oficial | 491903.194098 |
| `PNTBT_11` | double | sem descrição no dicionário oficial | 470549.461635 |
| `PNTBT_12` | double | sem descrição no dicionário oficial | 528704.1949728 |
| `DESCR` | string | sem descrição no dicionário oficial | 1005282038 |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/EP.parquet`

427 linhas. 19 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 7019-A2-A4 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `SUB_GRP_PR` | string | sem descrição no dicionário oficial | A2A |
| `SUB_GRP_SE` | string | sem descrição no dicionário oficial | A4 |
| `ENE_01` | double | sem descrição no dicionário oficial | 287243.139681 |
| `ENE_02` | double | sem descrição no dicionário oficial | 250791.40293 |
| `ENE_03` | double | sem descrição no dicionário oficial | 277459.755803 |
| `ENE_04` | double | sem descrição no dicionário oficial | 277708.147725 |
| `ENE_05` | double | sem descrição no dicionário oficial | 302452.686455 |
| `ENE_06` | double | sem descrição no dicionário oficial | 283688.620972 |
| `ENE_07` | double | sem descrição no dicionário oficial | 307500.781105 |
| `ENE_08` | double | sem descrição no dicionário oficial | 324763.890581 |
| `ENE_09` | double | sem descrição no dicionário oficial | 315606.284636 |
| `ENE_10` | double | sem descrição no dicionário oficial | 315068.126143 |
| `ENE_11` | double | sem descrição no dicionário oficial | 318493.8320627 |
| `ENE_12` | double | sem descrição no dicionário oficial | 306666.08942 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/EQCR.parquet`

43.749 linhas. 22 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1005284562 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `TIP_INST` | string | sem descrição no dicionário oficial | SE_AT |
| `UN_CR` | string | sem descrição no dicionário oficial | 15844 |
| `ODI` | string | sem descrição no dicionário oficial | 22001 |
| `TI` | string | sem descrição no dicionário oficial | 32 |
| `CM` | string | sem descrição no dicionário oficial | 010 |
| `TUC` | string | sem descrição no dicionário oficial | 125 |
| `A1` | string | sem descrição no dicionário oficial | 02 |
| `A2` | string | sem descrição no dicionário oficial | 15 |
| `A3` | string | sem descrição no dicionário oficial | 02 |
| `A4` | string | sem descrição no dicionário oficial | 34 |
| `A5` | string | sem descrição no dicionário oficial | 00 |
| `A6` | string | sem descrição no dicionário oficial | 00 |
| `UAR` | string | sem descrição no dicionário oficial | 125-01 |
| `IDUC` | string | sem descrição no dicionário oficial | 1000062950 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `DAT_IMO` | string | sem descrição no dicionário oficial | 01/12/1989 |
| `GRU_TEN` | string | sem descrição no dicionário oficial | MT |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/EQME_parte01.parquet`

35.390.202 linhas. 25 colunas.

Esquema comum às 4 partes desta camada.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 114145 |
| `PAC` | string | sem descrição no dicionário oficial | 3412741 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `TIP_INST` | string | sem descrição no dicionário oficial | RD_AER_URB |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 2 |
| `FAS_CON` | string | sem descrição no dicionário oficial | AN |
| `TIPMED` | int32 | sem descrição no dicionário oficial | 1 |
| `ODI` | string | sem descrição no dicionário oficial | 44000 |
| `TI` | string | sem descrição no dicionário oficial | 93 |
| `CM` | string | sem descrição no dicionário oficial | 999 |
| `TUC` | string | sem descrição no dicionário oficial | 295 |
| `A1` | string | sem descrição no dicionário oficial | 01 |
| `A2` | string | sem descrição no dicionário oficial | 01 |
| `A3` | string | sem descrição no dicionário oficial | 01 |
| `A4` | string | sem descrição no dicionário oficial | 07 |
| `A5` | string | sem descrição no dicionário oficial | 01 |
| `A6` | string | sem descrição no dicionário oficial | 01 |
| `UAR` | string | sem descrição no dicionário oficial | 295-01 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `DAT_IMO` | string | sem descrição no dicionário oficial | 05/02/1988 |
| `GRU_TEN` | string | sem descrição no dicionário oficial | BT |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `UC_UG` | string | sem descrição no dicionário oficial | 6ec4ca5d834c4dc52e8faf7ee7bf4a912b2abc412ee2384444f12c046864 |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/EQRE.parquet`

49.749 linhas. 33 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 205784550-89 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `TIP_INST` | string | sem descrição no dicionário oficial | RD_AER_URB |
| `UN_RE` | string | sem descrição no dicionário oficial | RT00027 |
| `POT_NOM` | string | sem descrição no dicionário oficial | 31 |
| `TEN_REG` | double | sem descrição no dicionário oficial | 1.02 |
| `LIG_FAS_P` | string | sem descrição no dicionário oficial | ABC |
| `LIG_FAS_S` | string | sem descrição no dicionário oficial | ABC |
| `COR_NOM` | string | sem descrição no dicionário oficial | 26 |
| `REL_TP` | string | sem descrição no dicionário oficial | 17 |
| `REL_TC` | string | sem descrição no dicionário oficial | 58 |
| `ODI` | string | sem descrição no dicionário oficial | 44000 |
| `TI` | string | sem descrição no dicionário oficial | 40 |
| `CM` | string | sem descrição no dicionário oficial | 999 |
| `TUC` | string | sem descrição no dicionário oficial | 340 |
| `A1` | string | sem descrição no dicionário oficial | 01 |
| `A2` | string | sem descrição no dicionário oficial | 07 |
| `A3` | string | sem descrição no dicionário oficial | 53 |
| `A4` | string | sem descrição no dicionário oficial | 23 |
| `A5` | string | sem descrição no dicionário oficial | 01 |
| `A6` | string | sem descrição no dicionário oficial | 00 |
| `UAR` | string | sem descrição no dicionário oficial | 340-01 |
| `IDUC` | string | sem descrição no dicionário oficial | 205784550-89 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `DAT_IMO` | string | sem descrição no dicionário oficial | 01/02/2014 |
| `PER_FER` | double | sem descrição no dicionário oficial | 230.0 |
| `PER_TOT` | double | sem descrição no dicionário oficial | 1315.0 |
| `R` | double | sem descrição no dicionário oficial | 4.15 |
| `XHL` | double | sem descrição no dicionário oficial | 3.28 |
| `GRU_TEN` | string | sem descrição no dicionário oficial | MT |
| `DESCR` | string | sem descrição no dicionário oficial | 1005283812 |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/EQSE.parquet`

10.782.529 linhas. 28 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1002510155 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `TIP_INST` | string | sem descrição no dicionário oficial | SE_AT |
| `UN_SE` | string | sem descrição no dicionário oficial | 20383 |
| `CLAS_TEN` | string | sem descrição no dicionário oficial | 4 |
| `ELO_FSV` | string | sem descrição no dicionário oficial | SC |
| `MEI_ISO` | string | sem descrição no dicionário oficial | SE |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `COR_NOM` | string | sem descrição no dicionário oficial | 35 |
| `ODI` | string | sem descrição no dicionário oficial | 268700 |
| `TI` | string | sem descrição no dicionário oficial | 33 |
| `CM` | string | sem descrição no dicionário oficial | 052 |
| `TUC` | string | sem descrição no dicionário oficial | 160 |
| `A1` | string | sem descrição no dicionário oficial | 01 |
| `A2` | string | sem descrição no dicionário oficial | 15 |
| `A3` | string | sem descrição no dicionário oficial | 55 |
| `A4` | string | sem descrição no dicionário oficial | 03 |
| `A5` | string | sem descrição no dicionário oficial | 01 |
| `A6` | string | sem descrição no dicionário oficial | 01 |
| `UAR` | string | sem descrição no dicionário oficial | 160-14 |
| `IDUC` | string | sem descrição no dicionário oficial | 20383 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `DAT_IMO` | string | sem descrição no dicionário oficial | 29/02/2020 |
| `ABER_CRG` | int32 | sem descrição no dicionário oficial | 0 |
| `GRU_TEN` | string | sem descrição no dicionário oficial | AT |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/EQTRAT.parquet`

7.763 linhas. 33 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1002503662 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `TIP_INST` | string | sem descrição no dicionário oficial | SE_AT |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | MTTF5-02 |
| `CLAS_TEN` | string | sem descrição no dicionário oficial | 15 |
| `POT_NOM` | string | sem descrição no dicionário oficial | 102 |
| `LIG` | string | sem descrição no dicionário oficial | 4 |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `TEN_PRI` | string | sem descrição no dicionário oficial | 94 |
| `TEN_SEC` | string | sem descrição no dicionário oficial | 82 |
| `TEN_TER` | string | sem descrição no dicionário oficial | 0 |
| `ODI` | string | sem descrição no dicionário oficial | 22033 |
| `TI` | string | sem descrição no dicionário oficial | 33 |
| `CM` | string | sem descrição no dicionário oficial | 014 |
| `TUC` | string | sem descrição no dicionário oficial | 570 |
| `A1` | string | sem descrição no dicionário oficial | 01 |
| `A2` | string | sem descrição no dicionário oficial | 82 |
| `A3` | string | sem descrição no dicionário oficial | 69 |
| `A4` | string | sem descrição no dicionário oficial | 99 |
| `A5` | string | sem descrição no dicionário oficial | 03 |
| `A6` | string | sem descrição no dicionário oficial | 01 |
| `UAR` | string | sem descrição no dicionário oficial | 570-01 |
| `IDUC` | string | sem descrição no dicionário oficial | 000091 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `DAT_IMO` | string | sem descrição no dicionário oficial | 01/01/2020 |
| `PER_FER` | double | sem descrição no dicionário oficial | 1.5 |
| `PER_TOT` | double | sem descrição no dicionário oficial | 3.5 |
| `POT_F01` | double | sem descrição no dicionário oficial | 0.0 |
| `POT_F02` | double | sem descrição no dicionário oficial | 0.0 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |
| `FLX_INV` | int32 | sem descrição no dicionário oficial |  |

### `aneel_bdgd/EQTRM.parquet`

752.770 linhas. 25 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 5003163-21 |
| `SUB` | string | sem descrição no dicionário oficial | 5003163 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `PAC` | string | sem descrição no dicionário oficial | EQTRM_5003163-21 |
| `TIP_INST` | string | sem descrição no dicionário oficial | SE_AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 43 |
| `ODI` | string | sem descrição no dicionário oficial | 250100 |
| `TI` | string | sem descrição no dicionário oficial | 32 |
| `CM` | string | sem descrição no dicionário oficial | 040 |
| `TUC` | string | sem descrição no dicionário oficial | 575 |
| `A1` | string | sem descrição no dicionário oficial | 12 |
| `A2` | string | sem descrição no dicionário oficial | 69 |
| `A3` | string | sem descrição no dicionário oficial | 30 |
| `A4` | string | sem descrição no dicionário oficial | 02 |
| `A5` | string | sem descrição no dicionário oficial | 42 |
| `A6` | string | sem descrição no dicionário oficial | 02 |
| `UAR` | string | sem descrição no dicionário oficial | 575-02 |
| `IDUC` | string | sem descrição no dicionário oficial | 5003163-21 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `DAT_IMO` | string | sem descrição no dicionário oficial | 01/12/1978 |
| `GRU_TEN` | string | sem descrição no dicionário oficial | AT |
| `DESCR` | string | sem descrição no dicionário oficial | 1019142764 |
| `UC_UG` | string | sem descrição no dicionário oficial | 36a9e7f1c95b82ffb99743e0c5c4ce95d83c9a430aac59f84ef3cbfab614 |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/EQTRMT.parquet`

6.328.539 linhas. 37 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1002495267 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `TIP_INST` | string | sem descrição no dicionário oficial | RD_AER_URB |
| `UNI_TR_MT` | string | sem descrição no dicionário oficial | 1002495267 |
| `CLAS_TEN` | string | sem descrição no dicionário oficial | 4 |
| `POT_NOM` | string | sem descrição no dicionário oficial | 8 |
| `LIG` | string | sem descrição no dicionário oficial | 2 |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `TEN_PRI` | string | sem descrição no dicionário oficial | 49 |
| `TEN_SEC` | string | sem descrição no dicionário oficial | 10 |
| `TEN_TER` | string | sem descrição no dicionário oficial | 0 |
| `LIG_FAS_P` | string | sem descrição no dicionário oficial | ABC |
| `LIG_FAS_S` | string | sem descrição no dicionário oficial | ABCN |
| `LIG_FAS_T` | string | sem descrição no dicionário oficial | 0 |
| `ODI` | string | sem descrição no dicionário oficial |   |
| `TI` | string | sem descrição no dicionário oficial | 00 |
| `CM` | string | sem descrição no dicionário oficial | 000 |
| `TUC` | string | sem descrição no dicionário oficial | 000 |
| `A1` | string | sem descrição no dicionário oficial | 00 |
| `A2` | string | sem descrição no dicionário oficial | 00 |
| `A3` | string | sem descrição no dicionário oficial | 00 |
| `A4` | string | sem descrição no dicionário oficial | 00 |
| `A5` | string | sem descrição no dicionário oficial | 00 |
| `A6` | string | sem descrição no dicionário oficial | 00 |
| `UAR` | string | sem descrição no dicionário oficial | 565-01 |
| `IDUC` | string | sem descrição no dicionário oficial | 5646778 |
| `SITCONT` | string | sem descrição no dicionário oficial | 0 |
| `DAT_IMO` | string | sem descrição no dicionário oficial |   |
| `PER_FER` | double | sem descrição no dicionário oficial | 130.0 |
| `PER_TOT` | double | sem descrição no dicionário oficial | 630.0 |
| `R` | double | sem descrição no dicionário oficial | 4.15 |
| `XHL` | double | sem descrição no dicionário oficial | 3.08 |
| `XHT` | double | sem descrição no dicionário oficial | 0.0 |
| `XLT` | double | sem descrição no dicionário oficial | 0.0 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/PIP.parquet`

21.280.308 linhas. 47 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1000127333 |
| `UC_ID` | string | sem descrição no dicionário oficial | 895.916.002-18 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `MUN` | string | sem descrição no dicionário oficial | 1300300 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17391 |
| `SUB` | string | sem descrição no dicionário oficial |   |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial |   |
| `CTMT` | string | sem descrição no dicionário oficial | NC-01 |
| `UNI_TR_MT` | string | sem descrição no dicionário oficial | 1002440970 |
| `PN_CON` | string | sem descrição no dicionário oficial | 1004627774 |
| `CLAS_SUB` | string | sem descrição no dicionário oficial | IP |
| `FAS_CON` | string | sem descrição no dicionário oficial | BCN |
| `GRU_TEN` | string | sem descrição no dicionário oficial | BT |
| `TEN_FORN` | string | sem descrição no dicionário oficial | 10 |
| `GRU_TAR` | string | sem descrição no dicionário oficial | B4A |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `ARE_LOC` | string | sem descrição no dicionário oficial | UB |
| `PAC` | string | sem descrição no dicionário oficial | 1471217 |
| `TIP_CC` | string | sem descrição no dicionário oficial | IP-Tipo1 |
| `CAR_INST` | double | sem descrição no dicionário oficial | 0.07 |
| `TIPO_LAMP` | string | sem descrição no dicionário oficial | 7 |
| `POT_LAMP` | double | sem descrição no dicionário oficial | 70.0 |
| `PERDA_REAT` | double | sem descrição no dicionário oficial | 0.0 |
| `PERDA_RELE` | double | sem descrição no dicionário oficial | 0.0 |
| `PERDA_OUTR` | double | sem descrição no dicionário oficial | 0.0 |
| `CONTROLE` | int32 | sem descrição no dicionário oficial | 0 |
| `TIP_SIST` | string | sem descrição no dicionário oficial | RD_ISOLADA |
| `ENE_01` | double | sem descrição no dicionário oficial | 26.257 |
| `ENE_02` | double | sem descrição no dicionário oficial | 23.716 |
| `ENE_03` | double | sem descrição no dicionário oficial | 26.257 |
| `ENE_04` | double | sem descrição no dicionário oficial | 25.41 |
| `ENE_05` | double | sem descrição no dicionário oficial | 26.257 |
| `ENE_06` | double | sem descrição no dicionário oficial | 25.41 |
| `ENE_07` | double | sem descrição no dicionário oficial | 26.257 |
| `ENE_08` | double | sem descrição no dicionário oficial | 26.257 |
| `ENE_09` | double | sem descrição no dicionário oficial | 25.41 |
| `ENE_10` | double | sem descrição no dicionário oficial | 26.257 |
| `ENE_11` | double | sem descrição no dicionário oficial | 25.41 |
| `ENE_12` | double | sem descrição no dicionário oficial | 26.257 |
| `DIC` | double | sem descrição no dicionário oficial | 1.0 |
| `FIC` | double | sem descrição no dicionário oficial | 1.0 |
| `LIV` | int32 | sem descrição no dicionário oficial | 0 |
| `SEMRED` | int32 | sem descrição no dicionário oficial | 0 |
| `DAT_CON` | string | sem descrição no dicionário oficial | 01/12/2018 |
| `DESCR` | string | sem descrição no dicionário oficial | 6016763 |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/PNT.parquet`

211 linhas. 18 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 7019-A4 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `SUB_GRP` | string | sem descrição no dicionário oficial | A4 |
| `ENE_01` | double | sem descrição no dicionário oficial | 127310.0 |
| `ENE_02` | double | sem descrição no dicionário oficial | 121164.0 |
| `ENE_03` | double | sem descrição no dicionário oficial | 134658.0 |
| `ENE_04` | double | sem descrição no dicionário oficial | 101966.0 |
| `ENE_05` | double | sem descrição no dicionário oficial | 117604.0 |
| `ENE_06` | double | sem descrição no dicionário oficial | 121184.0 |
| `ENE_07` | double | sem descrição no dicionário oficial | 138980.0 |
| `ENE_08` | double | sem descrição no dicionário oficial | 152694.0 |
| `ENE_09` | double | sem descrição no dicionário oficial | 140138.0 |
| `ENE_10` | double | sem descrição no dicionário oficial | 131311.0 |
| `ENE_11` | double | sem descrição no dicionário oficial | 124759.0 |
| `ENE_12` | double | sem descrição no dicionário oficial | 127212.0 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/PONNOT.parquet`

62.403.961 linhas. 28 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | omitido |
| `COD_ID` | string | sem descrição no dicionário oficial | omitido |
| `DIST` | int32 | sem descrição no dicionário oficial | omitido |
| `TIP_PN` | string | sem descrição no dicionário oficial | omitido |
| `TIP_INST` | string | sem descrição no dicionário oficial | omitido |
| `POS` | string | sem descrição no dicionário oficial | omitido |
| `ESTR` | string | sem descrição no dicionário oficial | omitido |
| `MAT` | string | sem descrição no dicionário oficial | omitido |
| `ESF` | string | sem descrição no dicionário oficial | omitido |
| `ALT` | string | sem descrição no dicionário oficial | omitido |
| `ARE_LOC` | string | sem descrição no dicionário oficial | omitido |
| `CONJ` | int32 | sem descrição no dicionário oficial | omitido |
| `MUN` | string | sem descrição no dicionário oficial | omitido |
| `ODI` | string | sem descrição no dicionário oficial | omitido |
| `TI` | string | sem descrição no dicionário oficial | omitido |
| `CM` | string | sem descrição no dicionário oficial | omitido |
| `TUC` | string | sem descrição no dicionário oficial | omitido |
| `A1` | string | sem descrição no dicionário oficial | omitido |
| `A2` | string | sem descrição no dicionário oficial | omitido |
| `A3` | string | sem descrição no dicionário oficial | omitido |
| `A4` | string | sem descrição no dicionário oficial | omitido |
| `A5` | string | sem descrição no dicionário oficial | omitido |
| `A6` | string | sem descrição no dicionário oficial | omitido |
| `UAR` | string | sem descrição no dicionário oficial | omitido |
| `SITCONT` | string | sem descrição no dicionário oficial | omitido |
| `DESCR` | string | sem descrição no dicionário oficial | omitido |
| `Shape` | binary | sem descrição no dicionário oficial | omitido |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | omitido |

### `aneel_bdgd/PT.parquet`

865 linhas. 18 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | B |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `CATEG` | string | sem descrição no dicionário oficial | B |
| `ENE_01` | double | sem descrição no dicionário oficial | 16972.0 |
| `ENE_02` | double | sem descrição no dicionário oficial | 13433.0 |
| `ENE_03` | double | sem descrição no dicionário oficial | 14947.0 |
| `ENE_04` | double | sem descrição no dicionário oficial | 11238.0 |
| `ENE_05` | double | sem descrição no dicionário oficial | 11695.0 |
| `ENE_06` | double | sem descrição no dicionário oficial | 12473.0 |
| `ENE_07` | double | sem descrição no dicionário oficial | 14980.0 |
| `ENE_08` | double | sem descrição no dicionário oficial | 17054.0 |
| `ENE_09` | double | sem descrição no dicionário oficial | 16323.0 |
| `ENE_10` | double | sem descrição no dicionário oficial | 16295.0 |
| `ENE_11` | double | sem descrição no dicionário oficial | 15623.0 |
| `ENE_12` | double | sem descrição no dicionário oficial | 15611.0 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/RAMLIG_parte01.parquet`

62.458.996 linhas. 24 colunas.

Esquema comum às 2 partes desta camada.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | omitido |
| `COD_ID` | string | sem descrição no dicionário oficial | omitido |
| `PN_CON_1` | string | sem descrição no dicionário oficial | omitido |
| `PN_CON_2` | string | sem descrição no dicionário oficial | omitido |
| `DIST` | int32 | sem descrição no dicionário oficial | omitido |
| `PAC_1` | string | sem descrição no dicionário oficial | omitido |
| `PAC_2` | string | sem descrição no dicionário oficial | omitido |
| `UNI_TR_MT` | string | sem descrição no dicionário oficial | omitido |
| `CTMT` | string | sem descrição no dicionário oficial | omitido |
| `FAS_CON` | string | sem descrição no dicionário oficial | omitido |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | omitido |
| `SUB` | string | sem descrição no dicionário oficial | omitido |
| `CONJ` | int32 | sem descrição no dicionário oficial | omitido |
| `ARE_LOC` | string | sem descrição no dicionário oficial | omitido |
| `TIP_INST` | string | sem descrição no dicionário oficial | omitido |
| `TIP_CND` | string | sem descrição no dicionário oficial | omitido |
| `POS` | string | sem descrição no dicionário oficial | omitido |
| `ODI` | string | sem descrição no dicionário oficial | omitido |
| `TI` | string | sem descrição no dicionário oficial | omitido |
| `CM` | string | sem descrição no dicionário oficial | omitido |
| `SITCONT` | string | sem descrição no dicionário oficial | omitido |
| `COMP` | double | sem descrição no dicionário oficial | omitido |
| `DESCR` | string | sem descrição no dicionário oficial | omitido |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | omitido |

### `aneel_bdgd/SEGCON.parquet`

48.680 linhas. 41 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | AZ_1_0_1 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `GEOM_CAB` | string | sem descrição no dicionário oficial | 3 |
| `FORM_CAB` | string | sem descrição no dicionário oficial | 1 |
| `BIT_FAS_1` | string | sem descrição no dicionário oficial | 11 |
| `BIT_FAS_2` | string | sem descrição no dicionário oficial | 0 |
| `BIT_FAS_3` | string | sem descrição no dicionário oficial | 0 |
| `BIT_NEU` | string | sem descrição no dicionário oficial | 120 |
| `MAT_FAS_1` | string | sem descrição no dicionário oficial | 5 |
| `MAT_FAS_2` | string | sem descrição no dicionário oficial | 0 |
| `MAT_FAS_3` | string | sem descrição no dicionário oficial | 0 |
| `MAT_NEU` | string | sem descrição no dicionário oficial | 4 |
| `ISO_FAS_1` | string | sem descrição no dicionário oficial | 12 |
| `ISO_FAS_2` | string | sem descrição no dicionário oficial | 0 |
| `ISO_FAS_3` | string | sem descrição no dicionário oficial | 0 |
| `ISO_NEU` | string | sem descrição no dicionário oficial | 12 |
| `CND_FAS` | int32 | sem descrição no dicionário oficial | 1 |
| `R1` | double | sem descrição no dicionário oficial | 0.6568 |
| `X1` | double | sem descrição no dicionário oficial | 0.45 |
| `R_REGUL` | string | sem descrição no dicionário oficial | AL1_0AWG |
| `FTRCNV` | double | sem descrição no dicionário oficial | 0.1476 |
| `CNOM` | double | sem descrição no dicionário oficial | 278.0 |
| `CMAX` | double | sem descrição no dicionário oficial | 310.0 |
| `TUC_FAS` | string | sem descrição no dicionário oficial | 190 |
| `A1_FAS` | string | sem descrição no dicionário oficial | 02 |
| `A2_FAS` | string | sem descrição no dicionário oficial | 02 |
| `A3_FAS` | string | sem descrição no dicionário oficial | 01 |
| `A4_FAS` | string | sem descrição no dicionário oficial | 11 |
| `A5_FAS` | string | sem descrição no dicionário oficial | 01 |
| `A6_FAS` | string | sem descrição no dicionário oficial | 00 |
| `TUC_NEU` | string | sem descrição no dicionário oficial | 190 |
| `A1_NEU` | string | sem descrição no dicionário oficial | 02 |
| `A2_NEU` | string | sem descrição no dicionário oficial | 08 |
| `A3_NEU` | string | sem descrição no dicionário oficial | 01 |
| `A4_NEU` | string | sem descrição no dicionário oficial | 56 |
| `A5_NEU` | string | sem descrição no dicionário oficial | 01 |
| `A6_NEU` | string | sem descrição no dicionário oficial | 00 |
| `UAR` | string | sem descrição no dicionário oficial | 190-01 |
| `DESCR` | string | sem descrição no dicionário oficial | 1x1/0 AWG + 4,87 mm2 |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/SSDAT.parquet`

663.938 linhas. 24 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1003164407 |
| `PN_CON_1` | string | sem descrição no dicionário oficial | 1004536774 |
| `PN_CON_2` | string | sem descrição no dicionário oficial | 1004538959 |
| `CTAT` | string | sem descrição no dicionário oficial | DDD-ILT4-01 |
| `CT_COD_OP` | string | sem descrição no dicionário oficial | LT DISTRITO DOIS/DISTRITO I 01 69KV |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17383 |
| `ARE_LOC` | string | sem descrição no dicionário oficial | UB |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `PAC_1` | string | sem descrição no dicionário oficial | 5744840 |
| `PAC_2` | string | sem descrição no dicionário oficial | 5744838 |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `TIP_INST` | string | sem descrição no dicionário oficial | LD_AER_AT |
| `TIP_CND` | string | sem descrição no dicionário oficial | LT_2 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `ODI` | string | sem descrição no dicionário oficial | 33038 |
| `TI` | string | sem descrição no dicionário oficial | 37 |
| `CM` | string | sem descrição no dicionário oficial | 999 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `COMP` | double | sem descrição no dicionário oficial | 141.4156 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `Shape_Length` | double | sem descrição no dicionário oficial | 0.0012724589769053066 |
| `Shape` | binary | sem descrição no dicionário oficial | <50 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/SSDBT_parte01.parquet`

29.150.216 linhas. 27 colunas.

Esquema comum às 2 partes desta camada.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1003377200 |
| `PN_CON_1` | string | sem descrição no dicionário oficial | 1005024207 |
| `PN_CON_2` | string | sem descrição no dicionário oficial | 1005053019 |
| `UNI_TR_MT` | string | sem descrição no dicionário oficial | 1002447954 |
| `CTMT` | string | sem descrição no dicionário oficial | SD-01 |
| `CT_COD_OP` | string | sem descrição no dicionário oficial | SD-01 |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | SDTF4-01 |
| `SUB` | string | sem descrição no dicionário oficial | 5003170 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17370 |
| `ARE_LOC` | string | sem descrição no dicionário oficial | UB |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABCN |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `PAC_1` | string | sem descrição no dicionário oficial | 6076598 |
| `PAC_2` | string | sem descrição no dicionário oficial | 1493530 |
| `TIP_INST` | string | sem descrição no dicionário oficial | RD_AER_URB |
| `TIP_CND` | string | sem descrição no dicionário oficial | T_1030_3 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `ODI` | string | sem descrição no dicionário oficial | 44000 |
| `TI` | string | sem descrição no dicionário oficial | 40 |
| `CM` | string | sem descrição no dicionário oficial | 999 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `COMP` | double | sem descrição no dicionário oficial | 25.6131 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `Shape_Length` | double | sem descrição no dicionário oficial | 0.00023157890994659263 |
| `Shape` | binary | sem descrição no dicionário oficial | <50 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/SSDMT_parte01.parquet`

30.420.109 linhas. 26 colunas.

Esquema comum às 2 partes desta camada.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1002728776 |
| `PN_CON_1` | string | sem descrição no dicionário oficial | 1004545399 |
| `PN_CON_2` | string | sem descrição no dicionário oficial | 1004543385 |
| `CTMT` | string | sem descrição no dicionário oficial | BR-02 |
| `CT_COD_OP` | string | sem descrição no dicionário oficial | BR-02 |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial |   |
| `SUB` | string | sem descrição no dicionário oficial |   |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17392 |
| `ARE_LOC` | string | sem descrição no dicionário oficial | NU |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `PAC_1` | string | sem descrição no dicionário oficial | 4984 |
| `PAC_2` | string | sem descrição no dicionário oficial | 5233 |
| `FAS_CON` | string | sem descrição no dicionário oficial | A |
| `TIP_INST` | string | sem descrição no dicionário oficial | RD_AER_RUR |
| `TIP_CND` | string | sem descrição no dicionário oficial | T_33_1 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `ODI` | string | sem descrição no dicionário oficial | 44000 |
| `TI` | string | sem descrição no dicionário oficial | 41 |
| `CM` | string | sem descrição no dicionário oficial | 999 |
| `SITCONT` | string | sem descrição no dicionário oficial | AT1 |
| `COMP` | double | sem descrição no dicionário oficial | 39.675 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `Shape_Length` | double | sem descrição no dicionário oficial | 0.00035752830713702954 |
| `Shape` | binary | sem descrição no dicionário oficial | <50 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/SUB.parquet`

7.811 linhas. 10 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1017091330 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `NOME` | string | sem descrição no dicionário oficial | SUBESTAÇÃO JOÃO PAULO (138 / 13,8 KV) |
| `DESCR` | string | sem descrição no dicionário oficial | SUBESTAÇÃO JOÃO PAULO (138 / 13,8 KV) // SIGLA: JP |
| `Shape_Length` | double | sem descrição no dicionário oficial | 0.003753868344479275 |
| `Shape_Area` | double | sem descrição no dicionário oficial | 8.01036459366719e-07 |
| `Shape` | binary | sem descrição no dicionário oficial | <118 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/UCAT_tab.parquet`

2.175 linhas. 100 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | omitido |
| `PN_CON` | string | sem descrição no dicionário oficial | omitido |
| `DIST` | int32 | sem descrição no dicionário oficial | omitido |
| `PAC` | string | sem descrição no dicionário oficial | omitido |
| `CTAT` | string | sem descrição no dicionário oficial | omitido |
| `SUB` | string | sem descrição no dicionário oficial | omitido |
| `CONJ` | int32 | sem descrição no dicionário oficial | omitido |
| `MUN` | string | sem descrição no dicionário oficial | omitido |
| `CEG_GD` | string | sem descrição no dicionário oficial | omitido |
| `BRR` | string | sem descrição no dicionário oficial | omitido |
| `CEP` | string | sem descrição no dicionário oficial | omitido |
| `CLAS_SUB` | string | sem descrição no dicionário oficial | omitido |
| `CNAE` | string | sem descrição no dicionário oficial | omitido |
| `TIP_CC` | string | sem descrição no dicionário oficial | omitido |
| `FAS_CON` | string | sem descrição no dicionário oficial | omitido |
| `GRU_TEN` | string | sem descrição no dicionário oficial | omitido |
| `TEN_FORN` | string | sem descrição no dicionário oficial | omitido |
| `GRU_TAR` | string | sem descrição no dicionário oficial | omitido |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | omitido |
| `DAT_CON` | string | sem descrição no dicionário oficial | omitido |
| `CAR_INST` | double | sem descrição no dicionário oficial | omitido |
| `DEM_CONT` | double | sem descrição no dicionário oficial | omitido |
| `LIV` | int32 | sem descrição no dicionário oficial | omitido |
| `ARE_LOC` | string | sem descrição no dicionário oficial | omitido |
| `TIP_SIST` | string | sem descrição no dicionário oficial | omitido |
| `DEM_P_01` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_02` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_03` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_04` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_05` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_06` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_07` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_08` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_09` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_10` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_11` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_12` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_01` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_02` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_03` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_04` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_05` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_06` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_07` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_08` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_09` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_10` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_11` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_12` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_01` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_02` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_03` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_04` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_05` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_06` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_07` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_08` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_09` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_10` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_11` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_12` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_01` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_02` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_03` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_04` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_05` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_06` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_07` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_08` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_09` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_10` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_11` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_12` | double | sem descrição no dicionário oficial | omitido |
| `DIC_01` | double | sem descrição no dicionário oficial | omitido |
| `DIC_02` | double | sem descrição no dicionário oficial | omitido |
| `DIC_03` | double | sem descrição no dicionário oficial | omitido |
| `DIC_04` | double | sem descrição no dicionário oficial | omitido |
| `DIC_05` | double | sem descrição no dicionário oficial | omitido |
| `DIC_06` | double | sem descrição no dicionário oficial | omitido |
| `DIC_07` | double | sem descrição no dicionário oficial | omitido |
| `DIC_08` | double | sem descrição no dicionário oficial | omitido |
| `DIC_09` | double | sem descrição no dicionário oficial | omitido |
| `DIC_10` | double | sem descrição no dicionário oficial | omitido |
| `DIC_11` | double | sem descrição no dicionário oficial | omitido |
| `DIC_12` | double | sem descrição no dicionário oficial | omitido |
| `FIC_01` | double | sem descrição no dicionário oficial | omitido |
| `FIC_02` | double | sem descrição no dicionário oficial | omitido |
| `FIC_03` | double | sem descrição no dicionário oficial | omitido |
| `FIC_04` | double | sem descrição no dicionário oficial | omitido |
| `FIC_05` | double | sem descrição no dicionário oficial | omitido |
| `FIC_06` | double | sem descrição no dicionário oficial | omitido |
| `FIC_07` | double | sem descrição no dicionário oficial | omitido |
| `FIC_08` | double | sem descrição no dicionário oficial | omitido |
| `FIC_09` | double | sem descrição no dicionário oficial | omitido |
| `FIC_10` | double | sem descrição no dicionário oficial | omitido |
| `FIC_11` | double | sem descrição no dicionário oficial | omitido |
| `FIC_12` | double | sem descrição no dicionário oficial | omitido |
| `DESCR` | string | sem descrição no dicionário oficial | omitido |
| `COD_ID` | string | sem descrição no dicionário oficial | omitido |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | omitido |

### `aneel_bdgd/UCBT_tab_parte01.parquet`

18.831.560 linhas. 67 colunas.

Esquema comum às 6 partes desta camada.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | omitido |
| `DIST` | int32 | sem descrição no dicionário oficial | omitido |
| `PAC` | string | sem descrição no dicionário oficial | omitido |
| `RAMAL` | string | sem descrição no dicionário oficial | omitido |
| `PN_CON` | string | sem descrição no dicionário oficial | omitido |
| `UNI_TR_MT` | string | sem descrição no dicionário oficial | omitido |
| `CTMT` | string | sem descrição no dicionário oficial | omitido |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | omitido |
| `SUB` | string | sem descrição no dicionário oficial | omitido |
| `CONJ` | int32 | sem descrição no dicionário oficial | omitido |
| `MUN` | string | sem descrição no dicionário oficial | omitido |
| `CEG_GD` | string | sem descrição no dicionário oficial | omitido |
| `BRR` | string | sem descrição no dicionário oficial | omitido |
| `CEP` | string | sem descrição no dicionário oficial | omitido |
| `CLAS_SUB` | string | sem descrição no dicionário oficial | omitido |
| `CNAE` | string | sem descrição no dicionário oficial | omitido |
| `TIP_CC` | string | sem descrição no dicionário oficial | omitido |
| `FAS_CON` | string | sem descrição no dicionário oficial | omitido |
| `GRU_TEN` | string | sem descrição no dicionário oficial | omitido |
| `TEN_FORN` | string | sem descrição no dicionário oficial | omitido |
| `GRU_TAR` | string | sem descrição no dicionário oficial | omitido |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | omitido |
| `DAT_CON` | string | sem descrição no dicionário oficial | omitido |
| `CAR_INST` | double | sem descrição no dicionário oficial | omitido |
| `LIV` | int32 | sem descrição no dicionário oficial | omitido |
| `ARE_LOC` | string | sem descrição no dicionário oficial | omitido |
| `TIP_SIST` | string | sem descrição no dicionário oficial | omitido |
| `ENE_01` | double | sem descrição no dicionário oficial | omitido |
| `ENE_02` | double | sem descrição no dicionário oficial | omitido |
| `ENE_03` | double | sem descrição no dicionário oficial | omitido |
| `ENE_04` | double | sem descrição no dicionário oficial | omitido |
| `ENE_05` | double | sem descrição no dicionário oficial | omitido |
| `ENE_06` | double | sem descrição no dicionário oficial | omitido |
| `ENE_07` | double | sem descrição no dicionário oficial | omitido |
| `ENE_08` | double | sem descrição no dicionário oficial | omitido |
| `ENE_09` | double | sem descrição no dicionário oficial | omitido |
| `ENE_10` | double | sem descrição no dicionário oficial | omitido |
| `ENE_11` | double | sem descrição no dicionário oficial | omitido |
| `ENE_12` | double | sem descrição no dicionário oficial | omitido |
| `DIC_01` | double | sem descrição no dicionário oficial | omitido |
| `DIC_02` | double | sem descrição no dicionário oficial | omitido |
| `DIC_03` | double | sem descrição no dicionário oficial | omitido |
| `DIC_04` | double | sem descrição no dicionário oficial | omitido |
| `DIC_05` | double | sem descrição no dicionário oficial | omitido |
| `DIC_06` | double | sem descrição no dicionário oficial | omitido |
| `DIC_07` | double | sem descrição no dicionário oficial | omitido |
| `DIC_08` | double | sem descrição no dicionário oficial | omitido |
| `DIC_09` | double | sem descrição no dicionário oficial | omitido |
| `DIC_10` | double | sem descrição no dicionário oficial | omitido |
| `DIC_11` | double | sem descrição no dicionário oficial | omitido |
| `DIC_12` | double | sem descrição no dicionário oficial | omitido |
| `FIC_01` | double | sem descrição no dicionário oficial | omitido |
| `FIC_02` | double | sem descrição no dicionário oficial | omitido |
| `FIC_03` | double | sem descrição no dicionário oficial | omitido |
| `FIC_04` | double | sem descrição no dicionário oficial | omitido |
| `FIC_05` | double | sem descrição no dicionário oficial | omitido |
| `FIC_06` | double | sem descrição no dicionário oficial | omitido |
| `FIC_07` | double | sem descrição no dicionário oficial | omitido |
| `FIC_08` | double | sem descrição no dicionário oficial | omitido |
| `FIC_09` | double | sem descrição no dicionário oficial | omitido |
| `FIC_10` | double | sem descrição no dicionário oficial | omitido |
| `FIC_11` | double | sem descrição no dicionário oficial | omitido |
| `FIC_12` | double | sem descrição no dicionário oficial | omitido |
| `SEMRED` | int32 | sem descrição no dicionário oficial | omitido |
| `DESCR` | string | sem descrição no dicionário oficial | omitido |
| `COD_ID` | string | sem descrição no dicionário oficial | omitido |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | omitido |

### `aneel_bdgd/UCMT_tab.parquet`

349.700 linhas. 78 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | omitido |
| `PN_CON` | string | sem descrição no dicionário oficial | omitido |
| `DIST` | int32 | sem descrição no dicionário oficial | omitido |
| `PAC` | string | sem descrição no dicionário oficial | omitido |
| `CTMT` | string | sem descrição no dicionário oficial | omitido |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | omitido |
| `SUB` | string | sem descrição no dicionário oficial | omitido |
| `CONJ` | int32 | sem descrição no dicionário oficial | omitido |
| `MUN` | string | sem descrição no dicionário oficial | omitido |
| `CEG_GD` | string | sem descrição no dicionário oficial | omitido |
| `BRR` | string | sem descrição no dicionário oficial | omitido |
| `CEP` | string | sem descrição no dicionário oficial | omitido |
| `CLAS_SUB` | string | sem descrição no dicionário oficial | omitido |
| `CNAE` | string | sem descrição no dicionário oficial | omitido |
| `TIP_CC` | string | sem descrição no dicionário oficial | omitido |
| `FAS_CON` | string | sem descrição no dicionário oficial | omitido |
| `GRU_TEN` | string | sem descrição no dicionário oficial | omitido |
| `TEN_FORN` | string | sem descrição no dicionário oficial | omitido |
| `GRU_TAR` | string | sem descrição no dicionário oficial | omitido |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | omitido |
| `DAT_CON` | string | sem descrição no dicionário oficial | omitido |
| `CAR_INST` | double | sem descrição no dicionário oficial | omitido |
| `DEM_CONT` | double | sem descrição no dicionário oficial | omitido |
| `LIV` | int32 | sem descrição no dicionário oficial | omitido |
| `ARE_LOC` | string | sem descrição no dicionário oficial | omitido |
| `TIP_SIST` | string | sem descrição no dicionário oficial | omitido |
| `DEM_01` | double | sem descrição no dicionário oficial | omitido |
| `DEM_02` | double | sem descrição no dicionário oficial | omitido |
| `DEM_03` | double | sem descrição no dicionário oficial | omitido |
| `DEM_04` | double | sem descrição no dicionário oficial | omitido |
| `DEM_05` | double | sem descrição no dicionário oficial | omitido |
| `DEM_06` | double | sem descrição no dicionário oficial | omitido |
| `DEM_07` | double | sem descrição no dicionário oficial | omitido |
| `DEM_08` | double | sem descrição no dicionário oficial | omitido |
| `DEM_09` | double | sem descrição no dicionário oficial | omitido |
| `DEM_10` | double | sem descrição no dicionário oficial | omitido |
| `DEM_11` | double | sem descrição no dicionário oficial | omitido |
| `DEM_12` | double | sem descrição no dicionário oficial | omitido |
| `ENE_01` | double | sem descrição no dicionário oficial | omitido |
| `ENE_02` | double | sem descrição no dicionário oficial | omitido |
| `ENE_03` | double | sem descrição no dicionário oficial | omitido |
| `ENE_04` | double | sem descrição no dicionário oficial | omitido |
| `ENE_05` | double | sem descrição no dicionário oficial | omitido |
| `ENE_06` | double | sem descrição no dicionário oficial | omitido |
| `ENE_07` | double | sem descrição no dicionário oficial | omitido |
| `ENE_08` | double | sem descrição no dicionário oficial | omitido |
| `ENE_09` | double | sem descrição no dicionário oficial | omitido |
| `ENE_10` | double | sem descrição no dicionário oficial | omitido |
| `ENE_11` | double | sem descrição no dicionário oficial | omitido |
| `ENE_12` | double | sem descrição no dicionário oficial | omitido |
| `DIC_01` | double | sem descrição no dicionário oficial | omitido |
| `DIC_02` | double | sem descrição no dicionário oficial | omitido |
| `DIC_03` | double | sem descrição no dicionário oficial | omitido |
| `DIC_04` | double | sem descrição no dicionário oficial | omitido |
| `DIC_05` | double | sem descrição no dicionário oficial | omitido |
| `DIC_06` | double | sem descrição no dicionário oficial | omitido |
| `DIC_07` | double | sem descrição no dicionário oficial | omitido |
| `DIC_08` | double | sem descrição no dicionário oficial | omitido |
| `DIC_09` | double | sem descrição no dicionário oficial | omitido |
| `DIC_10` | double | sem descrição no dicionário oficial | omitido |
| `DIC_11` | double | sem descrição no dicionário oficial | omitido |
| `DIC_12` | double | sem descrição no dicionário oficial | omitido |
| `FIC_01` | double | sem descrição no dicionário oficial | omitido |
| `FIC_02` | double | sem descrição no dicionário oficial | omitido |
| `FIC_03` | double | sem descrição no dicionário oficial | omitido |
| `FIC_04` | double | sem descrição no dicionário oficial | omitido |
| `FIC_05` | double | sem descrição no dicionário oficial | omitido |
| `FIC_06` | double | sem descrição no dicionário oficial | omitido |
| `FIC_07` | double | sem descrição no dicionário oficial | omitido |
| `FIC_08` | double | sem descrição no dicionário oficial | omitido |
| `FIC_09` | double | sem descrição no dicionário oficial | omitido |
| `FIC_10` | double | sem descrição no dicionário oficial | omitido |
| `FIC_11` | double | sem descrição no dicionário oficial | omitido |
| `FIC_12` | double | sem descrição no dicionário oficial | omitido |
| `SEMRED` | int32 | sem descrição no dicionário oficial | omitido |
| `DESCR` | string | sem descrição no dicionário oficial | omitido |
| `COD_ID` | string | sem descrição no dicionário oficial | omitido |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | omitido |

### `aneel_bdgd/UGAT_tab.parquet`

732 linhas. 95 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | omitido |
| `PN_CON` | string | sem descrição no dicionário oficial | omitido |
| `DIST` | int32 | sem descrição no dicionário oficial | omitido |
| `PAC` | string | sem descrição no dicionário oficial | omitido |
| `CTAT` | string | sem descrição no dicionário oficial | omitido |
| `CEG_GD` | string | sem descrição no dicionário oficial | omitido |
| `CONJ` | int32 | sem descrição no dicionário oficial | omitido |
| `MUN` | string | sem descrição no dicionário oficial | omitido |
| `SUB` | string | sem descrição no dicionário oficial | omitido |
| `BRR` | string | sem descrição no dicionário oficial | omitido |
| `CEP` | string | sem descrição no dicionário oficial | omitido |
| `CNAE` | string | sem descrição no dicionário oficial | omitido |
| `FAS_CON` | string | sem descrição no dicionário oficial | omitido |
| `GRU_TEN` | string | sem descrição no dicionário oficial | omitido |
| `TEN_CON` | string | sem descrição no dicionário oficial | omitido |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | omitido |
| `DAT_CON` | string | sem descrição no dicionário oficial | omitido |
| `POT_INST` | double | sem descrição no dicionário oficial | omitido |
| `DEM_CONT` | double | sem descrição no dicionário oficial | omitido |
| `TIP_SIST` | string | sem descrição no dicionário oficial | omitido |
| `DEM_P_01` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_02` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_03` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_04` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_05` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_06` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_07` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_08` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_09` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_10` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_11` | double | sem descrição no dicionário oficial | omitido |
| `DEM_P_12` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_01` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_02` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_03` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_04` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_05` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_06` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_07` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_08` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_09` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_10` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_11` | double | sem descrição no dicionário oficial | omitido |
| `DEM_F_12` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_01` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_02` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_03` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_04` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_05` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_06` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_07` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_08` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_09` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_10` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_11` | double | sem descrição no dicionário oficial | omitido |
| `ENE_P_12` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_01` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_02` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_03` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_04` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_05` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_06` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_07` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_08` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_09` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_10` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_11` | double | sem descrição no dicionário oficial | omitido |
| `ENE_F_12` | double | sem descrição no dicionário oficial | omitido |
| `DIC_01` | double | sem descrição no dicionário oficial | omitido |
| `DIC_02` | double | sem descrição no dicionário oficial | omitido |
| `DIC_03` | double | sem descrição no dicionário oficial | omitido |
| `DIC_04` | double | sem descrição no dicionário oficial | omitido |
| `DIC_05` | double | sem descrição no dicionário oficial | omitido |
| `DIC_06` | double | sem descrição no dicionário oficial | omitido |
| `DIC_07` | double | sem descrição no dicionário oficial | omitido |
| `DIC_08` | double | sem descrição no dicionário oficial | omitido |
| `DIC_09` | double | sem descrição no dicionário oficial | omitido |
| `DIC_10` | double | sem descrição no dicionário oficial | omitido |
| `DIC_11` | double | sem descrição no dicionário oficial | omitido |
| `DIC_12` | double | sem descrição no dicionário oficial | omitido |
| `FIC_01` | double | sem descrição no dicionário oficial | omitido |
| `FIC_02` | double | sem descrição no dicionário oficial | omitido |
| `FIC_03` | double | sem descrição no dicionário oficial | omitido |
| `FIC_04` | double | sem descrição no dicionário oficial | omitido |
| `FIC_05` | double | sem descrição no dicionário oficial | omitido |
| `FIC_06` | double | sem descrição no dicionário oficial | omitido |
| `FIC_07` | double | sem descrição no dicionário oficial | omitido |
| `FIC_08` | double | sem descrição no dicionário oficial | omitido |
| `FIC_09` | double | sem descrição no dicionário oficial | omitido |
| `FIC_10` | double | sem descrição no dicionário oficial | omitido |
| `FIC_11` | double | sem descrição no dicionário oficial | omitido |
| `FIC_12` | double | sem descrição no dicionário oficial | omitido |
| `DESCR` | string | sem descrição no dicionário oficial | omitido |
| `COD_ID` | string | sem descrição no dicionário oficial | omitido |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | omitido |

### `aneel_bdgd/UGBT_tab.parquet`

3.926.391 linhas. 61 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | omitido |
| `PN_CON` | string | sem descrição no dicionário oficial | omitido |
| `DIST` | int32 | sem descrição no dicionário oficial | omitido |
| `PAC` | string | sem descrição no dicionário oficial | omitido |
| `CEG_GD` | string | sem descrição no dicionário oficial | omitido |
| `UNI_TR_MT` | string | sem descrição no dicionário oficial | omitido |
| `CTMT` | string | sem descrição no dicionário oficial | omitido |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | omitido |
| `SUB` | string | sem descrição no dicionário oficial | omitido |
| `CONJ` | int32 | sem descrição no dicionário oficial | omitido |
| `MUN` | string | sem descrição no dicionário oficial | omitido |
| `BRR` | string | sem descrição no dicionário oficial | omitido |
| `CEP` | string | sem descrição no dicionário oficial | omitido |
| `CNAE` | string | sem descrição no dicionário oficial | omitido |
| `FAS_CON` | string | sem descrição no dicionário oficial | omitido |
| `GRU_TEN` | string | sem descrição no dicionário oficial | omitido |
| `TEN_CON` | string | sem descrição no dicionário oficial | omitido |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | omitido |
| `DAT_CON` | string | sem descrição no dicionário oficial | omitido |
| `POT_INST` | double | sem descrição no dicionário oficial | omitido |
| `DEM_CONT` | double | sem descrição no dicionário oficial | omitido |
| `TIP_SIST` | string | sem descrição no dicionário oficial | omitido |
| `ENE_01` | double | sem descrição no dicionário oficial | omitido |
| `ENE_02` | double | sem descrição no dicionário oficial | omitido |
| `ENE_03` | double | sem descrição no dicionário oficial | omitido |
| `ENE_04` | double | sem descrição no dicionário oficial | omitido |
| `ENE_05` | double | sem descrição no dicionário oficial | omitido |
| `ENE_06` | double | sem descrição no dicionário oficial | omitido |
| `ENE_07` | double | sem descrição no dicionário oficial | omitido |
| `ENE_08` | double | sem descrição no dicionário oficial | omitido |
| `ENE_09` | double | sem descrição no dicionário oficial | omitido |
| `ENE_10` | double | sem descrição no dicionário oficial | omitido |
| `ENE_11` | double | sem descrição no dicionário oficial | omitido |
| `ENE_12` | double | sem descrição no dicionário oficial | omitido |
| `DIC_01` | double | sem descrição no dicionário oficial | omitido |
| `DIC_02` | double | sem descrição no dicionário oficial | omitido |
| `DIC_03` | double | sem descrição no dicionário oficial | omitido |
| `DIC_04` | double | sem descrição no dicionário oficial | omitido |
| `DIC_05` | double | sem descrição no dicionário oficial | omitido |
| `DIC_06` | double | sem descrição no dicionário oficial | omitido |
| `DIC_07` | double | sem descrição no dicionário oficial | omitido |
| `DIC_08` | double | sem descrição no dicionário oficial | omitido |
| `DIC_09` | double | sem descrição no dicionário oficial | omitido |
| `DIC_10` | double | sem descrição no dicionário oficial | omitido |
| `DIC_11` | double | sem descrição no dicionário oficial | omitido |
| `DIC_12` | double | sem descrição no dicionário oficial | omitido |
| `FIC_01` | double | sem descrição no dicionário oficial | omitido |
| `FIC_02` | double | sem descrição no dicionário oficial | omitido |
| `FIC_03` | double | sem descrição no dicionário oficial | omitido |
| `FIC_04` | double | sem descrição no dicionário oficial | omitido |
| `FIC_05` | double | sem descrição no dicionário oficial | omitido |
| `FIC_06` | double | sem descrição no dicionário oficial | omitido |
| `FIC_07` | double | sem descrição no dicionário oficial | omitido |
| `FIC_08` | double | sem descrição no dicionário oficial | omitido |
| `FIC_09` | double | sem descrição no dicionário oficial | omitido |
| `FIC_10` | double | sem descrição no dicionário oficial | omitido |
| `FIC_11` | double | sem descrição no dicionário oficial | omitido |
| `FIC_12` | double | sem descrição no dicionário oficial | omitido |
| `DESCR` | string | sem descrição no dicionário oficial | omitido |
| `COD_ID` | string | sem descrição no dicionário oficial | omitido |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | omitido |

### `aneel_bdgd/UGMT_tab.parquet`

63.781 linhas. 72 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | omitido |
| `PN_CON` | string | sem descrição no dicionário oficial | omitido |
| `DIST` | int32 | sem descrição no dicionário oficial | omitido |
| `PAC` | string | sem descrição no dicionário oficial | omitido |
| `CEG_GD` | string | sem descrição no dicionário oficial | omitido |
| `CTMT` | string | sem descrição no dicionário oficial | omitido |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | omitido |
| `SUB` | string | sem descrição no dicionário oficial | omitido |
| `CONJ` | int32 | sem descrição no dicionário oficial | omitido |
| `MUN` | string | sem descrição no dicionário oficial | omitido |
| `BRR` | string | sem descrição no dicionário oficial | omitido |
| `CEP` | string | sem descrição no dicionário oficial | omitido |
| `CNAE` | string | sem descrição no dicionário oficial | omitido |
| `FAS_CON` | string | sem descrição no dicionário oficial | omitido |
| `GRU_TEN` | string | sem descrição no dicionário oficial | omitido |
| `TEN_CON` | string | sem descrição no dicionário oficial | omitido |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | omitido |
| `DAT_CON` | string | sem descrição no dicionário oficial | omitido |
| `POT_INST` | double | sem descrição no dicionário oficial | omitido |
| `DEM_CONT` | double | sem descrição no dicionário oficial | omitido |
| `TIP_SIST` | string | sem descrição no dicionário oficial | omitido |
| `DEM_01` | double | sem descrição no dicionário oficial | omitido |
| `DEM_02` | double | sem descrição no dicionário oficial | omitido |
| `DEM_03` | double | sem descrição no dicionário oficial | omitido |
| `DEM_04` | double | sem descrição no dicionário oficial | omitido |
| `DEM_05` | double | sem descrição no dicionário oficial | omitido |
| `DEM_06` | double | sem descrição no dicionário oficial | omitido |
| `DEM_07` | double | sem descrição no dicionário oficial | omitido |
| `DEM_08` | double | sem descrição no dicionário oficial | omitido |
| `DEM_09` | double | sem descrição no dicionário oficial | omitido |
| `DEM_10` | double | sem descrição no dicionário oficial | omitido |
| `DEM_11` | double | sem descrição no dicionário oficial | omitido |
| `DEM_12` | double | sem descrição no dicionário oficial | omitido |
| `ENE_01` | double | sem descrição no dicionário oficial | omitido |
| `ENE_02` | double | sem descrição no dicionário oficial | omitido |
| `ENE_03` | double | sem descrição no dicionário oficial | omitido |
| `ENE_04` | double | sem descrição no dicionário oficial | omitido |
| `ENE_05` | double | sem descrição no dicionário oficial | omitido |
| `ENE_06` | double | sem descrição no dicionário oficial | omitido |
| `ENE_07` | double | sem descrição no dicionário oficial | omitido |
| `ENE_08` | double | sem descrição no dicionário oficial | omitido |
| `ENE_09` | double | sem descrição no dicionário oficial | omitido |
| `ENE_10` | double | sem descrição no dicionário oficial | omitido |
| `ENE_11` | double | sem descrição no dicionário oficial | omitido |
| `ENE_12` | double | sem descrição no dicionário oficial | omitido |
| `DIC_01` | double | sem descrição no dicionário oficial | omitido |
| `DIC_02` | double | sem descrição no dicionário oficial | omitido |
| `DIC_03` | double | sem descrição no dicionário oficial | omitido |
| `DIC_04` | double | sem descrição no dicionário oficial | omitido |
| `DIC_05` | double | sem descrição no dicionário oficial | omitido |
| `DIC_06` | double | sem descrição no dicionário oficial | omitido |
| `DIC_07` | double | sem descrição no dicionário oficial | omitido |
| `DIC_08` | double | sem descrição no dicionário oficial | omitido |
| `DIC_09` | double | sem descrição no dicionário oficial | omitido |
| `DIC_10` | double | sem descrição no dicionário oficial | omitido |
| `DIC_11` | double | sem descrição no dicionário oficial | omitido |
| `DIC_12` | double | sem descrição no dicionário oficial | omitido |
| `FIC_01` | double | sem descrição no dicionário oficial | omitido |
| `FIC_02` | double | sem descrição no dicionário oficial | omitido |
| `FIC_03` | double | sem descrição no dicionário oficial | omitido |
| `FIC_04` | double | sem descrição no dicionário oficial | omitido |
| `FIC_05` | double | sem descrição no dicionário oficial | omitido |
| `FIC_06` | double | sem descrição no dicionário oficial | omitido |
| `FIC_07` | double | sem descrição no dicionário oficial | omitido |
| `FIC_08` | double | sem descrição no dicionário oficial | omitido |
| `FIC_09` | double | sem descrição no dicionário oficial | omitido |
| `FIC_10` | double | sem descrição no dicionário oficial | omitido |
| `FIC_11` | double | sem descrição no dicionário oficial | omitido |
| `FIC_12` | double | sem descrição no dicionário oficial | omitido |
| `DESCR` | string | sem descrição no dicionário oficial | omitido |
| `COD_ID` | string | sem descrição no dicionário oficial | omitido |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | omitido |

### `aneel_bdgd/UNCRAT.parquet`

473 linhas. 19 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1020225262 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 10 |
| `POT_NOM` | string | sem descrição no dicionário oficial | 24 |
| `PAC_1` | string | sem descrição no dicionário oficial | 6426898 |
| `PAC_2` | string | sem descrição no dicionário oficial |   |
| `SUB` | string | sem descrição no dicionário oficial | 5003222 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17372 |
| `MUN` | string | sem descrição no dicionário oficial | 1302504 |
| `ARE_LOC` | string | sem descrição no dicionário oficial | NU |
| `DAT_CON` | string | sem descrição no dicionário oficial | 15/02/2023 |
| `BANC` | int32 | sem descrição no dicionário oficial | 1 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/UNCRBT.parquet`

34 linhas. 22 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 707BC000085169 |
| `DIST` | int32 | sem descrição no dicionário oficial | 380 |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 10 |
| `POT_NOM` | string | sem descrição no dicionário oficial | 1 |
| `PAC_1` | string | sem descrição no dicionário oficial | BT3687309277189514CI09 |
| `PAC_2` | string | sem descrição no dicionário oficial |  |
| `UNI_TR_MT` | string | sem descrição no dicionário oficial | 707ET000888449 |
| `CTMT` | string | sem descrição no dicionário oficial | CIV09 |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | 707TRCIV7TR69 |
| `SUB` | string | sem descrição no dicionário oficial | CIV |
| `CONJ` | int32 | sem descrição no dicionário oficial | 16083 |
| `MUN` | string | sem descrição no dicionário oficial | 3205002 |
| `ARE_LOC` | string | sem descrição no dicionário oficial | UB |
| `DAT_CON` | string | sem descrição no dicionário oficial | 17/12/2004 |
| `BANC` | int32 | sem descrição no dicionário oficial | 0 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `DESCR` | string | sem descrição no dicionário oficial |  |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | EDP_ES_380_2025-12-31_V11_20260830-0341 |

### `aneel_bdgd/UNCRMT.parquet`

29.170 linhas. 21 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 205733285 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 10 |
| `POT_NOM` | string | sem descrição no dicionário oficial | 6 |
| `PAC_1` | string | sem descrição no dicionário oficial | 387298 |
| `PAC_2` | string | sem descrição no dicionário oficial |   |
| `CTMT` | string | sem descrição no dicionário oficial | MG-10 |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | MGTF4-02 |
| `SUB` | string | sem descrição no dicionário oficial | 5003159 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17384 |
| `MUN` | string | sem descrição no dicionário oficial | 1302603 |
| `ARE_LOC` | string | sem descrição no dicionário oficial | UB |
| `DAT_CON` | string | sem descrição no dicionário oficial | 01/06/2005 |
| `BANC` | int32 | sem descrição no dicionário oficial | 1 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/UNREAT.parquet`

42 linhas. 18 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 6449780 |
| `DIST` | int32 | sem descrição no dicionário oficial | 4950 |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 14 |
| `TIP_REGU` | string | sem descrição no dicionário oficial | T |
| `PAC_1` | string | sem descrição no dicionário oficial | SEGM#6449751 |
| `PAC_2` | string | sem descrição no dicionário oficial | SEGM#2762391037 |
| `SUB` | string | sem descrição no dicionário oficial | 1726831 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17050 |
| `MUN` | string | sem descrição no dicionário oficial | 3148707 |
| `DAT_CON` | string | sem descrição no dicionário oficial | 24/11/2016 |
| `BANC` | int32 | sem descrição no dicionário oficial | 0 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Cemig-D_4950_2025-12-31_V11_20260821-0106 |

### `aneel_bdgd/UNREMT.parquet`

17.811 linhas. 20 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 100003244-48 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 14 |
| `TIP_REGU` | string | sem descrição no dicionário oficial | T |
| `PAC_1` | string | sem descrição no dicionário oficial | 6188295 |
| `PAC_2` | string | sem descrição no dicionário oficial | 6188296 |
| `CTMT` | string | sem descrição no dicionário oficial | IB-04 |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | IBTF4-03 |
| `SUB` | string | sem descrição no dicionário oficial | 5003263 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17391 |
| `MUN` | string | sem descrição no dicionário oficial | 1301852 |
| `DAT_CON` | string | sem descrição no dicionário oficial | 01/04/2014 |
| `BANC` | int32 | sem descrição no dicionário oficial | 0 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/UNSEAT.parquet`

59.881 linhas. 20 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 20608 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `PAC_1` | string | sem descrição no dicionário oficial | 389 |
| `PAC_2` | string | sem descrição no dicionário oficial | 5327026 |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 33 |
| `P_N_OPE` | string | sem descrição no dicionário oficial | A |
| `CAP_ELO` | string | sem descrição no dicionário oficial | SC |
| `COR_NOM` | string | sem descrição no dicionário oficial | 27 |
| `TLCD` | int32 | sem descrição no dicionário oficial | 0 |
| `DAT_CON` | string | sem descrição no dicionário oficial | 31/12/1978 |
| `SUB` | string | sem descrição no dicionário oficial | 5003163 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17374 |
| `MUN` | string | sem descrição no dicionário oficial | 1302603 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `DESCR` | string | sem descrição no dicionário oficial | 1002509929 |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/UNSEBT.parquet`

156.855 linhas. 24 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 366349096 |
| `DIST` | int32 | sem descrição no dicionário oficial | 390 |
| `PAC_1` | string | sem descrição no dicionário oficial | 0-3040015815D60B13A |
| `PAC_2` | string | sem descrição no dicionário oficial | 0-3040015815D60B13B |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABCN |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 22 |
| `P_N_OPE` | string | sem descrição no dicionário oficial | F |
| `CAP_ELO` | string | sem descrição no dicionário oficial | 0 |
| `COR_NOM` | string | sem descrição no dicionário oficial | 12 |
| `TLCD` | int32 | sem descrição no dicionário oficial | 0 |
| `DAT_CON` | string | sem descrição no dicionário oficial | 15/10/2011 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `UNI_TR_MT` | string | sem descrição no dicionário oficial | 428043311 |
| `CTMT` | string | sem descrição no dicionário oficial | REG0301 |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial |   |
| `SUB` | string | sem descrição no dicionário oficial | ESLO |
| `CONJ` | int32 | sem descrição no dicionário oficial | 12928 |
| `MUN` | string | sem descrição no dicionário oficial | 3549953 |
| `ARE_LOC` | string | sem descrição no dicionário oficial | UB |
| `DESCR` | string | sem descrição no dicionário oficial | Objeto fictocio existente no diagrama esquemctico do mundo i |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Enel_SP_390_2025-12-31_V11_20260827-0135 |

### `aneel_bdgd/UNSEMT.parquet`

5.272.726 linhas. 23 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 100314584B |
| `DIST` | int32 | sem descrição no dicionário oficial | 5707 |
| `PAC_1` | string | sem descrição no dicionário oficial | 220871062-1421728608 |
| `PAC_2` | string | sem descrição no dicionário oficial | 220871062-1421728608C |
| `FAS_CON` | string | sem descrição no dicionário oficial | ABC |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 57 |
| `P_N_OPE` | string | sem descrição no dicionário oficial | A |
| `CAP_ELO` | string | sem descrição no dicionário oficial | LAM |
| `COR_NOM` | string | sem descrição no dicionário oficial | 27 |
| `TLCD` | int32 | sem descrição no dicionário oficial | 0 |
| `DAT_CON` | string | sem descrição no dicionário oficial | 21/07/2025 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `CTMT` | string | sem descrição no dicionário oficial | CM1CM103 |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial |   |
| `SUB` | string | sem descrição no dicionário oficial | CM1 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 12525 |
| `MUN` | string | sem descrição no dicionário oficial | 4303509 |
| `ARE_LOC` | string | sem descrição no dicionário oficial | NU |
| `DESCR` | string | sem descrição no dicionário oficial | RV26020 |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | CEEE_Equatorial_5707_2025-12-31_V11_20260826-0037 |

### `aneel_bdgd/UNTRAT.parquet`

7.635 linhas. 79 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | ADTF4-01 |
| `SUB` | string | sem descrição no dicionário oficial | 5003139 |
| `BARR_1` | string | sem descrição no dicionário oficial | ADBR2-01 |
| `BARR_2` | string | sem descrição no dicionário oficial | ADBR2-01 |
| `BARR_3` | string | sem descrição no dicionário oficial |   |
| `PAC_1` | string | sem descrição no dicionário oficial | 5655695 |
| `PAC_2` | string | sem descrição no dicionário oficial | 288 |
| `PAC_3` | string | sem descrição no dicionário oficial |   |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `FAS_CON_P` | string | sem descrição no dicionário oficial | ABC |
| `FAS_CON_S` | string | sem descrição no dicionário oficial | ABC |
| `FAS_CON_T` | string | sem descrição no dicionário oficial | 0 |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 41 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `ARE_LOC` | string | sem descrição no dicionário oficial | UB |
| `POT_NOM` | double | sem descrição no dicionário oficial | 26.6 |
| `POT_F01` | double | sem descrição no dicionário oficial | 26.6 |
| `POT_F02` | double | sem descrição no dicionário oficial | 26.6 |
| `PER_FER` | double | sem descrição no dicionário oficial | 1.5 |
| `PER_TOT` | double | sem descrição no dicionário oficial | 3.5 |
| `BANC` | int32 | sem descrição no dicionário oficial | 0 |
| `DAT_CON` | string | sem descrição no dicionário oficial | 01/12/1989 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17393 |
| `MUN` | string | sem descrição no dicionário oficial | 1302603 |
| `TIP_TRAFO` | string | sem descrição no dicionário oficial | T |
| `ALOC_PERD` | string | sem descrição no dicionário oficial | A3 |
| `ENES_01` | double | sem descrição no dicionário oficial | 4231455.843 |
| `ENES_02` | double | sem descrição no dicionário oficial | 3873320.373 |
| `ENES_03` | double | sem descrição no dicionário oficial | 4083586.395 |
| `ENES_04` | double | sem descrição no dicionário oficial | 4890868.013 |
| `ENES_05` | double | sem descrição no dicionário oficial | 3015130.551 |
| `ENES_06` | double | sem descrição no dicionário oficial | 5128089.46 |
| `ENES_07` | double | sem descrição no dicionário oficial | 5906416.46 |
| `ENES_08` | double | sem descrição no dicionário oficial | 5699246.062 |
| `ENES_09` | double | sem descrição no dicionário oficial | 5717669.099 |
| `ENES_10` | double | sem descrição no dicionário oficial | 5544802.281 |
| `ENES_11` | double | sem descrição no dicionário oficial | 5381924.837 |
| `ENES_12` | double | sem descrição no dicionário oficial | 5633393.349 |
| `ENET_01` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_02` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_03` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_04` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_05` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_06` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_07` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_08` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_09` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_10` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_11` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_12` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_01_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_02_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_03_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_04_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_05_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_06_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_07_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_08_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_09_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_10_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_11_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENES_12_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_01_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_02_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_03_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_04_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_05_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_06_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_07_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_08_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_09_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_10_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_11_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `ENET_12_IN` | double | sem descrição no dicionário oficial | 0.0 |
| `DESCR` | string | sem descrição no dicionário oficial | 1002503560 |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |

### `aneel_bdgd/UNTRMT.parquet`

6.235.162 linhas. 35 colunas.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `OBJECTID` | int64 | sem descrição no dicionário oficial | 1 |
| `COD_ID` | string | sem descrição no dicionário oficial | 1019478627 |
| `DIST` | int32 | sem descrição no dicionário oficial | 7019 |
| `PAC_1` | string | sem descrição no dicionário oficial | 6337329 |
| `PAC_2` | string | sem descrição no dicionário oficial | 1473106 |
| `PAC_3` | string | sem descrição no dicionário oficial | 1473106 |
| `FAS_CON_P` | string | sem descrição no dicionário oficial | ABC |
| `FAS_CON_S` | string | sem descrição no dicionário oficial | ABCN |
| `FAS_CON_T` | string | sem descrição no dicionário oficial | 0 |
| `SIT_ATIV` | string | sem descrição no dicionário oficial | AT |
| `TIP_UNID` | string | sem descrição no dicionário oficial | 38 |
| `POS` | string | sem descrição no dicionário oficial | PD |
| `ATRB_PER` | int32 | sem descrição no dicionário oficial | 1 |
| `TEN_LIN_SE` | double | sem descrição no dicionário oficial | 0.22 |
| `CAP_ELO` | string | sem descrição no dicionário oficial | 5H |
| `CAP_CHA` | string | sem descrição no dicionário oficial | 12 |
| `TAP` | double | sem descrição no dicionário oficial | 1.0 |
| `ARE_LOC` | string | sem descrição no dicionário oficial | UB |
| `CONF` | string | sem descrição no dicionário oficial | RA |
| `POSTO` | string | sem descrição no dicionário oficial | PT |
| `POT_NOM` | double | sem descrição no dicionário oficial | 112.5 |
| `PER_FER` | double | sem descrição no dicionário oficial | 255.0 |
| `PER_TOT` | double | sem descrição no dicionário oficial | 1260.0 |
| `DAT_CON` | string | sem descrição no dicionário oficial | 04/04/2024 |
| `CTMT` | string | sem descrição no dicionário oficial | MO-20 |
| `UNI_TR_AT` | string | sem descrição no dicionário oficial | MOTF5-04 |
| `SUB` | string | sem descrição no dicionário oficial | 5003158 |
| `CONJ` | int32 | sem descrição no dicionário oficial | 17375 |
| `MUN` | string | sem descrição no dicionário oficial | 1302603 |
| `BANC` | int32 | sem descrição no dicionário oficial | 0 |
| `TIP_TRAFO` | string | sem descrição no dicionário oficial | T |
| `MRT` | int32 | sem descrição no dicionário oficial | 0 |
| `DESCR` | string | sem descrição no dicionário oficial |   |
| `Shape` | binary | sem descrição no dicionário oficial | <21 bytes> |
| `bdgd_arquivo` | string | Nome do geodatabase de origem, isto é, distribuidora, código e data de referência | Amazonas_Energia_7019_2025-12-31_V11_20260826-0005 |
