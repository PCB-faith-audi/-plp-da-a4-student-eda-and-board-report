
# Assignment 4: Student Performance EDA and Duka Board Report

Two analyst engagements in one repository: finding the story (EDA for a county education office) and telling it (a one-page visual report and dashboard for the Duka Electronics board).

## The two engagements

**Engagement 1: County Education Office.** A County Director of Education needs evidence on which learners are most at risk and what is associated with better results. `student_eda.ipynb` explores 1,200 students (seed 55) through the five EDA steps (Structure, Univariate, Bivariate, Multivariate, Hypotheses) and ends with Findings, Recommendations and Limitations.

**Engagement 2: Duka Electronics Board.** The board needs a single-page visual report on H1 2026 sales and a recommendation for H2. `board_report.ipynb` holds the storyboard (audience, decision, Big Idea, SCR), every chart, the before/after chart makeover and the one-page report. A live Looker Studio dashboard is linked in `dashboard.md`.

## How to run

```bash
pip install -r requirements.txt
python generate_data.py          # creates student_performance.csv (seed 55) and duka_sales.csv (seed 2026)
jupyter notebook                 # open and run student_eda.ipynb and board_report.ipynb top to bottom
```

Run the notebooks with *Restart Kernel and Run All*. They write charts to `figures/`, the board report to `reports/` and the dashboard data to `data/`.

## Repository contents

| Path | Purpose |
|---|---|
| `generate_data.py` | Both dataset generators, unchanged |
| `student_eda.ipynb` | Engagement 1 analysis |
| `board_report.ipynb` | Engagement 2 storyboard, charts, makeover and report |
| `figures/` | EDA charts, plus `before.png` and `after.png` |
| `reports/duka_board_report.png` | One-page board report (PDF copy included) |
| `dashboard.md` | Looker Studio link and screenshots |
| `data/duka_sales_enriched.csv` | Data source for the dashboard |
| `requirements.txt` | Libraries used |

## Five key EDA insights (Engagement 1)

1. **99 of 1,200 learners (8.2%) are At Risk** (average below 60). The overall mean is 72.0; 56.0% are Meeting and 35.8% Exceeding.
2. **Study hours show the strongest link to scores** (r = 0.70). Each extra weekly study hour is associated with 2.12 more points (R² = 0.50). The At Risk share falls from 21.2% in the fewest-hours quartile to 0.3% in the most-hours quartile.
3. **Attendance matters too** (r = 0.36). The At Risk share is 17.7% in the low-attendance third versus 2.6% in the high-attendance third.
4. **Private schools score 5.5 points higher than Public** (76.0 vs 70.5; 95% bootstrap interval 4.5 to 6.6). The gap stays positive in every attendance band and every study-hour quartile, so attendance and study time do not explain it away.
5. **County and gender differences are small.** The At Risk share ranges only from 6.4% to 9.2% by county (Nairobi highest), and girls and boys differ by 0.2 points. The sharpest risk group is low attendance plus fewest study hours: 102 students, 45.1% of them At Risk.

All findings are associations, not proof of cause (see Limitations in the notebook).

## Final one-page board report

![Duka Electronics board report](reports/duka_board_report.png)

## Board Summary (150 words)

Duka Electronics sold KES 71.8 million across 1,000 orders in the first half of 2026. Almost all of it comes from two products: laptops bring in 58% of revenue and tablets 27%. Nairobi is our biggest branch at 36%. The concern is the trend. Monthly revenue peaked in April at KES 13.5 million and has fallen two months in a row to KES 10.9 million. Laptops explain nearly all of that drop, falling from KES 8.1 million to KES 5.7 million. Online is a bright spot: it brings in 32% of revenue, and online orders are as large as in-store ones. Chargers and headphones make up 37% of orders but only 3% of revenue. For the second half we recommend four steps: win back laptop sales, protect tablets, invest in online growth, and sell chargers and headphones as add-ons to bigger orders. These steps protect our biggest revenue sources first.

## Dashboard

See [dashboard.md](dashboard.md) for the public Looker Studio link and screenshots.
