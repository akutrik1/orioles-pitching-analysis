# Baltimore Orioles Pitching Analysis

**Status: In Progress — Data Engineering Phase**

## The Question

Do individual pitching metrics such as spin rate, velocity, pitch mix, etc. meaningfully correlate with overall pitcher efficiency? Or are outcomes driven by factors that go beyond what a pitcher can control on a given outing?

This project uses the entirety of the 2024 season of Baltimore Orioles pitching data to explore those relationships.

---

## Motivation

Pitcher evaluation in baseball has traditionally relied on counting stats like ERA and wins. But modern baseball analytics has shifted toward metric-based evaluation — how hard does a pitcher throw, how much does the ball spin, what pitches do they use and how often? This project asks whether those underlying metrics actually predict how efficiently a pitcher performs.

Pitching is an essential part of the game and building a staff of reliable, efficient pitchers is crucial for a team's success. Discovering specific attributes to look for in either a future prospect, or a trade opportunity can grant team's a competitive edge in their pitchers and their overall success.

---

## Data

- **Source:** [Statcast / Baseball Savant](https://baseballsavant.mlb.com/)
- **Scope:** One full season of Baltimore Orioles pitching data
- **Key variables:** Spin rate, average velocity, pitch type distribution, and pitcher efficiency metrics

---

## What's Been Done

- [x] Sourced raw Statcast pitching data for all Orioles pitchers in the target season
- [x] Cleaned and resolved inconsistencies across pitcher records
- [x] Engineered a structured, analysis-ready dataset
- [ ] Exploratory data analysis and correlation analysis
- [ ] Visualization of metric-to-efficiency relationships
- [ ] Summary of findings

---

## Tools

- Python
- pandas
- Matplotlib
- Jupyter Notebook

---

## Repository Structure

```
orioles-pitching-analysis/
│
├── data/
│   └── orioles_pitching_clean.csv   # Cleaned dataset
├── notebooks/
│   └── 01_data_cleaning.ipynb       # Data sourcing and cleaning
└── README.md
```

---

*This project is actively in development. Check back for updates as analysis and visualizations are added.*
