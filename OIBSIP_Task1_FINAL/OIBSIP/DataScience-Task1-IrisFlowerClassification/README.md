# 🌸 Iris Flower Classification

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Rene-Twizerimana/OIBSIP/blob/main/DataScience-Task1-IrisFlowerClassification/Rene_Twizerimana_Task1.ipynb)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange)

**Oasis Infobyte Data Science Internship (OIBSIP) - Task 1**
**Author:** Rene Twizerimana

## 1. Problem statement
Predict the species of an iris flower (*setosa*, *versicolor* or *virginica*) from four measurements: sepal length, sepal width, petal length and petal width (all in cm).

- **Type:** multiclass classification (3 classes)
- **Data:** the classic Iris dataset (Fisher, 1936), loaded with `sklearn.datasets.load_iris()` - 150 flowers, 50 per species, no missing values

## 2. Results at a glance

| Metric (final model on the held-out test set, 30 flowers) | Value |
|---|---|
| **Selected model** | **SVM, RBF kernel (`C=1`, `gamma=0.1`)** |
| Test accuracy | **96.7 %** (29 / 30 correct) |
| 95 % confidence interval (Wilson) | 83.3 % - 99.4 % |
| Macro F1-score | 0.967 |
| ROC-AUC (one-vs-rest) | 0.993 |
| Cross-validated accuracy (5-fold, training set) | 97.5 % |

### Model comparison

| Model | Test accuracy | CV accuracy, 5x10 repeated (mean ± std) |
|---|---|---|
| **SVM (RBF)** | **0.967** | **0.962 ± 0.031** |
| Logistic Regression | 0.933 | 0.953 ± 0.035 |
| K-Nearest Neighbours | 0.933 | 0.951 ± 0.028 |
| Random Forest | 0.900 | 0.951 ± 0.034 |
| Decision Tree | 0.933 | 0.939 ± 0.040 |

> **Reading these numbers honestly:** with 30 test flowers, one mistake equals 3.3 percentage points, and the gaps between the top models are smaller than their cross-validation standard deviation. The SVM is selected because it ranked first in both repeated cross-validation and tuned grid search - **not** because of a single lucky test split. The model was chosen by cross-validation on the training data; the test set was used once at the end.

## 3. Key findings
1. **Clean, balanced data:** no missing values, 50 / 50 / 50 classes.
2. **Petal length and width are the key predictors.** Petal features alone reach the same cross-validated accuracy as all four features (95.3 %); petal length by itself reaches 94.7 %. Sepal features alone reach only 81.3 %.
3. **Setosa is perfectly separable;** every observed error is a versicolor ↔ virginica confusion.
4. The single test error is a borderline versicolor (6.7 / 3.0 / 5.0 / 1.7 cm) predicted as virginica with only about 60 % confidence, which lies inside the species' overlap zone.

## 4. Visual highlights

| Pairwise relationships | Feature relevance |
|---|---|
| ![pairplot](figures/02_pairplot.png) | ![relevance](figures/05_feature_relevance.png) |

| Cross-validated model comparison | Final confusion matrix |
|---|---|
| ![cv](figures/07_cv_comparison.png) | ![cm](figures/08_final_confusion_matrix.png) |

![decision regions](figures/09_decision_boundary.png)

## 5. Methodology
| Step | What was done |
|---|---|
| EDA | Shape, dtypes, nulls, duplicates, descriptive statistics, class balance, IQR outlier check |
| Visualisation | Pairplot by species, box plots per feature, correlation heatmap |
| Feature analysis | ANOVA F-score, mutual information, random-forest importance, plus a feature-subset ablation study |
| Split | 80 / 20, stratified, `random_state=42` |
| Models | Logistic Regression, KNN, Decision Tree, Random Forest, SVM (RBF) - each in a `Pipeline` so scaling never leaks test information |
| Evaluation | Accuracy, macro-F1, confusion matrix, classification report, ROC-AUC; 5-fold × 10-repeat stratified cross-validation |
| Tuning | `GridSearchCV` (5-fold) on the training set only |
| Selection | Best cross-validated score, ties resolved in favour of the simpler model - never by test score |
| Extras | Wilson confidence interval, error analysis, decision-region plot, saved model + `predict_species()` helper |

## 6. How to run
### Option A - Google Colab (recommended)
Click the **Open in Colab** badge at the top, then choose **Runtime ▸ Run all**. Nothing needs installing and no files need uploading.

### Option B - locally
```bash
git clone https://github.com/Rene-Twizerimana/OIBSIP.git
cd OIBSIP/DataScience-Task1-IrisFlowerClassification
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Rene_Twizerimana_Task1.ipynb
```

## 7. Using the saved model
```python
import joblib, pandas as pd

bundle = joblib.load("iris_best_model.joblib")
flower = pd.DataFrame([[5.9, 2.8, 4.3, 1.3]], columns=bundle["features"])
proba = bundle["model"].predict_proba(flower)[0]
print(dict(zip(bundle["classes"], proba.round(3))))
```
> The model file was saved with scikit-learn 1.6.1. Loading it with a different version may print a version warning; for exact results use `pip install scikit-learn==1.6.1`.

The notebook also defines `predict_species(sepal_length, sepal_width, petal_length, petal_width)`, which returns the species and the class probabilities.

## 8. Repository contents
```
DataScience-Task1-IrisFlowerClassification/
├── Rene_Twizerimana_Task1.ipynb   # full analysis (executed, with outputs)
├── README.md                      # this file
├── requirements.txt               # dependencies
├── iris_best_model.joblib         # trained model (SVM, refit on all 150 flowers)
└── figures/                       # all charts produced by the notebook
```

## 9. Limitations and next steps
- Iris is a small, clean benchmark; real-world data would bring noise, missing values and drift.
- The test set is tiny (30), so the test accuracy carries wide uncertainty (see the interval above).
- The model can only output the three species it was trained on.
- Next steps: wrap `predict_species()` in a Streamlit / FastAPI app, add a confidence threshold that routes uncertain predictions to manual review, and monitor input distributions after deployment.

## 10. Reproducibility
All random operations use `random_state=42`. The results in the notebook were produced in Google Colab (Python 3.13, scikit-learn 1.6.1, pandas 2.2). Other library versions can differ slightly in the third decimal.

---
*Built for the Oasis Infobyte Data Science Internship. Feedback is welcome.*
