# Personal Loan Targeting

A bank wants to convert liability (deposit) customers into personal-loan customers. This project predicts which customers are likely to accept a loan offer and identifies the attributes that drive acceptance, prioritising **recall** — missing a likely borrower (false negative) is a lost-revenue opportunity, while a false positive only costs a marketing contact.

Originally completed as a Great Learning / UT Austin AIML course project in 2025, then cleaned and re-run end-to-end for this repo (verified 2026-12-31, ~80 seconds on CPU).

## Approach

- EDA and cleaning of 5,000 customers (9.6% accepted a personal loan), including fixing negative `Experience` values.
- ZIP codes enriched with county/state. The original notebook called the Nominatim web API concurrently for 467 ZIP codes; this repo uses the offline `zipcodes` package instead (faster, reproducible, and within Nominatim's usage policy). County categories match the original run; state is now the 2-letter code. Note `uszipcode`, installed in the original, no longer imports with current `sqlalchemy_mate` versions.
- Logistic regression (class-weighted) vs decision trees: default, pre-pruned (grid-searched depth/leaf constraints) and post-pruned (cost-complexity pruning, `ccp_alpha=0.002`), all with class weights favouring the minority class. 70/30 train/test split.

## Results

Test set (1,500 customers). Re-run values first; original course-run values in brackets where they differ.

| Model | Test accuracy | Test recall |
|---|---|---|
| Logistic regression | 0.905 | 0.859 (precision 0.514, F1 0.643) |
| Decision tree (default) | 0.978 | 0.861 [0.854] |
| Decision tree (pre-pruned) | 0.967 | 0.917 |
| Decision tree (post-pruned) | 0.959 | **0.972** |

The default tree memorises the training data (100% train accuracy/recall). Pruning trades a little accuracy for much better recall: the post-pruned tree catches 97% of likely borrowers on the test set. Income and credit-card spending (CCAvg) are the dominant drivers — higher-income, higher-spending depositors are far more likely to accept a loan, so they are the segment to target first.

## Data

`data/personal_loan.csv` — 5,000 rows × 13 columns, course-provided (the widely circulated AllLife Bank / loan-modelling dataset; demographics, income, family size, education, mortgage, account holdings, ZIP code, and the `Personal_Loan` target). The sequential customer `ID` column was removed before publication; ZIP codes are retained because the enrichment and modelling use them — they are area-level geography in a course dataset, not individual addresses. The dataset's original license/redistribution terms should be confirmed before reuse beyond this portfolio context.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook personal_loan_targeting.ipynb
```

Python 3.10–3.12. No network access needed. Run cells top to bottom; the notebook reads `data/personal_loan.csv` by relative path.

## Files

- `personal_loan_targeting.ipynb` — EDA, enrichment, modelling and recommendations
- `data/personal_loan.csv` — course dataset with ID column removed
- `requirements.txt` — pinned dependencies (verified 2026-12-31)

## License

MIT — see [LICENSE](LICENSE). The dataset in `data/` is not covered by this license; its original license should be confirmed before redistribution.
