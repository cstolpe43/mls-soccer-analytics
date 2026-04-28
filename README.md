# MLS Soccer Analytics — Player Performance, Team Standings & Predictive Modeling

An end-to-end data analysis project exploring Major League Soccer performance data, from 2024 player-level statistics to historical team standings trends. Includes an Inter Miami CF spotlight covering their record-breaking 2024 Supporters' Shield season and a linear regression model predicting final standings points from goals scored and conceded.

---

## Project Overview

This project applies exploratory data analysis, data visualization, and predictive modeling to two MLS datasets spanning nearly three decades of league history. The analysis answers four core questions:

1. Who were the top performers in the 2024 MLS season, and how did Inter Miami's historic roster compare to the rest of the league?
2. Which teams have sustained the highest performance levels across MLS history?
3. How strongly does goal differential predict final standings position?
4. Can a simple linear model using only goals for and goals against accurately predict a team's final points total?

---

## Key Findings

**2024 Player Analysis**
- Inter Miami won the 2024 Supporters' Shield with a record 74 points — the greatest single-season performance in MLS history
- Messi recorded 20 goals and 16 assists in just 19 appearances, posting the highest goals-per-90 rate among players with 10+ goals
- Inter Miami's attacking output was the product of a deep squad rather than dependence on a single player

**Historical Standings**
- Goal differential is the strongest single predictor of final points (Pearson r > 0.90)
- A small group of clubs have sustained elite points-per-game averages across multiple decades
- Eastern and Western Conference competitive balance has fluctuated significantly across MLS history

**Predictive Model**
- A linear regression model using only GF and GA achieves R² > 0.90 on held-out data
- Goals For and Goals Against contribute approximately symmetrically to standings outcomes
- RMSE of ~6 points represents residual variance from schedule strength, home/away splits, and situational factors

---

## Dataset Sources

| Dataset | Source | Coverage |
|---------|--------|----------|
| 2024 MLS Player Stats | [Kaggle — flynn28](https://www.kaggle.com/datasets/flynn28/mls-player-stats-database) | 2024 season, 818 players |
| Historical MLS Standings | [Kaggle — josephvm](https://www.kaggle.com/datasets/josephvm/major-league-soccer-dataset) | 1996–2021, all teams |
| MLS Match Results | [Kaggle — josephvm](https://www.kaggle.com/datasets/josephvm/major-league-soccer-dataset) | 1996–2022, 7,000+ matches |

---

## Technical Stack

- **Language:** Python 3.x
- **Environment:** Jupyter Notebook
- **Libraries:** pandas, NumPy, matplotlib, scikit-learn

---

## Repository Structure

```
mls-soccer-analytics/
│
├── data/
│   └── README.md                        # Data download instructions
│
├── notebooks/
│   ├── 01_data_exploration.ipynb        # Load, profile, and validate all datasets
│   ├── 02_player_analysis.ipynb         # 2024 player stats and Inter Miami spotlight
│   ├── 03_team_standings.ipynb          # Historical standings trends and team rankings
│   └── 04_predictive_model.ipynb        # Linear regression: GF + GA → Points
│
├── outputs/
│   └── figures/                         # All saved visualizations
│
└── README.md
```

---

## Visualizations

The project produces eight figures across the four notebooks:

- Goals per game trend — MLS historical average (1996–2022)
- Top 15 goal scorers — 2024 MLS season with Inter Miami highlighted
- Top 15 players by goal contributions (goals + assists)
- Team total goals — 2024 MLS season
- Inter Miami CF top 10 contributors — 2024 season spotlight
- League trends — average points and goals by season
- All-time team PPG rankings
- Goal differential vs. points scatter with correlation
- Predicted vs. actual points — model performance

---

## Inter Miami 2024 Season Context

Inter Miami CF's 2024 MLS regular season broke the all-time points record with 74 points, surpassing the previous record by a significant margin. Lionel Messi contributed 20 goals and 16 assists in 19 appearances. The club's Supporters' Shield win represented the culmination of a roster built around world-class talent supported by experienced MLS contributors — a case study in how individual brilliance and squad depth interact to produce historically elite team performance.
