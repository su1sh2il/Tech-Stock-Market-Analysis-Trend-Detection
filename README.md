# 📈 Tech Stock Market Analysis & Trend Detection (2019–2024)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Viz-4c72b0)

An end-to-end **Exploratory Data Analysis (EDA)** and **time-series trend detection** project examining five years of historical stock market data (`2019-01-02` to `2023-12-29`) across major technology equities. Built to uncover long-term price trajectories, trading volume dynamics, and market behavior during major macroeconomic events.

---

## 🎯 Project Objectives
- **Data Quality & Preprocessing:** Validate, clean, and transform raw historical OHLCV (Open, High, Low, Close, Adjusted Close, Volume) market data into an analysis-ready time-series format.
- **Trend Detection:** Analyze multi-year closing price movements to evaluate long-term growth trajectories and event-driven volatility (e.g., COVID-19 shock and post-pandemic recovery).
- **Volume & Liquidity Analysis:** Examine trading volume distributions and spikes relative to price action to identify periods of heightened investor activity.

---

## 📊 Dataset Overview

- **Source File:** `major-tech-stock-2019-2024.csv`
- **Total Records:** **6,290 rows** × **8 columns**
- **Time Period:** January 2, 2019 – December 29, 2023
- **Data Integrity:** `0` missing values | `0` duplicate rows

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `Date` | `datetime64[ns]` | Trading date (converted from `object`) |
| `Open` | `float64` | Stock opening price for the trading session |
| `High` | `float64` | Highest intraday price |
| `Low` | `float64` | Lowest intraday price |
| `Close` | `float64` | Closing price at market close |
| `Adj Close` | `float64` | Adjusted closing price accounting for splits/dividends |
| `Volume` | `int64` | Total number of shares traded |
| `Ticker` | `object` | Company stock ticker symbol (e.g., `AAPL`, `TSLA`) |

### Descriptive Statistics Snapshot
- **Closing Price (`Close`):** Mean **$151.20** | Std Dev **$80.94** | Min **$11.93** | Median **$137.79** | Max **$409.97**
- **Trading Volume (`Volume`):** Mean **74.90M** | Min **8.99M** | Median **58.54M** | Max **914.08M**

---

## 🛠️ Methodology & Workflow

1. **Environment Setup & Data Ingestion**
   - Loaded the historical dataset using `pandas` and inspected schema, dimensions, and sample records.
2. **Data Preprocessing & Validation**
   - Converted the `Date` column from string (`object`) to `datetime64[ns]` for accurate time-series plotting and slicing.
   - Executed automated checks confirming zero null values (`df.isnull().sum()`) and zero duplicate entries (`df.duplicated().sum()`).
   - Generated full statistical summaries (`df.describe()`) to understand price dispersion and volume ranges.
3. **Exploratory Data Analysis (EDA) & Visualization**
   - **Stock Price Trend Analysis:** Filtered and plotted Apple (`AAPL`) daily closing prices from 2019 to 2024 using `matplotlib` to evaluate long-term momentum and crisis-era drawdowns.
   - **Volume Analysis:** Visualized trading volume patterns to correlate market participation surges with major price inflection points.

---

## 🔍 Key Insights

- **Strong Long-Term Growth (`AAPL`):** Apple demonstrated a sustained upward trend across the 2019–2024 window, reflecting consistent business expansion and investor confidence.
- **Macroeconomic Volatility:** Distinct price fluctuations align with major global events, notably the **2020 COVID-19 market shock** and the subsequent **post-pandemic recovery rally**.
- **High-Liquidity Dataset:** With a median daily volume of ~58.5M shares and peak activity exceeding 914M shares, the dataset provides a robust foundation for quantitative modeling.

---

## 📸 Visualizations

> *Add your exported notebook charts to an `images/` folder and uncomment below:*

<!--
### Apple (`AAPL`) Closing Price Trend (2019–2024)
![Apple Stock Closing Price](images/aapl_closing_price.png)

### Trading Volume Analysis
![Volume Analysis](images/volume_analysis.png)
-->

---

## 📂 Project Structure

```text
StockTrend-Analytics/
├── major-tech-stock-2019-2024.csv   # Historical OHLCV dataset (6,290 rows)
├── stock_trend_analysis.ipynb       # Jupyter Notebook with preprocessing & EDA
├── images/                          # (Optional) Exported charts & visuals
└── README.md                        # Project documentation

