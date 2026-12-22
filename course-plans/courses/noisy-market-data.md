# Course plan: Modelling Noisy Market Data

- **Slug:** `noisy-market-data` · **Pathways:** `quantitative-research`, `machine-learning-research`
- **Level:** intermediate · **Time:** ~7 h · **Status:** verified
- **Prerequisites:** `machine-learning-foundations`
- **Assumes:** `estimators`, `confidence-intervals`, `multiple-testing`, `ols-regression`, `regression-diagnostics`, `regularised-regression`, `validation-and-leakage`, `bias-variance`, `eigenvalues-svd`, `variance-covariance`, `normal-and-clt`, `python-basics`
- **Revisits:** `gradient-boosting`
- **Teaches:** `returns-and-tails`, `stationarity`, `volatility-modelling`, `information-coefficient`, `signal-construction`, `portfolio-construction`, `walk-forward-testing`, `transaction-costs`, `backtest-overfitting`

## Module 01: What market data looks like

1. **Prices, returns and fat tails** (14 min). Teaches `returns-and-tails`.
   - Objectives: Convert between simple and log returns; Describe how returns differ from a normal distribution
   - Interactive: opens with a problem; 3 quizzes
2. **When the past stops applying** (16 min). Teaches `stationarity`.
   - Objectives: Recognise a non-stationary series; Explain spurious regression and mean reversion
   - Interactive: opens with a problem; 3 quizzes; exercises `nm-half-life`; recalls `regression-diagnostics`
3. **Volatility is the predictable part** (14 min). Teaches `volatility-modelling`.
   - Objectives: Compute an exponentially weighted volatility; Annualise volatility and scale positions by it
   - Interactive: opens with a problem; 3 quizzes; exercises `nm-ewma`

## Module 02: From a weak signal to a strategy

1. **Why a 2% correlation is useful** (16 min). Teaches `information-coefficient`.
   - Objectives: Relate signal strength and breadth to the Sharpe ratio; Put a standard error on a Sharpe ratio
   - Interactive: opens with a problem; 3 quizzes; exercises `nm-rank-ic`
2. **Build and combine signals** (15 min). Teaches `signal-construction`.
   - Objectives: Neutralise a signal against known factors; Combine correlated forecasts sensibly
   - Interactive: opens with a problem; 4 quizzes; recalls `ols-regression`, `gradient-boosting`
3. **From forecasts to positions** (16 min). Teaches `portfolio-construction`.
   - Objectives: Derive the mean-variance weights; Explain why inverse covariance magnifies noise
   - Interactive: opens with a problem; 3 quizzes; exercises `nm-shrunk-weights`

## Module 03: Backtests you can believe

1. **Test in the order things happened** (15 min). Teaches `walk-forward-testing`.
   - Objectives: Design a walk-forward evaluation; Remove training rows whose labels overlap the test period
   - Interactive: opens with a problem; 3 quizzes; exercises `nm-purged-splits`; recalls `validation-and-leakage`
2. **Costs decide what is tradable** (14 min). Teaches `transaction-costs`.
   - Objectives: Convert turnover into a cost per day; Explain market impact and capacity
   - Interactive: opens with a problem; 3 quizzes
3. **How many ideas did you try?** (16 min). Teaches `backtest-overfitting`.
   - Objectives: Estimate the best Sharpe ratio expected by luck; Set up a research process that limits self-deception
   - Interactive: opens with a problem; 4 quizzes; exercises `nm-luck`

## Project

- **Build an honest backtest**

## Tests

- **Mock test: noisy market data**: 14 questions
- **Check: returns and volatility**: 6 questions
- **Check: signals and portfolios**: 6 questions

## Glossary

Basis point, Long and short, Sharpe ratio, Information coefficient, Stationary, Cointegration, Purging, Embargo, Turnover, Market impact, Capacity.
