# From market quotes to an implied volatility surface

Does the S&P 500 volatility curve really slope down, and by more than the bid–ask spread? This notebook checks it on one day of real quotes: S&P 500 index options (SPXW) at 16:00 ET on 30 November 2026. It goes from raw quotes to parity-implied forwards, Black implied vols and an interpolated surface, then tests that surface on quotes it has not seen.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bezgourhiba/implied-volatility-surface/blob/main/implied_volatility_surface.ipynb)

![Implied vol against log-moneyness for three expiries, with the bid–ask band of each](figures/smile_by_expiry.png)

## Results, 30 November 2026 at 16:00 ET

- **Lower strikes have higher vols, at every expiry.** The vol 5% below the forward exceeds the vol at the forward at all 34 expiries, from 7 to 304 days. For the 31-day expiry: 22.6% against 17.4%, a skew of **+5.2 vol points**. The gap survives the least favourable reading of the quotes (bid vol below the forward, ask vol at it) at every expiry, by at least 1.6 points.
- **The surface recovers quotes it has not seen.** With one inner strike in five removed (call and put) and everything re-estimated on the rest, the surface prices **80.4%** of the 1,592 held-out contracts inside their bid–ask, against **2.9%** for a flat at-the-money vol. Median error 0.29 index points, for a median spread of 1.30.
- Holding out whole expiries is harder (59.2% inside). The worst cases are Friday and Monday expiries: interpolating in calendar time ignores that variance accrues on trading days.
- Mid prices often break convexity on a 5-point strike grid, but no violation can be traded at the quoted bid and ask.

These numbers describe one snapshot; nothing here says how stable they are over time.

## What the notebook does

1. **Data**: provider, snapshot time, settlement (SPXW only: European, cash-settled, settled on the close) and a cleaning table that counts every exclusion (21,588 quotes on the day, 16,926 kept).
2. **Forwards and discounting** from put–call parity: a weighted regression of C − P on the strike for each expiry, one pooled rate (4.60%, standard error 0.17%) and a parity forward per expiry.
3. **Implied vols**: Black on the forward, solved with Brent's method; price bounds are checked first and every failure gets a reason. Only out-of-the-money options enter the smile.
4. **Skew**: vol at k = ln(K/F) = −0.05 minus vol at k = 0 for each expiry, tested against the bid–ask, a stricter spread filter and the choice of rate.
5. **Surface**: total variance linear in k within an expiry and linear in time at fixed k, with no extrapolation.
6. **Out-of-sample tests** on held-out strikes and on held-out expiries, against a flat-vol reference.
7. **No-arbitrage checks**: bounds, monotonicity, convexity and calendar, on mids and at executable prices, separating the violations of the mids from those added by the interpolation.
8. **Nine targeted tests**: parity, a known vol recovered, bounds, short expiries, units, invalid quotes, convexity on an irregular grid, train/test separation.

## Running it

The quote file is not in this repository: the provider's terms allow research use but not redistribution of the raw data. To rerun the analysis:

1. Download the November 2026 SPXW end-of-day file from [Marilux](https://marilux.dev/en/data/SPXW/options) (`SPXW_options_eod_2026-11-01_2026-11-30_1.zip`).
2. Open the notebook in Colab with the badge above, choose *Runtime → Run all* and upload the zip when asked. Locally: `pip install -r requirements.txt`, put the zip next to the notebook and run it with Jupyter.

The notebook compares the file's SHA-256 with the one analysed here. For the same licensing reason, the two cells that print individual quotes are empty in the published copy; they fill in when you run it.

## Files

| | |
|---|---|
| `implied_volatility_surface.ipynb` | the analysis, with its outputs |
| `figures/smile_by_expiry.png` | the figure above, written by the notebook |
| `requirements.txt` | Python packages |
