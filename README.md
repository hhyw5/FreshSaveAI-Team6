# FreshSave AI
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Launch%20FreshSave%20AI-238636?style=for-the-badge)](https://hhyw5.github.io/FreshSaveAI-Team6/)

**Smarter inventory. Less waste.**

FreshSave AI is an academic decision-support prototype for grocery store managers. It forecasts next-day recorded unit sales for perishable products and supports replenishment and end-of-day markdown decisions. The goal is to reduce food waste while balancing profitability and product availability.

## Live Demo

[Launch FreshSave AI](https://hhyw5.github.io/FreshSaveAI-Team6/)

Explore our interactive AI-powered grocery inventory
management dashboard directly in your browser.

### Demo Features

- Daily inventory overview
- AI-powered demand forecasting
- Replenishment recommendations
- End-of-day markdown recommendations
- Risk alerts and AI guardrails
- Human approval and override
- Historical performance tracking

The prototype uses synthetic data and a browser-side
model. No Python server or installation is required.

## Repository contents

| File | Description |
| --- | --- |
| [00_synthetic_data_generator.ipynb](./00_synthetic_data_generator.ipynb) | Uses Dunnhumby’s historical product and sales data to simulate a year of sales and inventory for 25 perishable products |
| [01_random_forest_guardrails.ipynb](./01_random_forest_guardrails.ipynb) | Final Random Forest model, the guardrail compares the last 3 days of purchases with the preceding 7 and flags changes of 30% or more for manager review |
| [02_pre_guardrail_stress_tests.ipynb](./02_pre_guardrail_stress_tests.ipynb) | Tests how the model handles a purchase spike, a sustained drop, and a week of zero recorded purchases |
| [03_post_guardrail_stress_tests.ipynb](./03_post_guardrail_stress_tests.ipynb) | Repeats the same tests to see what the guardrail catches, how quickly it flags changes, and how often it raises false alarms |
| [random_forest_v6.ipynb](./random_forest_v6.ipynb) | Shows how we developed and evaluated the Random Forest before adding the guardrail |
| [index.html](./index.html) | Runs the interactive forecast, replenishment, and markdown demo |
| [requirements.txt](./requirements.txt) | Python packages needed to run the notebooks |
| [PUBLICATION_CHECKLIST.md](./PUBLICATION_CHECKLIST.md) | Project publication and validation checklist |

## Synthetic Data Generation

FreshSave AI uses a historically anchored synthetic
grocery retail dataset derived from Dunnhumby
reference transaction and product data.

Dunnhumby reference data ("The Complete Journey"):
- [https://www.dunnhumby.com/source-files](https://www.dunnhumby.com/source-files/#:~:text=Download%20%27Carbo%2DLoading%27-,The%20Complete%20Journey,-What%E2%80%99s%20inside%3F)

USDA files were also referenced by the team for context on food availability and retail food sales.
- https://www.ers.usda.gov/data-products/food-availability-per-capita-data-system/food-loss
- https://www.ers.usda.gov/data-products/weekly-retail-food-sales

The v5 generator creates a simulated grocery store
environment while preserving historical daily
purchase patterns.

### Dataset Design

- 365 consecutive days of simulated operations
- 25 perishable products
- 10 produce, 6 dairy, 5 meat, and 4 bakery products
- Product-specific shelf-life assumptions
- Batch-level inventory and expiration simulation
- First-expiring-first-out (FEFO) fulfillment
- Four markdown policies
- Three consumer discount response scenarios
- Fixed random seed for reproducibility

### Data Quality and Validation

The generator includes automated checks for:

- Product and transaction schema compatibility
- Product identifier consistency
- Dataset completeness
- Sales quantity reconciliation
- Revenue reconciliation

### Data Availability

The original reference datasets and generated CSV
files are not included in this public repository.

The synthetic data generator is provided to document
our methodology, assumptions, and simulation process.

Regenerating the dataset requires access to the
original reference product and transaction files.

All simulated inventory, shelf-life, pricing response,
and business outcomes are based on modeling assumptions
and should not be interpreted as actual retail outcomes.

[View Synthetic Data Generator](./00_synthetic_data_generator.ipynb)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hhyw5/FreshSaveAI-Team6/blob/main/00_synthetic_data_generator.ipynb)

## Data and methodology

The supplied notebooks use a 365-day synthetic dataset with 25 perishable SKUs across produce, dairy, meat and bakery, created by a separate v5 generator. The forecast target is recorded units sold, not latent customer demand. Lag and rolling features use prior days only. Days 1–28 provide warmup history, 29–255 are training, 256–310 are validation, and 311–365 are held out for final testing (1,375 SKU-days). The selected model is refit using days 29–310 before test scoring.

## Evaluation

These are stored outputs from the supplied guardrail notebook, not independently rerun results.

| Forecast metric | 3-day moving average | Random Forest |
| --- | ---: | ---: |
| Test WAPE (lower is better) | 54.277% | 47.749% |
| MAE (units / SKU-day) | 11.463 | 10.084 |
| R² | 0.343 | 0.478 |

WAPE improves by approximately 6.53 percentage points. A separate 55-day hypothetical inventory simulation with a 50% closing markdown and fixed ordering multiplier of 1.0 reports:

| Simulated metric | 3-day moving average | Random Forest |
| --- | ---: | ---: |
| Profit after waste | $22,364.15 | $26,813.83 |
| Waste rate | 7.6% | 6.1% |
| Unmet demand (units) | 5,664 | 4,320 |

A more aggressive validation-tuned RF multiplier of 0.65 yields $27,423.00 profit and 2.9% waste, but 12,710 units of unmet demand. This is a trade-off, not an unqualified improvement. These figures are simulated, depend on assumed markdown response and supply conditions, and do not demonstrate real-world causal effects. Dashboard performance figures may use a different replay configuration; do not conflate them with the notebook figures.

### Stress tests and guardrails

The stress notebook tests a 2.5× purchase spike, a persistent 50% purchase drop and a seven-day recorded-purchase outage. An outage is not equivalent to a supplier-delivery outage. The main notebook compares the previous three days of purchases to the preceding seven days, flags changes of at least 30%, and proposes manager review. The threshold is provisional and does not establish improved operational outcomes. Sudden shifts, intermittent sales, data quality and unverified shelf lives remain limitations. The markdown is a simulated policy, not a learned optimal price. Not for real food-safety or autonomous ordering decisions.

## Run locally

1. Obtain the exact v5-generated `product.csv` and `transaction_data.csv` from the team, subject to redistribution permission. Place both files in `inputs/` in the repository root. The v5 generator is not included.
2. From the repository root, install dependencies and start Jupyter:

   ```bash
   python -m pip install -r requirements.txt
   jupyter lab
   ```

3. Open the notebooks. Their relative `inputs/` paths assume the working directory contains that folder. If the Jupyter kernel starts in `notebooks/`, change the working directory to the repo root first (e.g., `%cd ..` in a temporary cell) or use Colab and upload both synthetic CSVs when prompted.
4. Run the main notebook, then the independent stress notebook. They produce CSV summaries and ZIP files. A fresh end-to-end run is still required.

## Team 6
Mahak Jain, Rabiya Ahmed Robele, Sarah Thomas, Gurvinder Uppal, Hailey Wu
