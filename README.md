# House Price Prediction

A linear regression project to predict house prices using a local dataset.

## Dataset

- **File:** `data set/InteractiveSheet_2026-04-17_15_57_51.xlsx`
- **Size:** 545 rows × 13 columns
- **Target:** `price`
- **Features:** `area`, `bedrooms`, `bathrooms`, `stories`, `mainroad`, `guestroom`, `basement`, `hotwaterheating`, `airconditioning`, `parking`, `prefarea`, `furnishingstatus`

## Notebook

`housepricing.ipynb` contains the full pipeline:
1. Data loading and EDA
2. Categorical encoding with dummy variables
3. Train-test split
4. Feature scaling (MinMaxScaler)
5. Recursive Feature Elimination (RFE)
6. OLS regression with statsmodels
7. VIF analysis
8. Prediction and evaluation (R² score)

## Fixes Applied

- Loads local `.xlsx` dataset instead of a hardcoded Colab path
- Dummy-encodes all categorical columns
- Pops the target (`price`) **before** scaling to avoid scaling the target variable
- Uses `fit_transform` on train and `transform` on test to prevent data leakage
- Refactors `build_model()` to avoid adding duplicate constant columns
