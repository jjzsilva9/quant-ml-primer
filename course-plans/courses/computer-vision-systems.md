# Course plan: Computer Vision Systems

- **Slug:** `computer-vision-systems` · **Pathways:** `applied-ml-and-vision`
- **Level:** intermediate · **Time:** ~6 h · **Status:** verified
- **Prerequisites:** `machine-learning-foundations`, `deep-learning-in-depth`
- **Assumes:** `classification-metrics`, `validation-and-leakage`, `logistic-regression`, `matrix-algebra`, `bivariate-normal`, `attention`, `python-basics`, `ml-vocabulary`
- **Revisits:** `bias-variance`
- **Teaches:** `box-overlap`, `detection-metrics`, `detector-design`, `vision-data`, `camera-models`, `homographies`, `state-estimation`, `multi-object-tracking`, `edge-deployment`

## Module 01: Detection

1. **One object, many boxes** (15 min). Teaches `box-overlap`.
   - Objectives: Compute intersection over union; Implement non-maximum suppression and know when it fails
   - Interactive: opens with a problem; 3 quizzes; exercises `cv-nms`
2. **Score a detector** (16 min). Teaches `detection-metrics`.
   - Objectives: Compute average precision by hand; Choose metrics that match the product
   - Interactive: opens with a problem; 3 quizzes; exercises `cv-ap`; recalls `classification-metrics`
3. **How detectors differ** (16 min). Teaches `detector-design`.
   - Objectives: Explain the imbalance problem and focal loss; Compare dense detectors with transformer detectors
   - Interactive: opens with a problem; 4 quizzes; recalls `attention`
4. **Improve the data first** (15 min). Teaches `vision-data`.
   - Objectives: Turn an error analysis into a data plan; Plan for domain shift
   - Interactive: opens with a problem; 3 quizzes; recalls `bias-variance`

## Module 02: From pixels to the world

1. **The pinhole camera** (16 min). Teaches `camera-models`.
   - Objectives: Convert between pixels, metres and depth; Explain what calibration estimates
   - Interactive: opens with a problem; 4 quizzes; exercises `cv-project`
2. **Flat surfaces are special** (15 min). Teaches `homographies`.
   - Objectives: Explain when a homography is exact; Estimate one from point pairs
   - Interactive: opens with a problem; 3 quizzes; exercises `cv-homography`

## Module 03: Tracking and deployment

1. **Trust the model or the measurement?** (16 min). Teaches `state-estimation`.
   - Objectives: Perform a one-dimensional Kalman update; Tune process and measurement noise
   - Interactive: opens with a problem; 3 quizzes; exercises `cv-kalman`; recalls `bivariate-normal`
2. **Which box is which object?** (15 min). Teaches `multi-object-tracking`.
   - Objectives: Set up association as an assignment problem; Compare tracking metrics
   - Interactive: opens with a problem; 3 quizzes; exercises `cv-associate`
3. **Fit it on the device** (16 min). Teaches `edge-deployment`.
   - Objectives: Separate latency from throughput; Explain quantisation and its risks
   - Interactive: opens with a problem; 4 quizzes

## Tests

- **Check: detection**: 6 questions
- **Check: geometry and tracking**: 7 questions
- **Mock test: computer vision systems**: 14 questions

## Glossary

IoU, NMS, mAP, Focal loss, Intrinsics, Extrinsics, Homography, RANSAC, Kalman gain, Identity switch, Quantisation.
