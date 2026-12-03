# Breast-cancer-classification
Breast-cancer classification exercise: Decision Tree vs Random Forest on the Wisconsin Diagnostic dataset (scikit-learn)— not for clinical use.
# Breast Cancer Classification — Decision Tree vs Random Forest

Beginner ML exercise: use cell measurements to predict whether a sample is **malignant (1)** or **benign (0)**.

>  For learning only. This is the public Wisconsin Diagnostic Breast Cancer teaching dataset bundled with `scikit-learn`. **Not for diagnosis or clinical decisions.**

## Dataset

- **File:** `breast_cancer_students.csv`
- **Rows:** 569
- **Features (6):** `mean_radius`, `mean_texture`, `mean_perimeter`, `mean_area`, `mean_smoothness`, `mean_concavity`
- **Target:** `malignant` — `1 = malignant`, `0 = benign`
- **Class balance:** 357 benign (0) / 212 malignant (1)
- **Missing values:** None

## What this notebook does

1. Load + explore the CSV
2. Bar chart of benign vs malignant
3. Define `X` (6 measurements) and `y` (`malignant`)
4. Train/test split: `test_size=0.25, random_state=42, stratify=y`
   - Train: 426 rows
   - Test: 143 rows
5. Train a Decision Tree (`max_depth=3`)
6. Evaluate with accuracy, precision, recall, F1 + confusion matrix
7. Train a Random Forest (`n_estimators=100`)
8. Compare the two models
9. Bonus: Feature importance

## Results (on this test split)

| Model | Accuracy | Precision (1) | Recall (1) | F1 (1) |
| :--- | :--- | :--- | :--- | :--- |
| Decision Tree (depth 3) | 0.909 | 0.917 | 0.830 | 0.871 |
| **Random Forest (100 trees)** | **0.951** | **0.960** | **0.906** | **0.932** |

**Confusion matrix `[[TN, FP], [FN, TP]]`:**

Decision Tree:
[[86 4]
[ 9 44]]

Random Forest:
[[88 2]
[ 5 48]]

**Winner on this split:** Random Forest — higher accuracy *and* higher recall. It missed 5 cancers vs the tree's 9, with only 2 false alarms vs 4.

This does **not** mean it would generalize to clinical use.

## Feature Importance (Random Forest)

1. `mean_area` — 0.233
2. `mean_concavity` — 0.211
3. `mean_perimeter` — 0.207
4. `mean_radius` — 0.200
5. `mean_smoothness` — 0.075
6. `mean_texture` — 0.073

Importance ≠ causation. It just means the variable was most useful for splitting.

## Why recall matters here

- **False Negative** = model says benign (0) but truth is malignant (1) — a missed cancer.
- **False Positive** = model says malignant (1) but truth is benign (0) — unnecessary worry / tests.

In screening you want high recall to catch cancers, but also decent precision to avoid too many false alarms.





