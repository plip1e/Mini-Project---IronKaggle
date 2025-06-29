# 🏡 MiniProject - IronKaggle: House Price Prediction in King County
 
**Duration**: 3-day Individual Project  
**Dataset**: King County house sales data (May 2014 – May 2015)

---
## Files

| Filename                          | Description |
|-----------------------------------|-------------|
| `notebook3.ipynb`                 | Main Jupyter Notebook with full EDA, preprocessing, model training (Linear Regression, Random Forest, XGBoosts), and evaluation |
| `Presentation-IronKaggle.pptx`    | Final presentation summarizing problem, modeling process, and results |
| `king_ country_ houses_aa.csv`   | Main dataset: King County house sales (May 2014 – May 2015) |
| `README_project.md`                       | Project overview, methods, results, and instructions (this file) |
| `readme.md`                       | Project overview and instructions from Ironhack |

---

## Objective

Develop a machine learning model that accurately predicts house prices in King County, Washington. The goal was to explore patterns in real estate data and evaluate several models, with a focus on performance and generalizability.

---

## Dataset Overview

- Source: [Kaggle Dataset](https://www.kaggle.com/datasets/minasameh55/king-country-houses-aa)
- Target: `price` (sale price of each home)
- 21 features, including:
  - **Numerical**: sqft_living, bedrooms, bathrooms, etc.
  - **Categorical or Encoded**: condition, grade, view, waterfront, etc.
  - **Datetime**: date
  - **Geospatial**: latitude, longitude, zipcode

---

## Project Workflow

### Step 1: EDA & Minimal Preprocessing

- **EDA Focus**: Univariate analysis only (as per instructor guidance).
  - Used `df.describe()`, histograms, and boxplots to inspect distributions and outliers.
  - Identified important features based on correlation with `price`.
- **Minimal Cleaning**:
  - Dropped `id` and `date`
  - Converted `date` to datetime
  - Created binary feature `was_renovated`
  - Checked and documented outliers in price (IQR, boxplot, ±3 std deviation)
  - Handled `yr_renovated` logically (0 = never renovated)

---

### Step 2: Baseline Modeling

- **Model**: Linear Regression
- **Train/Test Split**: 80/20
- **Evaluation Metrics**:
  - MAE (Mean Absolute Error)
  - RMSE (Root Mean Squared Error)
  - R² (Coefficient of Determination)

#### Key Findings:
- R² ≈ 0.70 → explains ~70% of price variance
- RMSE ≈ $212,000 → large average error, likely due to outliers
- Model generalizes well (train and test scores are similar)

---

### Step 3: Model Comparisons

Model_1 (Baseline Model) - Linear Regression:
Train MAE: 124,766.16
Train RMSE: 198,022.20
Train R²: 0.6999
Test MAE: 127,188.95
Test RMSE: 212,003.30
Test R²: 0.7027

Model_2 - Random Forest:
Train MAE: 25,860.89
Train RMSE: 47,266.25
Train R²: 0.9829
Test MAE: 72,824.37
Test RMSE: 149,075.59
Test R²: 0.8530

Model_3 - XGBoost (Initial xgb):
Train MAE: 39,490.46
Train RMSE: 55,451.33
Train R²: 0.9765
Test MAE: 71,751.38
Test RMSE: 147,991.93
Test R²: 0.8551

Model_3.1 - XGBoost_2 (Tuned – xgb_2):
Train MAE: 37,844.16
Train RMSE: 52,785.53
Train R²: 0.9787
Test MAE: 67,218.37
Test RMSE: 147,295.78
Test R²: 0.8565


| Model              | MAE (Test) | RMSE (Test) | R² (Test) |
|-------------------|------------|-------------|-----------|
| Linear Regression | $127,189   | $212,003    | 0.7027    |
| Random Forest     | $72,824    | $149,076    | 0.8530    |
| XGBoost           | $71,751    | $147,992    | 0.8551    |
| **XGBoost_2 (Tuned)** | **$67,218** | **$147,296** | **0.8565** |

- Used `RandomizedSearchCV` to tune XGBoost hyperparameters
- Tuned model had the lowest errors and highest R²
- No major overfitting (train vs test metrics were stable)

---


## Techniques Used

- **EDA**: `pandas`, `matplotlib`, `seaborn`
- **Modeling**: `scikit-learn`
  - Linear Regression
  - Random Forest Regressor
  - Train/Test split
  - Evaluation metrics (`MAE`, `RMSE`, `R²`)
- **Hyperparameter Tuning**:
  - `RandomizedSearchCV`
- **Gradient Boosting**: `xgboost.XGBRegressor`

---

## Key Takeaways

- Linear Regression struggles with outliers and assumes linearity
- Tree-based models (Random Forest, XGBoost) capture nonlinear relationships and are more robust to skewed distributions
- Hyperparameter tuning improved XGBoost performance significantly

---

## Future Directions

- Feature engineering (e.g., log-transform `price` or skewed variables)
- Feature scaling (if using linear models)
- Outlier removal or binning
- Geographic segmentation (e.g., by zipcode or lat/long)
- Explore feature selection techniques

---

## Deliverables

- [`notebook3.ipynb`](notebook3.ipynb)
- [`Presentation-IronKaggle.pptx`](Presentation-IronKaggle.pptx)
- This `README_project.md`

---


## Author

**Iva Zdilar**  
*Ironhack Data Science & Machine Learning Bootcamp*  
Berlin, Germany


