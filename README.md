# Indonesia GDP Shadow Reconciliation (Q1 2026)

Independent triangulation of Indonesia’s official Q1 2026 GDP growth figure,
using publicly available data only.

### What it does

1.  **Expenditure‑side weighted reconstruction** with official BPS component shares.
2.  **High‑frequency proxy substitution** where material discrepancies exist
    (PMI, retail sales, credit growth, vehicle sales, electricity output).
3.  **Government spending distortion adjustment** (THR, MBG programme, base effects).
4.  **Production‑side consistency check** using physical and survey indicators.
5.  **Monte Carlo simulation (10 000 runs)** to quantify parameter uncertainty.
6.  **Historical comparison** of official vs shadow estimates for persistence analysis.

### Data

Input data lives in `data/`:

- `historical.csv` – official growth, shadow estimate, and gap for recent quarters.
- `proxies.csv` – official and proxy growth rates per expenditure component, plus notes on the proxy source.

All sources are publicly available (BPS, S&P Global, Bank Indonesia, Gaikindo, PLN, BKPM).

### Requirements

- Python 3.8+
- pandas
- numpy
- matplotlib
- tabulate

Install with:

```bash
pip install pandas numpy matplotlib tabulate
```

### Usage

Run the script from the project root:
```bash
python reconcile_gdp.py
```

It prints a detailed reconciliation table and generates these files in the `output/` folder:

- `reconciliation_table.csv` – tabular breakdown.
- `sensitivity_monte_carlo.csv` – full Monte Carlo results.
- `dashboard.png` – 2×2 diagnostic chart (histogram, heatmap, historical comparison, bar chart).

### Methodology

The approach follows UN SNA principles and IMF guidance on quarterly national accounts.
All assumptions are explicitly documented and tested via sensitivity analysis.

### Licence

This project is licensed under the MIT Licence – see the [LICENCE](LICENCE) file for details.