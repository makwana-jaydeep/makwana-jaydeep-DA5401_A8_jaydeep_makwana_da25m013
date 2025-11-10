# DA5401 Assignment 8: Ensemble Learning for Complex Regression

## Course Information
- **Course Code:** DA5401  
- **Assignment:** A8 – Ensemble Learning for Complex Regression  
- **Dataset:** Bike Sharing Dataset (`hour.csv`)  
- **Student Name:** Jaydeep Makwana 
- **Roll No:** DA25M013

---

## Objective
This assignment demonstrates how ensemble learning methods can improve regression model performance by addressing the bias–variance trade-off.  
Three primary ensemble techniques — Bagging, Boosting, and Stacking — are applied to the Bike Sharing dataset to predict hourly bike rental counts (`cnt`).

---

## Project Workflow

### 1. Data Preprocessing
- Loaded the `hour.csv` dataset.
- Dropped irrelevant columns: `instant`, `dteday`, `casual`, and `registered`.
- Applied One-Hot Encoding on categorical variables: `season`, `weathersit`, `mnth`, `hr`, and `weekday`.
- Prepared the data for regression modeling.

---

### 2. Exploratory Data Analysis (EDA)
Performed detailed visualization and analysis to identify patterns:

| Graph | Insight |
|:------|:--------|
| Distribution of Rentals (`cnt`) | Right-skewed distribution showing most hours have moderate rentals. |
| Average Rentals by Hour | Two clear peaks around 8 AM and 5–6 PM (commuting hours). |
| Rentals by Season | Highest in summer and fall, lowest in winter. |
| Temperature vs Rentals | Strong positive correlation between temperature and total rentals. |
| Correlation Heatmap | `temp` and `atemp` are highly correlated with `cnt`; humidity and windspeed have weak effects. |

**Conclusion:**  
Bike rental demand is strongly influenced by time-based and weather-related features, showing mild non-linear behavior suitable for ensemble models.

---

### 3. Baseline Models

| Model | RMSE | Observation |
|:------|------:|:------------|
| Linear Regression | 100.50 | Captures general trend well; limited for complex non-linear relationships. |
| Decision Tree (max_depth=6) | 118.50 | Handles non-linearity but higher variance and limited generalization. |

**Selected Baseline:** Linear Regression (RMSE = 100.5)

---

### 4. Ensemble Methods

#### a. Bagging Regressor
- **Base Estimator:** Decision Tree (max_depth=6)  
- **n_estimators:** 50  
- **RMSE:** 112.34  
**Insight:** Reduced variance compared to a single tree but still higher bias; moderate improvement.

#### b. Gradient Boosting Regressor
- **RMSE:** 78.97  
**Insight:** Substantially lower RMSE. Boosting sequentially corrects previous errors, effectively reducing bias.

#### c. Stacking Regressor
- **Base Learners (Level-0):**  
  - K-Nearest Neighbors (KNN)  
  - Bagging Regressor  
  - Gradient Boosting Regressor  
- **Meta-Learner (Level-1):** Ridge Regression  
- **RMSE:** 67.04  

**Insight:** Stacking achieved the lowest error by combining the strengths of different models, balancing bias and variance effectively.

---

### 5. Comparative Summary

| Model | Purpose | RMSE | Key Advantage |
|:------|:---------|------:|:--------------|
| Linear Regression | Baseline | 100.50 | Simple and interpretable |
| Decision Tree | Non-linear single model | 118.50 | Captures non-linearity |
| Bagging Regressor | Variance Reduction | 112.34 | Improves stability |
| Gradient Boosting | Bias Reduction | 78.97 | Learns complex patterns |
| Stacking Regressor | Optimal Combination | **67.04** | Balances bias and variance |

---

## Final Analysis

### Observations
1. Linear Regression performed best among single models.  
2. Bagging reduced variance but did not significantly lower error.  
3. Gradient Boosting improved prediction accuracy through bias reduction.  
4. Stacking achieved the lowest RMSE by blending multiple models.

### Conclusion
- **Best Model:** Stacking Regressor (RMSE = 67.04)  
- **Reason for Improvement:**  
  Stacking leverages the diversity of different algorithms to minimize both bias and variance.  
  - Bagging stabilizes predictions (lowers variance).  
  - Boosting reduces systematic error (lowers bias).  
  - The Ridge meta-learner in Stacking learns optimal weights for each model, combining their strengths.  
- This approach achieves superior generalization and robustness compared to any individual model.

---

## Key Takeaways
- **Bagging** primarily reduces variance.  
- **Boosting** effectively reduces bias.  
- **Stacking** optimally combines multiple models to minimize both bias and variance.  
- Ensemble learning provides significant performance gains for complex, real-world regression problems.

---

## Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-Learn  
- Matplotlib, Seaborn  
- Jupyter Notebook

---

## Final RMSE Improvement
- Decision Tree: 118.5  
- Stacking Regressor: 67.04  
**Error Reduction:** 43.5% improvement in RMSE.

