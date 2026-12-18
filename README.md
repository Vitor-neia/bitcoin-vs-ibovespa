# Bitcoin vs Ibovespa: comparação de desempenho (Python)

> Quem rendeu mais entre janeiro de 2021 e março de 2026: o Bitcoin ou o Ibovespa? E a que custo de volatilidade?

Análise comparativa do fechamento mensal do Bitcoin e do Ibovespa, com limpeza dos dados, normalização em base 100 e gráficos interativos em Plotly.

## Principais conclusões

| Ativo | Início (jan/2021) | Fim (mar/2026) | Base 100 no fim | Pico | Fundo |
|---|---|---|---|---|---|
| **Bitcoin** | US$ 33,1 mil | US$ 71,5 mil | **216** | 350 | 50 |
| **Ibovespa** | 115 mil pontos | 178 mil pontos | **154** | 164 | 86 |

- **O Bitcoin rendeu mais:** terminou o período com +116%, contra +54% do Ibovespa.
- **Mas com muito mais risco:** o Bitcoin chegou a cair para metade do valor inicial (base 50) e também a valer 3,5 vezes mais (base 350). O Ibovespa oscilou numa faixa bem mais estreita, entre 86 e 164.
- **O resultado depende muito da data de saída:** quem vendeu Bitcoin perto do pico ganhou bem mais do que quem ficou até março de 2026, que pegou uma queda forte no fim do período.

## Como foi feito

1. **Dados:** fechamento mensal do Bitcoin e do Ibovespa, no formato de exportação "Dados Históricos" (colunas `Data`, `Último`, `Abertura`, `Máxima`, `Mínima`, `Vol.` e `Var%`), 63 meses de cada ativo.
2. **Limpeza:** conversão dos preços do formato brasileiro (`71.542,2`) para número e da coluna `Data` (`dd.mm.aaaa`) para data, usada como índice.
3. **Gráficos individuais:** evolução do fechamento de cada ativo no período.
4. **Comparação:** os dois ativos foram juntados numa mesma tabela pela data e normalizados em **base 100** (valor ÷ valor do primeiro mês × 100). Assim dá para comparar o desempenho mesmo com preços em escalas totalmente diferentes.

## Como reproduzir

O notebook foi feito no Google Colab e lê os CSVs da pasta `/content`, que não estão no repositório.

1. Exporte o histórico **mensal** de Bitcoin e de Ibovespa (jan/2021 a mar/2026) no formato "Dados Históricos".
2. Abra o notebook no Colab pelo botão no topo do arquivo e envie os dois CSVs para a sessão, com os nomes `Dados Históricos - Bitcoin (3).csv` e `Dados Históricos - Ibovespa (1).csv` (ou ajuste os caminhos nas células de leitura).
3. Execute as células em ordem.

Para rodar localmente:

```bash
pip install pandas plotly
jupyter notebook projeto_bitcoin_ibov.ipynb
```

## Estrutura do repositório

```
├── projeto_bitcoin_ibov.ipynb   # notebook com toda a análise
└── README.md
```

## Tecnologias

Python · Pandas · Plotly Express · Google Colab

## Limitações

- **Moedas diferentes:** o Bitcoin está cotado em dólar e o Ibovespa em pontos (reais). A base 100 compara a variação de cada um na própria moeda, sem conversão cambial.
- **Dados mensais:** o fechamento mensal esconde a volatilidade dentro de cada mês, que no Bitcoin é grande.
- **Sem dividendos:** a variação do Ibovespa não inclui dividendos reinvestidos.
- **Resultado sensível ao período:** começar ou terminar a análise em outro mês muda bastante a comparação.
- Projeto educacional, sem caráter de recomendação de investimento.
