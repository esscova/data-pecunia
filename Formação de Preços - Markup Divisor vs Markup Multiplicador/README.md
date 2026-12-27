# Formação de Preços: Markup Divisor vs. Markup Multiplicador

Comparação entre os métodos de markup divisor e multiplicador em um cenário simulado de revenda, com validação do resultado por DRE e análise de sensibilidade ao ICMS e à margem de lucro.

## Objetivo

Responder se a fórmula usada para formar o preço de venda entrega de fato a margem de lucro desejada. A pergunta importa porque aplicar percentuais que incidem sobre a venda diretamente em cima do custo pode gerar prejuízo mesmo com faturamento positivo. Além de calcular os dois preços, o projeto monta a DRE de cada um e mostra como a diferença entre eles se comporta quando as premissas mudam.

## Sobre o Dataset

Não há base externa: o cenário é simulado, com valores ilustrativos próximos da realidade de uma pequena revenda no lucro presumido, sem representar uma empresa real.

| Parâmetro | Percentual sobre o preço de venda |
|---|---|
| ICMS | 12,00% |
| PIS | 0,65% |
| COFINS | 3,00% |
| IRPJ | 1,20% |
| Adicional de IR | 0,40% |
| CSLL | 1,08% |
| Comissão de vendas | 3,00% |
| Frete | 1,50% |
| Rateio de despesas fixas | 8,00% |
| Margem de lucro desejada | 6,00% |
| **Total** | **36,83%** |

Custo de compra: R\$ 100,00, líquido de impostos recuperáveis.

## Metodologia

1. **Definição do cenário**: custo de compra e percentuais que incidem sobre o preço de venda.
2. **Cálculo dos preços**: markup divisor, `custo / (1 - soma)`, e markup multiplicador, `custo * (1 + soma)`.
3. **DRE de validação**: apuração do lucro líquido com cada um dos dois preços.
4. **Análise de sensibilidade**: variação da alíquota de ICMS e da margem de lucro desejada.
5. **Generalização**: fórmula da diferença entre os preços e margem em que o multiplicador zera o lucro.
6. **Visualizações**: comparação dos preços, evolução da diferença e margem obtida contra a desejada.

## Principais Resultados

| Métrica | Markup divisor | Markup multiplicador |
|---|---|---|
| Preço de venda | R\$ 158,30 | R\$ 136,83 |
| Lucro líquido | R\$ 9,50 | -R\$ 5,35 |
| Margem sobre a receita | 6,00% | -3,91% |

O preço pelo markup divisor é 15,69% maior (R\$ 21,47) e é o único dos dois que entrega a margem desejada.

### Sensibilidade à margem de lucro desejada

| Margem desejada | Preço (divisor) | Preço (multiplicador) | Diferença | Lucro com multiplicador |
|---|---|---|---|---|
| 3% | R\$ 151,13 | R\$ 133,83 | R\$ 17,30 | -R\$ 7,43 |
| 6% | R\$ 158,30 | R\$ 136,83 | R\$ 21,47 | -R\$ 5,35 |
| 10% | R\$ 169,00 | R\$ 140,83 | R\$ 28,17 | -R\$ 2,59 |
| 15% | R\$ 184,60 | R\$ 145,83 | R\$ 38,77 | R\$ 0,87 |

### Sensibilidade à alíquota de ICMS

| ICMS | Preço (divisor) | Preço (multiplicador) | Diferença |
|---|---|---|---|
| 4% | R\$ 140,51 | R\$ 128,83 | R\$ 11,68 |
| 7% | R\$ 146,69 | R\$ 131,83 | R\$ 14,86 |
| 12% | R\$ 158,30 | R\$ 136,83 | R\$ 21,47 |
| 20% | R\$ 181,26 | R\$ 144,83 | R\$ 36,43 |
| 22% | R\$ 188,08 | R\$ 146,83 | R\$ 41,25 |

A alíquota de 22% corresponde à interna padrão do Rio de Janeiro somada ao FECP (20% + 2%).

### Por que a diferença cresce

Sendo `C` o custo e `s` a soma dos percentuais, a diferença entre os preços é `C * s² / (1 - s)`. No cenário base, o multiplicador só deixa de gerar prejuízo quando a margem desejada passa de 13,74%, e ainda assim entrega um lucro muito abaixo da meta.

## Ressalvas

- O cenário é fictício e não representa a estrutura tributária de uma empresa real.
- As regras de PIS e COFINS usadas valem até 2026. A partir de 2027 essas contribuições dão lugar à CBS.
- PIS e COFINS são calculados sobre o preço cheio. Na prática, o ICMS destacado não integra essa base (Tema 69 do STF).
- O adicional de IR incide apenas sobre a parcela da base presumida que excede R\$ 20 mil por mês, limite que uma revenda pequena pode não atingir.
- O ICMS a recuperar é tratado apenas de forma implícita, no custo de compra líquido. Substituição tributária e diferencial de alíquota não são modelados.
- O rateio das despesas fixas como percentual depende do volume de vendas.
- Simples Nacional e elasticidade de demanda não são avaliados.

## Tecnologias Utilizadas

- Python
- pandas
- matplotlib
- session_info

## Referências

* Disciplina de Contabilidade Gerencial, Bacharelado em Ciências Contábeis, Universidade Veiga de Almeida (UVA).
* GARRISON, R. H. et al. Contabilidade gerencial. 14. ed. Porto Alegre: AMGH, 2012.
* IUDÍCIBUS, S. de. Contabilidade gerencial: da teoria à prática. 7. ed. São Paulo: Atlas, 2020.
* SEFAZ-RJ, [Alíquotas internas](https://portal.fazenda.rj.gov.br/pagamentos/aliquotas-internas/).
* Migalhas, [Lucro presumido em xeque: o que muda em 2027](https://www.migalhas.com.br/depeso/455334/lucro-presumido-em-xeque-o-que-muda-em-2027).
* Documentação do [pandas](https://pandas.pydata.org/docs/).
* Documentação do [matplotlib](https://matplotlib.org/stable/).

## Autor

**Wellington M. Santos**, Cientista de Dados

[LinkedIn](https://www.linkedin.com/in/wellington-moreira-santos) · [GitHub](https://github.com/esscova) · [Contato](mailto:wsantos08@hotmail.com)

---

> Material desenvolvido para estudos e composição de portfólio a partir da disciplina
> de Contabilidade Gerencial (UVA), para o repositório
> [financas-quantitativas](https://github.com/esscova/financas-quantitativas);
> com auxílio do Claude Anthropic para revisões e estruturação.
