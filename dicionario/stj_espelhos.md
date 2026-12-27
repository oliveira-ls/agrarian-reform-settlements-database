# Espelhos de acórdãos do Superior Tribunal de Justiça (STJ)

Espelhos dos acórdãos da Primeira Turma, da Segunda Turma e da Primeira Seção do STJ, órgãos que julgam a matéria de direito público, inclusive desapropriação para reforma agrária e causas do INCRA, publicados no portal de dados abertos do tribunal (dadosabertos.web.stj.jus.br) sob a licença CC BY. Cada pacote traz uma base histórica em ZIP e um arquivo JSON por mês. A conversão gera um Parquet por pacote, um acórdão por linha, com o registro original inteiro na coluna `registro` e cinco colunas de conveniência copiadas dele. O espelho não tem campo de partes, e o único campo de nome é o do ministro relator, em ato oficial.

| Arquivo | Linhas |
| --- | --- |
| `espelhos-de-acordaos-primeira-secao.parquet` | 26.272 |
| `espelhos-de-acordaos-primeira-turma.parquet` | 116.010 |
| `espelhos-de-acordaos-segunda-turma.parquet` | 156.150 |

### `stj_espelhos/espelhos-de-acordaos-primeira-secao.parquet`

26.272 linhas. 7 colunas.

Esquema comum aos 3 arquivos.

| Coluna | Tipo | Descrição | Exemplo |
| --- | --- | --- | --- |
| `arquivo_origem` | string | Arquivo de origem do registro no pacote do portal, no formato `<zip>:<json>` para os registros da base histórica | omitido |
| `id` | string | Cópia do campo `id` do registro. ID. Código identificador do acórdão na base de Jurisprudência | omitido |
| `numeroRegistro` | string | Cópia do campo `numeroRegistro` do registro. Número de Registro no STJ. Número de registro do processo autuado no STJ. | omitido |
| `siglaClasse` | string | Cópia do campo `siglaClasse` do registro. Classe do processo - Sigla. Sigla da classe processual padronizada conforme autuação no STJ. | omitido |
| `nomeOrgaoJulgador` | string | Cópia do campo `nomeOrgaoJulgador` do registro. Órgão Julgador. Órgão colegiado responsável pelo julgamento do processo. | omitido |
| `dataDecisao` | string | Cópia do campo `dataDecisao` do registro. Data do julgamento. Data da sessão de julgamento em que o processo foi decidido. | omitido |
| `registro` | string | Registro completo do acórdão, o objeto JSON original serializado com as chaves em ordem alfabética | omitido |


## Campos do registro

Descrições do dicionário oficial `dicionario-espelhodoacordao.csv`, que acompanha cada pacote.

| Campo | Descrição |
| --- | --- |
| `acordaosSimilares` | Acórdãos Similares. Lista de acórdãos julgados pelo mesmo Ministro Relator, no mesmo órgão julgador e que possuem similaridade de teses apresentadas na ementa. Há links para a consulta processual e para o inteiro teor de tais acórdãos. |
| `classePadronizada` | sem descrição no dicionário oficial |
| `dataDecisao` | Data do julgamento. Data da sessão de julgamento em que o processo foi decidido. |
| `dataPublicacao` | Data de publicação/Fonte. Data em que a decisão foi publicada e a fonte de sua publicação. |
| `decisao` | Acórdão. Resultado final do julgamento, com informações sobre a votação (unânime ou por maioria), bem como ausências de Ministros , sustentações orais e tese firmada em demanda repetitiva quando for o caso. |
| `descricaoClasse` | Classe do processo - Por extenso. Nome por extenso da classe processual padronizada conforme autuação no STJ. |
| `ementa` | Ementa. Resumo do conteúdo da decisão, elaborado pelo Ministro Relator ou, quando vencido, pelo Ministro Relator do Acórdão. |
| `id` | ID. Código identificador do acórdão na base de Jurisprudência |
| `informacoesComplementares` | Informações Complementares à Ementa. Informações extraídas do inteiro teor sobre teses decididas no acórdão e que não constam da ementa. |
| `jurisprudenciaCitada` | Jurisprudência citada. Lista, organizada por temas, de decisões, Informativos e repositórios jurisprudenciais citados no acórdão como fundamentação adotada pelos Ministros em seus votos.  Há links que possibilitam acesso direto a tais decisões. |
| `ministroRelator` | Ministro Relator. Ministro responsável pela relatoria do processo ou, quando vencido, do Ministro responsável pela relatoria do acórdão. |
| `nomeOrgaoJulgador` | Órgão Julgador. Órgão colegiado responsável pelo julgamento do processo. |
| `notas` | Notas. Índice de assuntos relevantes e de alterações de acórdãos que podem ser aplicados à consulta jurisprudencial. |
| `numeroDocumento` | sem descrição no dicionário oficial |
| `numeroProcesso` | Número do Processo no STJ. Número do processo autuado no STJ |
| `numeroRegistro` | Número de Registro no STJ. Número de registro do processo autuado no STJ. |
| `referenciasLegislativas` | Referência Legislativa. Lista de atos normativos que espelham as teses apreciadas e os fundamentos do acórdão. |
| `siglaClasse` | Classe do processo - Sigla. Sigla da classe processual padronizada conforme autuação no STJ. |
| `tema` | Tema. Número do Tema Repetitivo, conforme estabelecido pelo Núcleo de Gestão de Precedentes. |
| `termosAuxiliares` | Termos Auxiliares à Pesquisa. Termos alternativos, baseados nas relações de sinonímia definidas no Tesauro Jurídico do STJ, que auxiliam no resgate das informações contidas no inteiro teor do acórdão. |
| `teseJuridica` | Tese Jurídica. Tese firmada em sede de Precedentes Qualificados. |
| `tipoDeDecisao` | Tipo de decisão. Decisão judicial proferida por magistrado singular (decisão monocrática) ou por colegiado de julgadores (acórdão). |
