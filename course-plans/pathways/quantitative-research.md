# Pathway plan: Quantitative research

- **Slug:** `quantitative-research`
- **Goal:** Build a predictive signal, test it honestly, and reason about bets, quotes and options.
- **Depth:** solid · **Level:** advanced · **Time:** ~13 h
- **Audience:** a computer science graduate who has trained models before and wants to solve problems quickly and explain the reasoning.
- **Entry knowledge (`entry_assumes`):** `python-basics`, `calculus`, `matrix-algebra`, `ml-vocabulary`
- **Builds on:** `foundations`
- **Strands:** Markets
- **Notation:** $\mathbb{E}$, $\operatorname{Var}$, $\operatorname{Cov}$; $\hat\theta$ for an estimate; $X$ is $n\times d$ with one row per example; $\ln$ is the natural log.
- **Approved:** delegated. The owner asked for a reasonable set of pathways without reviewing each plan.
- **Deviation from the guidelines:** courses are 5 to 7 hours and not 8 to 20, so that a pathway fits into a few weeks. Breadth inside a topic was cut before exercises and tests.

## Status

| Step | Course | Strand | Hours | Status | Shared with |
| --- | --- | --- | --- | --- | --- |
| 1 | `noisy-market-data` | markets | 7 | verified | machine-learning-research |
| 2 | `decisions-under-uncertainty` | markets | 6 | verified | — |

## Courses

### 1. `noisy-market-data`: Modelling Noisy Market Data
- **Why here:** Applies the foundations where the signal is weak and the past keeps changing. Also in Machine learning research.
- **Prerequisites:** `machine-learning-foundations`
- **Teaches:** `returns-and-tails`, `stationarity`, `volatility-modelling`, `information-coefficient`, `signal-construction`, `portfolio-construction`, `walk-forward-testing`, `transaction-costs`, `backtest-overfitting`
- **Assumes:** `estimators`, `confidence-intervals`, `multiple-testing`, `ols-regression`, `regression-diagnostics`, `regularised-regression`, `validation-and-leakage`, `bias-variance`, `eigenvalues-svd`, `variance-covariance`, `normal-and-clt`, `python-basics`
- **Modules:** What market data looks like; From a weak signal to a strategy; Backtests you can believe
- **Tests:** Mock test: noisy market data, Check: returns and volatility, Check: signals and portfolios
- **Course plan:** `course-plans/courses/noisy-market-data.md`

### 2. `decisions-under-uncertainty`: Decisions Under Uncertainty
- **Why here:** From forecasts to decisions: stakes, quotes and prices.
- **Prerequisites:** `probability-problems`
- **Teaches:** `mental-arithmetic`, `estimation`, `betting-and-kelly`, `market-making`, `adverse-selection`, `mixed-strategies`, `option-payoffs`, `risk-neutral-pricing`, `option-greeks`
- **Assumes:** `expectation`, `conditional-expectation`, `bayes-rule`, `normal-and-clt`, `random-walks`, `calculus`, `python-basics`
- **Modules:** Speed and estimation; Bets, markets and games; Options from scratch
- **Tests:** Mock test: decisions under uncertainty, Check: bets, markets and games, Mental maths sprint, Check: options
- **Course plan:** `course-plans/courses/decisions-under-uncertainty.md`

## Ledger check

| Step | Assumes / revisits | Satisfied by |
| --- | --- | --- |
| 1 | `estimators` | `foundations` pathway |
| 1 | `confidence-intervals` | `foundations` pathway |
| 1 | `multiple-testing` | `foundations` pathway |
| 1 | `ols-regression` | `foundations` pathway |
| 1 | `regression-diagnostics` | `foundations` pathway |
| 1 | `regularised-regression` | `foundations` pathway |
| 1 | `validation-and-leakage` | `foundations` pathway |
| 1 | `bias-variance` | `foundations` pathway |
| 1 | `eigenvalues-svd` | `foundations` pathway |
| 1 | `variance-covariance` | `foundations` pathway |
| 1 | `normal-and-clt` | `foundations` pathway |
| 1 | `python-basics` | entry |
| 1 | `gradient-boosting` | `foundations` pathway |
| 2 | `expectation` | `foundations` pathway |
| 2 | `conditional-expectation` | `foundations` pathway |
| 2 | `bayes-rule` | `foundations` pathway |
| 2 | `normal-and-clt` | `foundations` pathway |
| 2 | `random-walks` | `foundations` pathway |
| 2 | `calculus` | entry |
| 2 | `python-basics` | entry |
| 2 | `order-statistics` | `foundations` pathway |

No concept is taught twice.

## Coverage

| Source | Used for | Left out |
| --- | --- | --- |
| Topics in Mathematics with Applications in Finance (18.S096) | Scope of the volatility, portfolio and option material. | Stochastic calculus proofs, interest rate models |

## Sources

- MIT OpenCourseWare, *Topics in Mathematics with Applications in Finance (18.S096)*: https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/
