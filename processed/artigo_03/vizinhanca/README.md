# Vizinhança por projeto e setor censitário

Lista dos setores censitários vizinhos de cada projeto, para o entorno do Artigo 2, gerada pelas regras de vizinhança do recorte territorial do Artigo 3. A tabela não escolhe o entorno: ela traz, para cada projeto, todos os setores candidatos de cada tipo de vizinhança, com as colunas que permitem aplicar a regra mínima do protocolo do Artigo 2 ou qualquer das suas sensibilidades.

O script é `scripts/analysis/artigo_03/vizinhanca/vizinhanca_por_projeto_setor.py`, rodado da raiz do repositório, sem argumentos.

## Arquivos

| Arquivo | Conteúdo | SHA-256 |
| --- | --- | --- |
| `vizinhanca_por_projeto_setor.parquet` | 158.214 linhas, uma por projeto, setor e tipo de vizinhança, para os 7.134 projetos do universo do Artigo 3 | `fd4e36a954e74d9034331a3edb7a9425275417c5cfc46b53ce172c335cfe184b` |
| `vizinhanca_resumo.json` | Contagem de linhas e de projetos por tipo de vizinhança |  |
| `insumos/domicilios_por_setor.parquet` | Endereços de domicílio do CNEFE 2022 por setor da malha de 2022, 463.200 setores: `setor`, `dom` (domicílios do setor) e `dom_dentro` (domicílios do setor dentro de algum perímetro) | `c872bfc635811eecacbcaa97c0a65623233650486ceb1a7151d78c7045f63ef9` |
| `insumos/domicilios_projeto_setor.parquet` | Endereços de domicílio do CNEFE 2022 por projeto e setor, 22.885 pares de 8.035 projetos: `cd_sipra`, `setor` e `dom` | `1cf60a3b8ffeca28fc317641b38bcc3da6ac0452888cd5b3618ab19cf163973d` |

Os dois insumos são cópia congelada da passagem dos endereços do CNEFE pelos perímetros e pela malha de setores feita na análise principal do Artigo 3, com cada endereço contado uma vez por projeto. Os demais insumos vêm da versão `v0.1-dados` (malha de setores de 2022 e perímetros do INCRA de 06/10/2026) e de `artigo_03/insumos/estados_por_projeto.json` (universo e data de criação).

## Como os setores são filtrados

A geometria é calculada em SIRGAS 2000, projeção policônica do Brasil (EPSG 5880), em metros. Perímetros com o mesmo código do SIPRA são unidos num só. A malha de 2022 guarda 914 setores de várias partes em mais de uma linha de geometria, com os mesmos atributos, e cada setor entra uma vez por projeto e tipo.

1. **Universo.** Os 7.134 projetos do Artigo 3, com perímetro público e ao menos 10 domicílios. AL0214000 e MA0511000 foram criados depois de 31/07/2022, data de referência do Censo, e são os dois que separam este universo dos 7.132 do Artigo 2. Para usar o universo do Artigo 2, basta tirar as linhas com `data_criacao` posterior a 2022-07-31.
2. **`mesmo_setor`.** Todo setor com ao menos um endereço de domicílio do projeto dentro do perímetro. A razão `dom_projeto_no_setor / dom_setor` é a pureza do setor para o projeto.
3. **`fronteira`.** Uma faixa de 100 m de cada lado da linha do perímetro, com a linha simplificada a 20 m. Entra todo setor que toca a faixa, tem ao menos um domicílio e tem no máximo 5% dos domicílios dentro de algum perímetro. Nenhum filtro de situação ou de tipo é aplicado aqui, para que cada regra se aplique sobre a lista.
4. **`anel_2km`, `anel_5km` e `anel_10km`.** Uma faixa de 2, 5 ou 10 km em volta do perímetro, com o perímetro simplificado a 50 m. Entra o setor que toca a faixa e cumpre quatro condições: tipo comum (`tipo_setor` 0), situação rural (5 a 8), ao menos um domicílio e nenhum domicílio dentro de algum perímetro. Os anéis são cumulativos, e um setor do anel de 2 km aparece também nos de 5 e 10 km.

| Regra | Filtro sobre a tabela | Linhas |
| --- | --- | --- |
| Fronteira, regra mínima do protocolo do Artigo 2 | `tipo_vizinhanca == "fronteira"`, `dom_em_perimetro == 0`, `tipo_setor == "0"` e `forma_ocupacao` em `aglomerado_rural` ou `rural_disperso` | 5.493 |
| Fronteira sem domicílio em perímetro, qualquer situação e tipo | `tipo_vizinhanca == "fronteira"` e `dom_em_perimetro == 0` | 7.010 |
| Fronteira com até 5% em perímetro | `tipo_vizinhanca == "fronteira"` | 9.258 |
| Anel de 5 km | `tipo_vizinhanca == "anel_5km"` | 33.167 |
| Entorno separado por forma de ocupação | o filtro do tipo escolhido e `forma_ocupacao` | |

## Colunas

| Coluna | Conteúdo |
| --- | --- |
| `cd_sipra` | Código do projeto no SIPRA |
| `data_criacao` | Data de criação do projeto, aaaa-mm-dd |
| `setor` | Código do setor censitário na malha de 2022 (`CD_SETOR`, 15 dígitos), a chave para os agregados por setor do Censo 2022 |
| `tipo_vizinhanca` | `mesmo_setor`, `fronteira`, `anel_2km`, `anel_5km` ou `anel_10km` |
| `situacao_setor` | Situação do setor na malha de 2022 (`CD_SIT`, de 1 a 9). O setor 430000200000000 não tem situação na malha e aparece só em `fronteira` |
| `tipo_setor` | Tipo do setor na malha de 2022 (`CD_TIPO`), em que 0 é o setor comum |
| `forma_ocupacao` | Lida da situação: `urbana_alta_densidade` (1), `urbana_baixa_densidade` (2), `nucleo_urbano` (3), `aglomerado_rural` (5 a 7), `rural_disperso` (8) e `massa_dagua` (9) |
| `dom_setor` | Endereços de domicílio do CNEFE 2022 no setor |
| `dom_em_perimetro` | Desses, os que caem dentro de algum perímetro da camada do INCRA |
| `dom_projeto_no_setor` | Endereços de domicílio do projeto no setor. Preenchido só em `mesmo_setor` |

## Contagens por tipo

| Tipo | Linhas | Projetos com ao menos um setor |
| --- | --- | --- |
| `mesmo_setor` | 20.160 | 7.134 |
| `fronteira` | 9.258 | 4.360 |
| `anel_2km` | 13.960 | 5.087 |
| `anel_5km` | 33.167 | 6.195 |
| `anel_10km` | 81.669 | 6.808 |

## Limitações

- Os domicílios são endereços do CNEFE 2022, não os domicílios recenseados. Somados em `mesmo_setor`, eles reproduzem a passagem dos endereços pela malha de setores, que difere em 19 domicílios, em 9 projetos, da contagem por projeto usada nas medidas do Artigo 3, feita pelo código de setor do próprio CNEFE.
- A faixa de fronteira e os anéis partem do perímetro público do INCRA. Projeto com perímetro deslocado ou incompleto herda o erro na vizinhança.
