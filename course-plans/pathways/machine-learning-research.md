# Pathway plan: Machine learning research

- **Slug:** `machine-learning-research`
- **Goal:** Derive and implement modern architectures, explain why a model fails, and design an evaluation that would survive a sceptical reviewer.
- **Depth:** solid · **Level:** advanced · **Time:** ~14 h
- **Audience:** a computer science graduate who has trained models before and wants to solve problems quickly and explain the reasoning.
- **Entry knowledge (`entry_assumes`):** `python-basics`, `calculus`, `matrix-algebra`, `ml-vocabulary`
- **Builds on:** `foundations`
- **Strands:** Machine learning, Noisy data
- **Notation:** $\mathbb{E}$, $\operatorname{Var}$, $\operatorname{Cov}$; $\hat\theta$ for an estimate; $X$ is $n\times d$ with one row per example; $\ln$ is the natural log.
- **Approved:** delegated. The owner asked for a reasonable set of pathways without reviewing each plan.
- **Deviation from the guidelines:** courses are 5 to 7 hours and not 8 to 20, so that a pathway fits into a few weeks. Breadth inside a topic was cut before exercises and tests.

## Status

| Step | Course | Strand | Hours | Status | Shared with |
| --- | --- | --- | --- | --- | --- |
| 1 | `deep-learning-in-depth` | ml | 7 | verified | applied-ml-and-vision |
| 2 | `noisy-market-data` | data | 7 | verified | quantitative-research |

## Courses

### 1. `deep-learning-in-depth`: Deep Learning in Depth
- **Why here:** Backpropagation to transformers, diffusion and reinforcement learning, each built by hand once. Also in Applied ML and computer vision.
- **Prerequisites:** `machine-learning-foundations`
- **Teaches:** `backpropagation`, `optimisers`, `normalisation-residuals`, `attention`, `transformers`, `sequence-models`, `self-supervised-learning`, `diffusion-models`, `reinforcement-learning`
- **Assumes:** `gradient-descent`, `logistic-regression`, `bias-variance`, `eigenvalues-svd`, `expectation`, `variance-covariance`, `matrix-algebra`, `calculus`, `python-basics`, `ml-vocabulary`
- **Modules:** Why training works, or doesn't; Attention and sequence models; Learning without labels
- **Tests:** Check: attention and sequences, Mock test: deep learning, Check: training dynamics
- **Course plan:** `course-plans/courses/deep-learning-in-depth.md`

### 2. `noisy-market-data`: Modelling Noisy Market Data
- **Why here:** A hard test of everything so far: weak signals, drift and overfitted backtests. Also in Quantitative research.
- **Prerequisites:** `machine-learning-foundations`
- **Teaches:** `returns-and-tails`, `stationarity`, `volatility-modelling`, `information-coefficient`, `signal-construction`, `portfolio-construction`, `walk-forward-testing`, `transaction-costs`, `backtest-overfitting`
- **Assumes:** `estimators`, `confidence-intervals`, `multiple-testing`, `ols-regression`, `regression-diagnostics`, `regularised-regression`, `validation-and-leakage`, `bias-variance`, `eigenvalues-svd`, `variance-covariance`, `normal-and-clt`, `python-basics`
- **Modules:** What market data looks like; From a weak signal to a strategy; Backtests you can believe
- **Tests:** Mock test: noisy market data, Check: returns and volatility, Check: signals and portfolios
- **Course plan:** `course-plans/courses/noisy-market-data.md`

## Ledger check

| Step | Assumes / revisits | Satisfied by |
| --- | --- | --- |
| 1 | `gradient-descent` | `foundations` pathway |
| 1 | `logistic-regression` | `foundations` pathway |
| 1 | `bias-variance` | `foundations` pathway |
| 1 | `eigenvalues-svd` | `foundations` pathway |
| 1 | `expectation` | `foundations` pathway |
| 1 | `variance-covariance` | `foundations` pathway |
| 1 | `matrix-algebra` | entry |
| 1 | `calculus` | entry |
| 1 | `python-basics` | entry |
| 1 | `ml-vocabulary` | entry |
| 1 | `validation-and-leakage` | `foundations` pathway |
| 2 | `estimators` | `foundations` pathway |
| 2 | `confidence-intervals` | `foundations` pathway |
| 2 | `multiple-testing` | `foundations` pathway |
| 2 | `ols-regression` | `foundations` pathway |
| 2 | `regression-diagnostics` | `foundations` pathway |
| 2 | `regularised-regression` | `foundations` pathway |
| 2 | `validation-and-leakage` | `foundations` pathway |
| 2 | `bias-variance` | `foundations` pathway |
| 2 | `eigenvalues-svd` | `foundations` pathway |
| 2 | `variance-covariance` | `foundations` pathway |
| 2 | `normal-and-clt` | `foundations` pathway |
| 2 | `python-basics` | entry |
| 2 | `gradient-boosting` | `foundations` pathway |

No concept is taught twice.

## Coverage

| Source | Used for | Left out |
| --- | --- | --- |
| Understanding Deep Learning | Scope and order of the deep learning material. | GANs, normalising flows, graph networks |
| Topics in Mathematics with Applications in Finance (18.S096) | Scope of the volatility, portfolio and option material. | Stochastic calculus proofs, interest rate models |

## Sources

- Simon J. D. Prince, *Understanding Deep Learning*: https://udlbook.github.io/udlbook/
- MIT OpenCourseWare, *Topics in Mathematics with Applications in Finance (18.S096)*: https://ocw.mit.edu/courses/18-s096-topics-in-mathematics-with-applications-in-finance-fall-2013/
