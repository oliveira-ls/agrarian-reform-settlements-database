| Variável | Papel na cadeia | Observabilidade, no cenário mais exigente |
| --- | --- | --- |
| `divergencia_area` | tratamento, primeira ordem | a levantar |
| `certificacao` | primeira ordem | difícil de observar, julgamento a conferir |
| `titulacao` | segunda ordem | difícil de observar, julgamento a conferir |
| `registro_fora_prazo` | resultado | a levantar |
| `regiao` | confusão | a levantar |
| `tamanho` | confusão | a levantar |
| `ano_criacao` | confusão | a levantar |

| Seta | Origem |
| --- | --- |
| `divergencia_area` para `certificacao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `certificacao` para `titulacao` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `titulacao` para `registro_fora_prazo` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `divergencia_area` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `registro_fora_prazo` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `tamanho` para `divergencia_area` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `tamanho` para `registro_fora_prazo` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ano_criacao` para `divergencia_area` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ano_criacao` para `registro_fora_prazo` | Proposta de trabalho, a fundamentar em literatura e a validar |

| Cenário de observação | Identificável | Porta dos fundos, conjuntos mínimos de ajuste | Porta da frente, pelos mediadores | Variável instrumental |
| --- | --- | --- | --- | --- |
| todas as variáveis observadas | sim | {`ano_criacao`, `regiao`, `tamanho`} | `certificacao`, `titulacao` | não |
| sem certificacao | sim | {`ano_criacao`, `regiao`, `tamanho`} | `titulacao` | não |
| sem titulacao | sim | {`ano_criacao`, `regiao`, `tamanho`} | `certificacao` | não |
| sem certificacao, titulacao | sim | {`ano_criacao`, `regiao`, `tamanho`} | não | não |
