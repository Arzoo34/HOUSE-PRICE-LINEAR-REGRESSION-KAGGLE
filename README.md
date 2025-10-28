# 🏡 House Price Prediction — Linear Regression (Kaggle)

This project is based on the **Kaggle competition**:  
👉 [House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

It predicts the **final sale price of houses** using multiple numeric and categorical features such as area, number of rooms, and quality of construction.  
The model uses **Linear Regression** as a baseline and can be extended with Ridge, Lasso, or XGBoost for higher accuracy.

---

## 📂 Dataset Overview

The dataset contains information about residential homes in Ames, Iowa, including 79 explanatory variables.  
The target variable is:

SalePrice — the property’s sale price in dollars.


### Files used:
- `train.csv` — training dataset (with `SalePrice`)
- `test.csv` — test dataset (without `SalePrice`)
- `sample_submission.csv` — example submission format

---

## 🧠 Workflow

### 1. Data Loading
 python
train_df = pd.read_csv("/kaggle/input/house-prices-advanced-regression-techniques/train.csv")
test_df = pd.read_csv("/kaggle/input/house-prices-advanced-regression-techniques/test.csv")

2. Data Preprocessing

Handling missing values

Selecting key numerical features

Encoding categorical variables (if needed)

3. Model Training
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)

4. Evaluation

Metrics used:

R² Score

RMSE (Root Mean Squared Error)

5. Kaggle Submission
submission = pd.DataFrame({
    'Id': test_df['Id'],
    'SalePrice': predictions
})
submission.to_csv('submission.csv', index=False)

📊 Results
Metric	Score
R² Score	~0.83
RMSE	~35000

(Results may vary slightly based on selected features and preprocessing.)

🧰 Tools & Libraries

Python 🐍

pandas

NumPy

scikit-learn

matplotlib

seaborn

🚀 How to Run

Clone this repository:

git clone https://github.com/Arzoo34/HOUSE-PRICE-LINEAR-REGRESSION-KAGGLE.git


Open the project folder:

cd HOUSE-PRICE-LINEAR-REGRESSION-KAGGLE


Run the notebook or Python script:

jupyter notebook house_price.ipynb

📈 Future Improvements

Add feature scaling and one-hot encoding

Try Ridge, Lasso, and XGBoost

Perform hyperparameter tuning using GridSearchCV

Build a Streamlit web app for user price prediction

🧑‍💻 Author

Arzoo Dhoundiyal
📧 arzoodhoundiyal31@gmail.com

🌍 Kaggle Profile
 | GitHub
