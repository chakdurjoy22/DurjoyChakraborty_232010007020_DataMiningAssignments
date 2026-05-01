# Assignment 1: Digit Recognition using Supervised Learning

## Objective
To recognize handwritten digits (0–9) using a supervised learning algorithm applied to the sklearn digits dataset.

## Dataset Description
- **Source:** `sklearn.datasets.load_digits()` (built-in)
- **Samples:** 1,797 images
- **Features:** 64 pixel values per image (8×8 grayscale grid, values 0–16)
- **Target:** Digit labels 0 through 9

## Technologies / Libraries Used
- Python 3.x
- scikit-learn
- matplotlib
- numpy

## Methodology
1. Load the digits dataset from sklearn
2. Explore data shape and visualize sample images
3. Split data into training (80%) and testing (20%) sets
4. Train a Support Vector Machine (SVM) classifier
5. Predict on the test set
6. Evaluate using accuracy score and classification report
7. Display confusion matrix

## Results Summary
- **Algorithm:** Support Vector Machine (SVM) with RBF kernel
- **Test Accuracy:** ~98%
- **Evaluation:** Classification report + Confusion matrix

## Conclusion
SVM performs excellently on the digits dataset, achieving ~98% accuracy. The model correctly classifies most handwritten digits, with minor confusion between visually similar digits like 4 & 9, or 3 & 8.
