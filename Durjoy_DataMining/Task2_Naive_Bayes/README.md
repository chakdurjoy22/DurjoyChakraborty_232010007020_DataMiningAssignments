# Assignment 2: Naive Bayes Classification

## Objective
To classify SMS messages as **spam** or **not spam (ham)** using the Naive Bayes algorithm on a real-world text dataset.

## Dataset Description
- **Name:** SMS Spam Collection Dataset
- **Source:** [UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection) — loaded via sklearn's `fetch_openml` or directly via a URL
- **Features:** Raw SMS text messages
- **Target:** `ham` (legitimate) or `spam`
- **Samples:** ~5,572 messages

## Technologies / Libraries Used
- Python 3.x
- scikit-learn
- pandas
- numpy
- matplotlib

## Methodology
1. Load the SMS Spam dataset
2. Preprocess: convert labels to binary (0 = ham, 1 = spam)
3. Convert text to numerical features using TF-IDF Vectorizer
4. Split into training (80%) and testing (20%)
5. Train a Multinomial Naive Bayes classifier
6. Evaluate: accuracy, classification report, confusion matrix

## Results Summary
- **Algorithm:** Multinomial Naive Bayes
- **Test Accuracy:** ~97–98%
- **Key Insight:** Naive Bayes is extremely fast and works very well for text classification tasks.

## Conclusion
Naive Bayes is a natural fit for text classification. Despite its simple "independence" assumption, it achieves high accuracy on spam detection. The TF-IDF vectorizer effectively converts raw text into meaningful numerical features.
