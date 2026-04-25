# Customer Churn Prediction: Demographic vs Behavioral Data

## Introduction

Customer churn represents a significant challenge for financial institutions, as it directly impacts revenue, increases customer acquisition costs, and reduces overall customer lifetime value. Retaining existing customers is often more cost-effective than acquiring new ones, making the ability to accurately predict churn a critical business priority (Gupta & Lehmann, 2003). In highly competitive markets, organizations that can identify at-risk customers early are better positioned to implement targeted retention strategies and maintain long-term profitability.

This project focuses on predicting customer churn using data-driven techniques, with the goal of identifying which types of data are most effective in forecasting customer behavior. Specifically, two datasets were analyzed. One dataset contains general customer attributes such as demographic information, account details, and static financial characteristics. The other dataset focuses on customer behavioral patterns, including variables such as transaction count, transaction amount, utilization ratio, and months of inactivity. Rather than combining these datasets, they were evaluated separately to compare their predictive strength. By applying machine learning models to both datasets, this project aims to determine which data characteristics provide the most meaningful insights for churn prediction and support more effective business decision-making.

---

## Methodology

To address the business problem of customer churn, a structured data science approach was applied using two distinct datasets: one containing general customer attributes and another focused on customer behavioral patterns. These datasets were intentionally analyzed separately to evaluate their individual predictive strength and determine which type of data provides more meaningful insight into customer churn. Initial data exploration was conducted using descriptive statistics, including dataset dimensions, variable distributions, and summary measures such as mean, minimum, and maximum values, to better understand the structure and quality of each dataset. Data quality was also assessed through the identification and handling of missing values to ensure the datasets were suitable for modeling and to reduce the risk of biased results.

Following exploration and preparation, relevant features were selected from each dataset to support model development. Multiple machine learning models were then applied to compare performance across different approaches:

- **Logistic Regression**: linear baseline  
- **Decision Tree**: rule-based segmentation  
- **Random Forest**: captures complex, non-linear patterns  
- **K-Nearest Neighbors (KNN)**: similarity-based classification  

Each dataset was split into training and testing sets, and model performance was evaluated using accuracy as well as precision, recall, and F1 score to provide a more comprehensive assessment of model effectiveness.

---

## Results and Analysis

The modeling results across both datasets indicate that **Random Forest consistently outperformed** the other algorithms, including Logistic Regression, Decision Tree, and K-Nearest Neighbors.

### **Dataset 1 (Demographic Data)**

- **Accuracy:** 0.86  
- **Precision (churn):** 0.71  
- **Recall (churn):** 0.45  
- **F1 Score:** 0.55  

The confusion matrix shows **215 false negatives**, meaning many customers who churned were not identified.

---

### **Dataset 2 (Behavioral Data)**

- **Accuracy:** 0.92  
- **Precision (churn):** 0.78  
- **Recall (churn):** 0.68  
- **F1 Score:** 0.73  

- **True Negatives:** 1,637  
- **True Positives:** 222  
- **False Positives:** 62  
- **False Negatives:** 105  

This dataset shows a significantly improved ability to identify churners.

---

### **Key Insight**

**Behavioral data provides stronger predictive power than demographic data.**

- Demographic data = static  
- Behavioral data = real-time engagement  
- Stronger predictive signals  

---

## Solution

Based on the results, organizations should prioritize **behavioral data** in churn prediction models.

Key indicators include:
- Decreased transaction activity  
- Lower utilization  
- Increased inactivity  

Retention strategies:
- Personalized offers  
- Loyalty incentives  
- Customer outreach  

Organizations should also prioritize minimizing **false negatives**, as missed churners represent lost revenue.

---

## Conclusion

This analysis demonstrates that behavioral data provides stronger predictive power than demographic data in customer churn prediction. While both datasets produced reasonably accurate models, the demographic dataset showed clear limitations, particularly in its ability to identify churn customers.

Behavioral data achieved significantly better recall and F1 scores, improving the model’s ability to identify at-risk customers and supporting more effective retention strategies.

---

## References

Gupta, S., & Lehmann, D. R. (2003). *Customers as assets*. Journal of Interactive Marketing, 17(1), 9–24. https://doi.org/10.1002/dir.10045  

Ngai, E. W. T., Xiu, L., & Chau, D. C. K. (2009). *Application of data mining techniques in customer relationship management*. Expert Systems with Applications, 36(2), 2592–2602. https://doi.org/10.1016/j.eswa.2008.02.021  

Verbeke, W., Dejaeger, K., Martens, D., Hur, J., & Baesens, B. (2012). *New insights into churn prediction*. European Journal of Operational Research, 218(1), 211–229. https://doi.org/10.1016/j.ejor.2011.09.031  
