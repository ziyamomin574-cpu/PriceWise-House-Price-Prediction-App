# 🏡 PriceWise: House Price Prediction

## 📌 Project Overview

PriceWise is a beginner-level Machine Learning project developed as part of my Week 1 Remote Machine Learning Internship at SkillMe.

The main objective of this project is to predict house prices using the California Housing Dataset and a Linear Regression Machine Learning algorithm.

This project demonstrates the basic concepts of data analysis, data visualization, regression, model training, and model evaluation.

## 🎯 Project Objectives

- Explore the California Housing Dataset.
- Understand the relationship between housing features and house prices.
- Visualize data using Matplotlib.
- Build a Linear Regression model.
- Evaluate model performance using Mean Absolute Error (MAE).
- Compare the model against a simple baseline prediction.

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab
- Jupyter Notebook

## 📊 Dataset Information

**Dataset:** California Housing Dataset

**Source:** Scikit-learn

The dataset contains information about California housing districts.

Important features include:

- MedInc: Median income in the area.
- HouseAge: Median house age.
- AveRooms: Average number of rooms.
- AveBedrms: Average number of bedrooms.
- Population: Population of the area.
- AveOccup: Average household occupancy.
- Latitude: Geographic latitude.
- Longitude: Geographic longitude.

**Target Variable:** MedHouseVal (Median House Value)

Note: House prices are represented in units of $100,000. The dataset has a maximum recorded target value of 5.0, representing $500,000.

## ⚙️ Project Workflow

### 1. Data Loading
Loaded the California Housing Dataset using Scikit-learn and explored it using Pandas.

### 2. Exploratory Data Analysis (EDA)
Used:
- `df.head()` to view the first five rows.
- `df.describe()` to understand statistical information.
- Histograms to understand house price distribution.
- Scatter plots to explore relationships between features and prices.

### 3. Data Visualization
Created visualizations for:
- House Price Distribution.
- Median Income vs House Price.
- House Age vs House Price.
- Actual vs Predicted House Prices.

### 4. Data Splitting
Split the dataset into:
- 80% Training Data.
- 20% Testing Data.

Used `random_state=42` for reproducibility.

### 5. Baseline Model
Created a simple baseline model that always predicts the average house price from the training dataset.

### 6. Linear Regression Model
Trained a Linear Regression model using Scikit-learn.

### 7. Model Evaluation
Evaluated the model using Mean Absolute Error (MAE).

MAE measures the average absolute difference between actual and predicted house prices.

For example, an MAE of 0.5 means the model's predictions are approximately $50,000 away from actual prices on average.

## 📈 Model Performance

Results will be updated after running the notebook.

| Evaluation Metric | Result |
|---|---|
| Baseline MAE | Add your result |
| Linear Regression MAE | Add your result |
| Model Performance | Add your observation |

**Goal:** The Linear Regression model should achieve a lower test MAE than the baseline model.

## 💡 Key Learnings

Through this project, I learned:

- Fundamentals of Machine Learning and Regression.
- How to explore datasets using Pandas.
- How to create visualizations using Matplotlib.
- How to split data into training and testing sets.
- How to train a Linear Regression model.
- How to evaluate predictions using MAE.
- Why comparing a model against a baseline is important.

## ⚠️ Limitations

- The dataset contains information about California housing only.
- House prices are capped at 5.0 ($500,000).
- Linear Regression may not capture complex relationships between housing features and prices.
- The model is intended for educational purposes and not for actual property valuation.

## 🚀 Future Improvements

- Try advanced regression algorithms.
- Improve model accuracy.
- Build an interactive house price prediction web application.
- Add a user-friendly interface using Streamlit.

## 👨‍💻 Internship Information

**Internship:** Remote Machine Learning Internship

**Organization:** SkillMe

**Week:** 1

**Project:** PriceWise – House Price Prediction App

**Level:** Beginner

## 📂 Project Files

```text
PriceWise/
│
├── PriceWise_Week1_House_Price_Prediction.ipynb
│
└── README.md
```

---

⭐ This project is part of my journey into Machine Learning and Data Science.

Thank you for visiting my project!