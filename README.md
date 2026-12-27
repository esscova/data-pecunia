<p align="center">
  <img src="_assets/Data-Pecunia_ Ciência e Finanças.png" alt="Data Pecunia" width="100%">
</p>

# data-pecunia

Estudos e projetos de finanças e contabilidade com Python, aplicando análise de dados e métodos quantitativos a informações reais do mercado brasileiro.

## Objetivo

Este repositório reúne tudo o que eu estudo e produzo sobre finanças e contabilidade, independentemente da técnica utilizada. A proposta é conectar a teoria vista na graduação em Ciências Contábeis e nos cursos complementares com a análise prática de dados reais da CVM e do mercado de capitais, em notebooks narrativos que explicam cada decisão tomada. O que diferencia o material de um exercício de curso é que cada projeto é construído como um estudo completo, com contexto, justificativa, análise e interpretação dos resultados.

Projetos de ciência de dados sem relação direta com finanças ou contabilidade, como machine learning, deep learning e mineração de dados em outros domínios, ficam no repositório [data-trivium](https://github.com/esscova/data-trivium).

## Escopo

- Contabilidade: análise de demonstrações, contabilidade gerencial, contabilidade de custos e contabilidade societária.
- Finanças quantitativas: análise fundamentalista, análise técnica, valuation e estratégias de seleção de ativos.
- Matemática financeira: juros, valor presente, fluxos de caixa e formação de preços.
- Mercado de capitais: ações, índices e câmbio.

## Fontes de Dados

- [CVM Dados Abertos](https://dados.cvm.gov.br/), demonstrações financeiras anuais (DFP) e trimestrais (ITR).
- [Yahoo Finance](https://finance.yahoo.com/), séries históricas de preços, índices e câmbio, coletadas com a biblioteca `yfinance`.
- [Fundamentus](https://www.fundamentus.com.br/), indicadores fundamentalistas de ações da B3, coletados com a biblioteca `fundamentus`.
- Dados simulados, quando o objetivo do estudo é didático e a teoria é o foco.

## Projetos

| Projeto | Tema |
|---|---|
| [Análise Horizontal da DRE](Analise%20Horizontal%20da%20DRE%20-%20coletando%20dados%20de%20empresas%20na%20CVM) | Coleta da DRE consolidada de uma empresa listada na B3 na CVM, estruturação em painel de contas por anos e cálculo da variação acumulada em relação ao ano-base |
| [Análise Fundamentalista de Ações da B3](An%C3%A1lise%20Fundamentalista%20de%20A%C3%A7%C3%B5es%20da%20B3%20com%20Python) | Pipeline de coleta de indicadores com a biblioteca `fundamentus` e funil de seleção por P/L, ROE e Dividend Yield |
| [P/L Histórico da Itaúsa](Coletando%20PL%20hist%C3%B3rico%20de%20empresas%20listadas%20na%20B3%20com%20dados%20da%20CVM) | Cálculo do múltiplo P/L histórico da ITSA4 combinando o lucro por ação da CVM com os preços do Yahoo Finance |
| [Evolução Patrimonial no Setor de Elétricas](Evolu%C3%A7%C3%A3o%20Patrimonial%20no%20Setor%20de%20El%C3%A9tricas) | Evolução do Patrimônio Líquido consolidado de cinco empresas do setor elétrico entre 2020 e 2025, com dados da CVM |
| [Formação de Preços](Forma%C3%A7%C3%A3o%20de%20Pre%C3%A7os%20-%20Markup%20Divisor%20vs%20Markup%20Multiplicador) | Comparação entre markup divisor e multiplicador em um cenário simulado de revenda, com validação por DRE e análise de sensibilidade |
| [Ibovespa Dolarizado](Ibovespa%20dolarizado) | Conversão do Ibovespa para dólares para avaliar o desempenho da bolsa sob a ótica de um investidor internacional |
| [Análise Técnica e Fundamentalista da PETR4](PETR4%20-%20an%C3%A1lise%20tecnica%20e%20fundamentalista) | Leitura integrada de um ativo, com candlestick, médias móveis, RSI, MACD, Bandas de Bollinger e múltiplos fundamentalistas |

## Organização

Cada projeto fica em uma subpasta própria, com um notebook narrativo em Jupyter. Quando o projeto tem README, ele descreve o dataset, a metodologia e os resultados.

## Como Executar

```bash
git clone https://github.com/esscova/data-pecunia.git
cd data-pecunia
jupyter notebook
```

As dependências de cada estudo estão descritas no notebook correspondente, na seção de imports e configurações.

## Tecnologias Utilizadas

- Python
- Jupyter Notebook
- Pandas e NumPy
- Matplotlib e Seaborn
- yfinance, fundamentus e mplfinance, conforme o projeto

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

## Autor

**Wellington M. Santos**, Cientista de Dados

[LinkedIn](https://www.linkedin.com/in/wellington-moreira-santos) · [GitHub](https://github.com/esscova) · [Contato](mailto:wsantos08@hotmail.com)

---

> Material desenvolvido para estudos e composição de portfólio,
> para o repositório
> [data-pecunia](https://github.com/esscova/data-pecunia);
> com auxílio do Claude Anthropic para revisões e estruturação.
