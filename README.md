# Social Media Usage and User Productivity Analysis

Regression analysis of 30,000 **simulated** records on digital habits, lifestyle, work and productivity.
Course project for Data Analysis and Visualization, by Armela Peci.

## Key findings

- In this dataset, social media use, sleep, stress and notifications **do not predict** actual productivity.
- Job satisfaction carries nearly all of the predictive signal (r = 0.88).
- Linear Regression, Random Forest and Gradient Boosting perform about the same.

| Model (all features) | Test R² | Test RMSE | Test MAE |
|---|---|---|---|
| Linear Regression | 0.710 | 1.022 | 0.790 |
| Random Forest | 0.715 | 1.013 | 0.776 |
| Gradient Boosting | 0.718 | 1.009 | 0.773 |

| Gradient Boosting inputs | 5-fold CV R² |
|---|---|
| All features | 0.715 |
| Job satisfaction only | 0.716 |
| Without job satisfaction | -0.004 |

![Actual vs. predicted](images/actual_vs_predicted.png)

## Method

1. Drop rows with a missing target (30,000 to 27,635).
2. Engineer features; keep target-derived ones for exploration only.
3. Exclude perceived productivity, a near-copy of the target (r = 0.96).
4. Split 80/20, then impute, scale and encode inside scikit-learn pipelines.
5. Compare three models on the test set, with 5-fold cross-validation on the training set.

## Limitations

- The data is simulated, so nothing here is evidence about real people.
- Job satisfaction may be a proxy for the target.
- About 9% of rows lack job satisfaction and receive the median, which creates the flat band in the plot above.
- The results are associations, not causes.

## Run it

```
pip install -r requirements.txt
jupyter notebook productivity_analysis.ipynb
```

The notebook writes its charts to `images/` and a cleaned CSV for Power BI.

## Data and license

[Social Media vs Productivity](https://www.kaggle.com/datasets/mahdimashayekhi/social-media-vs-productivity)
by Mahdi Mashayekhi, licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
The CSV included here is under that license, for non-commercial use.
