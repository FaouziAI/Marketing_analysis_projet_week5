
# Marketing Analytics Project – Week 5

## 1. Project Overview

This project focuses on analyzing digital marketing campaign performance using Python.

The objective is to automate the calculation of key marketing performance indicators (KPIs) and compare the effectiveness of different advertising campaigns.

The dataset contains performance data from three hypothetical Meta Ads campaigns for a Moroccan healthy food delivery business.

## 2. Business Objective

The marketing team wants to identify which campaign generates the best results based on advertising costs, customer acquisition, and revenue.

The analysis aims to answer the following questions:

- Which campaign generates the highest CTR?
- Which campaign has the lowest CPC and CPL?
- Which campaign converts the most leads into orders?
- Which campaign generates the highest ROAS?

## 3. Dataset

File: `campaign_performance.csv`

The dataset contains 6 observations representing 3 marketing campaigns over 2 days.

| Column | Description |
|---|---|
| campaign | Campaign name |
| date | Campaign date |
| spend_mad | Advertising spend in MAD |
| impressions | Number of impressions |
| clicks | Number of clicks |
| leads | Number of leads |
| orders | Number of orders |
| revenue_mad | Revenue generated in MAD |

## 4. Tools and Technologies

- Python
- Jupyter Notebook
- CSV
- Python standard library (`csv`)

## 5. Analysis Process

The project follows these steps:

1. Import the CSV dataset.
2. Explore and read the data using Python.
3. Aggregate campaign performance using dictionaries and loops.
4. Create reusable functions to calculate marketing KPIs.
5. Generate an automated campaign performance report.
6. Identify the best-performing campaign.

## 6. Marketing KPIs

The following indicators were calculated:

- **CTR:** Click-through rate.
- **CPC:** Cost per click.
- **CPM:** Cost per thousand impressions.
- **CPL:** Cost per lead.
- **Conversion Rate:** Percentage of leads converted into orders.
- **ROAS:** Return on advertising spend.

## 7. Key Findings

- **Office Lunch** achieved the highest ROAS (21.67x).
- **Healthy Meals** achieved the highest CTR (2.50%).
- **Healthy Meals** also had the lowest CPC (0.40 MAD).
- **Office Lunch** achieved the highest lead-to-order conversion rate (38.24%).

## 8. Marketing Recommendations

- Consider gradually increasing the budget for Office Lunch while monitoring its performance.
- Investigate why Fitness Box has a lower conversion rate.
- Maintain and monitor Healthy Meals because of its strong click performance and competitive acquisition costs.
- Collect more data before making significant budget allocation decisions.

## 9. Project Structure

```text
Marketing_analysis_projet_week5/
│
├── campaign_performance.csv
├── projetweek5.ipynb
└── README.md
```

## 10. Conclusion

This project demonstrates how Python can be used to automate marketing campaign analysis.

It also provides practical experience with CSV files, dictionaries, loops, functions, and marketing KPI calculations.

The next step is to use Pandas to perform more advanced data manipulation and exploratory data analysis.
