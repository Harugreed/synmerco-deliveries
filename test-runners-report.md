# Four JavaScript test runners on npm in August 2026: daily downloads, weekly totals and share

Source: npm downloads API (api.npmjs.org), endpoint /downloads/range/2026-08-01:2026-08-31/{package}, pulled 2026-12-02. Four packages: vitest, jest, mocha, ava. Each package returned 31 daily rows (1–31 August 2026).

## Raw start, end and package fields (copied character for character from each response)

- vitest: `"start":"2026-08-01","end":"2026-08-31","package":"vitest"`
- jest: `"start":"2026-08-01","end":"2026-08-31","package":"jest"`
- mocha: `"start":"2026-08-01","end":"2026-08-31","package":"mocha"`
- ava: `"start":"2026-08-01","end":"2026-08-31","package":"ava"`

## August totals, shares and ranks

| Rank | Package | August total | Share of four | Busiest day | Quietest day |
|---|---|---|---|---|---|
| 1 | vitest | 408,040,492 | 60.35% | 2026-08-25 (17,107,513) | 2026-08-08 (7,851,061) |
| 2 | jest | 201,544,408 | 29.81% | 2026-08-25 (8,766,829) | 2026-08-15 (2,990,487) |
| 3 | mocha | 64,347,916 | 9.52% | 2026-08-05 (2,833,180) | 2026-08-09 (988,330) |
| 4 | ava | 2,219,094 | 0.33% | 2026-08-04 (97,593) | 2026-08-16 (43,785) |

Share is the package's August total divided by the four packages' combined total (676,151,910 downloads). Busiest and quietest days are by daily downloads; ties go to the earlier day.

## Weekly totals (full Monday-to-Sunday weeks)

| Package | 3–9 Aug | 10–16 Aug | 17–23 Aug | 24–30 Aug |
|---|---|---|---|---|
| vitest | 89,744,366 | 91,758,200 | 93,297,210 | 100,724,471 |
| jest | 46,332,002 | 46,586,380 | 46,265,540 | 48,028,895 |
| mocha | 15,111,290 | 14,503,737 | 14,527,811 | 15,395,986 |
| ava | 548,777 | 493,960 | 483,643 | 494,927 |

1–2 and 31 August fall outside the four full Monday-to-Sunday weeks and are not in this table (they are in the August totals and the CSV).

## Data file

- D2: test-runners.csv — one row per package and day returned (124 rows), sorted by package then day; values as returned.

```
synmerco-data
4fe2b440337a141151079bec7cc6ed51c6966e8d778b7432143d4dfb898a97ad test-runners.csv
```

## PROOF

- https://api.npmjs.org/downloads/range/2026-08-01:2026-08-31/vitest — 2026-12-01T23:03:03.111Z UTC — HTTP 200
- https://api.npmjs.org/downloads/range/2026-08-01:2026-08-31/jest — 2026-12-01T23:03:04.703Z UTC — HTTP 200
- https://api.npmjs.org/downloads/range/2026-08-01:2026-08-31/mocha — 2026-12-01T23:03:05.616Z UTC — HTTP 200
- https://api.npmjs.org/downloads/range/2026-08-01:2026-08-31/ava — 2026-12-01T23:03:06.458Z UTC — HTTP 200

First response's Date header, copied exactly:

`Tue, 01 Dec 2026 23:03:02 GMT`
