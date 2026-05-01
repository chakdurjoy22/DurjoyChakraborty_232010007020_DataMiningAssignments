# Assignment 3: K-Nearest Neighbors (KNN) on IRIS Dataset

## Objective
To classify iris flowers into 3 species using the K-Nearest Neighbors (KNN) algorithm, and to find the optimal value of K by comparing accuracies.

## Dataset Description
- **Source:** `sklearn.datasets.load_iris()` (built-in)
- **Samples:** 150 (50 per class)
- **Features:** 4 (sepal length, sepal width, petal length, petal width) — all in cm
- **Target Classes:**
  - 0: Setosa
  - 1: Versicolor
  - 2: Virginica

## Technologies / Libraries Used
- Python 3.x
- scikit-learn
- matplotlib
- numpy
- pandas

## Methodology
1. Load the IRIS dataset
2. Explore data (shape, features, class distribution)
3. Split into training (80%) and testing (20%)
4. Train KNN with different K values (1 to 15)
5. Record accuracy for each K
6. Plot K vs Accuracy graph
7. Train final model with optimal K
8. Evaluate using classification report and confusion matrix

## Results Summary
- **Best K Value:** 5 (typically)
- **Test Accuracy:** ~97–100%
- **Graph:** K vs Accuracy plot clearly shows the optimal K

## Conclusion
KNN is a simple but powerful algorithm for classification. On the IRIS dataset, it achieves near-perfect accuracy. Choosing the right K is critical — too small causes overfitting, too large causes underfitting. K=5 is generally a good sweet spot for this dataset.
