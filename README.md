# 🚗 Ford Car Price Prediction using Machine Learning

A machine learning project that predicts the price of Ford cars using vehicle specifications such as model, year, mileage, fuel type, transmission, engine size, and MPG.

---

## 📌 Project Overview

The goal of this project is to build a regression model capable of estimating the selling price of a Ford car based on its features.

The project covers the complete machine learning workflow:

- Data Collection
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Feature Engineering
- Feature Scaling
- Model Training
- Model Evaluation

---

## 📂 Dataset

The project uses the **Ford Car Price Prediction Dataset**.

Features include:

- Model
- Year
- Transmission
- Mileage
- Fuel Type
- Tax
- MPG
- Engine Size
- Price (Target Variable)

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis

The notebook includes:

- Price Distribution
- Correlation Heatmap
- Mileage vs Price
- Engine Size vs Price
- Transmission vs Price
- Fuel Type vs Price
- Model-wise Price Distribution

---

## ⚙ Data Preprocessing

- Checked for missing values
- One-Hot Encoding for categorical features
- Label Encoding (for comparison)
- Standard Scaling
- Train-Test Split

---

## 🤖 Machine Learning Model

**Algorithm Used**

- Linear Regression

The model was trained using Scikit-learn's `LinearRegression`.

---

## 📈 Model Evaluation

Performance was evaluated using:

- R² Score
- Adjusted R²
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)


---

## 🚀 How to Run

Clone the repository

```bash
git clone https://github.com/yourusername/car-price-prediction.git
```

Navigate to the project

```bash
cd car-price-prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
car-price-prediction.ipynb
```

---

## 📚 Future Improvements

- Random Forest Regressor
- XGBoost Regressor
- Hyperparameter Tuning
- Model Deployment using Streamlit
- Cross Validation
- Feature Importance Analysis

---

## 👨‍💻 Author

**Daksh**

If you found this project useful, consider giving it a ⭐ on GitHub.