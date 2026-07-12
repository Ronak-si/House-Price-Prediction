# House-Price-Prediction
# 🏡 House Price Prediction using Machine Learning

An end-to-end Machine Learning project that predicts house prices using Exploratory Data Analysis (EDA), Feature Engineering, Data Preprocessing, and Regression algorithms. The project analyzes various housing attributes to identify the key factors affecting property prices and builds predictive models to estimate house values accurately.

---

## 📌 Project Overview

House price prediction is an important regression problem in the real estate industry. This project explores a housing dataset, performs detailed exploratory data analysis, preprocesses the data, engineers useful features, and trains multiple regression models to predict house prices.

The project follows a complete Machine Learning pipeline, including:

- Data Collection
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Preprocessing
- Model Building
- Hyperparameter Tuning
- Model Evaluation
- Feature Importance Analysis

---

## 📂 Dataset

- **Source:** Kaggle
- **Dataset:** House Data
- **Link:** https://www.kaggle.com/datasets/shree1992/housedata

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- KaggleHub

---

## 📊 Exploratory Data Analysis

The project includes:

- Dataset Overview
- Missing Value Analysis
- Duplicate Value Check
- Data Wrangling
- Feature Engineering
- 15+ Visualizations
- Correlation Analysis
- Pair Plot Analysis

---

## 🤖 Machine Learning Models

The following regression models were implemented:

- Linear Regression
- Ridge Regression
- Random Forest Regressor

Each model was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

Cross-validation and hyperparameter tuning were also performed to improve model performance.

---

## 📈 Key Insights

- Living area (`sqft_living`) has the strongest impact on house prices.
- Higher construction grade significantly increases property value.
- Waterfront properties generally have higher prices.
- Larger houses with more bathrooms tend to sell at higher prices.
- Location-based features also play an important role in price prediction.

---

## 📁 Project Structure

```
House-Price-Prediction/
│
├── House_Price_Prediction.ipynb
├── README.md
├── requirements.txt
└── images/
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/Ronak-si/House-Price-Prediction-ML.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebook

```bash
jupyter notebook
```

or run it directly in **Google Colab**.

---

## 📊 Results

Among all implemented models, the **Random Forest Regressor** achieved the best overall performance with the highest prediction accuracy and strongest generalization capability after hyperparameter tuning.

---

## 🎯 Future Improvements

- Implement XGBoost and LightGBM
- Deploy the model using Streamlit or Flask
- Add real-time price prediction interface
- Perform advanced feature selection

---

## 👨‍💻 Author

**Ronak Singh**

- GitHub: https://github.com/Ronak-si
- LinkedIn: https://linkedin.com/in/ronak-singh-55a886320

---

⭐ If you found this project useful, consider giving it a star!
