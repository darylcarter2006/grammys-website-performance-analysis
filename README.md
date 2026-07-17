# Grammys Website Performance Analysis

Analyzing the impact of splitting grammy.com and recordingacademy.com into two independent websites, using daily traffic, engagement, and demographic data from The Recording Academy (2017-2023).

## Background

In February 2022, The Recording Academy split its combined web presence into two dedicated properties — **grammy.com** (the consumer-facing awards/fan site) and **recordingacademy.com** (the industry/membership site) — to better serve their distinct audiences. This project analyzes whether that split actually improved user engagement, using six years of daily traffic data plus demographic and device-level breakdowns.

## Key Findings

- **Show Night dominates traffic.** The Grammy Awards ceremony draws roughly **43x** the visitors of a typical day (~1.39M vs. ~32K). A secondary, lesser-known spike also lines up with the annual nominations announcement.
- **The split improved engagement depth.** Pages per session rose from **1.59** (combined era) to **2.14** on grammy.com (+35%) and **2.78** on recordingacademy.com (+75%) — the strongest and most consistent positive signal in the data.
- **The two audiences now behave differently.** recordingacademy.com attracts a smaller, more invested, slightly younger audience with longer sessions (128.5s avg.); grammy.com serves a broader, more casual fan base with shorter but more page-dense visits (83.0s avg.).
- **Relative to a competitor benchmark** (American Music Awards website, Apr-Jun 2023), Grammys beats AMA on bounce rate (40.16% vs. 54.31%) but trails on time-on-site and pages/session, indicating room to grow session depth.
- **Recommendation:** keep the sites split, and focus the next round of strategy on reducing dependence on the single-night traffic spike.

## Repository Structure

```
grammys-website-performance-analysis/
├── notebooks/
│   └── website_performance_analysis.ipynb   # full analysis, code, charts, and write-up
├── data/                                     # source CSVs (traffic, demographics, device split)
├── figs/
│   └── ama_benchmark_dashboard.png           # competitor benchmark dashboard used in Section 6
├── reports/
│   └── executive_memo.md                     # standalone business recommendation memo
├── requirements.txt
└── README.md
```

## Data

| File | Description |
|---|---|
| `grammy_live_web_analytics.csv` | Daily traffic for grammy.com, 2017-2023 (spans the pre- and post-split periods) |
| `ra_live_web_analytics.csv` | Daily traffic for recordingacademy.com, post-split only |
| `grammys_age_demographics.csv` / `tra_age_demographics.csv` | Visitor age-group breakdowns for each site |
| `desktop_users.csv` / `mobile_users.csv` | Daily visitor counts by device type |

## Tools

- Python — `pandas` for data wrangling, `plotly.express` for visualization
- Jupyter Notebook

## Running Locally

```bash
git clone <this-repo-url>
cd grammys-website-performance-analysis
pip install -r requirements.txt
jupyter notebook notebooks/website_performance_analysis.ipynb
```

## Author

Daryl Carter
