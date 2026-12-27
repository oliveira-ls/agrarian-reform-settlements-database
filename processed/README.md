# data/processed

Bases tratadas e validadas, versionadas conforme o `CHANGELOG.md`.

| Arquivo | Conteúdo |
| --- | --- |
| `municipios_com_assentamento.csv` | Os 2.680 municípios com assentamento consultados no Cadastro Único por município, com o código IBGE de 7 dígitos e a origem: `perimetro`, para os 2.472 municípios que contêm perímetro de assentamento, e `sipra_nome`, para os 208 acrescentados pelo nome do município sede na relação do SIPRA |
| `sipra_municipio_sem_casamento.csv` | Os 60 projetos da relação do SIPRA cujo município sede não casou com o cadastro de municípios do IBGE, com o nome como consta na relação |

## Artigo 3, causas do atraso e judicialização

Saídas das análises descritas em `articles/artigo_03_tipologia_indice_modelagem/analise/causas_do_atraso_e_judicializacao.md`, na pasta `artigo_03/`. Os insumos são cópia congelada de saídas da análise principal do artigo, identificadas pelo sha256.

| Arquivo | Conteúdo | SHA-256 |
| --- | --- | --- |
| `insumos/sipra_projetos.csv` | Relação do SIPRA com as colunas usadas nas análises do Artigo 3, 9.964 projetos | `d1c6d9481d0031852dc6da6ba8bbbdd0b617e0d9e1a31c0bfda81068b26025de` |
| `insumos/recorte_por_assentamento.csv` | Recorte do Artigo 3 por projeto com perímetro, 8.090 projetos: região pela UF geográfica, pertença ao conjunto do artigo e domicílios do Censo 2022 dentro e no entorno do perímetro, com cada setor de várias partes da malha de 2022 contado uma vez | `f161521db4d4a8abf327955e1968fb1556b1109ea0a8b3aeb779b97097f19bf1` |
| `insumos/estados_por_projeto.json` | Estado da água, da energia e do acesso por projeto, com os intervalos da água nas variantes de sensibilidade, a marca de lacuna do mapa viário e a UF pela geometria do perímetro. Gerado por `scripts/analysis/artigo_03/insumos/estados_por_projeto.py` | `950ada5bac42f04a84af922866338b8cdefa3a76311ad0d268fb2223d19f5c75` |
| `insumos/uf_geografica.csv` | UF e município de cada um dos 8.096 perímetros públicos, tirados da geometria pela malha municipal 2024 do IBGE, com o campo UF do cadastro ao lado. O campo do cadastro é o prefixo do código e em cinco Superintendências não é uma unidade da federação | `332640cae0a3196ea0dcced9a1e8d885a9bc05ae2201bd7536232d9cc5d7a6c4` |
| `judicializacao/datajud_panorama.json` | Panorama do DataJud: processos por ano, ações civis públicas por tribunal e cruzamentos de assunto | `32a138c46f36fd51ddec0a9b15d260f09c7c279bfd79e113d840a31a5f8ad999` |
| `judicializacao/stj_agregados.json` | Regra de 05/11/2026, superada pela auditoria. Acórdãos do STJ no universo da reforma agrária: contagens por tópico, ano, resultado, classe e coocorrência | `4c0015e102a7e789dd0d227a32eb11a64f60b2a342fb5571736da7887d41fbb6` |
| `judicializacao/stj_classificados.jsonl` | Um acórdão por linha, com id, ano, tópicos, resultado, classe e órgão, sem texto | `b8c0d29f3ed75f27e393f25ae7e8eb27c45f0fcbb77d4c6060ddb0d6862dada9` |
| `judicializacao/stj_amostra_ids.json` | Ids dos 60 acórdãos sorteados para a conferência humana | `ea8c515a6a5dec5eaafd03aa6c6aef9e7e873bcdfc93679491b7b819c5f701ad` |
| `judicializacao/stj_ligacao_agregados.json` | Ligação dos acórdãos a projetos por nome e UF, em contagens | `ebf5235a9def855a45b98ff0952468d0dbd46159bc0103ddbe8ea745bf0e0161` |
| `judicializacao/stj_por_projeto.csv` | Acórdãos por projeto ligado e por tópico | `07a314204bbdb478cc83182d550fa8a55b409e833e16e581c1a3f5f4459ff4a4` |
| `judicializacao/auditoria/stj_regras.jsonl` | Regras 1 e 2 aplicadas aos mesmos registros: pertença ao universo, marca tributária e tópicos de cada regra, por acórdão, sem texto | `43f43ffbd5c640d01ac406ecc5048073c4359328a0f5b6abc38e99e7875ea94b` |
| `judicializacao/auditoria/leitura/` | Veredictos de leitura de cada lote e revisão dos casos de dúvida com o registro completo, por acórdão, sem texto |  |
| `judicializacao/auditoria/stj_veredictos_auditoria.jsonl` | Veredicto final de cada um dos 1.363 acórdãos: universo, motivo de exclusão, tópicos, contexto ambiental e etapa que decidiu | `c41af1a44a1152bd9a9b45235be0dd22c505701d1cfdb61c2724690b8c6cf1ac` |
| `judicializacao/auditoria/stj_agregados_auditados.json` | Universo auditado: contagens por tópico, motivo de exclusão, ano, classe e órgão julgador | `2b0839d7c383d21323c71cdda6d9a0c867d71931b4926a8f6df4a2a7dc686fd5` |
| `judicializacao/auditoria/stj_metricas_regras.json` | Precisão e cobertura das regras 1 e 2 contra a leitura, no universo e por tópico | `c071a6f7bac2038111f128d5dfeda45cc779b965676454c0743167912fddfc5b` |
| `judicializacao/auditoria/stj_classificados_auditados.jsonl` | Os 1.122 acórdãos do universo auditado, com ano, tópicos, classe e órgão | `39f63849f988a4187cfb265f3564a2b91bc9fc72f48d29259539efe0fe33ca0d` |
| `judicializacao/auditoria/stj_ligacao_auditada.json` | Ligação dos acórdãos auditados a projetos, em contagens | `26280305f055fcbe7b05f710dc0411b312cdc3f5a351df4aa14c94d61376d453` |
| `judicializacao/auditoria/stj_por_projeto_auditado.csv` | Acórdãos auditados por projeto ligado e por tópico | `20a31f028655e4f963ee02bc870980b8f0a9e0c7af16018a06d3bae4c64bca84` |
| `causas/grafos/` | Grafos das hipóteses H1 a H4 em DOT, tabelas de papel, origem das setas e identificação, `identificacao.json` e a figura |  |
| `causas/auditoria_sinal.json` | Auditoria de sinal e ruído das variáveis das hipóteses | `a6dc8eefb1f655595b5147f7b7500f0855a43c29b1e69adfa7a45a77f3959c82` |
| `causas/estimativas_exploratorias.json` | Estimativas de H1, H2 e H4 com as refutações básicas | `46922dd1c2d5faa297eb4c94f4eb9fed0b0bb3c538acf9dba2ce36577ea1882f` |
| `causas/sensibilidade_nao_observada.json` | Efeito sob causa comum não observada simulada, por força | `c8a4922a8b97d5862f9affbfdf0a89b39853b3c86a3e90997429395889d98d73` |
| `causas/estimativas_camada_sinal.json` | H1 reestimada na camada de sinal, por recorte regional | `f3ad34825d12e6321ac2821d896994d900dd69fc9ad14e5787cf664ff8c41e0f` |
| `causas/curva_especificacoes.csv` | Curva de especificações, 432 estimativas | `5e349763cd852ddc42cac347fd134b67779f0ab98c75851b38411c77dd23c828` |
| `causas/curva_resumo.csv` | Resumo da curva por resultado e recorte | `04c77f806aaa505db4af55e708ac9e5f3207264d27754c86851e8bb7e0342bbb` |
| `causas/hte_energia.json` | Efeitos por subgrupo do tempo de entrada sobre a energia, floresta causal com placebo, sementes e subamostras | `699edfcf8d428a70ad5fe1de23105c7c2679d7b5855aa723f3243de6a3681192` |
| `causas/hte_agua.json` | O mesmo para a água, com o Norte e fora do Norte e as sensibilidades lineares | `8524365947bc2919b67b8db8dac6a8f24c224d2ed5af57471e57b3031de07a2c` |
| `causas/busca_completa.json` | Busca completa: 22 estimativas principais e 12 só com projetos criados a partir de 2008, em cinco formas de ajuste, com menor efeito detectável, valor de robustez, Holm e classificação de cada caminho | `8699dbcb6feedff600eabe1ebf145ffac56e82ccd207e3f45e33460ce6ceb914` |
| `causas/robustez_formal.json` | Limites formais de Cinelli e Hazlett (2020) para as 22 estimativas principais, com três covariáveis de referência e k de 1 a 3, e a classe de cada caminho pela regra antiga e pela nova | `0f3114c791f6fd6ebf031179247c5fd15e49aa89a40be7539e12f1948d3906e4` |
| `causas/sigef_fidelidade_assentamentos.json` | Teste de fidelidade da cópia pública do SIGEF (GeoOne/incra-brasil, commit `29b8402`): camada de assentamentos da cópia contra a base oficial do INCRA, registro a registro, com os projetos que diferem | `899d779f7f7404a9072a774f5e1d992fab6efcb1bb003df25c90324c06af303e` |
| `causas/sigef_datas_camadas.json` | Data mais recente de submissão e de aprovação em cada camada da cópia, lida só nas colunas de data e situação | `5f2bc8582934f46416439a80cb686397e017f3690d03fc1a4052cfdd0d3c1590` |
| `causas/mediadores_h2.json` | Mediadores da divergência de área (certificação do perímetro, titulação e lotes medidos) na data do prazo e em 27/10/2026: 12 estimativas em cinco formas de ajuste, limites formais, Holm na família principal e o segundo elo | `4d0da024ddb8ac0798439cccc1e09cf6fa35f5e07ef522bb6a8b65f0ca4f6c31` |
| `causas/diag_energia_forma.txt` | Diagnóstico da energia sob quatro formas de ajuste linear, feito depois do resultado | `ea51edfb7e95ec5f45238f624f3cf2a14664fdf4c0395a2c8876bc3fcb68fb8f` |

## Artigo 3, vizinhança por projeto e setor

Lista dos setores censitários vizinhos de cada projeto, em formato longo, para o entorno do Artigo 2, na pasta `artigo_03/vizinhanca/`. A filtragem, as colunas e o filtro de cada regra estão no `README.md` da pasta, e o script é `scripts/analysis/artigo_03/vizinhanca/vizinhanca_por_projeto_setor.py`.

| Arquivo | Conteúdo | SHA-256 |
| --- | --- | --- |
| `vizinhanca/vizinhanca_por_projeto_setor.parquet` | 158.214 linhas, uma por projeto, setor e tipo de vizinhança (mesmo setor, fronteira e anéis de 2, 5 e 10 km), para os 7.134 projetos do universo do Artigo 3 | `fd4e36a954e74d9034331a3edb7a9425275417c5cfc46b53ce172c335cfe184b` |
| `vizinhanca/insumos/domicilios_por_setor.parquet` | Endereços de domicílio do CNEFE 2022 por setor da malha de 2022, com os que caem dentro de algum perímetro | `c872bfc635811eecacbcaa97c0a65623233650486ceb1a7151d78c7045f63ef9` |
| `vizinhanca/insumos/domicilios_projeto_setor.parquet` | Endereços de domicílio do CNEFE 2022 por projeto e setor | `1cf60a3b8ffeca28fc317641b38bcc3da6ac0452888cd5b3618ab19cf163973d` |

## Artigo 3, cadeia das medidas

Saídas da primeira parte da cadeia do Artigo 3 (protocolo 2.1, portões 1, 3 e 5 e seções 4 a 10): regras de higienização, auditoria dos dados, passagem dos setores censitários aos perímetros, recorte territorial, divisão da amostra e medidas de água, energia e acesso por projeto, na pasta `artigo_03/`. Tudo é refeito, a partir dos dados públicos das versões v0.1-dados a v0.3-dados, por `bash scripts/analysis/artigo_03/cadeia_medidas.sh TMP_DIR`. As camadas grandes e refeitas pelo roteiro (malha viária, perímetros do universo e domicílios dentro dos perímetros) ficam fora do repositório.

| Arquivo | Conteúdo | SHA-256 |
| --- | --- | --- |
| `higienizacao/regras_higienizacao.md` | As 46 regras de higienização coluna a coluna do portão 5, com o que foi medido, a regra e a justificativa | `78c2f973b7cdacf553caa4f6790738f8f2b2d269196176ce9d7f665aac194013` |
| `higienizacao/regras_higienizacao.xlsx` | As mesmas regras em planilha, com a coluna de aprovação | `462a409c448883713aedfa6b1c2dc4a709619995cba44859ef7e967390abceae` |
| `higienizacao/h1_sipra_perimetros.json` | Métricas de qualidade da relação do SIPRA e da camada de perímetros | `3fe8d273b5e05dd3c189c8806f85326b5253b98f4953d75ec70fae3f1e8e5768` |
| `higienizacao/h2_cnefe_censo.json` | Métricas de qualidade do CNEFE e dos agregados do Censo 2022 por setor | `e03c1961eb36922d648b2665cbd462e2ddb7750f5eeda883f9e556df1c35cb3b` |
| `higienizacao/h3_bdgd_vias_dou.json` | Métricas de qualidade das unidades consumidoras da BDGD e do SNV. As métricas do DOU ficam com o portão 2 | `4690da3f865528f97b2d01a82c968a68000e19c983c5a91f06269e75190e7b1e` |
| `auditoria/a_sipra_projetos.csv` | Relação do SIPRA com as colunas usadas na auditoria, 9.964 projetos | `d1c6d9481d0031852dc6da6ba8bbbdd0b617e0d9e1a31c0bfda81068b26025de` |
| `auditoria/a_universo.json` | Universo e cobertura da camada de perímetros | `963a2738131b06a4e3ca6af627a0bd1fa89ad27e5bc19672bf8085f64d9e6c04` |
| `auditoria/a_fluxo_universo.json` | Fluxo de exclusão do universo, da relação de 9.964 projetos aos 7.134, e cobertura da camada de perímetros nas modalidades federais de reforma agrária e nas quilombolas | `d53d879dcd580034ad1476900c2800d280009ab1779cbdcd52aa93c634dd7187` |
| `auditoria/a_cobertura_por_faixa_ano.csv` | Cobertura de perímetro por faixa de ano de criação | `101eb5e0d8e54a8ed17f857b30798135e2c7fc450ea4fcebfccfa57c23818cdb` |
| `auditoria/a_cobertura_por_faixa_capacidade.csv` | Cobertura de perímetro por faixa de capacidade de famílias | `14fb12b589f6543491d4e2037aeac15cb3f47e5ed22cec6c1d38f4845c93353f` |
| `auditoria/a_cobertura_por_fase.csv` | Cobertura de perímetro por fase do SIPRA | `25c4d2ba8768cae3887108f31d2b50a99b97ce9d6bcb1493cffcd21a286c57df` |
| `auditoria/a_cobertura_por_forma_obtencao.csv` | Cobertura de perímetro por forma de obtenção | `45bc168e55aba3b815ff83cc739ab8e261d759e57ba1542b2727232406f0b5f2` |
| `auditoria/a_cobertura_por_prefixo.csv` | Cobertura de perímetro por prefixo do código do projeto | `d1211988704d6c3c72fe23ec5435b3fab7011545ef355bcd23f92753cccffda7` |
| `auditoria/a_cobertura_por_uf.csv` | Cobertura de perímetro por UF | `e9d6d27e80b7f86e2f16aa369ac6e3902b84998b1b944926b81f15f723597b36` |
| `auditoria/b_passagem_malha.json` | Resumo da passagem dos endereços do CNEFE ao perímetro pela malha de setores de 2022 | `e8921762e51c8ea4da99ba0bda2920ff092c6b247a29366f5be586d65cf47c20` |
| `auditoria/b_por_assentamento_malha.csv` | Endereços e domicílios por projeto, com setores de origem e pureza, cada endereço contado uma vez por projeto | `4a197cbce642d488613858ef7511539b3066714155e3565e75acd3835a06dbb9` |
| `auditoria/b_por_setor_malha.parquet` | Domicílios por setor da malha de 2022, com os que caem dentro de algum perímetro | `a24128dff6afb64dcea6cf4fd325bbd38516cf917a13afd2a48fedd969025e82` |
| `auditoria/b_partes_malha/` | Domicílios por projeto e setor e por setor, um par de arquivos por UF |  |
| `auditoria/b2_sigilo_malha.json` | Sigilo e massa suprimida das variáveis do Censo 2022 usadas, nos setores da malha | `f12491a896ef90aa26d4ed1a8f23427a8aaae3b0d50b2f374f143a24539de421` |
| `auditoria/b2_massa_suprimida_malha.json` | Massa suprimida da água, do esgoto e do lixo nos setores da malha tocados pelos perímetros, com a média ponderada pelos domicílios dentro dos perímetros | `e93d8715492ee9aa03adad9580c9c63c262649f0a71e76f74a8ae5c1f640fa4c` |
| `auditoria/b3_codigo_setor.json` | Setores tocados cujo código no CNEFE não existe na malha de 2022 nem nos agregados do Censo, com a fração dos domicílios dentro dos perímetros | `d615cabff7265d392b21523f3b40409964752641ef69614beadd23308fd2016d` |
| `auditoria/c_energia.json` | Auditoria da BDGD: unidades consumidoras, pontos notáveis, ligação, distribuidoras e cobertura nos municípios com assentamento | `2522ad8597af2383fed6fd327ae9448e923111147b34f409472bd98aa2744872` |
| `auditoria/c_ligacao_por_distribuidora.csv` | Unidades consumidoras e taxa de localização por distribuidora, no total e na zona rural | `28b6456ba6533f89925ff925b3206640c8c3834d499b21999e6d3f6295db0ad6` |
| `auditoria/c2_distribuidoras.json` | Distribuidoras das versões da BDGD usadas, por data final da versão, e as que não publicam a tabela de baixa tensão | `8354de09018357ce097857bd71b8f9b2bec3a448c2a4984f95846e42542bad50` |
| `auditoria/d_acesso.json` | Auditoria da malha viária do SNV e do OpenStreetMap junto aos perímetros | `1d50d47c7f133e5a094144d06dfd07901a14d970a66ff0ead943cbe0ec38004c` |
| `auditoria/e_recorte.json` | Resumo do recorte territorial do artigo | `fdb863f08ea186248d57fdf88318e8afce06cc7c3396bb7a0bf10236122bfb03` |
| `auditoria/e_recorte_por_assentamento.csv` | Recorte por projeto com perímetro, 8.090 projetos, com cada setor de várias partes contado uma vez | `f161521db4d4a8abf327955e1968fb1556b1109ea0a8b3aeb779b97097f19bf1` |
| `amostra/divisao_amostra.csv` | Divisão do universo de 7.134 projetos entre a parte exploratória e a confirmatória, por componente conexa e Superintendência (seção 10 do protocolo 2.1) | `f9db1c80f8733cc2929df094e5fa043a2256f6541186040957871b433c2a6a87` |
| `medidas/medidas_projeto.parquet` | Energia e acesso por projeto, com intervalos, estados e a marca de lacuna do mapa viário | `9c793a39e1588aca959756ab54af48c20b8a2d197d5ccae1a4d75d2bcbae63f5` |
| `medidas/pecas_limpas.parquet` | Peças de cada projeto por setor, com os domicílios do CNEFE | `1805f69be5aa3c6fa461348cd34150284ce6bcd203a599be94eb187a6b737f45` |
| `medidas/tabela_projeto.parquet` | Tabela por projeto com água, energia e acesso, intervalos e estados | `80475fd5f169f6ffb60ba3bcdc34ae2f28b69351591935b78a9eb8e726af1c9f` |
| `medidas/tabela_projeto_k.parquet` | A mesma tabela com a água pela vacância limitada (k = 1,48) e as sensibilidades de k | `a7d5f74afaeec235b3664f94b7ef6691b252aaaaac121312b49539d18ecb1ebe` |
| `medidas/margem_energia.json` | Margem da energia (portão 3), com o Cadastro Único e o Censo Agropecuário 2017 na parte exploratória | `93bd9ffdc71aad13f9b2683d7cbb3a35f2ab2026d8459fd331c6aa062aad1045` |
| `medidas/calibracao_vacancia.json` | Calibração da vacância em setores dominados por projetos contra setores rurais sem projeto, com k95 e k50 | `77a174554e4d7de0f40ecf63a352fb5e98fc48a0f0a00122a0a2e57de2ede61a` |
| `medidas/calibracao_vacancia_m.csv` | Razão de vacância por município, 1.061 municípios | `d086aa98b1dcbbe8eb365b995af998f476c43e2d3068e9a1c9ca1197fbaeadd1` |
| `medidas/aplicacao_k.json` | Água por k, contagens de estado e largura dos intervalos, no total e por classe legal | `ac192e7310926161cc21cfb66191d73ed37b46616435d709735a23e70a43016c` |
| `medidas/confere_acesso.json` | Conferência independente da medida de acesso em 30 projetos sorteados | `e8f626740153b61c9e5592db8a6077945165dfa3edd67ab7f4c569bf2fe4750b` |
| `medidas/acesso_pae_paf.json` | Projetos agroextrativistas e florestais (PAE e PAF, pelo prefixo do nome) no universo, no Norte e entre os de acesso não atendido, com a marca de lacuna do mapa viário | `97dedc700e530a2df67bf6cd6db4fe2d34590c6d6b3c5894369c3209ce821133` |

## Artigo 3, cadeia dos resultados

Saídas da segunda parte da cadeia do Artigo 3 (protocolo 2.1, portões 3, 6 e 7 e seções 7 a 13): testes da parte confirmatória sobre a divisão registrada, dependência entre itens, custo de saber, sensibilidades e ablações, checagens da vacância limitada, conferência independente do código e estudo de simulação, em `artigo_03/resultados/`. Tudo é refeito, depois de `cadeia_medidas.sh` e com o mesmo `TMP_DIR`, por `bash scripts/analysis/artigo_03/cadeia_resultados.sh TMP_DIR`. Os testes do portão 6 leem o registro fixado na parte exploratória (`artigo_03/portao6/`), conferível pelo SHA-256 em `articles/artigo_03_tipologia_indice_modelagem/registros_hash.md`, sem novo ajuste. O registro foi ajustado com as medidas da manhã de 05/11/2026, antes da regra E2a da BDGD e da correção do índice da distância à via, registradas no protocolo no mesmo dia, e antes da contagem única dos endereços de 06/11/2026. Essas entradas ficam em `artigo_03/portao6/entradas_2026-11-05/`, e `bash scripts/analysis/artigo_03/portao6/confere_registro.sh CENSO_DOM1.parquet SAIDA.json` refaz o registro a partir delas e confere o SHA-256 registrado. Ajustado de novo sobre as medidas atuais, o portão 6 dá a mesma penalização de H2, o mesmo setor puro e o mesmo critério de H4, H3 igual até a última casa de ponto flutuante e outro modelo auxiliar e outras cargas da medida composta, o que é esperado, porque a parte confirmatória lê o registro congelado. Todo sorteio tem semente fixa no próprio script, e as linhas lidas da passagem por setor são ordenadas por projeto e setor, então o resultado não depende da ordem das linhas dos arquivos. Entre rodadas mudam só os campos `segundos`, que registram o tempo de cada etapa, e, em `dependencia/causal.json`, a última casa das estimativas da DoWhy, com diferença relativa abaixo de 10⁻¹⁰.

Dependências: Python 3 com `pandas`, `numpy`, `scipy`, `scikit-learn`, `patsy`, `pyarrow`, `geopandas`, `shapely` e `duckdb`, e a biblioteca DoWhy para a avaliação causal exploratória, num ambiente indicado pela variável `PY_DOWHY`. O teste de unidade do núcleo da simulação roda com `python3 -m pytest scripts/analysis/artigo_03/simulacao/test_nucleo.py`.

| Arquivo | Conteúdo | SHA-256 |
| --- | --- | --- |
| `portao6/registro_portao6.json` | Registro do portão 6, o que se fixou na parte exploratória antes de abrir a confirmatória (penalização de H2, nós dos splines de H2 e H3, setor puro, modelo auxiliar da água e cargas da medida composta), com o SHA-256 registrado em 05/11/2026 | `a6283d27c8e688a002fbb05b8231f092bec3c5983ba14707c7fbeb40695115ae` |
| `portao6/registro_portao6.md` | Texto do mesmo registro, com as regras de avaliação e os limites declarados. O script citado no texto está hoje em `scripts/analysis/artigo_03/portao6/portao6.py` | `732b27fdae1fdaddbeb791311956f9e6df1c22112e389309b5b84dcf08e6dbb5` |
| `portao6/entradas_2026-11-05/tabela_projeto.parquet` | Medidas por projeto da manhã de 05/11/2026, com a energia e o acesso anteriores à regra E2a e à correção do índice da distância, entrada do registro do portão 6 | `506dcc158c22ada77fef8342c38211817a79abc35ea0c723ceb36b42d4fdebf1` |
| `portao6/entradas_2026-11-05/divisao_amostra.csv` | Divisão exploratória e confirmatória anterior à contagem única de 06/11/2026, entrada do registro do portão 6 | `531a4e73073544bead6285324c8c49de250c3f1e425f43a2edccbfb23761e18d` |
| `portao6/entradas_2026-11-05/pecas_limpas.parquet` | Pedaços de projeto e setor anteriores à contagem única de 06/11/2026, entrada do registro do portão 6 | `714a1c82e28f5e5aa46553d15cccdc543b61d1df48663b15110fe1e7b6e29f75` |
| `resultados/portao3/simulacao_margem.json` | Simulação da margem do falso atendido de energia e acesso (portão 3), 7.134 projetos sintéticos e 200 réplicas | `34bae5e8dfe0cf9539701ccb8490e89913b8bca96fa16834418cec72c8d7baac` |
| `resultados/confirmatoria.json` | Testes da parte confirmatória (H2 exploratória declarada, H3 e H4), medida composta e modelo auxiliar da água, com bootstrap de 2.000 reamostras de componentes conexas | `6e2909f3ff36cde9a7ed17e0769b5505b76a81c9ba5c25b544dfe76486b59167` |
| `resultados/h3_poder.json` | Poder de H3 no tamanho da parte confirmatória, 1.000 réplicas | `0b9b1bab91c7bff505df6c8045dda9cb8bb33b411ddc1a74c17413ee870da101` |
| `resultados/descritivos/descritivos.json` | Estados por item, classe legal e Superintendência na regra adotada (k = 1,48) | `346392b356f960a0a94a9903ee3c04730728fe538b0b828b9d24a9ef763ff59a` |
| `resultados/descritivos/m0_por_grupo.csv` | Agregação M0 por classe legal e por Superintendência | `eed204981dd086d18ebdbf79b89d010eb2a12f26c7d6e26f886573ea01277690` |
| `resultados/descritivos/dominancia_superintendencia.csv` | Dominância entre Superintendências pelos intervalos, sem ordenar projetos | `d9370f7e02ad2c855fae6219bb35c61c7084c1962cf234613ab805b343d386a7` |
| `resultados/dependencia/independencia.json` | H4, correlações parciais entre as carências nos projetos de setor puro, condicionais à distância à cidade e à Superintendência | `46ffd8e45fc4051cf5e026841e91405e97a5e7ed0dbe70a5fadda3d61d516bc2` |
| `resultados/dependencia/projetos_puros.parquet` | Projetos de setor puro com as três carências e as covariáveis, entrada da avaliação causal | `faa5771aa36c5a14735e73647d5493df710ef98f6ecf2cead111f5abbc45115d` |
| `resultados/dependencia/causal.json` | Avaliação causal exploratória, não registrada, das associações entre as carências (DoWhy, critério backdoor e quatro refutações) | `722c59dd0f26350fde9f44f5e8912c9afcda18f4010a52d47d51335b9e2a89d4` |
| `resultados/secao9/curvas_custo.json` | Seção 9 na regra registrada da água: ganho de informação e valor da informação amostral por teto de formulários | `59bf34aede52ee2f5689c0718f91e811811902ee56fd757788653a2f531adde8` |
| `resultados/secao9/curvas_por_grupo.csv` | As mesmas curvas por classe legal e Superintendência | `33e810b326d78cc748886404ad225bb4fc258531467a663a7ee26ad76eb5eb38` |
| `resultados/secao9/alocacao_por_projeto.parquet` | Formulários por projeto em cada teto, que reproduzem os totais nacionais das curvas, para agregação e nunca como lista de prioridade | `a7394dc503e69a907ec8cfdf47cc8caa0e91503989f37ba43b019a369d39192f` |
| `resultados/secao9_k148/curvas_custo.json` | Seção 9 sob a vacância limitada adotada (k = 1,48) | `36d95564c9174faa74e41d7342526d7b3119f75df9983e595e015a82bcb5c54b` |
| `resultados/secao9_k148/curvas_por_grupo.csv` | As mesmas curvas por classe legal e Superintendência, com k = 1,48 | `5bbd19ef801f70a39f4ccfe8f94ad185dab7d1539c93bcb32993e8d038cc447e` |
| `resultados/secao9_k148/alocacao_por_projeto.parquet` | Formulários por projeto em cada teto, com k = 1,48 | `0c33ed318cccd90907136dcc9644d32ab663dd5980fa0a0b19bea9bc0f358643` |
| `resultados/secao9_k148/sem_priori.json` | Tamanho de amostra de campo sem priori, pelo teste hipergeométrico exato, nos projetos com a água não determinada | `786895aae9baade2e9109f540c42a83769513a242bf1f9d2b2abb5b238973916` |
| `resultados/sensibilidades/sensibilidades.json` | Fração das combinações de sensibilidade em que cada conclusão se mantém, pelo mapa da seção 12 do protocolo 2.1 | `bcc038d898dce378635a146a94ae1da4aa49834d6dcf10e512d1c983f220b980` |
| `resultados/sensibilidades/c1_agua.csv` | Combinações da conclusão sobre a água antes e depois do prazo | `790d6bf9872a9025b907cecb4d55c91174077e98a6ac81e04fe8c3d6ff5f5d11` |
| `resultados/sensibilidades/c2_energia.csv` | Combinações do resultado contrário na energia | `97bbf0cdf5e851b5fa0b00cba9f6bd7a0c78016a712194be68c20c12c1deefad` |
| `resultados/sensibilidades/c2_acesso.csv` | Combinações do resultado contrário no acesso | `3db75c83a5d5480cb20a00ed2bc72b7ac623eedc79c5942fa8fdb99a829ee62c` |
| `resultados/sensibilidades/c3_h3.csv` | Combinações de H3 | `e85cf9edd16fd3c9e7d5ae6ac0a84454c2465d3f4ce2a6a63ddef377a1df8f24` |
| `resultados/sensibilidades/triagem_distribuidoras.csv` | Triagem das distribuidoras pela versão da BDGD | `77b807f8baa2835400fa6aa68670dd12c9bfdda7e49124e4d41f002899b5df1d` |
| `resultados/sensibilidades/acesso_cortes.json` | Acesso com os cortes de 2 e 10 km, com a conferência dos cortes de 4, 5 e 6 km contra a medida principal | `3e59dbba96c15cbcd8df54576be778d89375cef450348d0cbf9b39853a9657c1` |
| `resultados/sensibilidades/acesso_cortes.csv` | Estados do acesso por corte e classe legal | `615575bdec5099fd6d720ad43b41a3f8bcf8ab4fb04bc26652e191c27a9cc7cc` |
| `resultados/estreitamento/viabilidade_cadunico.json` | Viabilidade do Cadastro Único municipal como referência da água e da energia nos projetos de setor puro | `d81498df3d5cd8b66ea8d94293f97bfa9488e62e911d51f290fe77964a69f7da` |
| `resultados/estreitamento/validacao_mistura.json` | Validação da vacância limitada com dado real: 732 projetos de setor puro misturados a setores rurais sem projeto, 14.640 misturas | `e31400f4a1fd1df4a054ad31b2b826be22bb7c995992409e6af4f01384b43da6` |
| `resultados/estreitamento/cobertura_k.json` | Cobertura dos limites da água por k, com a vacância verdadeira sorteada da distribuição calibrada e erro nos domicílios | `039c2b6606e6ef28737c4cd64516ca6fab7ec5b44c936e168950b7c57d373a1b` |
| `resultados/ablacoes/ablacoes_reais.json` | Ablações da seção 12 nos dados reais, com bootstrap por componentes conexas | `2f8529269c0ee306bc4629c66e66f8deed5c59afacec813f917739510d32b9af` |
| `resultados/ablacoes/ablacoes_simulacao.json` | Ablações da seção 12 na simulação, 30 réplicas com k = 1,48 e erro de 10% nos domicílios | `f8ecd933aa9d6482e78c0b0413bcc0094d1215619c99ace75eeb78e325a525dc` |
| `resultados/portao7/conferencia_portao7.json` | Conferência do código (portão 7): limites contra força bruta, cobertura sob erro na pureza, medidas da seção 9 contra cálculo independente e poder de H4 com 200 réplicas | `521d176df582c9feb1565c2a484bb3ad1e7420200034aa0c481390e31180af61` |
| `resultados/portao7/h4_1000.json` | Poder de H4 no tamanho da parte exploratória, 1.000 réplicas, com intervalos de Bonferroni | `c0ab8e42ac64e70193789b32373da9fa063a8c933dcfbdc85b6a770114f624ef` |
| `resultados/simulacao/viabilidade.json` | Teste de viabilidade da seção 13 na estrutura real com carência sintética | `8d086aec2f4fd471224d2efd31540cc373d3ad1fb6ba6c7b715e4a8f5784c5b1` |
| `resultados/simulacao/viabilidade_2026-11-03.json` | O mesmo teste como rodado em 03/11/2026, antes do protocolo 2.1, cujos números o protocolo e o artigo citam (814 projetos de setor puro, poder de 0,85 com carga 0,4 em 20 réplicas). Guardado como registro: a versão do script daquele dia lia os pedaços de projeto e setor na ordem dos arquivos, o que fazia os sorteios dependerem dessa ordem, fixada em 19/11/2026, e o setor puro ainda não tinha a definição pela pureza mínima congelada no portão 6. A cadeia atual refaz o teste com a ordem fixa e o universo de 7.134 e dá 813 projetos e poder de 0,65 (13 em 20), valor que o intervalo de Wilson de 95% do teste de 03/11, de 0,64 a 0,95, contém. A taxa de 3,5% sob a hipótese nula em 200 réplicas, citada no protocolo, não está nesta saída | `436d3e3cc64f4cf7210dd4ac3be5b6ade8731061537c6e05d19df967bb3c4ab5` |
| `resultados/figuras/agregados_figuras.json` | Agregados que as figuras do Artigo 3 calculam e o texto cita: estados da energia em cada margem de referência e, por região, a medida pública contra os levantamentos por lote publicados (energia a 0, 100 e 500 m, intervalo da água com a vacância limitada e os valores publicados). Gerado por `scripts/analysis/artigo_03/figuras/figuras_a3.py`, que grava as figuras em `TMP_DIR/figuras` | `1b424e807960fea0a8c374e5869b950ada1b84b8af3550b7ffe981e7d03d0d98` |
| `resultados/simulacao/simulacao.json` | Estudo de simulação da seção 13, 10 réplicas com carência concentrada e espalhada | `6b89a49dbb140cd3d9a80683217cc5e0f64d979ab10c2dceb7d6d848328c974c` |
