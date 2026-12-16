# SWYNEX TECHNOLOGIES — Task 4: Present Quantified Recommendations

## Project scope
This is a **simulated retail profitability practice case**. The analysis uses the supplied synthetic retail dataset and is intended for learning and demonstration. It is not a real-client analysis, a production recommendation, or a guarantee of financial results.

## Deliverables
- `Task4_Decision_Memo.docx` — decision memo with findings, ranked proposals, assumptions, risks and next steps.
- `Swynex_Task4_Quantified_Recommendations.pptx` — six-slide presentation.
- `Task4_Validation_Evidence.csv` — expected-versus-observed validation cases.
- `retail-sales-raw.csv` — original raw input supplied for the exercise.
- `cleaned_transactions.csv` — accepted cleaned working dataset used for the baseline calculations.
- `data-dictionary.csv` — field definitions supplied for the exercise.

Use the actual filenames in the repository if they differ from the names above.

## Original-to-output workflow
1. Retain the supplied raw CSV as the original source; do not overwrite it.
2. Use the cleaned working dataset (`cleaned_transactions.csv`) for the accepted-record analysis.
3. Recalculate the baseline KPIs from the cleaned dataset.
4. Compare the recalculated values with the Task 3 dashboard baseline.
5. Summarise category margins and return rates.
6. Model three clearly labelled illustrative scenarios.
7. Record validation cases and prepare the decision memo and presentation.

The raw source contains 525 records and 8 fields. The accepted cleaned working dataset contains 483 records and includes the derived `sales_amount` field.

## Validated baseline
| Measure | Value |
|---|---:|
| Accepted records | 483 |
| Net sales | 699,180.00 |
| Cost | 454,517.12 |
| Gross profit | 244,662.88 |
| Gross margin | 34.99% |
| Return rate | 8.07% |

The source does not specify a currency. All monetary figures are therefore expressed in **dataset currency units**.

## Category observations
| Category | Net sales | Gross profit | Gross margin | Return rate |
|---|---:|---:|---:|---:|
| Office | 172,420.00 | 58,465.05 | 33.91% | 6.03% |
| Electronics | 180,580.00 | 64,139.99 | 35.52% | 10.08% |
| Accessories | 155,730.00 | 53,451.66 | 34.32% | 9.73% |
| Home | 190,450.00 | 68,606.18 | 36.02% | 6.40% |

## Ranked recommendations and scenario assumptions
1. **Office — test a 1% price increase.** Illustrative uplift: 1,724.20, calculated as 1% of Office net sales (172,420.00). Assumes no reduction in sales volume, no product-mix change and no additional costs.
2. **Electronics — investigate and aim for a 20% relative reduction in returns.** Illustrative uplift: 1,656.65, calculated as 20% of a theoretical returned-transaction profit opportunity of 8,283.26. The opportunity is calculated from returned rows as quantity × (unit_price − unit_cost). Returned rows have zero recorded net sales in the cleaned dataset; this is a hypothetical recovery scenario, not recorded or proven lost profit. Assumes the stated portion is recovered without extra remediation cost.
3. **Accessories — review supplier/process options for a 1.5% unit-cost reduction.** Illustrative uplift: 1,534.18, calculated as 1.5% of the non-returned cost base of 102,278.34. Assumes quality, sales and availability remain unchanged.

Combined illustrative uplift: **4,915.03**, approximately **2.01%** of observed gross profit. This simple combined scenario assumes the actions operate independently; actual effects may overlap and should be measured through controlled tests.

## Calculation definitions
- Net sales: sum of `sales_amount`.
- Non-returned cost: `quantity × unit_cost` for rows where `returned = 0`; returned rows are assigned zero cost in the baseline calculation.
- Gross profit: net sales minus non-returned cost.
- Gross margin: gross profit divided by net sales.
- Return rate: count of rows with `returned = 1` divided by all accepted rows.
- Category percentages are calculated from the cleaned working dataset and rounded to two decimal places for display.

## Validation
See `Task4_Validation_Evidence.csv` for three test cases:
- Normal input: recomputation of accepted-record totals and baseline KPIs.
- Empty input: confirms zero records and zero sales are handled, with margin shown as N/A.
- Constraint violation: a synthetic `returned = 2` value is detected because the allowed values are 0 and 1.

The synthetic edge-case tests do not modify the original raw or cleaned files.

## Assumptions and limitations
- The case data is synthetic; results should not be represented as real business performance.
- The source does not identify a currency.
- The dataset does not explain return reasons, customer behaviour, price elasticity, supplier constraints or implementation costs.
- The scenario estimates are sensitivity calculations, not forecasts, causal estimates or guaranteed savings.
- The three scenarios are additive only under the stated independence assumption.
- Any real-world use would require further validation, stakeholder review, controlled testing and monitoring of sales, margin, returns, quality and availability.

## Reproduction
Use Python with pandas and numpy, or an equivalent spreadsheet workflow. Keep the raw source unchanged, load the cleaned working CSV, apply the calculation definitions above, compare the resulting totals with the validated baseline, and review the CSV validation log. Monetary values should be rounded to two decimal places for reporting.
