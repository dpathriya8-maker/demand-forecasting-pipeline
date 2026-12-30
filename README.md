![Forecast error for 33 product families, from dairy to school supplies](docs/cover.png)

# Demand Forecasting Pipeline

Forecasts daily sales 16 days ahead for 1,782 store and product-family pairs, so a store can order the right stock.

**Result: 0.403 RMSLE against 0.626 for "repeat last week"**, a 36% lower error. Lower is better.

`LightGBM` · `statsmodels` · `pandas` · `walk-forward validation`

![Daily bread and bakery sales for one store, showing a weekly pattern](figures/example_series.png)

## The project on one page

<a href="docs/poster.png"><img src="docs/poster.png" width="480" alt="Poster: the problem, what I built and the result. Forecast error 0.403 against 0.626 for repeating last week"></a>

## The problem

Order too much food and it spoils. Order too little and the shelf is empty. A buyer needs a forecast for the next two weeks, for every store and every product family, made today.

Data: [Kaggle Store Sales, Corporación Favorita](https://www.kaggle.com/competitions/store-sales-time-series-forecasting). 54 stores in Ecuador, 33 product families, about 3 million rows, 2013 to 2017.

## How it works

```mermaid
flowchart LR
    A[Raw sales files] --> B[Full calendar<br/>missing days = 0]
    B --> C[Simple baselines<br/>last week, ETS]
    B --> D[24 features<br/>past sales, calendar, promotions, oil, store]
    D --> E[LightGBM<br/>one model for all series]
    E --> F[Test on 3 later periods]
    C --> F
    F --> G[Where does it fail?]
```

## Results

| Method | RMSLE | Tested on |
|---|---|---|
| Repeat last week | 0.626 | All series with sales, last 16 days |
| ETS (a classic statistical method) | 0.476 | Random sample of 150 series, last 16 days |
| **LightGBM** | **0.403** | Average of 3 test periods: 0.387, 0.408, 0.415 |

RMSLE measures the error as a ratio, so a small shop counts as much as a large one. The rows use different samples. On the same last 16 days, LightGBM scored 0.415 against 0.626. On the 150-series sample, "repeat last week" scored 0.542 against 0.476 for ETS.

## Three choices that mattered

1. **Only use what is known on the day of the forecast.** To predict 16 days ahead, the newest sales the model may see are 16 days old. Every past-sales feature is shifted by at least 16 days.
2. **Prove the leak.** I also built the features the wrong way, letting them include the day being predicted. The error fell to 0.012, which is impossible for a real forecast. This is what a data leak looks like.
3. **Test on the future, never on random days.** Each test trains on the past, skips 16 days, then predicts the next 16.

## Where it fails

- **Hardest product family:** school and office supplies, 0.801. **Easiest:** dairy, 0.154.
- **Hardest store:** number 25, 0.644.
- National holidays were only slightly harder (0.425 against 0.414).
- I expected families with many zero-sales days to be the hardest. They were not: the correlation is only 0.08.

## Limits

- The three test periods cover only June to August 2017.
- The model settings were chosen by hand, without a search.
- It gives one number per day, with no range around it.

## Run it

Open `demand_forecast_pipeline.ipynb` on Kaggle, attach the Store Sales competition data, and choose Run All. To run locally:

```bash
pip install -r requirements.txt
```

All numbers above come from the files in `reports/`, written by the notebook.
