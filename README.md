# 📱 Cellphone Price Prediction

## 📌 Project Overview

This project aims to predict the price range of mobile phones based on their technical specifications using Machine Learning classification algorithms.

The dataset contains information about battery power, RAM, internal memory, camera specifications, processor cores, screen resolution and connectivity features.

The objective is to help a mobile company make data-driven pricing and product development decisions.

## 🎯 Project Objectives

- Perform Exploratory Data Analysis (EDA).
- Understand relationships between mobile specifications and price ranges.
- Clean and preprocess the dataset.
- Build and compare multiple Machine Learning classification models.
- Perform hyperparameter tuning to improve model performance.
- Identify important features influencing mobile price categories.
- Provide business recommendations based on the analysis.

## 📂 Dataset Information

- **Dataset:** Cellphone Price Prediction
- **Total Records:** 2,000
- **Input Features:** 20
- **Target Variable:** `price_range`

### Price Categories

| Value | Category |
|---|---|
| 0 | Low Cost |
| 1 | Medium Cost |
| 2 | High Cost |
| 3 | Very High Cost |

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle

## ⚙️ Project Workflow

1. Data Loading and Understanding
2. Data Cleaning and Quality Checks
3. Exploratory Data Analysis
4. Correlation Analysis
5. Data Preprocessing
6. Train-Test Split
7. Feature Scaling
8. Machine Learning Model Building
9. Model Comparison
10. Hyperparameter Tuning
11. Feature Importance Analysis
12. Business Recommendations

## 🤖 Machine Learning Algorithms

The following classification algorithms were implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gradient Boosting Classifier

## 📊 Model Performance

Six classification models were evaluated using accuracy, precision, recall and F1-score.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 96.50% |
| Decision Tree | 83.00% |
| Random Forest | 88.00% |
| KNN | 50.00% |
| SVM | 89.50% |
| Gradient Boosting | 91.25% |
| **Tuned Logistic Regression** | **98.25%** |

### Best Model

The tuned Logistic Regression model achieved the highest test accuracy of **98.25%** after hyperparameter tuning using GridSearchCV with 5-fold cross-validation.

### Best Hyperparameters

- C: 100
- Solver: lbfgs
- Maximum Iterations: 1000

### Final Evaluation Metrics

- Accuracy: 98.25%
- Precision: 98.26%
- Recall: 98.25%
- F1-Score: 98.25%

## 🔍 Feature Importance

Permutation Importance was used to identify the most influential features.

Top important features:

| Feature | Importance |
|---|---:|
| RAM | 0.70700 |
| Battery Power | 0.23400 |
| Pixel Width | 0.12425 |
| Pixel Height | 0.11725 |
| Mobile Weight | 0.02400 |

RAM was identified as the most influential feature, followed by battery power.

## 💡 Business Insights

- Prioritize RAM configurations when designing mobile phones.
- Consider battery capacity when developing products for different price segments.
- Improve display resolution to differentiate product categories.
- Develop products targeting all four price ranges.
- Use Machine Learning predictions to support data-driven pricing decisions.

## 🏁 Conclusion

The project successfully developed a Machine Learning classification model for predicting mobile phone price categories based on technical specifications.

After comparing six classification algorithms and performing hyperparameter tuning, Logistic Regression achieved the best test accuracy of 98.25%.

The analysis identified RAM and battery power as the most influential features. These findings can help mobile companies understand product specifications and make informed pricing and product development decisions.

## 👩‍💻 Project Details

**Project Name:** Cellphone Price Prediction  
**Project ID:** PRCP-1009  
**Domain:** Data Science / Machine Learning  
**Problem Type:** Multi-class Classification
