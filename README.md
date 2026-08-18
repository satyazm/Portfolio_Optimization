# Markowitz Portfolio Optimizer

<p align="center">
  <img src="assets/images/dashboard_preview.png" alt="Portfolio optimizer dashboard preview" width="1000" />
</p>

<p align="center">
  <a href="https://github.com/Ares-Infenus/markowitz-portfolio-optimizer/actions/workflows/ci.yml">
    <img src="https://github.com/Ares-Infenus/markowitz-portfolio-optimizer/actions/workflows/ci.yml/badge.svg" alt="CI Pipeline" />
  </a>
  <a href="https://codecov.io/gh/Ares-Infenus/markowitz-portfolio-optimizer">
    <img src="https://codecov.io/gh/Ares-Infenus/markowitz-portfolio-optimizer/branch/main/graph/badge.svg" alt="Coverage" />
  </a>
  <img src="https://img.shields.io/badge/python-3.11-3776AB?logo=python&logoColor=white" alt="Python 3.11" />
  <img src="https://img.shields.io/badge/cvxpy-1.4+-orange" alt="cvxpy" />
  <img src="https://img.shields.io/badge/streamlit-1.35+-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/docker-ready-2496ED?logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License" />
</p>

A production-ready portfolio optimization system that blends quantitative strategies, market data backtests, and an interactive dashboard into one reproducible workflow.

## Overview

This project models how a portfolio would behave under four distinct optimization methods over six years of real US equity data, with monthly rebalancing, transaction costs, and a clean comparison layer for decision-making.

### Highlights

- 4 optimization strategies: Mean-Variance, Risk Parity, CVaR, and Black-Litterman
- 6-year backtest on 10 liquid US equities from 2019 to 2024
- Monthly rebalance engine with transaction cost modeling
- Interactive Streamlit dashboard for strategy comparison and allocation inspection
- Docker and local Python setup for quick reproduction
- Modular pipeline built around Parquet artifacts and strategy plug-ins

---

## Strategy snapshot

| Strategy | Annual Return | Worst Drawdown | Sharpe | Best fit |
|---|---:|---:|---:|---|
| Black-Litterman | +29.2% | -18.8% | 1.29 | Maximum long-term growth |
| Risk Parity | +18.7% | -21.0% | 0.84 | Smooth, lower-volatility returns |
| Mean-Variance | +18.6% | -24.4% | 0.73 | Diversified risk-aware optimization |
| CVaR | +13.4% | -18.4% | 0.54 | Tail-risk mitigation |
| Equal Weight | +20.6% | -21.8% | 0.91 | Benchmark baseline |

> The strongest performer over this period was Black-Litterman, delivering the highest return with a materially lower drawdown than the benchmark.

---

## What the system does

- Compares multiple allocation frameworks on the same data and constraints
- Runs a full pipeline from ingestion to backtesting and metric generation
- Stores processed outputs in Parquet format for efficient reuse and analysis
- Produces a dashboard for exploring cumulative return, drawdown, asset allocations, and risk metrics
- Makes it easy to swap tickers, dates, or optimization constraints through environment config

---

## Architecture

```text
yfinance API
    │
    ▼
Data ingestion ───────────────► prices.parquet
    │
    ▼
Return + covariance engine ───► returns.parquet / cov_matrix.parquet
    │
    ├──► Mean-Variance optimizer
    ├──► Risk Parity optimizer
    ├──► CVaR optimizer
    └──► Black-Litterman optimizer
              │
              ▼
        Backtest engine
              │
              ▼
    Performance analytics + weights output
              │
              ▼
         Streamlit dashboard
```

### Design principles

- Strategy pattern for optimizer implementations
- Idempotent pipeline stages that skip completed work automatically
- Failing optimizer does not stop the rest of the pipeline
- Dashboard reads generated artifacts instead of recomputing portfolio logic

---

## Repository structure

```text
markowitz-portfolio-optimizer/
├── .github/workflows/ci.yml
├── assets/images/
├── docker/
│   ├── Dockerfile.optimizer
│   └── Dockerfile.dashboard
├── docs/
│   └── architecture.md
├── src/
│   ├── backtest/
│   │   ├── engine.py
│   │   └── metrics.py
│   ├── dashboard/
│   │   ├── app.py
│   │   └── components/
│   ├── data/
│   │   ├── ingestion.py
│   │   └── preprocessing.py
│   ├── optimizers/
│   │   ├── base.py
│   │   ├── mean_variance.py
│   │   ├── risk_parity.py
│   │   ├── cvar.py
│   │   └── black_litterman.py
│   ├── pipeline/
│   │   └── run_pipeline.py
│   └── utils/
│       ├── config.py
│       └── logger.py
├── tests/
│   ├── conftest.py
│   ├── test_backtest.py
│   ├── test_ingestion.py
│   ├── test_metrics.py
│   ├── test_optimizers.py
│   └── test_preprocessing.py
├── .env.example
├── .gitignore
├── .python-version
├── docker-compose.yml
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
├── README.md
└── LICENSE
```

---

## Quickstart

### Option 1: Docker

```bash
git clone https://github.com/Ares-Infenus/markowitz-portfolio-optimizer.git
cd markowitz-portfolio-optimizer
cp .env.example .env
docker compose up --build optimizer
docker compose up dashboard
```

Open the dashboard at `http://localhost:8501`.

### Option 2: Local Python

```bash
git clone https://github.com/Ares-Infenus/markowitz-portfolio-optimizer.git
cd markowitz-portfolio-optimizer
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
PYTHONPATH=. python src/pipeline/run_pipeline.py
PYTHONPATH=. streamlit run src/dashboard/app.py
```

---

## Configuration

Copy `.env.example` to `.env` and adjust the universe, constraints, or date range as needed.

```bash
TICKERS=AAPL,MSFT,JPM,GS,JNJ,UNH,XOM,NEE,AMZN,PG
START_DATE=2019-01-01
END_DATE=2024-12-31
MAX_WEIGHT=0.20
MIN_WEIGHT=0.02
SECTOR_LIMIT=0.40
TRANSACTION_COST=0.001
RISK_FREE_RATE=0.05
CVAR_CONFIDENCE=0.95
BL_RISK_AVERSION=2.5
BL_TAU=0.05
```

---

## Methodology

### Asset universe

The project uses 10 diversified US equities across financial, technology, healthcare, energy, utilities, and consumer sectors.

### Portfolio constraints

- Max weight per asset: 20%
- Min weight per asset: 2%
- Sector concentration cap: 40%
- Long-only allocation with weights summing to 1.0
- Transaction cost applied at each rebalance

### Optimization methods

- Mean-Variance: convex quadratic optimization using `cvxpy`
- Risk Parity: equalizes marginal risk contribution across assets
- CVaR: tail-risk minimization with linear programming
- Black-Litterman: momentum-based views blended with market equilibrium returns

### Backtest design

- Data period: 2019-01-02 to 2024-12-30
- Rebalancing frequency: monthly
- Window type: expanding
- Benchmark: equal-weight portfolio
- Initial portfolio value: normalized to 1.0

---

## Testing

```bash
pip install -r requirements-dev.txt
PYTHONPATH=. pytest --cov=src -v
```

The suite validates weight constraints, solver behavior, backtest logic, and risk metric calculations.

---

## Tech stack

| Area | Stack |
|---|---|
| Optimization | `cvxpy`, `scipy` |
| Covariance estimation | `scikit-learn` |
| Data source | `yfinance` |
| Dashboard | `streamlit`, `plotly` |
| Storage | `parquet` |
| Containerization | `docker`, `docker-compose` |
| CI | GitHub Actions |
| Testing | `pytest`, `pytest-cov` |

---

## License

MIT © Sebastian — see [LICENSE](LICENSE) for details.

<p align="center">
  Built with Python 3.11 &nbsp;·&nbsp; 4 strategies &nbsp;·&nbsp; 6-year backtest &nbsp;·&nbsp; 1,509 trading days
</p>
