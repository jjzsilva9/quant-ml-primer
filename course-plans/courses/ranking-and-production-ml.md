# Course plan: Ranking and Production ML

- **Slug:** `ranking-and-production-ml` · **Pathways:** `applied-ml-and-vision`
- **Level:** intermediate · **Time:** ~6 h · **Status:** verified
- **Prerequisites:** `statistical-inference`, `machine-learning-foundations`, `deep-learning-in-depth`
- **Assumes:** `logistic-regression`, `gradient-boosting`, `classification-metrics`, `validation-and-leakage`, `eigenvalues-svd`, `experiment-design`, `experiment-pitfalls`, `self-supervised-learning`, `python-basics`, `ml-vocabulary`
- **Revisits:** `hypothesis-tests`
- **Teaches:** `embedding-retrieval`, `ranking-metrics`, `learning-to-rank`, `feedback-bias`, `ml-pipelines`, `drift-monitoring`, `safe-rollout`, `ml-system-design`

## Module 01: Recommendation and ranking

1. **From millions of items to hundreds** (16 min). Teaches `embedding-retrieval`.
   - Objectives: Explain the two-stage design; Train retrieval with sampled negatives
   - Interactive: opens with a problem; 4 quizzes; recalls `eigenvalues-svd`
2. **Measure the order** (14 min). Teaches `ranking-metrics`.
   - Objectives: Compute NDCG by hand; Choose an offline ranking metric
   - Interactive: opens with a problem; 3 quizzes; exercises `rp-ndcg`
3. **Train the ranker** (16 min). Teaches `learning-to-rank`.
   - Objectives: Compare pointwise and pairwise objectives; Combine several predicted outcomes into a score
   - Interactive: opens with a problem; 3 quizzes; exercises `rp-pairwise`
4. **The data watches itself** (15 min). Teaches `feedback-bias`.
   - Objectives: Correct clicks for position; Explain why a system needs exploration
   - Interactive: opens with a problem; 3 quizzes; exercises `rp-ips`

## Module 02: Keep it working

1. **Same code, same features** (16 min). Teaches `ml-pipelines`.
   - Objectives: Find and prevent training-serving skew; List what must be versioned
   - Interactive: opens with a problem; 4 quizzes
2. **Notice before users do** (15 min). Teaches `drift-monitoring`.
   - Objectives: Distinguish kinds of drift; Monitor when labels arrive late
   - Interactive: opens with a problem; 3 quizzes; exercises `rp-psi`; recalls `hypothesis-tests`
3. **Launch in small steps** (13 min). Teaches `safe-rollout`.
   - Objectives: Order the stages of a rollout; Define rollback conditions in advance
   - Interactive: opens with a problem; 3 quizzes

## Module 03: System design

1. **Give the problem a shape** (15 min). Teaches `ml-system-design`.
   - Objectives: Turn a vague request into a defined ML problem; Budget time across a design discussion
   - Interactive: opens with a problem; 3 quizzes
2. **Worked example: a short-video feed** (18 min). Teaches nothing new; it applies the course.
   - Objectives: Carry a design from goal to monitoring; Defend the main trade-offs
   - Interactive: opens with a problem; 3 quizzes; recalls `validation-and-leakage`

## Tests

- **Check: production**: 6 questions
- **Mock test: ranking and production ML**: 14 questions
- **Check: ranking**: 6 questions

## Glossary

Two-tower model, Retrieval, Cold start, NDCG, Position bias, Inverse propensity weighting, Training-serving skew, Point-in-time join, Idempotent, Canary, Shadow mode.
