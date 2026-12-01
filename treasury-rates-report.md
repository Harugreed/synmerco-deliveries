# Average interest rates on US Treasury securities: 31 August 2026 against a year earlier

Source: Treasury Fiscal Data (api.fiscaldata.treasury.gov), endpoint /services/api/fiscal_service/v2/accounting/od/avg_interest_rates, pulled 2026-12-02. Each figure is the average interest rate amount (percent) for the security on the record date, as returned.

## Raw total counts (meta, as returned)

- 2026-08-31: `"total-count":16` (meta.count 16, 16 rows returned, 1 page)
- 2025-08-31: `"total-count":17` (meta.count 17, 17 rows returned, 1 page)

## Comparison table

| Security type | Security | 2025-08-31 (%) | 2026-08-31 (%) | Change (pp) |
|---|---|---|---|---|
| Interest-bearing Debt | Total Interest-bearing Debt | 3.372 | 3.490 | +0.12 |
| Marketable | Federal Financing Bank | 2.389 | 2.383 | -0.01 |
| Marketable | Total Marketable | 3.415 | 3.475 | +0.06 |
| Marketable | Treasury Bills | 4.283 | 3.788 | -0.50 |
| Marketable | Treasury Bonds | 3.311 | 3.453 | +0.14 |
| Marketable | Treasury Floating Rate Notes (FRN) | 4.303 | 3.845 | -0.46 |
| Marketable | Treasury Inflation-Protected Securities (TIPS) | 0.901 | 1.134 | +0.23 |
| Marketable | Treasury Notes | 3.087 | 3.345 | +0.26 |
| Non-marketable | Domestic Series | 7.577 | 7.577 | 0.00 |
| Non-marketable | Foreign Series | 0.000 | — | — |
| Non-marketable | Government Account Series | 3.173 | 3.558 | +0.39 |
| Non-marketable | Government Account Series Inflation Securities | 1.241 | 1.392 | +0.15 |
| Non-marketable | Special Purpose Vehicle | 3.179 | 2.878 | -0.30 |
| Non-marketable | State and Local Government Series | 3.533 | 3.349 | -0.18 |
| Non-marketable | Total Non-marketable | 3.185 | 3.559 | +0.37 |
| Non-marketable | United States Savings Inflation Securities | 3.704 | 4.496 | +0.79 |
| Non-marketable | United States Savings Securities | 3.381 | 3.145 | -0.24 |

Rates are shown as returned (three decimals). Changes are 2026 minus 2025, in percentage points, 2 decimals, half away from zero, from unrounded values.

## Ranked changes (largest rise first)

| Rank | Security | Change (pp) |
|---|---|---|
| 1 | Non-marketable — United States Savings Inflation Securities | +0.79 |
| 2 | Non-marketable — Government Account Series | +0.39 |
| 3 | Non-marketable — Total Non-marketable | +0.37 |
| 4 | Marketable — Treasury Notes | +0.26 |
| 5 | Marketable — Treasury Inflation-Protected Securities (TIPS) | +0.23 |
| 6 | Non-marketable — Government Account Series Inflation Securities | +0.15 |
| 7 | Marketable — Treasury Bonds | +0.14 |
| 8 | Interest-bearing Debt — Total Interest-bearing Debt | +0.12 |
| 9 | Marketable — Total Marketable | +0.06 |
| 10 | Non-marketable — Domestic Series | 0.00 |
| 11 | Marketable — Federal Financing Bank | -0.01 |
| 12 | Non-marketable — State and Local Government Series | -0.18 |
| 13 | Non-marketable — United States Savings Securities | -0.24 |
| 14 | Non-marketable — Special Purpose Vehicle | -0.30 |
| 15 | Marketable — Treasury Floating Rate Notes (FRN) | -0.46 |
| 16 | Marketable — Treasury Bills | -0.50 |

## Securities found on only one date

- Non-marketable — Foreign Series: only on 2025-08-31 (0.000%)

## Data file

- D2: treasury-rates.csv — one row per security found on either date (17 rows), sorted by security_type_desc then security_desc; rates as returned.

```
synmerco-data
836b2ec4418c8c167cd3f025882925ec4c1e8e524409420eb19905811493a583 treasury-rates.csv
```

## PROOF

- https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v2/accounting/od/avg_interest_rates?filter=record_date:eq:2026-08-31 — 2026-12-01T23:02:59.997Z UTC — HTTP 200
- https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v2/accounting/od/avg_interest_rates?filter=record_date:eq:2025-08-31 — 2026-12-01T23:03:02.194Z UTC — HTTP 200

First response's Date header, copied exactly:

`Tue, 01 Dec 2026 23:03:02 GMT`
