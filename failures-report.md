# US bank failures 2017 to 2020: assets, estimated cost and resolution type

Source: FDIC BankFind API (api.fdic.gov), /banks/failures, filters FAILYR:[2017 TO 2020], fields NAME, CITYST, FAILDATE, QBFASSET, COST, RESTYPE1, limit 50, pulled 2026-12-02. QBFASSET and COST are in thousands of dollars, as returned. 2018 had no failures.

## Raw meta.total (as returned)

`"total":16`

The request returned 16 failures.

## Failure table (sorted by FAILDATE, oldest first)

| Bank | City, ST | Fail date | QBFASSET ($000) | COST ($000) | Resolution | Year | Cost % of assets |
|---|---|---|---|---|---|---|---|
| HARVEST COMMUNITY BANK | PENNSVILLE, NJ | 1/13/2017 | 124,223 | 22,158.238 | PA | 2017 | 17.84% |
| SEAWAY BANK AND TRUST COMPANY | CHICAGO, IL | 1/27/2017 | 297,809 | 43,690.516 | PA | 2017 | 14.67% |
| PROFICIO BANK | COTTONWOOD HEIGHTS, UT | 3/3/2017 | 68,208 | 10,138.032 | PA | 2017 | 14.86% |
| FIRST NBC BANK | NEW ORLEANS, LA | 4/28/2017 | 3,325,870 | 722,104.917 | PA | 2017 | 21.71% |
| GUARANTY BANK | MILWAUKEE, WI | 5/5/2017 | 1,031,900 | 131,962.188 | PA | 2017 | 12.79% |
| FAYETTE COUNTY BANK | SAINT ELMO, IL | 5/26/2017 | 34,370 | 8,087.724 | PA | 2017 | 23.53% |
| THE FARMERS AND MERCHANTS STATE BANK OF ARGONIA | ARGONIA, KS | 10/13/2017 | 33,012 | 280.365 | PA | 2017 | 0.85% |
| WASHINGTON FEDERAL BANK FOR SAVINGS | CHICAGO, IL | 12/15/2017 | 166,345 | 75,046.848 | PI | 2017 | 45.12% |
| ENLOE STATE BANK | COOPER, TX | 5/31/2019 | 36,738 | 18,263.231 | PI | 2019 | 49.71% |
| LOUISA COMMUNITY BANK | LOUISA, KY | 10/25/2019 | 28,163 | 4,264.465 | PA | 2019 | 15.14% |
| RESOLUTE BANK | MAUMEE, OH | 10/25/2019 | 23,292 | 1,570.592 | PA | 2019 | 6.74% |
| CITY NATIONAL BANK OF NEW JERSEY | NEWARK, NJ | 11/1/2019 | 120,574 | 1,226.619 | PA | 2019 | 1.02% |
| ERICSON STATE BANK | ERICSON, NE | 2/14/2020 | 100,879 | 23,278.878 | PA | 2020 | 23.08% |
| THE FIRST STATE BANK | BARBOURSVILLE, WV | 4/3/2020 | 151,808 | 43,704.984 | PA | 2020 | 28.79% |
| FIRST CITY BANK OF FLORIDA | FORT WALTON BEACH, FL | 10/16/2020 | 136,566 | 7,246.69 | PA | 2020 | 5.31% |
| ALMENA STATE BANK | ALMENA, KS | 10/23/2020 | 65,733 | 15,861.024 | PA | 2020 | 24.13% |

Cost percent is estimated cost (COST) as a percent of assets at failure (QBFASSET), 2 decimals, half away from zero. Where QBFASSET is 0 or empty, or COST is empty, the cost percent is not stated (none of the 16 rows is affected).

## Failures and total assets per year

| Year | Failures | Total QBFASSET ($000) |
|---|---|---|
| 2017 | 8 | 5,081,737 |
| 2018 | 0 | 0 |
| 2019 | 4 | 208,767 |
| 2020 | 4 | 454,986 |

## Failures per resolution type (RESTYPE1)

| RESTYPE1 | Failures |
|---|---|
| PA | 14 |
| PI | 2 |

PA = purchase and assumption; PI = payout / insured deposit payoff (FDIC resolution codes, as returned).

## Median cost percent

**16.49%** — the median of the 16 stated cost percents (even count: mean of the two middle values, from unrounded values).

## Data file

- D2: failures.csv — one row per failure returned (16 rows), sorted by FAILDATE as a date, oldest first, then NAME; values as returned.

```
synmerco-data
708f2f5f4d982963779815aaa0ae154d50afb15e02981b3f631cf4648d35976d failures.csv
```

## PROOF

- https://api.fdic.gov/banks/failures?filters=FAILYR%3A%5B2017%20TO%202020%5D&fields=NAME,CITYST,FAILDATE,QBFASSET,COST,RESTYPE1&limit=50 — 2026-12-01T23:03:09.291Z UTC — HTTP 200

First response's Date header, copied exactly:

`Tue, 01 Dec 2026 23:03:02 GMT`
