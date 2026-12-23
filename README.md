# Zippto – Night Owl Data Analytics Project

## Project Overview

This project analyzes Zippto, a 10-minute grocery delivery platform, to evaluate the profitability of its midnight-to-4 AM delivery service and measure the impact of a free-delivery experiment on customer behavior and business performance.

The analysis uses Python, Pandas, SQL, DuckDB, and Power BI to generate business insights and provide data-driven recommendations.

## Power BI Dashboard

[View Interactive Dashboard](https://app.powerbi.com/groups/me/reports/2a5d6d46-5aa7-4444-b54b-198c7966b559/8a5738a43b16b18cb450?experience=power-bi&bookmarkGuid=fcf19c4300550607a3ac)
## Business Objectives

- Evaluate the profitability of midnight-to-4 AM deliveries.
- Analyze contribution margin across different hour bands and cities.
- Identify operational performance trends.
- Measure the impact of free delivery on customer conversion, order frequency, and contribution.
- Provide recommendations to support business decisions.

## Tools and Technologies

- **Python:** Data cleaning and analysis
- **Pandas:** Data manipulation
- **SQL:** Business analysis queries
- **DuckDB:** SQL execution
- **Google Colab:** Development environment
- **Power BI:** Interactive dashboard
- **GitHub:** Project documentation and version control

## Dataset Information

The project uses the following datasets:

- Orders
- Customers
- Stores
- Riders
- Rider cost by hour
- Cost sheet
- Experiment assignment

*Note: An item-level dataset was not available, so product-level analysis was outside the scope of this project.*

## Project Methodology

1. Data loading and exploration
2. Data cleaning and preprocessing
3. Data quality validation
4. Revenue and operational cost calculations
5. Contribution margin analysis
6. SQL-based business analysis
7. A/B experiment evaluation
8. Power BI dashboard development
9. Business recommendations

## Key Business Findings

### Night Delivery Profitability

- Night contribution margin per delivered order: approximately **-₹18.69**.
- Daytime contribution margin per delivered order: approximately **₹96–₹98**.
- Night deliveries had an average delivery duration of approximately **12.51 minutes**.

### Free Delivery Experiment

- Control conversion rate: **95.81%**.
- Free-delivery conversion rate: **96.26%**.
- Control contribution per assigned customer: **₹659.77**.
- Free-delivery contribution per assigned customer: **₹643.30**.

The free-delivery group showed a slight increase in conversion but lower contribution per assigned customer.

## Business Recommendation

Avoid offering free delivery to all customers without conditions. Consider targeted or conditional free-delivery offers and investigate ways to improve night delivery economics before expanding the service.

## Project Files

| File | Description |
|---|---|
| `Zippto_Night_Owl_Analysis.ipynb` | Python and SQL analysis notebook |
| `Zippto_Night_Owl_Dashboard.pbix` | Power BI dashboard |
| `Zippto_Night_Owl_Project_Report.pdf` | Final project report |
| `zippto_night_owl_v1_dataset.zip` | Project datasets |

All project files are available inside the `Zippto_Project` folder.

## How to Run the Project

1. Download the analysis notebook.
2. Download and extract the dataset ZIP.
3. Upload the notebook to Google Colab.
4. Update dataset paths if required.
5. Run the notebook cells in order.

## Author

**Data Analytics Project – Zippto Night Owl**

Technologies: Python | SQL | Pandas | DuckDB | Power BI
