> **Registro de estudo, não é um projeto de análise.**
> Os dados são **fictícios**: a base de 150 pedidos foi gerada aleatoriamente com auxílio de IA, assim como as questões de prática. Nenhuma conclusão de negócio pode ser tirada dela.

O que foi praticado

- Como escrever fórmulas (começam com `=`) e a ordem das operações
- Funções de resumo: `SOMA`, `MÉDIA`, `MÍNIMO`, `MÁXIMO`, `CONT.VALORES`, `CONT.NÚM`
- Arredondamento: `ARRED` e `INT`
- Referência relativa, absoluta e mista ao copiar fórmulas
- Funções lógicas: `SE`, `E`, `OU`, `SE` aninhado, `SES` e `SEERRO`

## O que foi feito na aba Dados

Nesta cópia, o Status ficou na coluna G e a Quantidade na I, e as fórmulas seguem essa ordem.

| Coluna criada | O que calcula |
|---|---|
| **Valor Total** | Quantidade x Preço Unitário |
| **Atacado/Varejo** | `SE`: "Atacado" se a Quantidade for maior que 3, senão "Varejo" |
| **Prioridade** | `SE` com `E`: "Prioridade" se o Status for Pendente e a Quantidade for maior que 2, senão "Normal" |
| **Faixa de Valor (SE aninhado)** | Baixo, Médio ou Alto, de acordo com o Valor Total |
| **Faixa (SES)** | A mesma regra, usando `SES`. Confirmei que as duas colunas dão o mesmo resultado nas 150 linhas |
| **Cancelado?** | "Sim" se o Status for Cancelado, senão "Não" |
| **Valor Final** | 10% de desconto sobre o Valor Total quando a Quantidade for 4 ou mais, arredondado para 2 casas com `ARRED` |
| **Estatísticas** | Máximo, Mínimo, Média e Soma da Quantidade, e contagem de Status com `CONT.VALORES` |

Resultados de conferência: Máximo R$ 4.495,00, Mínimo R$ 19,90, Média R$ 540,65, soma das quantidades 413 e 150 pedidos.

## Questões respondidas (25)

**A. Revisão do Dia 1**

| Nº | Pergunta | Resposta |
|---|---|---|
| 1 | Intervalo da coluna H inteira e nº de células | H1:H151, 151 células |
| 2 | Tipo de dado de "PED-0001" | Texto, por ter letras |
| 3 | Célula mostra R$ 149,90 e a barra de fórmulas 149,9 | Conteúdo = 149,9; exibição = formato de moeda |
| 4 | A1:A5 e A1:E1 são o mesmo intervalo? | Não: mesmo tamanho, mas células diferentes (coluna vs. linha) |
| 5 | Tipo vs. formato | Tipo é a natureza do dado; formato é como ele aparece |

**B. Fórmulas básicas**

| Nº | Pergunta | Resposta |
|---|---|---|
| 6 | Digitar 10+5 sem `=` | Vira texto |
| 7 | `=2+3*4`, `=(2+3)*4`, `=2^3+1` | 14, 20 e 9 |
| 8 | `ARRED(7,456;1)`, `INT(7,9)`, `INT(-7,9)` | 7,5 / 7 / -8 |
| 9 | `CONT.VALORES` e `CONT.NÚM` na coluna de texto | 150 e 0 |
| 10 | `=B2*C2` copiado para a linha 3 | Vira `=B3*C3`; para travar, `$C$2` (ou `C$2`). Na minha base daria erro, porque B é texto |

**C. Funções lógicas**

| Nº | Pergunta | Resposta |
|---|---|---|
| 11 | Quantidade > 3 = Atacado | `=SE(I2>3;"Atacado";"Varejo")` |
| 12 | Pendente e Quantidade > 2 | `=SE(E(G2="Pendente";I2>2);"Prioridade";"Normal")` |
| 13 | `E(VERDADEIRO;FALSO)` e `OU(VERDADEIRO;FALSO)` | FALSO e VERDADEIRO |
| 14 | SE aninhado para as faixas | `=SE(J2<200;"Baixo";SE(J2<=600;"Médio";"Alto"))` |
| 15 | Mesma regra com `SES` | O último teste é `VERDADEIRO`, que pega o restante |
| 16 | `SEERRO(10/0;"Erro")` e `SE` com célula vazia | "Erro" e "Baixo" (vazio vale 0) |

**D. Prática na aba Dados**

| Nº | Pergunta | Resposta |
|---|---|---|
| 17 | Valor Total da linha 2 | R$ 649,50 |
| 18 | Máximo e mínimo do Valor Total | R$ 4.495,00 e R$ 19,90 |
| 19 | Média do Valor Total (2 casas) | R$ 540,65 |
| 20 | Soma da Quantidade e `CONT.VALORES` do Status | 413 e 150 |
| 21 | Faixa da linha 17 nas duas colunas | Médio nas duas |
| 22 | Cancelado? na linha 29 | Sim |
| 23 | Prioridade na linha 16 | Normal (Pendente, mas Quantidade 2) |
| 24 | Valor Final na linha 21 | R$ 854,55 |
| 25 | `=SOMA(B2:B151)` numa coluna de texto | 0, porque a SOMA ignora texto |
