
# Stage 5 — FX Hedging Validation Analysis

- **Scenario:** 19 — API Ingredients
- **Date:** 2026-12-04
- **Prepared by:** Ryan Tran

## 1. Independent LLM Execution

The independent LLM analysis was conducted on December 4, 2026, using ChatGPT in a fresh conversation without prior project history.

The LLM was provided with only the following two documents:

- [Stage 2 Technical Specification](../capabilities/fx-hedging/spec.md)
- [Stage 4 Market Data Memo](../data/2026-11-20-api-ingredients-market-data-memo.md)

The Excel workbook was not provided to the LLM. This allowed the LLM to independently reproduce the calculations using the documented formulas, market inputs, and assumptions.

The LLM calculated all five strategy outcomes, performed sensitivity analysis, evaluated covered interest parity, and provided a hedging recommendation.

The original response was preserved without substantive changes. Only Markdown formatting was adjusted for readability.

[Full Independent LLM Response](2026-12-04-api-ingredients-llm-response.md)

[Prompt Log](../prompt-log.md)

## 2. LLM vs. Workbook Comparison

The purpose of this comparison is to evaluate whether the independent LLM can accurately reproduce the FX hedging calculations using only the Stage 2 Technical Specification and Stage 4 Market Data Memo.

The Stage 4 Excel workbook serves as the reference model for this comparison. Both the LLM and workbook use the same EUR receivable amount, settlement period, spot exchange rate, forward exchange rate, interest rates, and option premiums.

The comparison evaluates all five strategies:

- Unhedged position
- Forward hedge
- Money-market hedge
- EUR put option hedge
- EUR call option comparison

Any discrepancies between the LLM and workbook results will be investigated to determine whether they arise from rounding, calculation errors, differences in assumptions, or ambiguities in the technical specification.

### 2.1 Settlement Exchange Rate Scenarios

The independent LLM results and Excel workbook results are compared at three settlement exchange rates based on the refreshed spot rate of 1.0990 USD/EUR.

| Scenario | Calculation | Settlement Rate (USD/EUR) |
|---|---|---:|
| EUR depreciation (-5%) | 1.0990 × 0.95 | 1.04405 |
| Base case (0%) | 1.0990 × 1.00 | 1.09900 |
| EUR appreciation (+5%) | 1.0990 × 1.05 | 1.15395 |

These three scenarios represent unfavorable, unchanged, and favorable exchange rate movements for the company's EUR receivable.

All five strategies are evaluated at each settlement exchange rate to determine whether the independent LLM reproduced the workbook's results accurately.

### 2.2 Comparison Table

The independent LLM results are compared against the Stage 4 Excel workbook.

**Reference workbook:** [model_stage4_updated.xlsx](../capabilities/fx-hedging/model_stage4_updated.xlsx)

All proceeds are expressed in USD and rounded to the nearest dollar. Differences are calculated as LLM proceeds minus Excel proceeds.

| Strategy | Scenario | LLM Result ($) | Excel Result ($) | Difference ($) |
|---|---|---:|---:|---:|
| Unhedged | -5% | 8,561,210 | 8,561,210 | 0 |
| Unhedged | 0% | 9,011,800 | 9,011,800 | 0 |
| Unhedged | +5% | 9,462,390 | 9,462,390 | 0 |
| Forward | -5% | 9,555,460 | 9,555,460 | 0 |
| Forward | 0% | 9,555,460 | 9,555,460 | 0 |
| Forward | +5% | 9,555,460 | 9,555,460 | 0 |
| Money market | -5% | 9,048,426 | 9,048,426 | 0 |
| Money market | 0% | 9,048,426 | 9,048,426 | 0 |
| Money market | +5% | 9,048,426 | 9,048,426 | 0 |
| Put option | -5% | 8,889,852 | 8,889,852 | 0 |
| Put option | 0% | 8,889,852 | 8,889,852 | 0 |
| Put option | +5% | 9,340,442 | 9,340,442 | 0 |
| Call comparison | -5% | 8,396,124 | 8,396,124 | 0 |
| Call comparison | 0% | 8,846,714 | 8,846,714 | 0 |
| Call comparison | +5% | 9,747,894 | 9,747,894 | 0 |

### 2.3 Discrepancy Analysis

#### Numerical Agreement

The independent LLM successfully reproduced all 15 hedge outcomes across the three selected settlement exchange rate scenarios. When rounded to the nearest dollar, there were no numerical differences between the LLM results and the Excel workbook.

Minor differences below one dollar are attributable to rounding. These differences do not affect the ranking of the hedging strategies or the overall hedging recommendation.

#### Discrepancy 1 — Covered Interest Parity Threshold

The independent LLM identified a CIP-implied forward rate of approximately 1.103467 USD/EUR compared with the scenario-provided forward rate of 1.1653 USD/EUR.

Both the LLM and Excel identified a parity difference of approximately 5.60%, equivalent to $507,034 on the EUR receivable.

However, the LLM applied a screening threshold of 1%, while the Excel workbook uses a threshold of 0.05%. This represents a discrepancy in the validation criteria rather than the calculated hedge proceeds.

Both thresholds result in a failed parity check. Therefore, this discrepancy does not change the validation outcome.

#### Discrepancy 2 — Put Option Break-Even Interpretation

The LLM stated that the put option outperforms the unhedged position when the settlement exchange rate is below 1.1139 USD/EUR.

However, this interpretation is incorrect. The correct break-even exchange rate is calculated by subtracting the carried premium per EUR from the strike price:

Carried premium per EUR = $121,947.71 / 8,200,000

Carried premium per EUR = 0.01487167 USD/EUR

Break-even rate = 1.0990 - 0.01487167

Break-even rate = 1.08412833 USD/EUR

The put option outperforms the unhedged position when the settlement exchange rate falls below approximately 1.08413 USD/EUR, representing a depreciation of approximately 1.35% from the current spot rate.

This is an interpretation error in the LLM response rather than an error in its sensitivity table.

#### Discrepancy 3 — Interpretation of the Forward Quote

The LLM described the $507,034 parity difference as a riskless arbitrage opportunity and suggested that the forward quote was a case-study artifact.

Although the parity discrepancy is supported by the calculations, these conclusions cannot be independently confirmed using the available information.

The interest rates are government yield proxies rather than executable company-specific borrowing and deposit rates. Differences in observation dates, maturities, transaction costs, and financing conditions also limit the ability to establish an actual arbitrage opportunity.

The scenario-provided forward rate of 1.1653 is therefore retained as instructed. Its executability should be confirmed before entering a real-world transaction.

#### Discrepancy 4 — Option Premium Treatment

The independent LLM and Excel workbook both carry the option premiums forward to maturity using the USD interest rate.

The Stage 4 FX Hedging Lab instead deducts the initial premium without carrying it forward to maturity. This explains the previously identified difference of approximately $1,408 in the put option proceeds.

This is not a discrepancy between the independent LLM and Excel workbook. It is a methodological difference between the workbook and the external FX Hedging Lab.

#### Overall Assessment

The independent LLM reproduced the workbook's numerical results accurately across all three selected settlement scenarios.

However, the differences in validation thresholds, the incorrect put option break-even interpretation, and unsupported conclusions regarding the forward quote demonstrate that numerical agreement alone does not guarantee that an AI-generated analysis is fully reliable.

Human review remains necessary to verify calculations, evaluate assumptions, and ensure that financial conclusions are supported by the available evidence.

## 3. Hand Verification

### 3.1 Forward Hedge

### 3.2 Money-Market Hedge

### 3.3 Put Option Hedge

## 4. Validation Conclusion

## 5. Spec Retrospective

### 5.1 LLM Errors and Assumptions

### 5.2 Specification Limitations

### 5.3 Proposed Improvements
