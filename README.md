# Gamma-Ray Event Classification (MAGIC Telescope)

Comparing 10 statistical learning models to tell gamma-ray signals apart from hadron background noise in telescope data.

**Team project** for Data Mining & Statistical Learning, University of Central Oklahoma (Spring 2026), with Carlota Martinez and Deepak Kethavarapu.

## The problem
The MAGIC telescope records particle showers in the atmosphere. Most are background noise from hadrons; the interesting ones come from gamma rays. The goal was to classify each event as **gamma** or **hadron** from 10 image features (shower length, width, size, concentration, asymmetry, angle and distance).

## Data
- [MAGIC Gamma Telescope dataset](https://archive.ics.uci.edu/dataset/159/magic+gamma+telescope) (UCI Machine Learning Repository)
- 19,020 events, 10 continuous features, no missing values
- Class imbalance: 64.8% gamma, 35.2% hadron
- 70/30 train/test split (13,314 / 5,706 events)

## Methods
| Group | Models |
|---|---|
| Linear / parametric | Logistic regression, LDA, QDA, Elastic net logistic regression |
| Distance / kernel | KNN (k tuned over 1–20), SVM with RBF kernel |
| Tree-based | Classification tree, pruned tree, Bagging, Random forest, Gradient boosting |

- Features standardized for KNN using training-set parameters only, to avoid test-set leakage
- Elastic net tuned with 10-fold cross-validation over α from 0 to 1
- Tree pruned using cross-validation
- Models compared on accuracy, **sensitivity** and **specificity**, since accuracy alone is misleading with a 65/35 imbalance

## Results
| Model | Accuracy | Sensitivity | Specificity |
|---|---|---|---|
| **Boosting** | **88.0%** | 94.3% | 76.3% |
| Random forest | 87.9% | 94.2% | 76.4% |
| Bagging | 87.4% | 93.6% | 75.9% |
| SVM (RBF) | 86.5% | 95.2% | 70.2% |
| KNN (k = 7) | 83.9% | 94.7% | 63.8% |
| Classification tree | 81.7% | 88.3% | 69.4% |
| Logistic regression | 79.9% | 90.6% | 60.1% |
| Elastic net | 79.9% | 90.6% | 60.0% |
| LDA | 79.0% | 91.4% | 55.9% |
| QDA | 78.1% | 93.7% | 49.1% |

**Key findings**
- Ensemble tree methods performed best, at about 88% accuracy.
- Every model found gamma events easier to identify than hadrons. Ensembles handled the imbalance best, raising specificity from about 60% (logistic regression) to 76%.
- Shower length (`fLength`) and width (`fWidth`) were the most important features in the random forest.

## Tools
R: `MASS`, `class`, `e1071`, `glmnet`, `tree`, `randomForest`, `gbm`

## Files
- `analysis.Rmd`: full code
- `report.pdf`: final report
