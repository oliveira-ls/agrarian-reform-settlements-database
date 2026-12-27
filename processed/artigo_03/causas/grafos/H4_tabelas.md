| Variável | Papel na cadeia | Observabilidade, no cenário mais exigente |
| --- | --- | --- |
| `norma_consolidacao` | gatilho | a levantar |
| `infra_nao_atendida` | tratamento, primeira ordem | a levantar |
| `afastamento` | segunda ordem | latente, medida por outra variável |
| `registro_fora_prazo` | resultado | a levantar |
| `regiao` | confusão | a levantar |
| `ano_criacao` | confusão | a levantar |
| `tamanho` | confusão | a levantar |
| `superintendencia` | confusão | a levantar |

| Seta | Origem |
| --- | --- |
| `norma_consolidacao` para `afastamento` | Norma: a Superintendência Regional, por decisão fundamentada aprovada pela Diretoria de Desenvolvimento, poderá afastar a consolidação (IN Incra 106/2021, art. 7º, § 5º) |
| `infra_nao_atendida` para `afastamento` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `afastamento` para `registro_fora_prazo` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `regiao` para `registro_fora_prazo` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ano_criacao` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `ano_criacao` para `registro_fora_prazo` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `tamanho` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `superintendencia` para `registro_fora_prazo` | Proposta de trabalho, a fundamentar em literatura e a validar |
| `superintendencia` para `infra_nao_atendida` | Proposta de trabalho, a fundamentar em literatura e a validar |

| Cenário de observação | Identificável | Porta dos fundos, conjuntos mínimos de ajuste | Porta da frente, pelos mediadores | Variável instrumental |
| --- | --- | --- | --- | --- |
| todas as variáveis observadas | sim | {`ano_criacao`, `regiao`, `superintendencia`} | não | `tamanho` |
