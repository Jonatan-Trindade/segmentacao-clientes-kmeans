![Segmentação de Clientes com K-Means](imagens/banner.jpeg)

# Segmentação de Clientes com K-Means

Projeto de curso (Data Science Academy) em que agrupei 500 clientes em 3 segmentos a partir de idade, renda anual e pontuação de gastos, usando K-Means em Python, com um relatório no Power BI.

![Segmentos de clientes por idade e renda anual](imagens/segmentos_idade_renda.png)

*A idade separa os jovens dos demais, e a renda separa os maduros em dois grupos.*

## Objetivo

Identificar perfis de clientes para apoiar ações de marketing mais direcionadas.

## Dados

- 500 clientes, com as variáveis `idade`, `renda_anual` e `pontuacao_gastos`.
- Conjunto de dados e materiais de apoio fornecidos no curso da Data Science Academy.

## Método

1. Exploração dos dados e verificação de valores ausentes.
2. Padronização das variáveis, para que a renda, em escala maior, não domine o cálculo das distâncias.
3. K-Means com k=3. O número de grupos foi definido pelo enunciado do problema de negócio.
4. Análise do perfil médio de cada grupo e visualização com Seaborn.
5. Geração de um relatório no Power BI a partir do notebook, com a biblioteca `powerbiclient`.

## Resultados

| Segmento | Clientes | Idade média | Renda anual média | Pontuação de gastos média |
|---|---|---|---|---|
| Jovens com renda média | 167 (33%) | 27 anos | 81.850 | 43,3 |
| Maduros com renda moderada | 187 (37%) | 53 anos | 51.534 | 54,4 |
| Maduros com renda alta | 146 (29%) | 54 anos | 119.677 | 46,9 |

- A separação vem principalmente de **idade** e **renda**.
- A pontuação de gastos varia pouco entre os grupos (de 43 a 54).
- O grupo de maior renda não é o que mais gasta. Por isso usei nomes que descrevem o perfil, e não uma escala como Bronze, Prata e Ouro.

### Hipóteses para o marketing (a testar)

- **Jovens com renda média:** campanhas de entrada e de recorrência, já que têm renda, mas gastam menos.
- **Maduros com renda moderada:** programas de fidelidade, por serem o grupo com maior pontuação de gastos.
- **Maduros com renda alta:** ofertas de maior valor, já que a renda sugere margem para gastar mais.

Esses pontos são hipóteses: os dados não provam que as ações funcionam.

## Limitações

- Os grupos se sobrepõem, principalmente entre 35 e 45 anos. O K-Means organiza o espaço mais do que revela grupos naturais.
- O número de grupos (k=3) veio do enunciado e não foi comparado com outros valores.
- Trata-se de um conjunto de dados de curso, e os resultados não devem ser generalizados.

## Como executar

Abra o notebook `segmentação_cliente.ipynb` no Jupyter ou no VS Code e execute as células em ordem.

Bibliotecas usadas: pandas, scikit-learn, seaborn, matplotlib e powerbiclient (instalada pela primeira célula do notebook).

A etapa do Power BI exige login com uma conta Power BI.

## Tecnologias

Python, Pandas, Scikit-learn, Seaborn, Matplotlib e Power BI.

## Autor

Jonatan Mateus dos Santos Trindade
[LinkedIn](https://linkedin.com/in/jonatan-trindade) | [GitHub](https://github.com/Jonatan-Trindade)

## Créditos

Projeto desenvolvido como parte de um curso da Data Science Academy. O enunciado, o conjunto de dados e a imagem do laboratório vêm do curso. A análise dos perfis, os nomes dos segmentos, as visualizações e este README são de minha autoria.
