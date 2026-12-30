# Task 3 — Car Price Prediction with Python

## Project Overview
This project uses machine learning to predict used-car selling prices based on the Car Details from CarDekho dataset. It covers data cleaning, exploratory analysis, feature engineering, preprocessing, regression modelling, cross-validation and model evaluation.

## Dataset
- **Dataset:** Car Details from CarDekho
- **Source:** [Kaggle — Vehicle Dataset from CarDekho](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho)
- **File:** `data/CAR DETAILS FROM CAR DEKHO.csv`
- **Target variable:** `selling_price` (Indian Rupees — INR)
- **Original records:** 4,340
- **Duplicates removed:** 763
- **Final records:** 3,577

## Methodology
1. Data inspection, cleaning and exploratory analysis.
2. Feature engineering and preprocessing of numerical and categorical variables.
3. 80:20 training-test split.
4. Development and comparison of four regression models:
   - Linear Regression
   - Decision Tree
   - Random Forest
   - Gradient Boosting
5. Five-fold cross-validation on training data for model selection.
6. Final evaluation on unseen test data.
7. Prediction analysis, residual diagnostics and feature interpretation.

## Cross-Validation Results

| Model | Mean CV RMSE (INR) | Mean CV R² |
|---|---:|---:|
| Gradient Boosting | **289,854.94** | 0.651 |
| Linear Regression | 299,459.74 | 0.629 |
| Random Forest | 300,452.88 | 0.626 |
| Decision Tree | 365,357.24 | 0.448 |

Gradient Boosting was selected because it achieved the lowest mean cross-validation RMSE.

## Final Performance on Unseen Test Data

| Metric | Result |
|---|---:|
| Selected model | Gradient Boosting |
| Test MAE | INR 162,637.37 |
| Test RMSE | INR 354,605.65 |
| Test R-squared | **0.610** |

The model explains approximately 61% of the variation in selling prices in the unseen test dataset, indicating moderate predictive performance.

## Project Structure
- `03_Car_Price_Prediction.ipynb` — Complete analysis and modelling notebook.
- `data/` — Dataset used.
- `outputs/` — Generated charts, evaluation metrics and diagnostic results.
- `README.md` — Project documentation.

## Running the Project
1. Upload the notebook to Google Colab.
2. Upload the dataset (You can get it from kaggle!!)
3. Execute the notebook cells sequentially.
4. Review the model evaluation results and visualisations.

## Limitations
The dataset represents used-car records from India and may not capture all factors influencing vehicle prices, such as vehicle condition, accident history, exact variants and geographical market differences. The model's predictions are estimates, not guaranteed transaction prices. Further feature engineering, hyperparameter tuning and independent validation could improve confidence in its performance.