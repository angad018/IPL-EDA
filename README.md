# IPL 2008–2025 — End-to-End EDA

A data analysis project on 17 seasons of IPL ball-by-ball data. Built as my second EDA project after completing a stock market analysis on ICICI Bank NSE data.

The goal was to go beyond surface-level stats and find patterns that even regular cricket fans wouldn't immediately know — and to be honest about what the data can and cannot tell you.

---

## Dataset

- `ipl_deliveries-25.csv` — 278,034 ball-by-ball records (2008–2025)
- `ipl_matches-24.csv` — 1095 match-level records (2008–2024)
- Source: Kaggle IPL dataset

**Data quality issues found and fixed:**
- Franchise rebrands mapped (Delhi Daredevils → Delhi Capitals, Kings XI Punjab → Punjab Kings, etc.)
- Season year parsing bug for cross-year seasons (2007/08, 2009/10, 2020/21)
- Superover deliveries separated from main data (171 balls across 15 matches)
- Venue name inconsistencies across seasons
- 2025 deliveries have no match-level join partner — handled separately

---

## What this project covers

| Phase | Focus |
|-------|-------|
| 1 | Data loading, cleaning, franchise unification |
| 2 | Tournament overview — growth across 17 seasons |
| 3 | Team performance — win rates, toss impact, bat first vs chase |
| 4 | Batting deep dive — efficiency matrix, phase-wise evolution |
| 5 | Bowling deep dive — wicket takers, economy, death specialists |
| 6 | Venue analysis — scoring profiles, chase success rates |
| 7 | Counterintuitive findings — myths vs data |
| 8 | Honest conclusions and limitations |

---

## Top 10 findings

**1. IPL scoring exploded post-2022**
Average innings score grew only 11 runs across 2008–2019, then jumped 18 runs between 2022 and 2024 alone. Death over run rate went from 9.5 to 10.4 RPO — the biggest structural change in IPL history.

**2. Toss is nearly meaningless**
Toss winner wins 50.6% of matches — a 0.6% edge across 1095 matches. Statistically meaningless. At Uppal Hyderabad, winning the toss is actually a disadvantage (34.7% win rate for toss winners).

**3. CSK's powerplay paradox**
CSK has the lowest average powerplay score of all active franchises (46.3 runs) yet the highest overall win rate (58%). Proves IPL matches are won through death batting and bowling, not powerplay aggression.

**4. Delhi: highest scoring ground, but batting first wins there**
Arun Jaitley Stadium averages 190 runs per innings — joint highest in IPL. But chasing teams win only 43.8% there. High totals create pressure that chasing teams can't handle. Scoring environment ≠ chasing environment.

**5. Spinners dominate wicket taking**
8 of the top 15 IPL wicket takers are spinners. Chahal leads with 221. Despite flat pitches and short boundaries, the middle overs economy rate is nearly identical to powerplay (7.50 vs 7.47).

**6. Narine is the most complete T20 bowler in IPL history**
Best overall economy (6.66), best death over economy (7.16) despite being a spinner, and 192 wickets across 187 matches. No other bowler combines all three.

**7. KKR are the most clutch team, RCB the most consistent chokers**
KKR: 52.2% league win rate → 76.9% in knockouts (+24.7%)
RCB: 48.2% league win rate → 30.8% in knockouts (-17.4%)
17 seasons of evidence — this is structural, not random.

**8. Jaipur is the strongest chase venue in IPL**
Sawai Mansingh Stadium: 68.1% chase success across 47 matches. Dew factor in evening games is real and measurable.

**9. Gujarat Titans win more away than at home**
52.4% home win rate vs 70.8% away — the largest reverse home advantage in IPL. World's largest stadium (132,000 capacity) may create pressure rather than comfort for a newer franchise.

**10. Powerplay score predicts match outcome linearly**
Teams scoring 65+ in powerplay win 61.7% of matches. Teams scoring under 35 win only 21.5%. Every bracket is cleanly higher — a near-perfect staircase relationship.

---

## Honest limitations

This EDA describes how IPL **has worked** across 17 seasons. It cannot predict future outcomes because:

- Squads change completely after every auction
- Current player form is not in this dataset
- No injury or weather information
- Recent seasons (2023–2025) are underrepresented in some analyses

For real match prediction you would need current squad data, recent T20 form, and a proper ML classification model — not historical averages.

---

## How to run

```bash
pip install pandas numpy matplotlib
```

1. Download IPL dataset from Kaggle
2. Place `ipl_deliveries-25.csv` and `ipl_matches-24.csv` in project folder
3. Open `IPL_EDA_2008_2025.ipynb`
4. Run all cells top to bottom

---

## Tools

Python · Pandas · NumPy · Matplotlib

---

## Project structure

```
IPL_EDA/
├── IPL_EDA_2008_2025.ipynb
├── ipl_deliveries-25.csv
├── ipl_matches-24.csv
├── ipl_deliveries_clean.csv
├── ipl_matches_clean.csv
├── ipl_joined_clean.csv
├── outputs/
│   └── plots/
└── README.md
```

---

*Second EDA project. Feedback welcome.*
