# Video Game Market Trends Analysis

*Exploratory analysis of video game sales data using statistical inference techniques.*

## Project Overview
This project analyzes a dataset of 1,770 video games released between 2004 and 2010,
including U.S. sales figures and gameplay characteristics sourced from How Long to Beat.
The analysis uses confidence intervals and hypothesis testing to answer two research
questions about the video game market.

## Research Questions & Findings
**1. What proportion of games in this dataset are third-person perspective games?**
- Sample proportion: ~75% of games in the dataset are third-person
- 95% confidence interval: [72.99%, 77%] — suggesting the true proportion
  in the broader market likely falls within this range

**2. Do Nintendo console games (DS, Wii) outsell Sony console games (PS3, PSP)?**
- Nintendo mean sales: $0.55M | Sony mean sales: $0.35M
- Simulation-based hypothesis test produced p-value of 0.497
- Failed to reject the null hypothesis — the observed difference is not
  statistically significant, likely driven by a few Nintendo blockbusters
  (Wii Sports, Mario Kart DS) rather than a systematic difference

## Technical Approach
- **Data:** 1,770 video games released 2004–2010, 166 features
- **Confidence Interval:** Bootstrap simulation (5,000 reps) on proportion
  of third-person games
- **Hypothesis Test:** Simulation-based permutation test comparing mean
  U.S. sales between Nintendo and Sony console games
- **Tools:** Python, Pandas, NumPy, Matplotlib, seaborn

## Limitations
Sales figures may be incomplete or estimated. Confounding factors like genre,
release year, and marketing spend were not controlled for, so platform differences
alone may not explain observed sales patterns.
