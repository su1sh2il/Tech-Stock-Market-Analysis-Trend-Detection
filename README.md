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

<!-- ![Project Workflow Diagram](images/project_workflow.png) -->

```mermaid
flowchart LR
    A[("01. Data Ingestion\n6,290 Rows × 8 Features")] --> B["02. Preprocessing\nDatetime Parsing & QA"]
    B --> C["03. Exploratory Analysis\nPrice Trends & Volume"]
    C --> D["04. Trend Detection\nVolatility & Macro Shocks"]
    D --> E["05. Insights & Reporting\nRecruiter-Ready Visuals"]

    style A fill:#1e3a5f,stroke:#4ea8de,color:#fff
    style B fill:#1e3a5f,stroke:#4ea8de,color:#fff
    style C fill:#1b4d5c,stroke:#56cfe1,color:#fff
    style D fill:#165359,stroke:#64dfdf,color:#fff
    style E fill:#145a4a,stroke:#72efdd,color:#fff
