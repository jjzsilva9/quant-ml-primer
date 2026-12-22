# Course plan: Deep Learning in Depth

- **Slug:** `deep-learning-in-depth` · **Pathways:** `machine-learning-research`, `applied-ml-and-vision`
- **Level:** advanced · **Time:** ~7 h · **Status:** verified
- **Prerequisites:** `machine-learning-foundations`
- **Assumes:** `gradient-descent`, `logistic-regression`, `bias-variance`, `eigenvalues-svd`, `expectation`, `variance-covariance`, `matrix-algebra`, `calculus`, `python-basics`, `ml-vocabulary`
- **Revisits:** `validation-and-leakage`
- **Teaches:** `backpropagation`, `optimisers`, `normalisation-residuals`, `attention`, `transformers`, `sequence-models`, `self-supervised-learning`, `diffusion-models`, `reinforcement-learning`

## Module 01: Why training works, or doesn't

1. **Backpropagation by hand** (16 min). Teaches `backpropagation`.
   - Objectives: Derive the gradient of a linear layer in matrix form; Explain vanishing and exploding gradients
   - Interactive: opens with a problem; 3 quizzes; exercises `dl-backprop`
2. **SGD, Adam and weight decay** (15 min). Teaches `optimisers`.
   - Objectives: Write the Adam update from memory; Explain decoupled weight decay and warm-up
   - Interactive: opens with a problem; 3 quizzes; exercises `dl-adam`
3. **Keep the signal at a sensible size** (15 min). Teaches `normalisation-residuals`.
   - Objectives: Derive the variance-preserving initialisation; Compare batch and layer normalisation
   - Interactive: opens with a problem; 3 quizzes

## Module 02: Attention and sequence models

1. **Attention as a soft lookup** (17 min). Teaches `attention`.
   - Objectives: Compute scaled dot-product attention by hand; Explain the scaling factor and the causal mask
   - Interactive: opens with a problem; 3 quizzes; exercises `dl-attention`; recalls `validation-and-leakage`
2. **Count the cost of a transformer** (16 min). Teaches `transformers`.
   - Objectives: Estimate parameters and attention cost; Explain positional information and caching
   - Interactive: opens with a problem; 3 quizzes
3. **Which sequence model, and when** (14 min). Teaches `sequence-models`.
   - Objectives: Compare sequence models on cost, memory and data needs; Defend a simple baseline
   - Interactive: opens with a problem; 3 quizzes

## Module 03: Learning without labels

1. **Make your own labels** (15 min). Teaches `self-supervised-learning`.
   - Objectives: Write the contrastive loss; Explain collapse and how methods avoid it
   - Interactive: opens with a problem; 3 quizzes; exercises `dl-infonce`
2. **Learn to remove noise** (16 min). Teaches `diffusion-models`.
   - Objectives: Derive the closed form of the forward process; Compare VAEs, GANs and diffusion
   - Interactive: opens with a problem; 3 quizzes
3. **Learning from reward** (17 min). Teaches `reinforcement-learning`.
   - Objectives: Apply one Q-learning update; Derive the policy gradient and explain baselines
   - Interactive: opens with a problem; 4 quizzes; exercises `dl-qlearning`

## Tests

- **Check: attention and sequences**: 6 questions
- **Mock test: deep learning**: 14 questions
- **Check: training dynamics**: 6 questions

## Glossary

Jacobian, Gradient checkpointing, AdamW, KV cache, Collapse, Score, Advantage, Baseline, Receptive field.
