# Iris Flower Classification

**Oasis Infobyte Data Science Internship (OIBSIP) — Task 1**

**Author:** Rene Twizerimana

## 1. Project Overview

This project develops a machine learning model to classify iris flowers into three species: Setosa, Versicolor and Virginica, using four measurements: sepal length, sepal width, petal length and petal width.

## 2. Dataset

- **Dataset:** Iris Dataset (Fisher, 1936)
- **Source:** `sklearn.datasets.load_iris()`
- **Observations:** 150
- **Features:** 4 numerical features
- **Target:** 3 flower species
- **Class distribution:** 50 observations per species
- **Missing values:** None

One duplicate observation and four mild outliers identified through the IQR method were retained because they were considered legitimate observations.

## 3. Methodology

The project followed these steps:

1. Data loading, inspection and exploratory analysis.
2. Data visualisation using pairplots, boxplots and correlation heatmaps.
3. Feature analysis using ANOVA F-scores, mutual information and Random Forest importance.
4. Stratified 80:20 train-test split (120 training and 30 test observations).
5. Feature standardisation within machine learning pipelines to prevent data leakage.
6. Development of five classification models:
   - Logistic Regression
   - K-Nearest Neighbours (KNN)
   - Decision Tree
   - Random Forest
   - Support Vector Machine (SVM with RBF kernel)
7. Model evaluation using accuracy, macro F1-score, confusion matrix and ROC-AUC.
8. Repeated five-fold cross-validation and hyperparameter tuning using Grid Search.
9. Final model selection and error analysis.

## 4. Exploratory Findings

- Setosa is clearly distinguishable from the other two species, particularly through petal length.
- Versicolor and Virginica show some overlap in their petal measurements.
- Petal length and petal width are the most informative features.
- Petal length and petal width have a strong positive correlation (r = 0.96).
- Petal features alone achieve approximately the same cross-validated accuracy as all four features (95.3%).

## 5. Model Evaluation

### 5.1 Model comparison

| Model | Test Accuracy | Repeated CV Accuracy (Mean ± SD) |
|---|---:|---:|
| SVM (RBF) | **96.7%** | **96.2% ± 3.1%** |
| Logistic Regression | 93.3% | 95.3% ± 3.5% |
| K-Nearest Neighbours | 93.3% | 95.1% ± 2.8% |
| Random Forest | 90.0% | 95.1% ± 3.4% |
| Decision Tree | 93.3% | 93.9% ± 4.0% |

### 5.2 Selected model: Support Vector Machine

The tuned SVM with an RBF kernel was selected based on its cross-validation performance.

| Metric | Result |
|---|---:|
| Kernel | RBF |
| C | 1 |
| Gamma | 0.1 |
| Final 5-fold CV accuracy | 97.5% |
| Test accuracy | 96.7% (29/30 correct) |
| 95% Wilson confidence interval | 83.3%–99.4% |
| Macro F1-score | 0.967 |
| ROC-AUC (one-vs-rest) | 0.993 |

### 5.3 Classification report

| Species | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Setosa | 1.000 | 1.000 | 1.000 |
| Versicolor | 1.000 | 0.900 | 0.947 |
| Virginica | 0.909 | 1.000 | 0.952 |

## 6. Model Selection

SVM achieved the highest repeated cross-validation accuracy among the default models and performed best in the tuned grid search.

Model selection was based on training-set cross-validation rather than test-set accuracy, helping preserve the independence of the final test evaluation.

Although Logistic Regression achieved 100% test accuracy after tuning, it was not selected because choosing a model based on test performance would introduce test-set selection bias.

The difference between the leading models is relatively small, so the cross-validation results provide a more stable comparison than the performance on the small test set alone.

## 7. Error Analysis

The selected model misclassified one test observation: a Versicolor flower predicted as Virginica.

Its measurements were:

- Sepal length: 6.7 cm
- Sepal width: 3.0 cm
- Petal length: 5.0 cm
- Petal width: 1.7 cm

The flower's petal measurements fall within the overlapping region between Versicolor and Virginica.

Setosa was correctly classified by all five models. The observed classification errors involved confusion between Versicolor and Virginica.

## 8. Visual Results

The following visualisations illustrate the dataset structure, feature relevance, model performance and classification boundaries.

| Pairwise relationships | Feature relevance |
|---|---|
| ![Pairplot](figures/02_pairplot.png) | ![Feature relevance](figures/05_feature_relevance.png) |

| Cross-validation comparison | Confusion matrix |
|---|---|
| ![Cross-validation comparison](figures/07_cv_comparison.png) | ![Final confusion matrix](figures/08_final_confusion_matrix.png) |

**SVM decision regions**

![Decision regions](figures/09_decision_boundary.png)

## 9. Running the Project

**Requirements:** Python 3, Jupyter Notebook or Google Colab, and the required Python libraries, including NumPy, pandas, Matplotlib, Seaborn and scikit-learn.

1. Clone or download the GitHub repository.
2. Open `Rene_Twizerimana_Task1.ipynb` in Jupyter Notebook or Google Colab.
3. Install the required dependencies if necessary.
4. Run the notebook cells sequentially.
5. Review the analysis, visualisations, model comparison and evaluation results.

The Iris dataset is loaded directly from scikit-learn, so no external dataset upload is required.

## 10. Conclusion

The project demonstrates that machine learning can classify iris flower species with high accuracy using simple physical measurements.

The tuned RBF Support Vector Machine achieved **96.7% accuracy**, a macro F1-score of **0.967** and an ROC-AUC of **0.993** on the held-out test set.

Petal length and petal width were the most informative features, while the remaining classification uncertainty was mainly between Versicolor and Virginica.

The complete analysis is available in `Rene_Twizerimana_Task1.ipynb`, and the trained model is saved as `iris_best_model.joblib`.