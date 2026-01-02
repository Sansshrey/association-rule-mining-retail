# Association Rule Mining for Retail
## Overview
This project explores market basket analysis for a retail store using the Apriori algorithm.  
The goal is to find patterns in customer purchases — for example, which products are often bought together.  
These insights can help the store improve **cross-selling, promotions, and inventory management.

## Dataset
File: retail_transactions_5500_dirty.csv`  
Description: Transactional data with invoice numbers, product names, and quantities.  
Data Cleaning: 
  - Removed cancelled orders  
  - Removed null or invalid product names  
  - Removed negative or zero quantities  

After cleaning, the dataset contains 4445 valid transactions.

## Methodology
1. Load & Clean Data: Handle missing values, cancelled orders, and invalid quantities.  
2. Basket Transformation: Convert transactional data into a format suitable for Apriori analysis.  
3. Apriori Algorithm: Generate frequent itemsets with a minimum support threshold.  
4. Association Rules: Extract rules from frequent itemsets, and rank them by `lift`, `confidence`, and `support`.  
5. Top Rules: Identify the top 10 strongest rules that can guide business decisions.

---

## Key Findings
- Certain products, like Coffee and Wheat Flour, often appear together.  
- Items like Cheese and Cooking Oil show strong associations with Milk.  
- The top 10 rules provide actionable insights for cross-selling and promotions.  

---

## Screenshots 
1. Raw dataset (df.head())  
2. Cleaned dataset (df.shape + head)  
3. Basket table (basket.head())  
4. Frequent itemsets (frequent_itemsets.head())  
5. Top 10 association rules (top_rules)  

> These screenshots are included in the repo for reference.

---

## How to Run
1. Open the notebook in Google Colab 
2. Upload the dataset retail_transactions_5500_dirty.csv (already included in repo)  
3. Run all cells sequentially to reproduce the results.  

---

## Conclusion
The Apriori algorithm successfully uncovers patterns in customer purchases.  
By using these association rules, businesses can:  
- Recommend products together (cross-selling)  
- Optimize inventory and stock levels  
- Plan promotions more effectively  
