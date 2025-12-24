# Market Risk Project – VaR & EVT

Academic project focused on **market risk measurement and quantitative analysis**
using financial time series.

---

## Project overview
This project studies **market risk** through classical and advanced quantitative
methods applied to financial data.

The main objective is to estimate and analyze portfolio risk using:
- Value-at-Risk (VaR)
- Expected Shortfall (ES)
- Extreme Value Theory (EVT)
- Price impact models
- Multiresolution analysis (wavelets)

---

## Risk measures and methods
The following methodologies are implemented:
- Historical VaR
- Parametric (Gaussian) VaR
- Expected Shortfall estimation
- EVT tail modeling (Peaks Over Threshold)
- Price impact analysis
- Correlation and Hurst exponent estimation

---

## Data
The project uses several datasets, including:
- Daily stock prices (Natixis)
- FX rate datasets
- Market datasets provided during coursework exercises

---

## Repository structure
```text
.
├── market_risk_analysis.ipynb      # Main analysis notebook
├── data/                           # Market datasets
│   ├── natixis_stock_prices.csv
│   ├── dataset_td4_price_impact.csv
│   └── dataset_td5_fx_rates.csv
├── presentation/                  # Slides and final report
│   ├── market-risk-presentation.pdf
│   ├── market-risk-report.pdf
│   └── README.md
└── README.md
