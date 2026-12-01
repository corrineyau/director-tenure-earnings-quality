# Board Tenure, Earnings Quality, and Future Firm Performance

**Live Report:** https://corrineyau.github.io/director-tenure-earnings-quality/

## Research Question
Does longer board tenure improve corporate governance through accumulated firm-specific experience (**Experience Hypothesis**), or weaken monitoring through reduced independence (**Independence Hypothesis**)? This project examines how board tenure relates to **earnings quality** and **future firm performance** among U.S. publicly listed firms.

## Data Source
We combine three licensed datasets accessed via WRDS (raw data files are omitted due to licensing restrictions):
- **ISS Directors (2007–2025):** Director-level service start dates, board size, age, and independence, aggregated to 28,343 firm-year observations.
- **Compustat Fundamentals Annual (2000–2025):** Firm-level accounting data for consolidated North American industrial firms (excluding financials, SIC 6000–6999, and utilities, SIC 4900–4999).
- **CRSP Monthly Stock File:** Monthly stock returns matched by six-digit CUSIP.

After merging and cleaning (with continuous variables winsorized at the 1st and 99th percentiles), the final regression sample consists of **18,304 firm-year observations**.

## Methods
- **Board Tenure & Renewal:** Primary measure is **Average Board Tenure**, tested alongside **Median Board Tenure**, **Long-Tenure Director Percentage** (> 10 years), and **Board Refreshment Rate** (≤ 3 years).
- **Earnings Quality:** **Absolute Discretionary Accruals (`|DA|`)** estimated using the Modified Jones Model, and **Absolute Scaled Total Accruals (`|TA|`)**.
- **Future Performance:** **12-Month Buy-and-Hold Return (BHAR)** and **one-year-ahead Return on Assets (`Future ROA`)**.
- **Empirical Model:** Fixed-effects OLS regressions in R (`fixest`, `dplyr`, `ggplot2`) controlling for firm size, ROA, leverage, industry fixed effects, and year fixed effects.

## Main Findings
The results support the **Experience Hypothesis** over the Independence Hypothesis:
- **Earnings Quality:** Average board tenure is not significantly associated with `|DA|` (β = −0.002), but is significantly associated with **lower scaled total accruals** (β = −0.001, *p* < 0.01), pointing to more conservative financial reporting.
- **Future Performance:** Longer board tenure is significantly associated with **higher 12-month BHAR** (β = 0.002, *p* < 0.05) and **higher Future ROA** (β = 0.001, *p* < 0.01).
- **Board Refreshment & Robustness:** Higher board refreshment rates are associated with weaker future stock returns (β = −0.025, *p* < 0.10) and lower Future ROA (β = −0.015, *p* < 0.01). Results remain consistent using median tenure and long-tenure director percentage.
