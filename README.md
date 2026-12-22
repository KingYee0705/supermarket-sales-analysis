<img width="1380" height="580" alt="image" src="https://github.com/user-attachments/assets/eed4ca1a-0a9b-4217-b2f7-d7a65082eddc" /># Supermarket Sales Analysis

## Project Overview

This project performs exploratory data analysis (EDA) on
supermarket sales data from July 2020 to June 2023 to identify
revenue trends, product performance and purchasing patterns.

## Dataset

- Source: [Kaggle Supermarket Sales Data](https://www.kaggle.com/datasets/yapwh1208/supermarket-sales-data)
- Original records: 878,503
- Sales records analysed: 878,042
- Time period: July 2020 – June 2023

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Analysis

| Business Question | Visualisation |
|---|---|
| How does revenue change over time? | Line chart |
| Which products generate the most revenue? | Bar chart |
| How are sales values distributed? | Histogram |
| How are price and quantity related? | Scatter plot |
| When are sales highest? | Heatmap |

## Visualisations

### 1. Monthly Revenue Trends

<img width="1380" height="580" alt="image" src="https://github.com/user-attachments/assets/ed1226fa-1aaa-49a1-b997-20d5cd0942e1" />

Monthly revenue fluctuates over time, reaching its highest
point in February 2021.

### 2. Top 10 Products by Revenue

<img width="1180" height="680" alt="download (1)" src="https://github.com/user-attachments/assets/6291ab8e-7c8e-438a-9beb-da74b0c92025" />

The top 10 products contribute 43.26% of total sales revenue.

### 3. Revenue Distribution

<img width="1180" height="580" alt="download (2)" src="https://github.com/user-attachments/assets/3eb931ac-ee30-4161-9c7e-6529267dabcc" />

Sales values exhibit a highly right-skewed distribution,
with a median of RMB 3.33.

### 4. Price and Quantity Relationship

<img width="1231" height="602" alt="download (3)" src="https://github.com/user-attachments/assets/ac31ab92-93a2-4834-b992-0b0524023e2a" />

Unit selling price and quantity purchased exhibit a negative
correlation of -0.3756.

### 5. Sales Patterns by Weekday and Hour

<img width="1461" height="680" alt="download (4)" src="https://github.com/user-attachments/assets/5e6ed072-e25d-4650-9764-0fbaf3646002" />

Weekend mornings generate the highest revenue, particularly
between 10 AM and 11 AM.

## Key Findings

- Average monthly gross revenue was RMB 93,667.
- The top 10 products contributed 43.26% of total revenue.
- Median revenue per sales record was RMB 3.33.
- Price and quantity exhibited a correlation of -0.3756.
- Sunday mornings between 10 AM and 11 AM generated
  the highest cumulative hourly revenue.

## Skills Demonstrated

- Data cleaning and validation
- Feature engineering
- Data aggregation
- Exploratory data analysis
- Statistical analysis
- Data visualisation
- Business interpretation

## View Analysis

[Open Jupyter Notebook](supermarket-sales-analysis-eda.ipynb)

## Future Improvements

- Product category analysis
- Profitability analysis
- Discount effectiveness analysis
- Sales forecasting
