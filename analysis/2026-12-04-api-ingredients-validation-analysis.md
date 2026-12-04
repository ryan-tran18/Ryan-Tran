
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

Independent calculations are performed to verify the accuracy of the Excel workbook and the independent LLM results. The forward hedge, money-market hedge, and EUR put option hedge are recalculated using the formulas specified in the Stage 2 Technical Specification and the refreshed inputs from the Stage 4 Market Data Memo.

The following inputs are used:

| Input | Value |
|---|---:|
| EUR receivable | €8,200,000 |
| Settlement period | 91 days |
| Day-count basis | 360 days |
| Spot exchange rate | 1.0990 USD/EUR |
| Forward exchange rate | 1.1653 USD/EUR |
| USD interest rate | 4.62% |
| EUR interest rate | 3.00% |
| Put option strike | 1.0990 USD/EUR |
| Put option premium | 0.0147 USD/EUR |

Calculations retain full precision until the final result is rounded.

### 3.1 Forward Hedge

The forward hedge locks in the USD value of the EUR receivable using the scenario-provided 91-day forward exchange rate.

**Formula:**

Forward proceeds = EUR receivable × Forward exchange rate

**Hand calculation:**

Forward proceeds = 8,200,000 × 1.1653

Forward proceeds = $9,555,460.00

**Verification:**

| Source | Forward Proceeds |
|---|---:|
| Independent calculation | $9,555,460.00 |
| Excel workbook | $9,555,460.00 |
| Independent LLM | $9,555,460.00 |
| Difference | $0.00 |

**Result: PASS**

The independent calculation matches both the Excel workbook and the LLM response. The forward hedge correctly locks in $9,555,460 regardless of the settlement exchange rate.

### 3.2 Money-Market Hedge

The money-market hedge involves borrowing EUR today, converting the borrowed EUR into USD at the current spot exchange rate, and investing the USD until the settlement date.

#### Step 1 — Borrow the present value of the EUR receivable

**Formula:**

EUR borrowed = EUR receivable / (1 + EUR interest rate × Days / Basis)

**Hand calculation:**

EUR borrowed = 8,200,000 / (1 + 0.0300 × 91 / 360)

EUR borrowed = 8,200,000 / 1.0075833333

EUR borrowed = €8,138,284.67

The EUR loan will grow to €8,200,000 at maturity and will be repaid using the company's EUR receivable.

#### Step 2 — Convert the borrowed EUR into USD

**Formula:**

USD received = EUR borrowed × Spot exchange rate

**Hand calculation:**

USD received = 8,138,284.674551 × 1.0990

USD received = $8,943,974.86

#### Step 3 — Invest the USD until maturity

**Formula:**

USD proceeds = USD received × (1 + USD interest rate × Days / Basis)

**Hand calculation:**

USD proceeds = 8,943,974.857332 × (1 + 0.0462 × 91 / 360)

USD proceeds = 8,943,974.857332 × 1.0116783333

USD proceeds = $9,048,425.58

#### Verification

| Calculation | Independent Calculation | Excel Workbook | Independent LLM |
|---|---:|---:|---:|
| Step 1: EUR borrowed | €8,138,284.67 | €8,138,284.67 | €8,138,284.67 |
| Step 2: USD received | $8,943,974.86 | $8,943,974.86 | $8,943,974.86 |
| Step 3: USD at maturity | $9,048,425.58 | $9,048,425.58 | $9,048,425.58 |

**Result: PASS**

All three steps of the money-market hedge match the Excel workbook and independent LLM response to the nearest cent. The money-market hedge locks in approximately $9,048,426 at settlement.

The calculation is mathematically consistent with the specified inputs. However, the interest rates are government yield proxies rather than executable company-specific borrowing and deposit rates, which limits the practical reliability of the result.

### 3.3 Put Option Hedge

The EUR put option provides downside protection by allowing the company to sell EUR at the strike exchange rate while retaining the ability to benefit from favorable exchange rate movements.

The base-case settlement exchange rate of 1.0990 USD/EUR is used for this independent calculation.

#### Step 1 — Calculate the initial option premium

**Formula:**

Initial premium = EUR receivable × Put premium per EUR

**Hand calculation:**

Initial premium = 8,200,000 × 0.0147

Initial premium = $120,540.00

#### Step 2 — Carry the premium forward to maturity

**Formula:**

Carried premium = Initial premium × (1 + USD interest rate × Days / Basis)

**Hand calculation:**

Carried premium = 120,540 × (1 + 0.0462 × 91 / 360)

Carried premium = $121,947.71

#### Step 3 — Calculate the gross settlement proceeds

**Formula:**

Gross proceeds = EUR receivable × MAX(Settlement rate, Strike rate)

**Hand calculation:**

Gross proceeds = 8,200,000 × MAX(1.0990, 1.0990)

Gross proceeds = $9,011,800.00

#### Step 4 — Calculate the net put option proceeds

**Formula:**

Net put proceeds = Gross proceeds - Carried premium

**Hand calculation:**

Net put proceeds = 9,011,800 - 121,947.7063

Net put proceeds = $8,889,852.29

#### Verification

| Source | Net Put Proceeds |
|---|---:|
| Independent calculation | $8,889,852.29 |
| Excel workbook | $8,889,852.29 |
| Independent LLM (rounded) | $8,889,852 |
| Difference (nearest dollar) | $0 |

**Result: PASS**

The independent calculation matches the Excel workbook and LLM response when rounded to the nearest dollar.

The calculation also confirms that carrying the premium forward to maturity reduces the net put proceeds by an additional $1,407.71 compared with deducting only the initial premium.

This explains the difference between the workbook and the Stage 4 FX Hedging Lab results.

### 3.4 Hand Verification Summary

| Calculation | Independently Calculated Result | Status |
|---|---:|---|
| Forward hedge | $9,555,460.00 | PASS |
| Money market — EUR borrowed | €8,138,284.67 | PASS |
| Money market — USD converted | $8,943,974.86 | PASS |
| Money market — USD at maturity | $9,048,425.58 | PASS |
| Put — Initial premium | $120,540.00 | PASS |
| Put — Carried premium | $121,947.71 | PASS |
| Put — Net proceeds | $8,889,852.29 | PASS |

The independent calculations confirm that the selected hedge outcomes are mathematically consistent with the Stage 2 Technical Specification and Stage 4 market inputs.

Although the calculations pass independent verification, the covered interest parity check remains unresolved. Mathematical accuracy does not establish that the scenario-provided forward quote or proxy interest rates are executable in the market.

## 4. Validation Conclusion

### Numerical Accuracy

The validation process demonstrated that the independent LLM was able to reproduce the five strategy outcomes using the Stage 2 Technical Specification and Stage 4 Market Data Memo. The comparison across three settlement exchange rate scenarios showed agreement between the LLM and workbook results when rounded to the nearest dollar.

The independent hand calculations also confirmed the forward hedge, all three steps of the money-market hedge, and the EUR put option hedge.

### Model Reliability

The model is mathematically consistent with the documented formulas, market inputs, and assumptions. The verified hedge outcomes at the base-case settlement exchange rate are:

| Strategy | Net USD Proceeds |
|---|---:|
| Unhedged | $9,011,800 |
| Forward hedge | $9,555,460 |
| Money-market hedge | $9,048,426 |
| Put option hedge | $8,889,852 |
| Call option comparison | $8,846,714 |

The forward hedge provides the highest guaranteed USD proceeds under the scenario-provided inputs.

### Remaining Limitations

Although the hedge calculations passed numerical verification, the covered interest parity check remains unresolved. The scenario-provided forward rate of 1.1653 USD/EUR exceeds the CIP-implied forward rate of approximately 1.103467 USD/EUR, resulting in a difference of approximately $507,034.

The use of government yield proxies, different observation dates, and mismatched interest rate maturities limits the ability to determine whether the quoted forward rate is executable in the actual market.

The independent LLM also demonstrated that numerical accuracy does not necessarily guarantee analytical accuracy. Its incorrect interpretation of the put option break-even rate and unsupported conclusions regarding arbitrage highlight the importance of human review.

### Final Validation Assessment

| Validation Criterion | Status |
|---|---|
| Consistency of market inputs | PASS |
| LLM and workbook comparison | PASS |
| Forward hedge hand verification | PASS |
| Money-market hedge hand verification | PASS |
| Put option hand verification | PASS |
| Covered interest parity | FAIL |
| LLM analytical interpretation | REVIEW REQUIRED |
| Overall model assessment | CONDITIONAL PASS |

The model is suitable for evaluating the hedging alternatives under the assigned scenario assumptions. However, the model should not be used to execute an actual financial transaction without first confirming the forward quote, obtaining executable company-specific interest rates, and reviewing applicable transaction costs.

The validation process demonstrates the importance of combining AI-assisted analysis with independent calculations and professional judgment.


## 5. Spec Retrospective

### 5.1 LLM Errors and Assumptions

Overall, I believe my Stage 2 Technical Specification was effective in communicating the formulas, inputs, and structure necessary to reproduce the FX hedging model. The independent LLM was able to reproduce the hedge outcomes across the selected settlement exchange rate scenarios without being provided with the Excel workbook.

However, the independent LLM made several analytical errors. One example was its interpretation of the put option break-even rate. The LLM incorrectly stated that the put option would outperform the unhedged position below 1.1139 USD/EUR, when the correct break-even rate is approximately 1.08413 USD/EUR.

The LLM also applied a covered interest parity screening threshold of 1%, while the workbook uses 0.05%. Although both thresholds resulted in a failed parity check, this difference demonstrates the importance of clearly communicating validation requirements.

Additionally, the LLM interpreted the parity discrepancy as a riskless arbitrage opportunity. This conclusion was not fully supported because the interest rates used in the model were government yield proxies rather than executable company-specific borrowing and deposit rates.

### 5.2 Specification Limitations

One limitation of my specification was that its original reference calculations were based on earlier market inputs. When the market data was refreshed during Stage 4, the original reference calculations no longer represented the current model outputs. Although the LLM correctly prioritized the refreshed market data, this could have created confusion.

Another limitation was the distinction between the EUR put option hedge and the EUR call option comparison. While the LLM correctly recognized that the call option does not provide downside protection for a EUR receivable, the specification could have more explicitly explained why the call is included for comparison rather than as a recommended hedging strategy.

The specification could also have provided clearer guidance on interpreting a failed covered interest parity check. A failed check identifies an inconsistency between the quoted forward rate and the interest-rate-implied forward rate, but it does not automatically establish an executable arbitrage opportunity.

### 5.3 Proposed Improvements

If I were to revise the technical specification, I would make the following improvements:

- Clearly distinguish historical reference calculations from current market-data-driven outputs.
- Establish a consistent and explicit covered interest parity validation threshold.
- Include formulas for calculating option break-even exchange rates.
- Explicitly define the option notional, expiration date, exercise assumptions, and premium timing.
- Explain why the EUR call option is included for comparison rather than as a hedge.
- Establish procedures for investigating failed validation checks without automatically replacing scenario-provided inputs.
- Require the LLM to distinguish verified calculations from assumptions and unconfirmed market interpretations.

The most important lesson I learned from this project is that obtaining the correct numerical results does not necessarily mean that an AI-generated financial analysis is completely reliable. The independent LLM was able to reproduce the model's calculations, but some of its interpretations still required human review.

This experience demonstrated the importance of developing clear technical specifications, documenting assumptions, independently verifying calculations, and applying professional judgment when using AI to support financial decisions.
