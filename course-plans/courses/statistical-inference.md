# Course plan: Statistical Inference and Regression

- **Slug:** `statistical-inference` · **Pathways:** `quantitative-research`, `machine-learning-research`, `applied-ml-and-vision`
- **Level:** intermediate · **Time:** ~6 h · **Status:** verified
- **Prerequisites:** `probability-problems`
- **Assumes:** `expectation`, `variance-covariance`, `normal-and-clt`, `conditional-probability`, `matrix-algebra`, `python-basics`
- **Revisits:** `bayes-rule`
- **Teaches:** `estimators`, `confidence-intervals`, `hypothesis-tests`, `multiple-testing`, `ols-regression`, `regression-diagnostics`, `regularised-regression`, `experiment-design`, `experiment-pitfalls`

## Module 01: Estimation and testing

1. **What makes an estimate good** (15 min). Teaches `estimators`.
   - Objectives: Decompose mean squared error into bias and variance; Derive a maximum likelihood estimate
   - Interactive: opens with a problem; 3 quizzes; recalls `expectation`
2. **Intervals and the bootstrap** (14 min). Teaches `confidence-intervals`.
   - Objectives: Build and interpret a confidence interval; Use the bootstrap when no formula is available
   - Interactive: opens with a problem; 3 quizzes; exercises `si-bootstrap`
3. **Tests, power and many tries** (16 min). Teaches `hypothesis-tests`, `multiple-testing`.
   - Objectives: Interpret p-values and power; Correct for multiple tests
   - Interactive: opens with a problem; 3 quizzes; exercises `si-bh`; recalls `bayes-rule`

## Module 02: Linear regression

1. **Least squares is a projection** (16 min). Teaches `ols-regression`.
   - Objectives: Derive the OLS solution from orthogonality; Relate slope, correlation and R squared
   - Interactive: opens with a problem; 3 quizzes; exercises `si-ols`
2. **When regression misleads** (16 min). Teaches `regression-diagnostics`.
   - Objectives: Predict the direction of omitted-variable bias; Diagnose collinearity and dependent errors
   - Interactive: opens with a problem; 3 quizzes
3. **Ridge and lasso** (16 min). Teaches `regularised-regression`.
   - Objectives: Compare how ridge and lasso shrink a coefficient; Choose between them for a given dataset
   - Interactive: opens with a problem; 3 quizzes; exercises `si-ridge`

## Module 03: Experiments

1. **How many users do you need?** (15 min). Teaches `experiment-design`.
   - Objectives: Compute a sample size for a two-group test; Explain what randomisation provides
   - Interactive: opens with a problem; 3 quizzes; exercises `si-sample-size`
2. **How good experiments go wrong** (16 min). Teaches `experiment-pitfalls`.
   - Objectives: Explain why peeking raises false positives; Reduce variance using pre-experiment data
   - Interactive: opens with a problem; 3 quizzes

## Tests

- **Check: estimation and testing**: 6 questions
- **Check: regression**: 7 questions
- **Mock test: statistics and regression**: 14 questions

## Glossary

Bias, Standard error, Bootstrap, Power, False discovery rate, Variance inflation factor, Attenuation, CUPED, Minimum detectable effect.
