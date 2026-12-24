# 📈 Quantitative Equity Analysis: Apple Inc. (AAPL)

![Python](https://shields.io)
![Pandas](https://shields.io)
![Matplotlib](https://shields.io)
![yfinance](https://shields.io)

A quantitative financial data analysis and technical visualization pipeline evaluating **Apple Inc. (AAPL)** stock performance across the **2025 calendar year** (`2025-01-01` to `2026-01-01`).

---

## 📋 Overview
This project implements an end-to-end financial analytics workflow in Python—covering automated market data ingestion, `MultiIndex` schema normalization, statistical return profiling, and high-resolution technical charting (`300 DPI`).

### Key Objectives
1. **Data Engineering:** Programmatically extract historical daily OHLCV (Open, High, Low, Close, Volume) market records and flatten hierarchical `yfinance` column structures.
2. **Macro Trend Evaluation:** Analyze full-year price trajectories, moving averages, and major directional shifts across 2025.
3. **Short-Term Technical Price Action:** Inspect intraday volatility, candlestick morphology, and volume confirmation over the final 60 trading days.
4. **Statistical Return Profiling:** Evaluate daily return distributions, skewness, and tail-risk behavior.

---

## 🛠️ Tech Stack
* **Language:** Python 3.14
* **Data Manipulation:** `pandas`, `numpy`
* **Market Data API:** `yfinance`
* **Data Visualization:** `matplotlib`, `seaborn`, `mplfinance`

---
---
## 🔗 Data Source
* **Provider:** [Yahoo Finance – Apple Inc. (AAPL) Historical Data](https://finance.yahoo.com/quote/AAPL/history/)
* **Extraction Method:** Programmatic API retrieval via the [`yfinance`](https://pypi.org) Python package (`AAPL`, `2025-01-01` to `2026-01-01`).
---

## 📂 Project Structure
```text
├── notebooks/
│   └── aapl_quantitative_analysis.ipynb   # Main Jupyter Notebook workflow
├── outputs/
│   ├── 1_price_trend.png                  # Full-year closing price & trend plot
│   ├── 2_candlestick_chart.png            # 60-day Yahoo-style candlestick & volume chart (300 DPI)
│   └── 3_return_distribution.png          # Seaborn statistical return/correlation analysis
├── requirements.txt                       # Python dependencies
└── README.md                              # Project documentation
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Create a Virtual Environment & Install Dependencies
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install yfinance pandas numpy matplotlib seaborn mplfinance scikit-learn scipy
```

*(Note: On Debian/Ubuntu systems enforcing PEP 668 externally managed environments outside a virtual environment, append `--break-system-packages` to the `pip install` command).*

---

## 🔬 Methodology & Pipeline

### Task 1: Data Ingestion & Preprocessing
* **Extraction:** Downloaded 1 year of daily `AAPL` trading records (`2025-01-01` to `2026-01-01`) via `yf.download()`.
* **Schema Flattening:** Normalized multi-level `yfinance` headers (`(Price, Ticker)`) into standard single-level OHLCV columns (`Open`, `High`, `Low`, `Close`, `Volume`).
* **Data Validation:** Verified index continuity, checked for missing trading sessions (`NaN` values), and computed daily percentage returns.

### Task 2: Exploratory & Technical Visualizations

| Plot | Visualization Type | Analytical Focus |
| :--- | :--- | :--- |
| **Plot 1** | Full-Year Price & Trend Line (`Matplotlib`) | Evaluates macro directional momentum, quarterly inflection points, and overall 2025 performance. |
| **Plot 2** | 60-Day Candlestick & Volume (`mplfinance`) | Captures short-term price action, support/resistance wicks, and volume-backed breakouts at `300 DPI`. |
| **Plot 3** | Statistical Distribution (`Seaborn`) | Profiles daily return symmetry, volatility clustering, and feature relationships. |

---

---

## 📊 Visual Outputs

### 60-Day Candlestick & Volume Chart
![AAPL Candlestick Chart](outputs/candle_stick_chart.png)

### Return Distribution Trend
![AAPL Candlestick Chart](outputs/return_distribution.png)

### Price Trend
![AAPL Candlestick Chart](outputs/price_trend.png)

---

## ⚠️ Disclaimer
This analysis is strictly retrospective for educational and quantitative research purposes based on historical 2025 market data and does not constitute financial or investment advice.
