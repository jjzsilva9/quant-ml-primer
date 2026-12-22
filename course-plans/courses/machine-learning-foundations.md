# Course plan: Machine Learning Foundations

- **Slug:** `machine-learning-foundations` · **Pathways:** `quantitative-research`, `machine-learning-research`, `applied-ml-and-vision`
- **Level:** intermediate · **Time:** ~6 h · **Status:** verified
- **Prerequisites:** `statistical-inference`
- **Assumes:** `estimators`, `ols-regression`, `regularised-regression`, `variance-covariance`, `conditional-probability`, `matrix-algebra`, `calculus`, `python-basics`, `ml-vocabulary`
- **Revisits:** `confidence-intervals`
- **Teaches:** `eigenvalues-svd`, `pca`, `gradient-descent`, `bias-variance`, `logistic-regression`, `trees-and-forests`, `gradient-boosting`, `validation-and-leakage`, `classification-metrics`

## Module 01: The maths underneath

1. **What a matrix does to space** (16 min). Teaches `eigenvalues-svd`.
   - Objectives: Compute eigenvalues of a small matrix quickly; Relate singular values, rank and conditioning
   - Interactive: opens with a problem; 4 quizzes
2. **Principal components** (14 min). Teaches `pca`.
   - Objectives: Compute PCA through the SVD; Explain when PCA discards useful information
   - Interactive: opens with a problem; 3 quizzes; exercises `ml-pca`; recalls `ols-regression`
3. **Why gradient descent zigzags** (16 min). Teaches `gradient-descent`.
   - Objectives: Find the largest stable step size for a quadratic; Explain the effect of conditioning and batch size
   - Interactive: opens with a problem; 3 quizzes; exercises `ml-gd`

## Module 02: Models worth knowing by heart

1. **Diagnose a model from two numbers** (15 min). Teaches `bias-variance`.
   - Objectives: Separate underfitting from overfitting; Predict which changes will help
   - Interactive: opens with a problem; 3 quizzes; recalls `estimators`
2. **Logistic regression from scratch** (15 min). Teaches `logistic-regression`.
   - Objectives: Interpret coefficients as log-odds; Derive the gradient of cross-entropy
   - Interactive: opens with a problem; 3 quizzes; exercises `ml-logistic-grad`
3. **Trees and random forests** (14 min). Teaches `trees-and-forests`.
   - Objectives: Compute the gain of a split; Explain what bagging and feature sampling each do
   - Interactive: opens with a problem; 3 quizzes
4. **Gradient boosting** (15 min). Teaches `gradient-boosting`.
   - Objectives: Run two rounds of boosting by hand; Compare boosting with random forests
   - Interactive: opens with a problem; 3 quizzes; exercises `ml-boost`

## Module 03: Evaluation that holds up

1. **Too good to be true** (15 min). Teaches `validation-and-leakage`.
   - Objectives: Pick a split for grouped or time-ordered data; Recognise common forms of leakage
   - Interactive: opens with a problem; 3 quizzes; exercises `ml-group-folds`; recalls `confidence-intervals`
2. **Pick the metric that matches the cost** (16 min). Teaches `classification-metrics`.
   - Objectives: Choose between ROC and precision-recall views; Turn costs into a decision threshold
   - Interactive: opens with a problem; 3 quizzes; exercises `ml-auc`

## Tests

- **Check: the maths underneath**: 6 questions
- **Mock test: machine learning foundations**: 15 questions
- **Check: models**: 7 questions

## Glossary

Eigenvector, Condition number, Cross-entropy, Bagging, Out-of-bag error, Leakage, Calibration, AUC, Double descent.
