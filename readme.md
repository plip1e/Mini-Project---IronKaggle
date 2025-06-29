Objective: Predict price using the 21 features provided.

Our primary focus is to understand which features most significantly impact the house price. Additionally, we aim to explore properties valued at $650K and above for more detailed insights.

Dataset: One year of housing sales data (May 2014–May 2015).
•	id: A unique identifier for a house.
•	date: The date on which the house was sold.
•	price: The sale price of the house (prediction target).
•	bedrooms: Number of bedrooms in the house.
•	bathrooms: Number of bathrooms in the house, per bedroom.
•	sqft_living: Square footage of the interior living space.
•	sqft_lot: Square footage of the land space.
•	floors: Number of floors (levels) in the house.
•	waterfront: Whether the house has a waterfront view.
•	view: Number of times the house has been viewed.
•	condition: The overall condition of the house.
•	grade: The overall grade given to the house, based on the King County grading system.
•	sqft_above: Square footage of the house apart from the basement.
•	sqft_basement: Square footage of the basement.
•	yr_built: The year the house was built.
•	yr_renovated: The year the house was renovated.
•	zipcode: ZIP code area.
•	lat: Latitude coordinate.
•	long: Longitude coordinate.
•	sqft_living15: The interior living space for the nearest 15 neighbors in 2015.
•	sqft_lot15: The land spaces for the nearest 15 neighbors in 2015.
•	TARGET --> Price: Our primary focus is to understand which features most significantly impact the house price. Additionally, we aim to explore properties valued at $650K and above for more detailed insights.

Deliverables:
- A clean, clear Jupyter notebook with your full process.
- A 6–15 minute mini-presentation outlining your ML pipeline.
- A README summarizing your methodology and reasoning.

Step-by-Step Plan
DAY 1 – Project Setup + Baseline Modeling
- Load & inspect the data.
- Basic univariate analysis (per instructor’s advice).
- Minimal EDA (per instructor's advice): check missing values, outliers, dtypes.
- Feature-target separation (X, y).
- Train/test split.
- Run a baseline regression model (e.g., Linear Regression or Random Forest).
- Evaluate with MAE, RMSE, and R².

DAY 2 – Feature Engineering + Model Improvement
- Feature selection & transformation (e.g., log transform skewed features).
- Address potential multicollinearity.
- Try advanced models (Random Forest, XGBoost, etc.).
- Hyperparameter tuning.
- Check if data is balanced across high/low price ranges (>650K).

DAY 3 – Polishing + Presentation
- Final model selection.
- Visualize important features.
- Save clean notebook & create slides.
- Write README.



basic preprocessing and univariate analysis so we can get a baseline model running fast, as your instructor recommends.

Step 1: Clean the data minimally
1. Inspect the first few rows.
2. Check datatypes and null values.
3. Move step-by-step through baseline modeling.
- Convert date to datetime format
- Drop or consider the id column
- Check for outliers or high-value targets

Step 2: Define X and y
- y = df['price']
- Drop price, id, maybe date from X

Step 3: Train/test split

Step 4: Baseline model using Linear Regression or Random Forest
Would you like me to walk you through the code for Step 1 now?

STEP 1: Setup & Initial Data Cleaning



what i've done
import libs and data set
EDA
    check for nmissing values
    check data types
        date needs to be converted to datetime in preprocessing
    other
        yr_renovated-what to do with this    
    check for outliers-price (target)
        box plot
        IQR
        mean and std
    check for important features
        correlation matrix
        correlation w heatmap 

Need to do
- histograms for distributions
- decide the important features 
- do the outliers for features-later...should this be based on the important ones only? should I do this after my baseline model?
- identifying and explaining outliers for price-finish in the interpretation
- identifying and explaining outliers for features-shoudl I do this later?

