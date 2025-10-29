# Housing Price Prediction

**Author:** Arsil Pathan  
**Project:** Regression Analysis on Housing Dataset

This project analyzes a housing dataset to predict median home prices using various regression and statistical modeling techniques.  
It demonstrates data preprocessing, exploratory data analysis (EDA), feature engineering, and multiple regression model comparisons.

---

##  Contents
- `HW1.ipynb` — main notebook with full data analysis and model building  
- `housing.header.txt` — raw dataset used for training and testing  
- `README.md` — project overview and usage instructions  

---

##  Objective
The goal of this project is to build and evaluate regression models that can predict house prices based on attributes such as:
- Crime rate
- Number of rooms
- Property tax rate
- Pupil–teacher ratio
- Accessibility to highways and more

---

##  Steps Performed
1. **Data Preprocessing**
   - Loaded dataset and handled missing values.
   - Standardized numerical features.
   - Split data into training and testing sets.

2. **Exploratory Data Analysis (EDA)**
   - Summary statistics and correlation matrix.
   - Visualizations using scatter plots and heatmaps.

3. **Model Building**
   - Implemented models such as:
     - Linear Regression
     - Ridge Regression
     - Lasso Regression
     - Decision Tree Regressor
     - Random Forest Regressor
   - Evaluated using RMSE and R² scores.

4. **Results and Discussion**
   - Compared model performances.
   - Identified most important predictors influencing house prices.

---

##  Results Summary
- Random Forest and Ridge Regression provided the most balanced accuracy and interpretability.
- Features such as average number of rooms and pupil–teacher ratio had the strongest influence on price.
- Visualizations show strong correlations between neighborhood quality and price.

---

##  How to Run
1. Make sure you have **Python 3.10+** installed.
2. Install dependencies:
   ```bash
   pip install numpy pandas scikit-learn matplotlib seaborn
