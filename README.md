# 🏠 House Price Prediction with One Hot Encoding

A beginner-friendly ML project that predicts house prices using **Linear Regression** with **One Hot Encoding** to handle categorical data (town names).

## 📌 What It Does
- Loads a housing dataset with `town`, `area`, and `price` columns
- Encodes the categorical `town` column using `pd.get_dummies()` (One Hot Encoding)
- Trains a **Linear Regression** model using scikit-learn
- Predicts house prices based on area and town
- Achieves **~99.1% R² score** on the dataset

## 🚀 Run It
```bash
pip install pandas scikit-learn
jupyter notebook 4Onehotencoding.ipynb
```

## 🔍 Sample Predictions
```python
model.predict([[2800, 0, 1]])  # → ~561,981  (Springfield)
model.predict([[3400, 1, 0]])  # → ~662,665  (Riverside)
```

## 🛠️ Built With
Python · Pandas · Scikit-learn · Jupyter Notebook
