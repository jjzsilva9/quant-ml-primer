# Course plan: Probability for Problem Solving

- **Slug:** `probability-problems` · **Pathways:** `quantitative-research`, `machine-learning-research`, `applied-ml-and-vision`
- **Level:** intermediate · **Time:** ~7 h · **Status:** verified
- **Prerequisites:** none
- **Assumes:** `python-basics`, `calculus`
- **Revisits:** none
- **Teaches:** `counting-methods`, `conditional-probability`, `bayes-rule`, `expectation`, `conditional-expectation`, `variance-covariance`, `first-step-analysis`, `random-walks`, `common-distributions`, `normal-and-clt`, `bivariate-normal`, `order-statistics`

## Module 01: Counting and conditioning

1. **Count the complement** (14 min). Teaches `counting-methods`.
   - Objectives: Choose between ordered and unordered counting; Use complements and inclusion-exclusion
   - Interactive: opens with a problem; 3 quizzes; exercises `pp-any-match`
2. **Condition on what you learned** (15 min). Teaches `conditional-probability`.
   - Objectives: Condition by restricting the sample space; Split a hard probability into cases
   - Interactive: opens with a problem; 3 quizzes
3. **Bayes' rule in odds form** (15 min). Teaches `bayes-rule`.
   - Objectives: Update a probability using a likelihood ratio; Combine several pieces of evidence quickly
   - Interactive: opens with a problem; 3 quizzes; exercises `pp-posterior`

## Module 02: Expectation and random walks

1. **Break it into indicators** (14 min). Teaches `expectation`.
   - Objectives: Write a count as a sum of indicators; Use linearity without checking independence
   - Interactive: opens with a problem; 3 quizzes; exercises `pp-first-special`
2. **Average within cases first** (15 min). Teaches `conditional-expectation`, `variance-covariance`.
   - Objectives: Compute a mean by conditioning; Split variance into within-case and between-case parts
   - Interactive: opens with a problem; 3 quizzes
3. **Write one equation per state** (16 min). Teaches `first-step-analysis`.
   - Objectives: Identify the states a process can be in; Solve for an expected waiting time
   - Interactive: opens with a problem; 3 quizzes; exercises `pp-pattern-wait`
4. **Random walks and stopping** (16 min). Teaches `random-walks`.
   - Objectives: Solve ruin problems for fair and biased walks; Use a martingale to find hitting probabilities and times
   - Interactive: opens with a problem; 3 quizzes; exercises `pp-ruin`

## Module 03: Distributions you should know cold

1. **Recognise the distribution** (15 min). Teaches `common-distributions`.
   - Objectives: Match a random process to a named distribution; Use memorylessness and Poisson approximation
   - Interactive: opens with a problem; 3 quizzes
2. **Standardise and approximate** (15 min). Teaches `normal-and-clt`.
   - Objectives: Turn a sum into a z-score; Say when the normal approximation fails
   - Interactive: opens with a problem; 3 quizzes
3. **Correlated normals** (16 min). Teaches `bivariate-normal`.
   - Objectives: Construct two normals with a chosen correlation; Find a conditional mean and a sign probability
   - Interactive: opens with a problem; 4 quizzes; exercises `pp-conditional-normal`
4. **Maximums, minimums and ranks** (14 min). Teaches `order-statistics`.
   - Objectives: Derive the distribution of a maximum; Use symmetry to answer rank questions without integrals
   - Interactive: opens with a problem; 3 quizzes; exercises `pp-expected-max`

## Tests

- **Check: counting and conditioning**: 6 questions
- **Check: distributions**: 7 questions
- **Check: expectation and random walks**: 7 questions
- **Mock test: probability**: 15 questions

## Glossary

Indicator variable, Linearity of expectation, Likelihood ratio, Tower rule, Martingale, Optional stopping, Memoryless, Order statistic, Central limit theorem.
