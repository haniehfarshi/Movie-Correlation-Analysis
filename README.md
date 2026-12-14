# Movie budgets, audience votes and box office revenue

I used Python and pandas to compare five movie features with box office revenue across 5,421 films. Production budget had the strongest linear correlation with revenue (Pearson’s r = 0.74), while audience vote count had the strongest rank correlation (Spearman’s ρ = 0.75).

[Explore the Python notebook](movie-correlation.ipynb) · [Review the correlation results](correlations.csv)

## Business problem

A studio analyst is preparing two reports. The first compares a proposed production budget with historical box office results. The second reviews how released films performed with audiences. Should the analyst use the same measures for both?

I compared budget, audience vote count, average score, runtime and release year with gross earnings. I also checked whether the conclusion changed when I compared films by rank instead of dollar amount.

## Results

### How closely does budget track gross earnings?

![Scatter plot of production budget versus box office gross for 5,421 films, with a rising fitted line.](images/budget-gross-regression.webp)

The fitted line slopes upward, but films with similar production budgets earned widely different amounts.

### Which features are most closely related to gross earnings?

![Pearson correlation heatmap for year, score, votes, budget, gross and runtime.](images/movie-correlations.webp)

In the gross earnings row, budget (0.74) and vote count (0.61) stand out. Average audience score has a weaker linear association with earnings (0.22).

Each column compares the same five features with gross earnings. Bold values mark the strongest association within each method.

| Feature | Pearson | Spearman | Kendall |
|---|---:|---:|---:|
| Production budget | **0.740** | 0.693 | 0.512 |
| Audience vote count | 0.615 | **0.746** | **0.554** |
| Runtime | 0.276 | 0.300 | 0.177 |
| Release year | 0.274 | 0.351 | 0.240 |
| Average audience score | 0.223 | 0.183 | 0.125 |

**Why the ranking changes**  
Pearson uses the original values, so the distance between a blockbuster and a modest release matters. Spearman compares rankings, and Kendall checks how often pairs of films appear in the same order. Both rank methods put vote count first. The analysis does not establish why the rankings differ.

**Audience attention and audience ratings tell different stories.** Vote count had a stronger association with gross than average score under every method. A widely seen film has more opportunities to collect votes, so the direction of the relationship is uncertain.

## Dataset and preparation

The original movies.csv contained 7,668 rows and 15 columns. Budget was missing for 2,171 films (28.3%), and 189 lacked gross earnings. I retained 5,421 complete records after excluding rows missing any field. The 2,247 excluded films may differ systematically from those retained.

**Dataset source**  
[CoolhandinMotion · Kaggle-dataset-analysis](https://github.com/CoolhandinMotion/Kaggle-dataset-analysis/blob/main/movies.csv) hosts the exact [movies.csv](data/movies.csv) used here. All 15 reported correlations were recalculated from movies.csv and matched the original notebook to six decimal places.

## Methodology

1. Review column types, descriptive statistics and missing values with pandas.
2. Convert budget and gross to nullable integers and filter incomplete records.
3. Inspect budget and gross with a scatter plot and a fitted line.
4. Compare Pearson, Spearman and Kendall correlations on the same films.
5. Review the numeric heatmap. Exclude arbitrary category codes from business conclusions because changing label order can change the correlation.

## Business recommendations

- **Before production**, compare proposed budgets with historical films in similar genres and release periods. Use a range of outcomes. The relationship cannot tell a studio how much extra revenue another dollar of spending will generate.
- **After release**, track vote volume alongside average score. Keep votes collected after opening out of any pre-release forecast.
- **For profitability**, obtain marketing, distribution and revenue-share data before estimating returns. Box office gross alone does not measure studio profit.

## Run the project

The input file is included at `data/movies.csv`. From the repository root, run the following commands in a Python environment.

```bash
python -m pip install pandas numpy scipy matplotlib seaborn jupyter
jupyter notebook movie-correlation.ipynb
```

Run the cells in order. The saved results table is available without the source file. A different dataset version may produce different counts.

## Next steps

Adjust financial amounts for inflation, compare results by genre and decade, and test whether the rankings hold when excluding only films missing the fields used in each comparison.
