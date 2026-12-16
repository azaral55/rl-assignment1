# RL Assignment 1: Contextual and non-stationary bandits

Mikhail Iakobi, BDA-2402, Student ID 241239
Course: GOOP 3210 Reinforcement Learning for Big Data

Linear ε-Greedy, LinUCB and Linear Thompson Sampling written from scratch with NumPy and compared with the classical ε-Greedy in three environments: stationary, sudden shift and gradual drift.

Config (seed 241239): K = 8, D = 5, T = 20,000, SHIFT = 10,075, DRIFT = 0.005, EPSILON = 0.15, C = 2.0. 5 runs per setting.

## Files

- `Assignment1_RL_Iakobi_241239.ipynb` - all code, plots and tables
- `Assignment1_Report_Iakobi_241239.pdf` - report
- `synthetic_log_shift_run0.csv` - generated dataset (sudden shift, run 0): contexts, true click probabilities and potential outcomes for every item
- `table1_final_performance.csv`, `table2_sensitivity.csv` - result tables
- `figures/` - plots

## How to run

```
pip install numpy pandas matplotlib
```

Open the notebook and run all cells. It takes about a minute and gives the same numbers every time because all seeds are fixed.
