# Data Analytics Projects

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
</p>

A portfolio of two Python and Jupyter Notebook projects covering pandemic data analysis and algorithmic trading performance.

## Projects

| Project | Description | Key Tools |
|---|---|---|
| [COVID-19 Pandemic Analysis](covid19-pandemic-analysis/) | End-to-end exploratory analysis of global COVID-19 cases, mortality, and socioeconomic indicators. | Pandas, NumPy, Matplotlib, SciPy, wbdata |
| [FX Trading Analysis](fx-trading-analysis/) | Statistical and risk analysis of 92 algorithmic trades, including profit distribution and Monte Carlo simulation. | Pandas, NumPy, Matplotlib, SciPy |

## COVID-19 Pandemic Analysis

This project combines JHU CSSE pandemic data with World Bank socioeconomic indicators to study confirmed, recovered, active, and mortality trends at global, continental, and country levels.

**Highlights:**
- Automated acquisition and processing of COVID-19 and World Bank datasets
- Time-series analysis of daily changes and growth since the 100th confirmed case
- Country, continent, global, and mortality-level visualizations
- Correlation analysis between pandemic outcomes and socioeconomic indicators
- Reusable plotting utilities in `covid_data_viz.py`

**Key artifacts:**
- `data/download_data.py` — downloads source data
- `features/` — cleaning and feature-generation scripts
- `visualizations/covid_data_viz.py` — reusable visualization class
- `notebooks/` — data wrangling and exploratory analysis notebooks

[Open the COVID-19 project](covid19-pandemic-analysis/)

## FX Trading Analysis

This project analyzes broker-generated trade reports from an algorithmic trading system. The notebook evaluates profitability, instrument and direction performance, trade timing, win/loss statistics, drawdown, consecutive losses, and trade duration.

**Highlights:**
- Cleaning and transforming 92 closed trades
- Profit-per-lot normalization across instruments and position sizes
- Skewness, kurtosis, and probability-distribution analysis
- Maximum-drawdown and consecutive-loss calculations
- Monte Carlo simulation of 100,000 portfolios of 100 future trades
- Trade-performance comparisons for instruments, directions, weekdays, and hours

**Key artifacts:**
- `Trading Results Analysis.ipynb` — complete analysis
- `img/` — generated charts
- `requirements.txt` — Python dependencies

[Open the FX trading project](fx-trading-analysis/)

## Repository Structure

```text
.
├── README.md
├── covid19-pandemic-analysis/
│   ├── data/
│   ├── features/
│   ├── notebooks/
│   ├── visualizations/
│   ├── tests/
│   └── requirements.txt
└── fx-trading-analysis/
    ├── Trading Results Analysis.ipynb
    ├── img/
    └── requirements.txt
```

## Getting Started

Python 3.8 or newer and Jupyter Notebook or JupyterLab are recommended.

### COVID-19 project

```bash
cd covid19-pandemic-analysis
pip install -r requirements.txt
python data/download_data.py
python features/make_all.py
jupyter notebook
```

Then open a notebook from the `notebooks/` directory.

### FX trading project

```bash
cd fx-trading-analysis
pip install -r requirements.txt
jupyter notebook
```

Open `Trading Results Analysis.ipynb`. The notebook expects a private broker export rather than the repository's bundled dataset, so provide your own CSV and update the file path when needed.

## Shared Technology

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib
- SciPy

The COVID-19 project additionally uses `wbdata` for World Bank indicators.

