# Portão 6 do Artigo 3: registro do que se fixou na parte exploratória

Registro de 05/11/2026, antes de abrir a parte confirmatória para H2, H3, H4 e o modelo auxiliar. O script é `codigo/portao6/portao6.py`, que lê só os 2.085 projetos da parte exploratória (conferido por asserção no código), e os valores completos estão em `registro_portao6.json` (sha256 iniciado por a6283d27c8e688a0). A tabela descritiva por classe legal da camada de identificação foi calculada em todos os projetos antes deste registro, como consta em `resultados/runs.jsonl`, e nenhum valor fixado aqui foi escolhido a partir dela.

## Regras de avaliação fixadas

Os modelos de H2 e H3 são ajustados na parte exploratória e avaliados, sem novo ajuste, na parte confirmatória, pela perda logarítmica média, com intervalo de bootstrap por componente conexa (2.000 reamostras, semente 20261113). Os nós dos splines são os da parte exploratória, e valores fora da faixa são truncados nos extremos.

## O que ficou fixado

| Elemento | Valor fixado na parte exploratória |
| --- | --- |
| H2, projetos | 1.959 vencidos (fase 10 fora), 138 na fase 07 |
| H2, spline da idade | Spline cúbica natural com nós em 15,1, 20,9, 26,5, 29,3 e 45,6 anos |
| H2, penalização do intercepto por Superintendência | 0,316, escolhida por validação cruzada em 5 dobras por componente, entre 13 valores de 0,001 a 1.000 (perda de 0,1422 no valor escolhido, contra 0,1516 no menor valor) |
| H3, desfecho e projetos | Água não determinada em 1.087 dos 2.085 projetos |
| H3, spline da pureza mínima | Nós em 0, 0,256, 0,581, 0,862 e 1. Os nós internos são os quartis da pureza positiva, porque cerca de 40% dos projetos têm pureza mínima zero |
| H3, termo de regularização | L2 desprezível (C = 10⁶), porque a pureza mínima zero determina o estado e o ajuste sem nenhum termo divergiria |
| Setor puro | Ao menos 90% dos domicílios em setores com pureza mínima de 0,9 ou mais: 253 projetos na parte exploratória |
| Modelo auxiliar da água | Mínimos quadrados ponderados da carência central de água sobre energia, acesso e Superintendência nos 253 projetos de setor puro. Coeficientes: intercepto 0,390, energia 0,315, acesso −0,024. Desvio-padrão residual ponderado de 0,206. Pesos pelo inverso da probabilidade de ser de setor puro, de uma logística com ano de criação, logaritmo dos domicílios, distância à cidade e Superintendência |
| Alcance do modelo auxiliar | Probabilidade de ser de setor puro entre 0,013 e 0,936 |
| Medida composta | Cargas do primeiro componente das três carências padronizadas: água 0,377, energia 0,671, acesso 0,638, com 42,0% da variância. Só é publicada se H4 se sustentar |
| H4 | Critério com Bonferroni (intervalos de 98,33%), aprovado em 04/11/2026 |

## Limites declarados neste registro

- O modelo auxiliar tem um coeficiente por Superintendência com 253 projetos, e algumas Superintendências têm poucos projetos de setor puro. O critério de uso da seção 8 (Brier ao menos 10% menor que o da priori uniforme e inclinação de calibração entre 0,8 e 1,2 na parte confirmatória) decide se ele é usado.
- O menor peso de propensão corresponde a probabilidade de 0,013, o que dá peso perto de 76 a um projeto. Não houve corte de pesos, e o efeito é relatado.
- Em H3, a pureza mínima zero responde pela maior parte dos não determinados, e o teste mede o que a classe legal acrescenta além disso.
