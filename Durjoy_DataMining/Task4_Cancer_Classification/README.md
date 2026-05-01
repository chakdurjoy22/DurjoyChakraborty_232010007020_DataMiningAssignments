# Assignment 4: Cancer Dataset Classification with Confusion Matrix

## Objective
To classify breast tumors as **malignant** or **benign** using Logistic Regression, and to thoroughly analyze the confusion matrix to understand model performance in a medical context.

## Dataset Description
- **Source:** `sklearn.datasets.load_breast_cancer()` (built-in)
- **Samples:** 569
- **Features:** 30 numerical features computed from digitized images of cell nuclei (e.g., mean radius, texture, perimeter, area, smoothness, etc.)
- **Target:**
  - 0: Malignant (cancerous)
  - 1: Benign (non-cancerous)
- **Class Distribution:** 212 Malignant | 357 Benign

## Technologies / Libraries Used
- Python 3.x
- scikit-learn
- matplotlib
- numpy
- pandas

## Methodology
1. Load the breast cancer dataset
2. Explore data and class distribution
3. Scale features using StandardScaler
4. Split into training (80%) and testing (20%)
5. Train Logistic Regression classifier
6. Predict and evaluate
7. Plot and explain confusion matrix in detail

## Results Summary
- **Algorithm:** Logistic Regression
- **Test Accuracy:** ~96–98%
- **Key Metric:** Recall for malignant class is prioritized (we don't want to miss cancer cases)

## Confusion Matrix Explanation
| | Predicted Benign | Predicted Malignant |
|---|---|---|
| **Actual Benign** | True Negative (TN) | False Positive (FP) |
| **Actual Malignant** | False Negative (FN) | True Positive (TP) |

- **TP:** Correctly predicted malignant — most critical
- **TN:** Correctly predicted benign
- **FP:** Benign predicted as malignant — unnecessary worry for patient
- **FN:** Malignant predicted as benign — **most dangerous! Must minimize**

## Conclusion
Logistic Regression achieves high accuracy (~97%) on the breast cancer dataset. In medical diagnosis, minimizing False Negatives (missed cancer cases) is the top priority. The model shows high recall for the malignant class, making it practically useful.
