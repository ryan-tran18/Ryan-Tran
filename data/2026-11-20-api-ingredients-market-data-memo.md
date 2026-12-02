# FX Hedging Market Data Memo – API Ingredients

**Scenario:** 19 – API Ingredients  
**Valuation Date:** November 20, 2026  
**Foreign Currency Receivable:** €8,200,000  
**Maturity:** 91 days

## 1. Market Data Inputs

| Input | Value | Source | Observation Date |
|---|---:|---|---|
| S0_in | 1.0990 USD/EUR | ECB euro reference rate | 2026-11-20 |
| R_USD | 4.62% | U.S. Treasury 1-Year Constant Maturity (FRED DGS1) | 2026-11-18 |
| R_FC | 3.00% | ECB euro-area AAA 1-Year government bond yield | 2026-11-19 |
| F0_in | 1.1653 USD/EUR | Scenario 19 indicative bank forward quote | Scenario-provided |
| K_PUT | 1.0990 USD/EUR | At-the-money strike linked to spot | Derived |
| K_CALL | 1.0990 USD/EUR | At-the-money strike linked to spot | Derived |
| PREM_PUT | 0.0147 USD/EUR | Scenario 19 | Scenario-provided |
| PREM_CALL | 0.0199 USD/EUR | Scenario 19 | Scenario-provided |
| FC_AMT | EUR 8,200,000 | Scenario 19 | Scenario-provided |
| T_DAYS | 91 days | Scenario 19 | Scenario-provided |
| BASIS | 360 days | Assignment day-count assumption | Assumption |

The market data inputs, sources, and observation dates
are consistent with the Inputs and Cover worksheets
of model_stage4_updated.xlsx.

The assigned bank forward quote of 1.1653 and the
original scenario option premiums remain unchanged.
The spot rate is a reference rate rather than an
executable dealing quote. Both interest rates are
market proxies rather than company-specific borrowing
or deposit rates.

## 2. Interest Rate Selection

**USD Interest Rate (R_USD):**

The USD interest rate of 4.62% was obtained from the U.S. Treasury 1-Year Constant Maturity series (FRED DGS1), with an observation date of November 18, 2026. This rate serves as a market proxy for the USD investment rate used in the money-market hedge and does not represent an actual company-specific deposit rate.

**EUR Interest Rate (R_FC):**

The EUR interest rate of 3.00% was obtained from the ECB euro-area AAA 1-Year government bond yield, with an observation date of November 19, 2026. This rate serves as a market proxy for the EUR borrowing rate used in the money-market hedge and does not represent an actual company-specific borrowing rate.

**Limitations:**

Both interest rates are annualized market proxies. Since the exposure has a maturity of 91 days, using one-year government bond yields introduces a maturity mismatch. Additionally, the market inputs have different observation dates, which may contribute to differences between the covered interest parity calculation and the assigned bank forward quote.

The interest rates, sources, and observation dates are consistent with the Inputs and Cover worksheets of model_stage4_updated.xlsx.

## 3. Covered Interest Parity Calculation

Using the updated market data inputs:

- Spot rate: 1.0990 USD/EUR
- USD interest rate: 4.62%
- EUR interest rate: 3.00%
- Maturity: 91 days
- Day-count basis: 360 days

F_CIP = 1.0990 × (1 + 0.0462 × 91/360)
               / (1 + 0.0300 × 91/360)

CIP-implied forward = 1.103466534 USD/EUR

Assigned bank forward = 1.1653 USD/EUR

Difference = 1.103466534 - 1.1653
           = -0.061833466 USD/EUR

USD difference = -0.061833466 × 8,200,000
               = approximately -$507,034.42

The CIP-implied forward is below the assigned bank
forward quote. This discrepancy may reflect differences
in observation dates, interest rate maturities, and
the use of market-reference proxies.

The assigned bank forward rate of 1.1653 remains
unchanged in the workbook. The CIP-implied forward
is used solely as a comparison benchmark.

## 4. Assumptions

- The assigned scenario forward quote remains unchanged.
- The assigned put and call premiums remain unchanged.
- Option strikes are set at or near the live EUR/USD spot rate, following the scenario convention.
- One-year government yields are used as market-reference proxies.
- The interest rates are annualized and their day-count conventions are documented.

## 5. Workbook Population and Validation

The live market inputs were entered into the workbook's named-range input cells.

The sensitivity table and chart were recalculated using the refreshed spot rate.

The workbook's forward and money-market hedge outputs were compared against the FX Hedging Lab. Any differences and corrections are documented below.

## Validation results:

After entering the updated market data into the workbook, I re-ran the model's validation checks. The named-range inputs were reviewed to ensure each market value was entered in the correct location. I also checked that the forward, money-market, put, and call calculations updated using formulas rather than hardcoded values.

The sensitivity table and chart were reviewed to confirm that they recalculated around the updated EUR/USD spot rate. The CIP-implied forward was compared with the scenario's bank forward quote, and the difference was documented in both exchange-rate and dollar terms.

Finally, I cross-checked the workbook's calculations against the FX Hedging Lab. Any discrepancies were investigated and resolved before submission.

## Structural fixes:

During the market-data update, I reviewed the workbook's structure to ensure that all four hedging strategies remained separated and functional. The forward, money-market, put, and call calculations were checked to ensure they used the appropriate input values and formulas. I also reviewed the named ranges and formula references to make sure the updated market data flowed through the workbook correctly.

The sensitivity analysis and chart were also reviewed to ensure they reflected the updated exchange-rate assumptions. Any formula or reference inconsistencies identified during this process were corrected to maintain consistency across the workbook.

Overall, the purpose of these structural checks was to ensure that the workbook remained organized, formula-driven, and capable of updating when market assumptions changed.

## 6. Conclusion

The refreshed market data provides a dated basis for evaluating the company's EUR receivable exposure and comparing the available hedging strategies.
