# AI-Driven Financial Investment Advisory System

An AI-driven, modular multi-agent financial advisory system that combines **market behavior, macroeconomic conditions, risk analysis, and user preferences** to generate transparent **BUY / HOLD / SELL recommendations** and personalized portfolio allocations.

## Overview

Financial markets are influenced by economic events, interest-rate decisions, market volatility, and global conditions, making investment decisions challenging for individual investors.

This project addresses this problem through a **multi-agent investment advisory framework**. Each agent performs a specialized analytical role, similar to the way different financial experts contribute to an investment decision.

The system integrates:

* Market and price-trend analysis
* Macroeconomic analysis
* Risk assessment
* Investment forecasting
* Portfolio recommendation
* User-specific investment preferences

The resulting signals are combined into a unified framework to provide interpretable investment guidance.

---

## Key Features

* **Multi-Agent Architecture** for specialized financial analysis
* **Market Trend Analysis** using technical indicators and forecasting
* **Macroeconomic Analysis** using multiple economic indicators
* **Dynamic Risk Assessment** using volatility, drawdowns, beta, and VaR
* **BUY / HOLD / SELL Recommendations**
* **Personalized Portfolio Recommendations**
* **Risk-Based Investment Allocation**
* **Multi-Horizon Forecasting**
* **Explainable and transparent recommendation framework**

---

## System Architecture

The system follows a modular multi-agent architecture consisting of four major analytical components.

### 1. Market Agent

The Market Agent analyzes market behavior and price trends.

It focuses on:

* Technical indicators
* Historical market behavior
* Multi-horizon forecasting
* Short-, medium-, and long-term trends

The forecasting component uses **XGBoost** to model market behavior across different time horizons.

The evaluation showed that longer-term forecasting performed better than short-term forecasting because short-term market behavior contains considerably more noise. The 3-year forecasting horizon achieved a positive R² and captured long-term market trends more effectively.

### 2. Macro Agent

The Macro Agent evaluates the broader economic environment.

It incorporates eight macroeconomic indicators:

* CPI
* GDP
* Unemployment
* Interest Rates
* VIX
* DXY
* Gold
* Oil

These indicators are used to identify economic regimes such as:

**Expansion → Peak → Contraction → Recovery**

The macro analysis helps identify whether the broader economic environment is supportive or unfavorable for an investment.

### 3. Risk Analysis Agent

The Risk Analysis Agent evaluates the potential risk associated with an asset.

It considers:

* Volatility
* Drawdowns
* Beta
* Value at Risk (VaR)

These risk measures are converted into an intuitive **0–100 risk score**, making the risk information easier to interpret.

### 4. Portfolio Recommendation Agent

The Portfolio Recommendation Agent combines the outputs of the other agents.

It generates:

* Asset-level recommendations
* BUY / HOLD / SELL signals
* Personalized portfolio allocations

The portfolio recommendation considers factors such as:

* Predicted performance
* Risk
* Investment horizon
* User risk preference
* Capital constraints
* Diversification requirements

This enables recommendations to be adapted to different investor profiles.

---

## Data Analysis

Exploratory Data Analysis was performed to understand market behavior and risk characteristics.

### Daily Returns

The daily return distribution shows that:

* Most returns are concentrated around zero.
* Small daily price movements are common.
* Long tails indicate occasional large gains and losses.
* Financial returns contain significant noise and extreme events.

### Rolling Volatility

Rolling volatility changes substantially over time.

* Volatility spikes indicate periods of increased market uncertainty.
* Lower-volatility periods represent more stable market conditions.
* The changing volatility supports the need for dynamic risk analysis.

---

## Recommendation Framework

The system combines:

```text
Market Signals
       +
Macro-Economic Signals
       +
Risk Metrics
       +
Forecast Trends
       +
User Preferences
       ↓
Composite / Fusion Score
       ↓
Investment Recommendation
       ↓
BUY / HOLD / SELL
       ↓
Personalized Portfolio
```

For individual assets, technical indicators, macroeconomic signals, risk metrics, and forecast trends are combined into a unified composite score.

For personalized portfolios, the system additionally considers the user's risk preference, investment horizon, capital constraints, predicted performance, and diversification requirements.

---

## Results

### Market Agent

The evaluation showed:

* Short-term forecasts such as 1-day to 1-month predictions are more affected by market noise.
* Long-term forecasting performed better.
* The 3-year horizon achieved positive R².
* The Market Agent is therefore more suitable for long-term investment guidance than precise short-term price prediction.
* MAE and RMSE varied across forecasting horizons.
* Optuna-based hyperparameter tuning improved model performance and stability.

### Macro Agent & Risk Agent

For the analyzed AAPL case:

* Macroeconomic indicators provided stable long-term support.
* GDP trends and overall market conditions contributed to the macro assessment.
* The risk profile indicated relatively low volatility and manageable drawdowns.
* The combined macro and risk analysis supported medium- to long-term investment decisions.

### Investment Recommendations

The system translates the combined analytical signals into:

* **BUY**
* **HOLD**
* **SELL**

recommendations for individual assets.

---

## Personalized Portfolio Recommendation

The portfolio component adapts recommendations according to investor-specific requirements.

It considers:

| Factor                | Purpose                                       |
| --------------------- | --------------------------------------------- |
| Risk Preference       | Determines acceptable investment risk         |
| Investment Horizon    | Influences asset selection and allocation     |
| Capital Constraints   | Ensures recommendations fit available capital |
| Predicted Performance | Helps identify potential opportunities        |
| Risk Balance          | Controls portfolio-level exposure             |
| Diversification       | Reduces concentration risk                    |

The system is designed to support different investor profiles, including:

* Conservative investors
* Moderate investors
* Aggressive investors

---

## Project Structure

A representative project structure is:

```text
AI-Financial-Investment-Advisory-System/
│
├── agents/
│   ├── market_agent
│   ├── macro_agent
│   ├── risk_agent
│   └── portfolio_recommendation_agent
│
├── data/
│
├── models/
│
├── notebooks/
│
├── results/
│
├── app/
│
├── requirements.txt
├── README.md
└── ...
```

> The exact folder and file names should match the implementation in the repository.

---

## Technologies & Methodology

* **Python**
* **XGBoost**
* **Optuna**
* Machine Learning
* Exploratory Data Analysis
* Technical Indicators
* Macroeconomic Analysis
* Risk Analytics
* Multi-Agent Architecture
* Portfolio Recommendation
* Financial Forecasting

XGBoost is used by the Market Agent for multi-horizon forecasting, while Optuna is used for hyperparameter tuning.

---

## How the System Works

```text
                 ┌─────────────────────┐
                 │    Market Data      │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │    Market Agent     │
                 │ Technical Analysis  │
                 │    Forecasting      │
                 └──────────┬──────────┘
                            │
                            │
┌──────────────────┐        │        ┌──────────────────────┐
│ Macro Indicators │────────┼───────▶│     Macro Agent      │
│ CPI, GDP, VIX... │        │        │ Economic Analysis    │
└──────────────────┘        │        └──────────┬───────────┘
                            │                   │
                            ▼                   ▼
                    ┌──────────────────────────────┐
                    │       Risk Analysis Agent    │
                    │ Volatility • Beta • VaR      │
                    │ Drawdown • Risk Score        │
                    └──────────────┬───────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │ Portfolio Recommendation     │
                    │ Agent                        │
                    └──────────────┬───────────────┘
                                   │
                                   ▼
                         ┌──────────────────┐
                         │ Composite Score  │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │ BUY / HOLD / SELL│
                         └────────┬─────────┘
                                  │
                                  ▼
                    ┌──────────────────────────┐
                    │ Personalized Portfolio   │
                    └──────────────────────────┘
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/RaviBandaru2324/AI-Financial-Investment-Advisory-System.git
```

Navigate into the project:

```bash
cd AI-Financial-Investment-Advisory-System
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

> If the repository uses additional configuration files, environment variables, APIs, or services, configure them according to the project's implementation.

---

## Running the Project

After installing the dependencies, run the project's main application or entry-point script.

For example:

```bash
python main.py
```

If the repository uses a different entry point, use the corresponding script provided in the project.

---

## Future Improvements

### Advanced Forecasting

Explore ensemble and hybrid forecasting approaches such as:

```text
XGBoost + LSTM
```

to improve robustness across different market regimes.

### Real-Time Market Data

Integrate real-time financial data to enable:

* Live asset monitoring
* Dynamic market analysis
* Real-time recommendation updates

### LLM-Based Explanations

Introduce an LLM layer to provide natural-language explanations of why a particular BUY, HOLD, or SELL recommendation was generated.

### Additional Asset Classes

Expand beyond the currently analyzed assets to include:

* Bonds
* International equities
* Fixed-income instruments
* Additional investment classes

### Extended Evaluation

Conduct:

* Extended backtesting
* User-based evaluation
* Long-term performance analysis
* Usability studies

---

## Disclaimer

This project is intended for **educational, analytical, and research purposes only**.

The recommendations generated by the system should **not be considered professional financial advice**. Financial markets are inherently uncertain, and model predictions may be inaccurate or fail under changing market conditions.

Users should conduct their own research and consult qualified financial professionals before making actual investment decisions.

---

## Author

**Ravi Bandaru**

GitHub: [RaviBandaru2324](https://github.com/RaviBandaru2324)
