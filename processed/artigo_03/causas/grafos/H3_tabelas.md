| Variável | Papel na cadeia | Observabilidade, no cenário mais exigente |
| --- | --- | --- |
| `credito_instalacao` | tratamento, primeira ordem | difícil de observar, julgamento a conferir |
| `ocupacao` | segunda ordem | a levantar |
| `infra_nao_atendida` | resultado | a levantar |
| `regiao` | confusão | a levantar |
| `distancia_cidade` | confusão | a levantar |
| `tamanho` | confusão | a levantar |
| `ano_criacao` | confusão | a levantar |

| Seta | Origem |
| --- | --- |
| `credito_instalacao` para `ocupacao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ocupacao` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `credito_instalacao` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `credito_instalacao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ano_criacao` para `credito_instalacao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ano_criacao` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `tamanho` para `credito_instalacao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `tamanho` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `distancia_cidade` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |

| Cenário de observação | Identificável | Porta dos fundos, conjuntos mínimos de ajuste | Porta da frente, pelos mediadores | Variável instrumental |
| --- | --- | --- | --- | --- |
| todas as variáveis observadas | sim | {`ano_criacao`, `regiao`, `tamanho`} | não | não |
| sem credito_instalacao | sim | {`ano_criacao`, `regiao`, `tamanho`} | não | não |
