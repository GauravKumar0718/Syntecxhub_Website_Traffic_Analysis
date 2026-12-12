# Website Traffic Analysis

A beginner-friendly exploratory data analysis (EDA) of website traffic from Google Analytics 4 (GA4). The project answers a simple question: **where does our traffic come from, how engaged are these visitors, and when do they show up?**

No prior analytics knowledge is needed to follow along. Key terms are explained below.

---

## Quick glossary

| Term | Meaning |
|---|---|
| **Users** | Unique visitors in a given hour |
| **Session** | One visit to the website (a user can have many) |
| **Engaged session** | A visit that lasted 10+ seconds, had a conversion event, or viewed 2+ pages |
| **Engagement rate** | Engaged sessions ÷ total sessions |
| **Channel group** | Where the visit came from (Direct, Organic Search, Organic Social, Referral, etc.) |

---

## Dataset

- **File:** `data-export (1).csv`, exported from GA4
- **Rows:** 3,182 (one row per channel per hour)
- **Period:** 6 April 2024 to 3 May 2024
- **Channels:** Direct, Organic Social, Organic Search, Referral, Unassigned, Organic Video, Email

| Column | Description |
|---|---|
| Channel group | Traffic source category |
| DateHour | Date and hour (`YYYYMMDDHH`) |
| Users / Sessions | Visitors and visits in that hour |
| Engaged sessions | Sessions that counted as engaged |
| Average engagement time per session | Time actively spent, in seconds |
| Engaged sessions per user | Engaged sessions ÷ users |
| Events per session | Average interactions per visit |
| Engagement rate | Share of sessions that were engaged (0 to 1) |
| Event count | Total events recorded |

> **Note:** the raw CSV has a comment line (`# ----`) above the real header. The notebook fixes this in the cleaning step.

---

## Questions answered

1. What patterns appear in sessions and users over time?
2. Which channel brings the most users?
3. Which channel has the highest average engagement time?
4. How does engagement rate vary by channel?
5. Which channels have more engaged than non-engaged sessions?
6. At what hours does each channel drive the most traffic?
7. Is high traffic linked to a high engagement rate?

## Key findings

1. **Clear daily cycle.** Traffic rises and falls every day, with a steady pattern across the month. The busiest hour was 17 April, 6 PM (513 sessions).
2. **Organic Social is the top channel**, with about 47,600 users, well ahead of Direct (about 30,000), Organic Search (about 28,400) and Referral (about 26,800).
3. **Organic Video has the longest engagement time** (about 180 seconds per session on average), followed by Referral (about 93 seconds). Organic Video has very little traffic (141 sessions), so treat this as a hint rather than a firm conclusion.
4. **Referral has the best engagement rate** among the large channels (about 66%), then Organic Search (about 58%) and Organic Social (about 54%). Direct is lowest (about 46%).
5. **Direct is the only large channel with more non-engaged than engaged sessions** (about 46% engaged). Referral, Organic Search and Organic Social all have more engaged sessions than non-engaged ones. Unassigned traffic is almost never engaged.
6. **Peak hours differ by channel.** Organic Social is busiest around midnight and 7 to 9 PM, Direct peaks late at night (11 PM), Referral in the evening (about 9 PM) and Organic Search in the afternoon (about 2 PM). Overall, traffic is highest from 7 to 9 PM and lowest from 4 to 6 AM.
7. **Traffic and engagement rate are essentially unrelated** (correlation of about -0.05), so more visitors does not mean better engagement.

*All figures are calculated from this dataset. Small channels (Email, Organic Video, Unassigned) have too few sessions for strong conclusions.*

---

## What the notebook does

1. **Load and clean:** fix the header row, rename columns, convert `DateHour` to a datetime, convert metrics to numbers and extract the hour of day.
2. **Inspect:** `info()` and `describe()` to check types and ranges.
3. **Visualise:**
   - Line chart: sessions and users over time
   - Bar chart: total users by channel
   - Bar chart: average engagement time by channel
   - Box plot: engagement rate by channel
   - Bar chart: engaged vs non-engaged sessions by channel
   - Heatmap: sessions by hour and channel
   - Line chart: engagement rate vs sessions over time

## Tech stack

Python 3, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## How to run

```bash
# 1. Install dependencies
pip install numpy pandas matplotlib seaborn jupyter

# 2. Put the dataset in the same folder as the notebook
#    (named "data-export (1).csv", or edit the filename in the notebook)

# 3. Launch the notebook and run all cells
jupyter notebook Website_Traffic_Analysis_Project.ipynb
```

## Project structure

```
.
├── Website_Traffic_Analysis_Project.ipynb
├── data-export (1).csv
└── README.md
```

## Possible improvements

- Compare weekday vs weekend traffic (weekends are noticeably quieter in this data)
- Plot engagement rate on its own scale, since it is invisible next to sessions in the last chart
- Remove outliers in engagement time (the maximum is 4,525 seconds)
- Forecast future traffic or build a dashboard

