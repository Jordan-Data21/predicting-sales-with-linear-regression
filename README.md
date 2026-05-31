# 📈 Marketing ROI Optimization: Multiple Linear Regression Analysis

## 🎯 Project Overview
This project applies **Multiple Linear Regression (OLS)** to evaluate the effectiveness of different marketing channels (YouTube, Facebook, and Newspaper) on overall sales. The goal is to provide data-driven recommendations for budget reallocation to maximize Return on Investment (ROI).

## 🛠️ Tech Stack & Tools
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn
* **Statistical Modeling:** Statsmodels, SciPy

## 📊 Methodology
An end-to-end statistical analysis was conducted, ensuring the integrity of the regression model by validating four key assumptions:
1. **Independence of Errors:** Verified using the Durbin-Watson statistic (Result: 2.08, confirming independence).
2. **Normality of Residuals:** Evaluated via Histograms and Q-Q Plots.
3. **Linearity:** Assessed through scatter plots (Sales vs. each advertising channel).
4. **Homoscedasticity:** Confirmed via Lagrange Multiplier test (p-value > 0.05).

## 💡 Key Business Insights
The regression model successfully explains **~90% of the variance in sales** (Adjusted R-squared: 0.896), leading to the following strategic conclusions:

* **Digital Platforms Drive Growth:** Investment in **YouTube** and **Facebook** ads showed highly significant positive impacts on sales (p-values < 0.05). Facebook yielded the highest return per dollar spent.
* **Ineffective Traditional Media:** The **Newspaper** channel is not statistically significant (p-value = 0.860) and has a slight negative correlation coefficient. 
* **Actionable Recommendation:** To maximize ROI, the business should completely halt newspaper advertising and reallocate that budget toward a balanced mix of Facebook and YouTube ads.

## 🚀 How to Run the Project
1. Clone this repository.
2. Ensure you have the `data_marketing.csv` file in the same directory.
3. Open `marketing_roi_regression.ipynb` in Jupyter Notebook, Google Colab, or VS Code.
4. Run all cells to view the statistical summaries and visualizations.

---
*If you need professional data cleaning, statistical analysis, or operational diagnostics for your business, feel free to reach out through my [Fiverr Profile](http://www.fiverr.com/s/7YP8kE1).*
