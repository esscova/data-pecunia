# Fórmula Mágica de Joel Greenblatt aplicada à B3

Ranqueamento das ações da B3 pela Fórmula Mágica, combinando ROIC e *earnings yield* sobre dados fundamentalistas coletados com a biblioteca `fundamentus`.

## Objetivo

Responder quais ações líquidas da B3 combinam melhor retorno sobre capital e preço, segundo a Fórmula Mágica de Joel Greenblatt. O diferencial em relação a um exercício de curso é aplicar a fórmula a todo o mercado, com exclusões setoriais, filtros documentados e limitações declaradas sobre a definição dos indicadores.

## Sobre o Dataset

[Fundamentus](https://www.fundamentus.com.br/), coletado com a biblioteca [fundamentus](https://pypi.org/project/fundamentus/). Foram 998 papéis e 21 colunas, em 30/12/2026, com cotação, múltiplos, margens, rentabilidade, endividamento e liquidez média de 2 meses.

A fonte mostra apenas a situação atual, portanto uma nova execução pode produzir valores diferentes.

## Metodologia

1. **Coleta**: tabela geral de indicadores de todos os papéis.
2. **Exclusão setorial**: remoção de empresas financeiras, seguradoras, holdings e utilidade pública.
3. **Liquidez**: volume médio mínimo de R$ 1 milhão por dia.
4. **Indicadores válidos**: EV/EBIT, ROIC e patrimônio líquido positivos.
5. **Uma ação por empresa**: manutenção do papel mais líquido.
6. **Ranqueamento**: soma das posições em *earnings yield* (inverso de EV/EBIT) e em ROIC, com desempate pelo maior ROIC.

## Principais Resultados

| Métrica | Valor |
|---|---|
| Papéis coletados | 998 |
| Após a exclusão setorial | 893 |
| Após o filtro de liquidez | 150 |
| Após o filtro de indicadores | 135 |
| Empresas no ranking | 128 |
| Mediana de *earnings yield* do universo | 14,50% |
| Mediana de ROIC do universo | 10,23% |
| Mediana de *earnings yield* do Top 20 | 26,04% |
| Mediana de ROIC do Top 20 | 19,11% |

### Dez primeiras do ranking

| Posição | Papel | ROIC | Earnings yield | Pontuação |
|---|---|---|---|---|
| 1 | LREN3 | 23,8% | 48,8% | 10 |
| 2 | PLPL3 | 22,9% | 62,1% | 11 |
| 3 | QUAL3 | 22,2% | 45,7% | 15 |
| 4 | PETR4 | 21,4% | 31,2% | 22 |
| 5 | ASAI3 | 22,7% | 28,0% | 25 |
| 6 | CURY3 | 40,2% | 22,1% | 28 |
| 7 | SEER3 | 17,5% | 28,3% | 33 |
| 8 | UGPA3 | 24,9% | 20,8% | 36 |
| 9 | CEAB3 | 14,7% | 41,3% | 38 |
| 10 | TEND3 | 14,0% | 36,9% | 41 |

O ROIC é o publicado pelo Fundamentus (EBIT dividido por ativos menos fornecedores e caixa), definição diferente da usada por Greenblatt. Este projeto tem finalidade educacional e não constitui recomendação de investimento.

## Tecnologias Utilizadas

- Python
- pandas e NumPy
- Matplotlib e Seaborn
- fundamentus (`get_resultado_raw`)
- requests (coleta dos papéis por setor)

## Referências

* GREENBLATT, Joel. *The Little Book That Still Beats the Market*. John Wiley & Sons, 2010.
* Portal [Fundamentus](https://www.fundamentus.com.br/).
* Biblioteca [fundamentus](https://github.com/mv/fundamentus-api).
* Documentação de [pandas](https://pandas.pydata.org/docs/), [Matplotlib](https://matplotlib.org/stable/) e [Seaborn](https://seaborn.pydata.org/).

## Autor

**Wellington M. Santos**, Cientista de Dados

[LinkedIn](https://www.linkedin.com/in/wellington-moreira-santos) · [GitHub](https://github.com/esscova) · [Contato](mailto:wsantos08@hotmail.com)

---

> Material desenvolvido para estudos e composição de portfólio a partir de
> [Fundamentus](https://www.fundamentus.com.br/), para o repositório
> [data-pecunia](https://github.com/esscova/data-pecunia);
> com auxílio do Claude Anthropic para revisões e estruturação.