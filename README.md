# PLP Data Analytics – Assignment 4
## Student Performance EDA and Duka Electronics Board Report

This project contains two data analytics engagements completed using Python, pandas, NumPy, Matplotlib, and Seaborn.

## Project Structure

- `generate_data.py` – generates the student performance and Duka sales datasets.
- `student_performance.csv` – student performance dataset.
- `duka_sales.csv` – Duka Electronics sales dataset.
- `student_eda.ipynb` – Student Performance Exploratory Data Analysis.
- `board_report.ipynb` – Duka Electronics business analysis and board report.
- `figures/` – charts produced for both engagements.
- `reports/duka_board_report.png` – one-page Duka Electronics board report.
- `screenshots/` – Looker Studio dashboard screenshots.
- `dashboard.md` – dashboard link, features, screenshots, and limitations.
- `requirements.txt` – Python dependencies.

## Engagement 1: Student Performance EDA

The first engagement explores a synthetic dataset of 1,200 students across five counties.

### Five Key Findings

1. **Overall performance:** The average student score was 72.01, with a median of 71.67.
2. **Performance bands:** 99 students (8.25%) were At Risk, 672 (56%) were Meeting expectations, and 429 (35.75%) were Exceeding expectations.
3. **Study hours and performance:** Study hours had a positive correlation of approximately 0.704 with average score. The descriptive trend had a slope of 2.1166 points per additional study hour and an R-squared of 0.4954. This does not establish causation.
4. **School type:** Private schools recorded an average score of 76.01 compared with 70.46 in public schools, a difference of 5.55 points. The analysis does not establish why this difference exists.
5. **County risk distribution:** Nairobi had the highest At Risk share at 9.24%, while Nakuru had the lowest at 6.44%.

The analysis includes data quality checks, descriptive statistics, distributions, correlations, segmentation, comparisons, and a study-hours trend analysis.

## Engagement 2: Duka Electronics Board Report

The second engagement analyses synthetic Duka Electronics sales data for January–June 2026 (H1 2026).

It examines:
- Total revenue, orders, and units sold.
- Monthly revenue trends.
- Revenue by branch.
- Revenue by product.
- Revenue by sales channel.
- Business findings and recommendations for H2 2026.

### One-Page Board Report

![Duka Electronics H1 2026 Board Report](reports/duka_board_report.png)

### Board Summary (150 words)

Duka Electronics generated KES 71,792,500 in sales revenue across 1,000 orders and 3,012 units from January to June 2026. Nairobi contributed the largest branch share, at 36.36%, while Eldoret contributed the smallest, at 12.32%. Laptops generated KES 41,535,000, and tablets generated KES 19,348,000; together, these products represented 84.80% of total revenue. In-store sales led channels with 57.07%, followed by online at 31.74%. Monthly revenue peaked in April at KES 13,518,300 before declining to KES 10,903,400 in June, a 19.34% decrease. For H2 2026, management should investigate the May–June decline, review product availability and margins for laptops and tablets, and assess opportunities to improve online sales. Nairobi's practices may offer lessons for other branches. These figures describe sales revenue, not profit, because costs and expenses are unavailable. The dataset is synthetic and intended for educational analysis; results should not be treated as verified company performance or used alone for operational decisions.

## Interactive Dashboard

The Looker Studio dashboard and its screenshots are documented here:

[View dashboard documentation](dashboard.md)

[Open the interactive Looker Studio dashboard](https://datastudio.google.com/reporting/ba75ea53-d5b2-4bd0-bffa-ad3a138b4c1f)

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Generate the datasets:

   ```bash
   python generate_data.py
   ```

4. Open `student_eda.ipynb` to explore student performance.
5. Open `board_report.ipynb` to explore Duka Electronics sales and the board report.

The notebooks can also be opened and run in Google Colab.

## Limitations

- Both datasets are synthetic educational datasets.
- Student performance associations do not establish causation.
- Duka revenue is sales value, not profit; cost and expense data are unavailable.
- Findings should not be treated as verified real-world company performance.
