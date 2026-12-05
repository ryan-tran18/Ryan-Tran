
# FX Hedging Decision Memo

**To:** Chief Financial Officer (CFO)

**From:** Ryan Tran, Treasury Analyst

**Date:** December 4, 2026

**Subject:** FX Hedging Recommendation — Scenario 19, API Ingredients

## A. Exposure Summary

The company is a U.S.-based active pharmaceutical ingredients manufacturer that has invoiced an Italian contract manufacturer for €8,200,000. The receivable is denominated in euros and is expected to be collected in 91 days.

Because the company measures its cash flows in U.S. dollars, it faces foreign exchange transaction exposure. If the euro depreciates against the U.S. dollar before settlement, the company will receive fewer dollars when converting the receivable. Conversely, an appreciation of the euro would increase the dollar value of the receivable.

Based on the refreshed spot exchange rate of 1.0990 USD/EUR, the current equivalent value of the receivable is $9,011,800. A 5% depreciation of the euro would reduce the settlement proceeds to $8,561,210, representing a potential reduction of $450,590.

The primary objective of the hedging strategy is to protect the dollar value of the receivable, reduce cash-flow uncertainty, and provide greater budget certainty while considering hedging costs, liquidity requirements, and potential upside opportunities.

## B. Hedge Outcomes

Five alternatives were evaluated using the refreshed Stage 4 market inputs and the Stage 2 Technical Specification. The calculations were evaluated through the Stage 5 independent LLM analysis and hand verification.

The following table summarizes the estimated net USD proceeds at the base-case settlement exchange rate of 1.0990 USD/EUR.

| Strategy | Net USD Proceeds | Difference vs. Unhedged |
|---|---:|---:|
| Unhedged position | $9,011,800 | $0 |
| Forward hedge | $9,555,460 | +$543,660 |
| Money-market hedge | $9,048,426 | +$36,626 |
| EUR put option hedge | $8,889,852 | -$121,948 |
| EUR call option comparison | $8,846,714 | -$165,086 |

### Unhedged Position

Remaining unhedged would provide estimated proceeds of $9,011,800 if the settlement exchange rate remains unchanged. Although this approach does not require an upfront premium or additional borrowing, it leaves the company fully exposed to unfavorable exchange rate movements.

### Forward Hedge

The forward hedge allows the company to sell its €8,200,000 receivable at the scenario-provided forward exchange rate of 1.1653 USD/EUR, locking in $9,555,460.

This represents an improvement of $543,660 over the base-case unhedged position. The forward provides cash-flow certainty without requiring an upfront option premium, although it eliminates the opportunity to benefit from favorable exchange rate movements beyond the contracted rate.

The forward quote must be confirmed before execution because of the unresolved covered interest parity discrepancy.

### Money-Market Hedge

The money-market hedge involves borrowing approximately €8,138,284.67, converting the borrowed euros into $8,943,974.86 at the current spot exchange rate, and investing the dollars until maturity.

The resulting settlement proceeds are approximately $9,048,425.58. Although this strategy provides protection against exchange rate fluctuations, it requires borrowing capacity and access to appropriate deposit rates.

The interest rates used in the model are government yield proxies, meaning actual company-specific borrowing and investment rates may produce different results.

### EUR Put Option Hedge

The EUR put option establishes a minimum exchange rate while allowing the company to benefit from an appreciation of the euro.

The initial premium is $120,540, which increases to $121,947.71 when carried forward to maturity. At the base-case settlement exchange rate, the net proceeds are approximately $8,889,852.

Although the put provides downside protection and preserves upside potential, its premium reduces the company's net proceeds. The company must therefore determine whether the flexibility provided by the option justifies its cost.

### EUR Call Option Comparison

The EUR call option produces approximately $8,846,714 in net proceeds at the base-case settlement exchange rate.

A long EUR call does not protect the company against depreciation of its EUR receivable. Instead, it increases exposure to favorable euro movements while requiring an upfront premium.

Therefore, the EUR call is included for analytical comparison rather than as a suitable hedge for the company's existing receivable.

## C. Sensitivity Interpretation

A sensitivity analysis was conducted to evaluate how changes in the settlement exchange rate affect the company's USD proceeds. The analysis considers a 5% depreciation and appreciation of the euro relative to the current spot exchange rate.

| Strategy | -5% (1.04405) | Base Case (1.0990) | +5% (1.15395) |
|---|---:|---:|---:|
| Unhedged | $8,561,210 | $9,011,800 | $9,462,390 |
| Forward hedge | $9,555,460 | $9,555,460 | $9,555,460 |
| Money-market hedge | $9,048,426 | $9,048,426 | $9,048,426 |
| Put option hedge | $8,889,852 | $8,889,852 | $9,340,442 |
| Call option comparison | $8,396,124 | $8,846,714 | $9,747,894 |

### Euro Depreciation

If the euro depreciates by 5%, the unhedged position loses $450,590 relative to the base case. Both the forward and money-market hedges eliminate this exchange rate uncertainty by locking in fixed settlement proceeds.

The put option also provides downside protection, maintaining minimum net proceeds of approximately $8,889,852 after accounting for the carried premium.

### Euro Appreciation

If the euro appreciates by 5%, the unhedged position benefits from the favorable exchange rate movement. The put option also allows the company to participate in this appreciation, although its premium reduces net proceeds.

The forward and money-market hedges do not participate in favorable exchange rate movements because their settlement proceeds are fixed.

Although the call option comparison produces the highest proceeds in the +5% scenario, it increases the company's currency exposure rather than protecting the existing receivable.

### Overall Interpretation

The forward hedge produces the highest proceeds among the suitable hedging alternatives throughout the tested sensitivity range. It provides both downside protection and greater budget certainty under the assigned scenario inputs.

However, its apparent financial advantage depends on the availability of the scenario-provided forward exchange rate of 1.1653 USD/EUR.

## D. Recommendation

### Recommended Hedging Strategy

I recommend that the company hedge its entire €8,200,000 receivable using a 91-day forward contract at the scenario-provided exchange rate of 1.1653 USD/EUR, subject to confirmation that the quoted rate is executable.

The forward contract would lock in settlement proceeds of $9,555,460, representing:

- $543,660 more than the base-case unhedged position.
- Approximately $507,034 more than the money-market hedge.
- Approximately $665,608 more than the base-case put option hedge.
- $994,250 more than the unhedged position under a 5% euro depreciation scenario.

The forward hedge provides the strongest combination of settlement certainty, modeled financial proceeds, and protection against unfavorable currency movements.

### Covered Interest Parity Assessment

Despite the financial advantages of the forward hedge, the validation process identified a significant covered interest parity discrepancy.

| Measure | Result |
|---|---:|
| Scenario-provided forward rate | 1.1653 USD/EUR |
| CIP-implied forward rate | 1.103467 USD/EUR |
| Exchange rate difference | 0.061833 USD/EUR |
| Relative difference | Approximately 5.60% |
| Dollar difference | Approximately $507,034 |

The discrepancy exceeds the workbook's validation threshold and therefore results in a failed parity check.

Potential contributing factors include differences in market observation dates, the use of one-year government yield proxies for a 91-day exposure, and differences between government yields and company-specific borrowing and deposit rates.

However, these factors have not been demonstrated to fully explain the discrepancy. The difference should not be interpreted as a confirmed arbitrage opportunity.

The scenario-provided forward rate is retained for the purposes of this analysis, but the treasury department should obtain confirmation of the actual executable forward quote before entering the transaction.

### Contingency Plan

If the quoted forward rate is unavailable, the company should obtain updated forward quotes and company-specific borrowing and deposit rates for the 91-day settlement period.

The money-market hedge should be considered as an alternative because it also provides settlement certainty. However, its actual financial benefit must be evaluated using executable interest rates and applicable borrowing costs.

The EUR put option should be considered if management places greater value on retaining upside potential and is willing to incur the associated premium.

The company should select the alternative that provides the most favorable risk-adjusted outcome while meeting its liquidity and cash-flow objectives.

## E. Executive Justification

### Cash-Flow Stability and Budget Certainty

The primary objective of the recommended hedging strategy is to protect the company's operating cash flows from foreign exchange volatility.

By locking in $9,555,460 under the scenario-provided forward rate, the company can establish greater certainty when planning operating expenses, supplier payments, working capital requirements, and future investments.

This is particularly important for a pharmaceutical ingredients manufacturer because unexpected reductions in receivable proceeds could affect its ability to meet financial obligations and maintain production activities.

### Liquidity

The forward hedge is preferable to the money-market hedge from a liquidity perspective because it does not require the company to borrow approximately €8.14 million to establish the hedge.

Unlike the put option, the forward contract also does not require an upfront option premium.

However, the treasury department should review potential collateral requirements, counterparty credit limits, and contractual obligations before execution.

### Optionality and Premium Costs

The primary disadvantage of the forward hedge is that the company gives up the opportunity to benefit from euro appreciation beyond the contracted forward rate.

The put option preserves this opportunity but requires an initial premium of $120,540, equivalent to approximately $121,948 at maturity.

Given that the forward hedge produces higher proceeds than the put option throughout the tested sensitivity range, the additional flexibility provided by the put does not appear to justify its premium under the assigned assumptions.

### Final Executive Recommendation

The company should prioritize protecting the USD value of its receivable rather than attempting to profit from future currency movements.

The forward hedge is the preferred strategy under the assigned scenario because it provides the highest modeled proceeds among the suitable hedging alternatives while eliminating settlement exchange rate uncertainty.

Nevertheless, the unresolved covered interest parity discrepancy requires further investigation before execution. Management should authorize the forward hedge only after the treasury department confirms the executable quote, counterparty terms, and applicable transaction costs.

This approach balances financial performance, risk management, liquidity preservation, and responsible decision-making.

## Supporting Documents

- [Technical Specification](../../capabilities/fx-hedging/spec.md)
- [Market Data Memo](../../data/2026-11-20-api-ingredients-market-data-memo.md)
- [FX Hedging Workbook](../../capabilities/fx-hedging/model_stage4_updated.xlsx)
- [Validation Analysis](../../analysis/2026-12-04-api-ingredients-validation-analysis.md)
- [Independent LLM Response](../../analysis/2026-12-04-api-ingredients-llm-response.md)
