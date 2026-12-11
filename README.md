
# Trading Desk Dashboard

**Financial Analytics | Python & Streamlit**

## Overview

An interactive financial dashboard developed as a personal
project to strengthen my Python and Streamlit skills through
practical financial market applications.

Initially inspired by a synthetic trading dataset provided by a professor, the project
was independently extended to incorporate performance analysis,
risk metrics, trader analytics and FX scenario analysis.

## Dashboard Preview

### Desk Overview

![Desk Overview](assets/desk_overview.png)

### Risk Analytics

![Risk Analytics](assets/risk_analytics.png)

### Trader Analytics

![Trader Analytics](assets/trader_analytics.png)

### FX & Rates

![FX & Rates](assets/fx_rates.png)

## Technical Stack

- Python
- Streamlit
- Pandas
- NumPy
- yfinance

## Project Structure

    trading-desk-dashboard/
    ├── main.py
    ├── requirements.txt
    ├── README.md
    ├── .gitignore
    ├── data/
    │   └── desk_trades.csv
    ├── assets/
    └── tabs/
        ├── __init__.py
        ├── tab1_desk_overview.py
        ├── tab2_risk_analytics.py
        ├── tab3_trader_analytics.py
        └── tab4_fx_rates.py

## Data Sources

- **Trading data:** Synthetic trading dataset provided by a professor.
- **Market data:** Historical SPY and FX prices retrieved
  through Yahoo Finance using yfinance.

## Installation & Usage

Tested with Python 3.14.7.

Clone the repository:

    git clone https://github.com/Kvnzac/trading-desk-dashboard.git
    cd trading-desk-dashboard

Install the dependencies:

    pip install -r requirements.txt

Launch the dashboard:

    streamlit run main.py

## Methodological Limitations

Monthly P&L-to-notional ratios are used as a proxy for
portfolio returns. Capital growth and risk metrics are
therefore illustrative.

FX analysis relies on historical market data rather than
real-time quotations.

This dashboard is intended for educational purposes.

## Learning Outcomes

- Building interactive financial dashboards with Streamlit
- Processing financial data with Pandas
- Implementing financial performance and risk metrics
- Integrating historical market data
- Organizing Python applications into separate modules
