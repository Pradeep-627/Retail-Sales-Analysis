# Project Report: Retail Sales Analysis

## 1. Objective
Analyze supermarket transaction data to understand sales performance, product category contribution, branch/city differences, and customer patterns.

## 2. Dataset
The project uses a public supermarket sales CSV containing transaction-level details such as invoice, branch, city, customer type, product line, quantity, unit price, total, date, payment method, and rating.

## 3. Methodology
- Load the CSV using Pandas
- Inspect columns, data types, missing values, and duplicate rows
- Convert transaction dates and derive month/day fields
- Calculate total revenue and average transaction value
- Compare revenue by product line and city
- Visualize monthly revenue and transaction values by customer type
- Review numeric correlations and customer ratings

## 4. Business questions
- Which product lines contribute the most revenue?
- Which city has the highest total sales?
- How does revenue change across the months in the dataset?
- Do transaction values differ between customer types?
- How are numeric sales variables related?

## 5. Conclusion
The notebook answers these questions with summary tables and visualizations. The results can help a retailer identify strong product categories and compare locations. Any business decision should consider additional data and context; observed correlations do not prove causation.

## 6. Tools
Python, Pandas, Matplotlib, Seaborn, Google Colab.
