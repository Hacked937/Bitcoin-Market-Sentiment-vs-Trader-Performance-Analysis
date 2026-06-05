# Bitcoin Market Sentiment vs Trader Performance Analysis

## Overview

This project analyzes the relationship between Bitcoin market sentiment and trader performance using:

1. Bitcoin Fear & Greed Index Dataset
2. Hyperliquid Historical Trader Dataset

The objective is to investigate how market sentiment influences trader profitability, win rates, trading volume, and overall trading behavior.

---

## Project Objective

The primary goals of this analysis are:

* Understand trader performance under different market sentiments.
* Compare profitability during Fear, Neutral, Greed, and Extreme Greed periods.
* Analyze trading volume and risk-taking behavior.
* Generate actionable insights for sentiment-aware trading strategies.

---

## Datasets

### 1. Bitcoin Fear & Greed Index

Contains daily market sentiment classifications.

Columns:

* timestamp
* value
* classification
* date

### 2. Hyperliquid Historical Trader Data

Contains detailed trade execution records.

Columns:

* Account
* Coin
* Execution Price
* Size Tokens
* Size USD
* Side
* Timestamp
* Direction
* Closed PnL
* Fee
* Trade ID

---

## Methodology

### Data Preprocessing

* Loaded datasets using Pandas
* Converted timestamps to datetime format
* Extracted date fields
* Standardized date formats
* Merged datasets on date

### Exploratory Data Analysis

Performed:

* Sentiment distribution analysis
* Profitability analysis
* Win rate analysis
* Trading volume analysis
* Trader performance analysis

### Visualizations

Generated:

* Average PnL by Sentiment
* Win Rate by Sentiment
* PnL Distribution Boxplot
* Correlation Heatmap
* Daily Profitability Trends

---

## Key Findings

### Win Rate

| Sentiment     | Win Rate (%) |
| ------------- | ------------ |
| Extreme Greed | 49.01        |
| Greed         | 44.65        |
| Fear          | 41.51        |
| Neutral       | 31.72        |

### Average Profit per Trade

| Sentiment     | Avg PnL |
| ------------- | ------- |
| Greed         | 87.89   |
| Fear          | 50.05   |
| Extreme Greed | 25.42   |
| Neutral       | 22.23   |

### Total Profitability

| Sentiment     | Total PnL    |
| ------------- | ------------ |
| Fear          | 6.70 Million |
| Greed         | 3.19 Million |
| Extreme Greed | 0.18 Million |
| Neutral       | 0.16 Million |

### Trading Volume

| Sentiment     | Total Volume    |
| ------------- | --------------- |
| Fear          | 704 Million USD |
| Greed         | 115 Million USD |
| Extreme Greed | 39 Million USD  |
| Neutral       | 22 Million USD  |

---

## Business Insights

* Fear periods generated the highest total profitability.
* Greed periods produced the highest average profit per trade.
* Extreme Greed resulted in the highest win rate.
* Neutral markets showed the weakest trading performance.
* Traders deployed significantly more capital during Fear periods.

---

## Recommendations

1. Increase exposure during Fear periods.
2. Apply momentum-based strategies during Greed periods.
3. Reduce trading activity during Neutral markets.
4. Implement stronger risk controls during Extreme Greed.
5. Incorporate sentiment indicators into trading systems.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Repository Structure

```text
project/
│
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── report/
│   └── Trader_Performance_Report.pdf
│
├── requirements.txt
└── README.md
```

---

## Conclusion

This analysis demonstrates a measurable relationship between Bitcoin market sentiment and trader performance. Integrating sentiment indicators into trading decision-making can improve strategy selection, risk management, and profitability.
