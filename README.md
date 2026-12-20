# YouTube Channel Performance Analysis

Statistical analysis of my own YouTube channel (LK Ghost 13) using Python.

## Objective
Understand what drives views on a growing channel: how concentrated views are, how much impressions, click-through rate (CTR) and audience retention matter, and whether upload day, topic or video length make a difference.

## Data
Video-level export from YouTube Studio (Advanced mode, lifetime to 18 Dec 2026). 158 videos published since Dec 2025 were analysed (3.8M views in total).

## Methods
- Data cleaning and feature engineering with **pandas**
- Descriptive statistics, outlier detection (IQR rule) and Pareto analysis
- Spearman correlation and multiple linear regression on log(views) with **statsmodels**
- Hypothesis testing with **scipy** (Mann-Whitney U, Welch t-test, Kruskal-Wallis)
- Visualisation with **matplotlib** and **seaborn**

## Key findings
- Views are highly concentrated: the top 5 videos produced about 45% of all views, and 20 outlier videos produced about 73%. Median views per video is about 6,000 versus a mean of about 24,000.
- Impressions are the strongest driver of views. CTR and average % viewed each add significant effects. The regression model has R-squared = 0.77, and the conclusions hold after removing outliers.
- Longer videos have lower average % viewed (Spearman rho = -0.72) but convert viewers into subscribers at a higher rate than Shorts.
- Upload day (weekday vs weekend) showed no significant effect on Shorts (Mann-Whitney p = 0.68). Topic differences were not statistically significant (p = 0.43).

## Files
- `YouTube_Channel_Analysis.ipynb`: full analysis with code, charts and commentary (open in Google Colab)

## Limitations
Small sample, most videos published within a few weeks of each other, topic labels from keyword matching, and YouTube Analytics data may be partly estimated.

## Author
Ama Ekanayaka, BSc in Applied Sciences (Statistics and Physics) undergraduate, Rajarata University of Sri Lanka.
