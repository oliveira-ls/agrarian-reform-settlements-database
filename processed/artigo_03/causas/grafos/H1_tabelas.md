| Variável | Papel na cadeia | Observabilidade, no cenário mais exigente |
| --- | --- | --- |
| `forma_obtencao` | gatilho | a levantar |
| `tempo_entrada` | tratamento, primeira ordem | a levantar |
| `ocupacao` | segunda ordem | difícil de observar, julgamento a conferir |
| `infra_nao_atendida` | resultado | a levantar |
| `lacuna_mapa` | medida | a levantar |
| `regiao` | confusão | a levantar |
| `distancia_cidade` | confusão | a levantar |
| `tamanho` | confusão | a levantar |
| `ano_criacao` | confusão | a levantar |

| Seta | Origem |
| --- | --- |
| `forma_obtencao` para `tempo_entrada` | Norma: a desapropriação para reforma agrária segue procedimento judicial de rito sumário com contraditório especial (Lei Complementar 76/1993, art. 1º), o que as outras formas de obtenção não exigem |
| `tempo_entrada` para `ocupacao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ocupacao` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `tempo_entrada` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `lacuna_mapa` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `forma_obtencao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `tempo_entrada` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `lacuna_mapa` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ano_criacao` para `forma_obtencao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ano_criacao` para `tempo_entrada` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ano_criacao` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `distancia_cidade` para `ocupacao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `distancia_cidade` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `tamanho` para `tempo_entrada` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `tamanho` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |

| Cenário de observação | Identificável | Porta dos fundos, conjuntos mínimos de ajuste | Porta da frente, pelos mediadores | Variável instrumental |
| --- | --- | --- | --- | --- |
| todas as variáveis observadas | sim | {`ano_criacao`, `regiao`, `tamanho`} | não | não |
| sem ocupacao | sim | {`ano_criacao`, `regiao`, `tamanho`} | não | não |
