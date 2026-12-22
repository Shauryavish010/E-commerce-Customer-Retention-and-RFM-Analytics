# E-commerce Customer Retention & RFM Analytics

An end-to-end customer analytics project on the Olist Brazilian e-commerce dataset, using **PostgreSQL** for data modelling, **Python** for RFM segmentation and cohort retention, and **Power BI** for a three-page dashboard.

**Key finding:** 97% of customers buy only once and month-1 retention is 0.47%. The growth lever is not acquisition, it is getting new customers to make a second purchase.

| Overview | RFM Segments | Retention |
|---|---|---|
| ![Overview](images/page1_overview.png) | ![RFM Segments](images/page2_rfm_segments.png) | ![Retention](images/page3_retention.png) |

## Key results

| Metric | Value |
|---|---|
| Customers | 93,357 |
| Revenue | R$15.42M |
| Average order value | R$159.9 |
| One-time buyers / repeat rate | 97.0% / 3.0% |
| Average month-1 retention | 0.47% |

| Segment | Customers | % of revenue | Avg spend | Avg recency (days) |
|---|---|---|---|---|
| At Risk High-Value | 22.1% | 40.0% | R$298.41 | 336 |
| New High Value | 31.0% | 36.7% | R$195.92 | 91 |
| Lost/Low-Value | 36.1% | 15.8% | R$72.47 | 338 |
| Loyal Repeat Buyers | 1.9% | 3.7% | R$317.45 | 132 |
| New Customers | 7.8% | 1.9% | R$39.58 | 90 |
| Lapsed Repeat Buyers | 1.1% | 1.9% | R$292.32 | 382 |

## Insights and recommendations

- **Win back At Risk High-Value customers first.** They are 22.1% of customers but 40.0% of revenue, and have not ordered in about 336 days.
- **Convert New High Value customers into repeat buyers.** They bring 36.7% of revenue, so a second-order incentive in the first 30 to 60 days is the biggest retention opportunity.
- **Protect Loyal Repeat Buyers.** They are only 1.9% of customers but spend the most per head.
- **Deprioritise Lost/Low-Value customers.** Cheap automated campaigns are enough.
- **Retention is weak from the start.** Only 0.47% return in month 1, and returning customers stay at roughly 0.1% to 0.3% afterwards.

## Methodology

- **Customer** = `customer_unique_id` (Olist creates a new `customer_id` for every order). Delivered orders only.
- **Revenue** = sum of `payment_value` in Brazilian reais, including freight.
- **RFM:** recency and monetary value are scored 1 to 5 with quintiles. Frequency uses the raw order count, because 97% of customers have one order.
- **Segments:** 2+ orders → *Loyal* (R ≥ 3) or *Lapsed* (R < 3). One order → *New High Value* (R ≥ 4, M ≥ 2), *New Customers* (R ≥ 4), *At Risk High-Value* (M ≥ 4), otherwise *Lost/Low-Value*.
- **Cohorts:** grouped by first-purchase month. The heatmap covers 2017-01 to 2018-06, because earlier cohorts are tiny, and unobserved months are left blank.

## Repository structure

```
├── data/raw/            # Olist CSVs (download from Kaggle)
├── edited_sql/          # schema, data quality checks, analysis views
├── python/              # customer_analysis.ipynb (RFM, cohorts, exports)
├── powerbi/             # .pbix, theme, DAX measures, dashboard data
├── images/              # dashboard screenshots
├── rfm_segments.csv
└── cohort_retention.csv
```

## How to run

1. Download the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) into `data/raw/`.
2. Create a PostgreSQL database named `ecommerce_analytics`, run `edited_sql/01Database_setup_edited.sql`, then import the CSVs.
3. Run `edited_sql/02Data_quality_checks_edited.sql`.
4. Create `python/.env` containing `DB_PASSWORD=<your password>` (git-ignored), install `sqlalchemy psycopg2-binary pandas numpy matplotlib seaborn jupyter`, and run `python/customer_analysis.ipynb`.
5. Open `powerbi/RFM_Dashboard.pbix` in Power BI Desktop and point the data sources to the CSVs.

## Limitations

The data covers Sept 2016 to Aug 2018. With 97% one-time buyers, segments rely on recency and spend, so labels like "At Risk" describe a pattern, not a prediction. The Retention page covers all customers, so the segment slicer does not filter it.

## Author

**Shaurya Vishwakarma** · [LinkedIn](https://linkedin.com/in/shaurya-vishwakarma/) · [GitHub](https://github.com/Shauryavish010) · shauryavish010@gmail.com
