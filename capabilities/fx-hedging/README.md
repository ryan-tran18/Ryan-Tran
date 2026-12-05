
# FX Hedging Model

This capability evaluates foreign-exchange transaction hedging strategies for companies with future foreign-currency receivables or payables.

It compares forward contracts, money-market hedges, and currency options to help treasury teams understand the trade-offs between certainty, cost, and potential exchange-rate outcomes.

## Model Specification

See [spec.md](spec.md) for the complete model requirements, assumptions, formulas, validation rules, and acceptance criteria.

## Authoritative Workbook

[View Current FX Hedging Workbook](model_stage4_updated.xlsx)

The authoritative workbook for Scenario 19 is `model_stage4_updated.xlsx`. This workbook contains the refreshed Stage 4 market inputs and serves as the basis for the Stage 5 validation analysis and final CFO decision memo.

Earlier workbook versions are retained for development history and should not be used as the final source of financial results.

## Engagements

| Scenario | Description | Status |
|---|---|---|
| 19 — api-ingredients | €8,200,000 receivable from an Italian contract manufacturer, due in 91 days | Complete — Conditional Validation Pass |

## Supporting Documents

- [Stage 1 — Executive Brief](../../docs/briefs/2026-10-23-api-ingredients-hedge-brief.md)
- [Stage 2 — Technical Specification](spec.md)
- [Stage 4 — Market Data Memo](../../data/2026-11-20-api-ingredients-market-data-memo.md)
- [Stage 4 — Updated Workbook](model_stage4_updated.xlsx)
- [Stage 5 — Independent LLM Response](../../analysis/2026-12-04-api-ingredients-llm-response.md)
- [Stage 5 — Validation Analysis and Spec Retrospective](../../analysis/2026-12-04-api-ingredients-validation-analysis.md)
- [Stage 5 — CFO Decision Memo](../../docs/decisions/2026-12-04-api-ingredients-hedge-decision-memo.md)
- [AI Prompt Log](../../prompt-log.md)

## Validation Status

The model received a conditional pass following independent LLM analysis and hand verification.

The covered interest parity check remains unresolved due to the discrepancy between the scenario-provided forward rate and the implied forward rate calculated using the refreshed market inputs.

## Final Recommendation

The recommended strategy is a 91-day forward hedge at the scenario-provided exchange rate of 1.1653 USD/EUR, locking in modeled settlement proceeds of $9,555,460.

This recommendation is conditional on confirming the executable forward quote and applicable transaction terms before entering the hedge.
