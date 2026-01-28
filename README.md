# Retail Inventory Prediction

## Objective and Business Purpose
The primary objective of this project is to build a machine learning model to forecast demand for retail store inventory. Accurate demand forecasting is crucial for retail businesses to:
*   **Optimize Inventory Levels:** Ensure popular products are in stock to meet customer demand while avoiding overstocking which ties up capital.
*   **Reduce Costs:** Minimize storage costs and losses due to unsold or expired goods.
*   **Improve Customer Satisfaction:** prevent stockouts so customers can find what they need.

## Methodology: What We Did

### 1. Data Processing and Exploration
We started by loading and cleaning the retail store inventory dataset. We performed an extensive Exploratory Data Analysis (EDA) to understand the data's characteristics:
*   **Feature Analysis:** Examined key features such as Date, Store ID, Product ID, Category, Region, Price, and Discount.
*   **Distribution Analysis:** Visualized the distribution of demand, identifying a right-skewed pattern (more instances of higher demand). Analyzing Price and Discount distributions to understand pricing strategies.
*   **Statistical Analysis:** Calculated mean, median, and quartiles for demand to understand central tendencies and variability.

### 2. Model Development
We implemented and trained four different regression algorithms to predict inventory demand:
*   **Linear Regression:** A statistical method that models the relationship between the independent variables and the dependent variable.
*   **Support Vector Regression (SVR):** A powerful algorithm that finds the best fit line within a threshold value.
*   **Decision Tree Regressor:** A tree-based model that splits the data into branches to make predictions.
*   **K-Neighbors Regressor (KNN):** A non-parametric method based on the similarity of data points.

### 3. Model Evaluation
We evaluated each model's performance using standard metrics:
*   **R² Score (R-Squared):** To measure how well the model explains the variance in the data.
*   **MSE (Mean Squared Error), RMSE (Root Mean Squared Error), MAE (Mean Absolute Error):** To quantify the prediction errors.

## Conclusion and Results

After rigorous testing, we compared the performance of all four models. Here are the key findings:

| Model | Testing R² | RMSE | Verdict |
|-------|------------|------|---------|
| **Linear Regression** | **0.9937** | **8.65** | **Best Performer** |
| Decision Tree Regressor | 0.9871 | 12.41 | Good, but showed signs of overfitting |
| SVR | 0.9781 | 16.14 | Decent, but higher errors |
| KNeighbors Regressor | 0.9430 | 26.06 | Worst Performer |

**Final Verdict:**
**Linear Regression** was identified as the best model for this dataset. It achieved the highest accuracy (R² = 0.9937) and the lowest error rates, demonstrating that it can reliably predict inventory demand without overfitting. This model is recommended for deployment to assist in inventory planning.
