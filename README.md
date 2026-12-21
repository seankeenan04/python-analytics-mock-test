# Python for Analytics: pandas, matplotlib and statsmodels

A timed practice test from the DCU module **BAA1118 Programming for Analytics & AI** (Autumn 2026): one hour, 50 marks, done in a Jupyter notebook in VS Code.

The dataset is made-up ratings of 20 dishes at 90+ restaurants ("Nando's Around the World"), with a second table of restaurant details such as waiting times.

## What the notebook covers
| Part | Tasks | Techniques |
|---|---|---|
| 1. pandas (25 marks) | Read and inspect data, find the least-liked dishes, score each restaurant, clean and join two tables | `read_csv`, `groupby`, `.agg()` with named aggregations, boolean filtering, `rename`, left and inner `merge`, checking for missing values |
| 2. Charts (11 marks) | Horizontal bar chart that highlights the weakest dishes; scatter plot of waiting time against score | matplotlib `subplots`, `barh`, `scatter`, highlighting by colour, chart titles that state the finding |
| 3. Statistics (14 marks) | Correlation and linear regression of score on waiting time; out-of-sample prediction error | `.corr()`, statsmodels `ols` formulas, train/test split |

## Results
- 3 of the 20 dishes (Garlic Bread, Mixed Leaf Salad, Macho Peas) are liked in fewer than 25% of restaurants.
- Waiting time has a moderate negative correlation with a restaurant's score (r = −0.47). Each extra minute of waiting is linked to about 1.1 percentage points fewer dishes liked (R² = 0.22).
- On a 75/25 train/test split, predictions for unseen restaurants miss by about 10 percentage points on average (MAE).

## Files
- [`test2_mock.ipynb`](test2_mock.ipynb): questions and my answers
- `data/`: the input CSVs (`ratings.csv`, `restaurants.csv`) and the ready-made fallback files

## How to run it
```bash
pip install pandas matplotlib statsmodels
jupyter notebook test2_mock.ipynb
```
Keep the notebook in the same folder as `data/`.

*Seán Keenan · BSc Digital Business & Innovation, Dublin City University*
