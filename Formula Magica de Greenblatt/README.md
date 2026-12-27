# Fórmula Mágica de Joel Greenblatt aplicada à B3

Ranqueamento de ações da B3 pela Fórmula Mágica, combinando ROIC e *earnings yield* sobre indicadores coletados com a biblioteca `fundamentus`, no setor Madeira e Papel.

## Objetivo

Responder quais empresas de um setor da B3 combinam melhor retorno sobre capital e preço, segundo a Fórmula Mágica de Joel Greenblatt. O diferencial em relação a um exercício de curso é calcular o capital empregado pela definição de Greenblatt (capital de giro líquido mais ativo fixo líquido), conferir as identidades contábeis da fonte, documentar cada aproximação e guardar snapshots para um backtest futuro.

## Sobre o Dataset

[Fundamentus](https://www.fundamentus.com.br/), coletado com a biblioteca [fundamentus](https://pypi.org/project/fundamentus/). Setor Madeira e Papel, com 9 papéis de 6 empresas e coleta em 23/12/2026. Os principais atributos são cotação, valor de mercado, valor da firma, EBIT dos últimos 12 meses, contas do balanço, liquidez corrente e volume médio de 2 meses.

O snapshot fica salvo em `dados/snapshots/`. O notebook lê esse arquivo, portanto os valores se mantêm a cada execução. O ROIC da fonte, usado apenas na comparação, foi consultado em 14/12/2026.

## Metodologia

1. **Coleta**: indicadores de cada papel do setor, convertidos para um formato interno único.
2. **Verificação**: conferência de valores ausentes e das identidades de dívida líquida e valor da firma.
3. **Limpeza**: filtro de volume médio mínimo de R$ 1 milhão por dia, remoção de valores que inviabilizam o cálculo e manutenção de uma ação por empresa.
4. **Indicadores**: ROIC, como EBIT sobre capital empregado, e *earnings yield*, como EBIT sobre valor da firma.
5. **Ranqueamento**: soma das posições nas duas listas, com desempate pelo maior ROIC.
6. **Histórico**: gravação do snapshot bruto e função de backtest contra o Ibovespa.

## Principais Resultados

| Métrica | Valor |
|---|---|
| Papéis coletados | 9 |
| Papéis após o filtro de liquidez | 7 |
| Empresas no universo final | 5 |
| Correlação de postos entre o ROIC calculado e o da fonte | 0,97 |

### Ranking

| Posição | Papel | ROIC | Earnings yield | Pontuação |
|---|---|---|---|---|
| 1 | RANI3 | 18,3% | 13,4% | 3 |
| 2 | EUCA4 | 12,4% | 22,9% | 3 |
| 3 | DXCO3 | 5,4% | 7,9% | 6 |
| 4 | KLBN11 | 5,1% | 5,3% | 8 |
| 5 | SUZB3 | 4,7% | 5,0% | 10 |

Com apenas 5 empresas de um único setor, a pontuação discrimina pouco. O backtest ainda não foi executado, pois exige ao menos dois snapshots. Este projeto tem finalidade educacional e não constitui recomendação de investimento.

## Extensões possíveis

* Ampliar o universo para todos os setores elegíveis da B3.
* Executar o backtest com os snapshots mensais acumulados.
* Trocar a fonte de dados pelas demonstrações da CVM.
* Reorganizar o código em uma aplicação monolítica com fonte e saída substituíveis.

## Tecnologias Utilizadas

- Python
- pandas e NumPy
- Matplotlib
- fundamentus (`get_papel`, `list_papel_setor`)
- yfinance (`download`)

## Referências

* GREENBLATT, Joel. *The Little Book That Still Beats the Market*. Wiley, 2010.
* Projeto de referência [formulaMagicaDeJoelComPython](https://github.com/GabrielCasemiro/formulaMagicaDeJoelComPython), Gabriel Casemiro.
* Documentação de [fundamentus](https://pypi.org/project/fundamentus/).
* Documentação de [yfinance](https://pypi.org/project/yfinance/).

## Autor

**Wellington M. Santos**, Cientista de Dados

[LinkedIn](https://www.linkedin.com/in/wellington-moreira-santos) · [GitHub](https://github.com/esscova) · [Contato](mailto:wsantos08@hotmail.com)

---

> Material desenvolvido para estudos e composição de portfólio a partir do livro
> *The Little Book That Still Beats the Market*, de Joel Greenblatt, para o repositório
> [data-pecunia](https://github.com/esscova/data-pecunia);
> com auxílio do Claude Anthropic para revisões e estruturação.
