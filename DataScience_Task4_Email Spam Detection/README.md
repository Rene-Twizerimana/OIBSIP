# Task 4: Email Spam Detection Using NLP and Machine Learning

**OASIS INFOBYTE — Data Science Internship**

## Project objective
Build a supervised text-classification model that identifies email messages as spam or ham (legitimate), and compare four machine-learning classifiers using a consistent TF-IDF representation.

## Dataset
`data/spam_ham_dataset.csv`

- 5,171 original records and 4 columns.
- Labels: `ham` (0) and `spam` (1).
- Email content is stored in `text`.
- The dataset contains no missing values or exact duplicate rows. Repeated email text is deduplicated before splitting to reduce the risk of identical messages appearing in both training and test sets.
- After removing repeated email texts, 4,993 unique email messages remain.

## Methods
1. Data inspection, label consistency checks and duplicate-text handling.
2. Exploratory analysis of class counts and email length.
3. Stratified 80/20 train-test split.
4. TF-IDF with unigrams and bigrams.
5. Four classifiers: Multinomial Naive Bayes, Logistic Regression, Linear SVM and SGD Classifier.
6. Holdout evaluation using accuracy, precision, recall, F1 and ROC-AUC.
7. Three-fold stratified cross-validation on the training data.
8. Confusion matrices, ROC and precision-recall curves.
9. Model-term interpretation, false-positive/false-negative review, practical prediction and a small sensitivity check.

## Results
The Linear SVM achieved the highest mean cross-validation F1 and was selected as the final model.

| Model | Test accuracy | Test precision | Test recall | Test F1 | Test ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Linear SVM | 0.9800 | 0.9446 | 0.9898 | **0.9667** | 0.9986 |
| SGD Classifier | 0.9790 | 0.9444 | 0.9863 | 0.9649 | 0.9981 |
| Logistic Regression | 0.9630 | 0.8879 | 1.0000 | 0.9406 | 0.9966 |
| Multinomial Naive Bayes | 0.9369 | 0.8363 | 0.9761 | 0.9008 | 0.9820 |

Linear SVM mean three-fold cross-validation F1: **0.9689** (standard deviation 0.0046).

## Practical use
The notebook defines `predict_email(email_text)`, which accepts raw email text and returns a spam/ham prediction and a decision score for the selected Linear SVM. The complete TF-IDF-plus-classifier pipeline is saved as `outputs/email_spam_classifier.joblib`.

## Limitations
- The dataset may not represent current spam tactics, languages, regions or email platforms.
- Text-only predictors omit sender reputation, URLs, attachments, headers and authentication signals.
- Deduplication reduces leakage risk but may remove repeated-message patterns that occur in real inboxes.
- A single holdout split and cross-validation do not replace prospective testing on future emails.
- The sensitivity check is limited and is not comprehensive adversarial or operational stress testing.
- False positives and false negatives have different costs; the appropriate operating threshold depends on the use case.
- Influential terms are model associations, not causal explanations.

## Files
- `04_Email_Spam_Detection.ipynb` — executed project notebook with code, outputs and observation notes.
- `data/spam_ham_dataset.csv` — source dataset.
- `outputs/` — model metrics, evaluation plots, important terms, error examples, robustness results and saved model.

## Reproducibility
The notebook uses Python and common libraries: pandas, NumPy, Matplotlib, Seaborn and scikit-learn. In Google Colab, upload `spam_ham_dataset.csv` if it is not already available in the notebook's working directory, then run the cells from top to bottom.
