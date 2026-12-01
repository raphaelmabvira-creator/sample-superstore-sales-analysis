# Sample Superstore Sales & Profitability Analysis

## Project Overview

This project explores sales and profitability performance using the Sample Superstore dataset. The objective was to identify business trends, evaluate product and regional performance, and generate insights that could support better business decisions.

The project demonstrates an end to end data analytics workflow, from data cleaning and exploratory analysis in Python to interactive dashboard development in Power BI.

## Tools & Technologies

- **Python:** Data cleaning, manipulation and exploratory data analysis.
- **Pandas:** Data preparation and analysis.
- **Matplotlib:** Data visualisation.
- **Power BI Desktop:** Interactive dashboard development and data visualisation.
- **DAX:** Creation of business performance measures.
- **GitHub:** Project documentation and portfolio publishing.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Sales | $2,296,195.59 |
| Total Profit | $286,241.42 |
| Profit Margin | 12.47% |
| Total Quantity Sold | 37,820 |
| Average Discount | 15.63% |

## Key Business Findings

### Sales
- Sales has a couple of outlier values which were kept because These are real sales transactions, not obvious data entry errors,
large orders are part of the business and should be included and not removed because them would change the overall picture of sales performance. 
 
### Product Category Performance
- Technology generated the highest sales and total profit among the three product categories.

### Sub-Category Performance
- Copiers, Phones and Accessories were the top three contributors to total profit.
- Tables, Bookcases and Supplies were the three loss making sub-categories.

### Regional Performance
- West generated the highest regional profit, approximately $108K.
- Central generated the lowest regional profit, approximately $40K.

### Customer Segment Performance
- Consumer generated the highest sales, approximately $1.16 million.
- Consumer also generated the highest total profit.
- Home Office achieved the highest profit margin.

### Discount Analysis
- Higher discounts were associated with lower profitability in parts of the dataset.
- The relationship between discount and profit was negative but relatively weak (correlation: -0.2197).
- This suggests that discounting is one factor worth investigating, rather than the sole explanation for profitability differences.
- The Correlation Matrix revealed that quantity doesn't increase with discount.


## Power BI Dashboard
![Power BI Sales Dashboard](Dashboard_Screenshot.png)
The Power BI dashboard includes:
- Five KPI cards.
- Sales by Product Category.
- Profit by Product Category.
- Profit by Region.
- Sales by Customer Segment.
- Profit by Customer Segment.
- Profit by Product Sub-Category.
- Interactive Region, Category and Segment slicers.

## Recommendations

1. Investigate the causes of losses in Tables, Bookcases and Supplies.
2. Review discount policies, particularly for low-performing sub-categories such as Tables and Bookcases.
3. Investigate the factors contributing to the strong performance of the West region.
4. Evaluate opportunities to improve the profitability of the Central region.
5. Continue monitoring the performance of each customer segment.

## Project Limitations

The dataset does not contain a usable date column in the cleaned analysis, so time series and sales growth analysis could not be performed.

The findings describe the dataset and should not automatically be interpreted as proof of causation.

## Raphael Mabvira

**Data Analytics Portfolio Project**

Skills demonstrated: Data Cleaning | Exploratory Data Analysis | Python | Pandas | Data Visualisation | Power BI | DAX | Business Intelligence
