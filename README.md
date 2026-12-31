# Stock Price Predictor

**Python · Time-series regression · scikit-learn · pandas · Jupyter**

An introductory forecasting experiment that estimates the next trading day's closing stock price from the current day's closing price using simple linear regression. The focus is the end-to-end modeling workflow: acquiring historical market data, constructing a supervised learning target, evaluating on a chronological holdout, and visualizing model performance.

## Results at a glance

The committed [executed notebook](stock_predictor.ipynb) contains the following historical test results for TSLA, using data requested from January 1, 2020, through January 1, 2024 (exclusive):

| Evaluation metric | Recorded value |
| --- | ---: |
| Mean squared error (USD²) | 48.84 |
| Mean absolute error (USD) | 5.21 |
| R² | 0.96 |

These are the notebook's existing saved outputs, not a fresh benchmark or a guarantee of future accuracy. The final prediction figure in the notebook compares actual and predicted closing prices on the held-out observations. The MAE represents the average absolute dollar error; R² is a regression fit measure, **not** a percentage of correctly predicted prices or profitable trades.

## Methodology

```text
Yahoo Finance historical closing prices
                 |
          Feature + target alignment
                 |
    Chronological 80% train / 20% test split
                 |
     Ordinary least-squares linear regression
                 |
    Predictions, error metrics, comparison plot
```

1. **Data acquisition:** Download daily historical prices through `yfinance` for a configurable ticker and date range.
2. **Feature and target:** Use the closing price at trading observation t as the single feature and the next available closing price as the target. Shift the close series by one row and remove missing observations.
3. **Training:** Fit scikit-learn's `LinearRegression` model on the first 80% of aligned observations without shuffling. This estimates an intercept and slope for the relationship between today's close and the next trading day's close.
4. **Evaluation:** Predict on the remaining 20%, calculate MSE, MAE and R², and plot predictions against realized closes.
5. **Model persistence:** Export the fitted model using `joblib`.

## Repository layout

| File | Purpose |
| --- | --- |
| [`stock_predictor.ipynb`](stock_predictor.ipynb) | Modeling pipeline, evaluation, and stored figures |
| [`requirements.txt`](requirements.txt) | Python dependencies |
| [`README.md`](README.md) | Project overview and reproducibility instructions |

The notebook is the primary entry point and keeps the analysis and its existing output together.

## Reproduce the experiment

The saved notebook metadata reports Python 3.13.5. Python package versions were not recorded in the original run. A current compatible Python environment with internet access to the data provider is required.

```bash
git clone https://github.com/Sami-Amtout/Stock-Price-Predictor.git
cd Stock-Price-Predictor
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
python -m pip install -r requirements.txt
jupyter lab
```

On Windows PowerShell, activate with ` .venv\Scripts\Activate.ps1` instead.

Open `stock_predictor.ipynb` in JupyterLab or VS Code and run the cells in order. Customize `ticker`, `start`, and `end` in the download cell if desired. Running the notebook produces:

- Historical closing-price plot and printed evaluation metrics.
- Actual-versus-predicted plot saved as `images/sample-output.png`.
- Fitted model saved as `stock_model.pkl`.

Historical market data may be revised; data-provider behavior and library versions can also change, so a fresh run may not reproduce the saved metrics exactly. The original notebook did not explicitly set `auto_adjust`; the saved execution includes a warning that yfinance's default changed to true.

## Validation and limitations

- **Time ordering:** The split disables shuffling, which is more appropriate than a random split for this task. However, shifting the target before splitting leaves the final training target aligned to the first held-out feature date. A stricter future version should split by target date or leave a boundary gap.
- **Baseline:** No persistence baseline (predicting tomorrow's close equals today's close) was evaluated. Because adjacent prices often move together, the high R² alone does not establish meaningful predictive improvement.
- **Forecast scope:** The notebook measures historical one-step-ahead predictions using the observed closing price at each test date. It does not perform multi-day forecasting, live inference, direction classification, or strategy backtesting.
- **Reproducibility:** There is no automated test suite or pinned environment. The committed notebook contains ten sequentially executed code cells and recorded results; no fresh model run is asserted here.

This is an educational modeling project, not financial advice or a trading system.

## Next steps

- Compare regression against a persistence baseline and use walk-forward validation.
- Evaluate additional lagged price, return, volume and volatility features without using future information.
- Record data-adjustment settings and package versions, and compare errors across multiple tickers and periods.
