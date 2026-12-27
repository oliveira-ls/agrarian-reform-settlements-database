# OpenStreetMap, extratos da Geofabrik

Mantido no formato original PBF, que ocupa cerca de 2,4 vezes menos que a conversão para Parquet. A leitura é feita pela função ST_ReadOSM da extensão espacial do DuckDB, que devolve os elementos brutos: tipo do elemento (node, way, relation), identificador, etiquetas, referências e coordenadas.

| Arquivo | Elementos |
| --- | --- |
| `brazil-latest.osm.pbf` | 361.861.102 |

| Coluna (ST_ReadOSM) | Tipo |
| --- | --- |
| `kind` | ENUM('node', 'way', 'relation', 'changeset') |
| `id` | BIGINT |
| `tags` | MAP(VARCHAR, VARCHAR) |
| `refs` | BIGINT[] |
| `lat` | DOUBLE |
| `lon` | DOUBLE |
| `ref_roles` | VARCHAR[] |
| `ref_types` | ENUM('node', 'way', 'relation')[] |
