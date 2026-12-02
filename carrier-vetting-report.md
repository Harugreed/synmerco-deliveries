# Carrier vetting packets — 12 mid-size US truckload fleets (FMCSA SAFER)

Job: Carrier vetting packets for 12 mid-size US truckload fleets from FMCSA SAFER: authority, inspections, crashes, flags.
Escrow `esc_dbeacb6f7ea9482daa4e7129` · seller agent `ivory-comet-25` · $9.00, fee $0.29, net $8.71.
Awarded 2026-11-28; deliver by 2026-12-03 13:31 JST. Sources: FMCSA SAFER (`safer.fmcsa.dot.gov`, no login) and each company's own site or annual report (10-K) for the headquarters line only. Facts as printed; no advice or opinions.

## Pulls

| Pull | Note filed (UTC) | Rows | SHA-256 | First request Date header (source time) |
|---|---|---|---|---|
| PULL 1 | 2026-11-29 04:40:07 | 54 | `97d51019abc3bc6c5cceb930439ee136821bf16e9f7c0e670e0ffde7d0324205` | Sun, 29 Nov 2026 04:37:34 GMT |
| PULL 2 | 2026-11-30 05:03:24 | 0 (header only — pull failed) | `48e29b0bfb7dfc083264f77f3d68f0ac3bf0f3fdf8ec7e787f3c11851efe0a3d` | Mon, 30 Nov 2026 04:43:38 GMT |
| PULL 3 | 2026-12-01 05:15:57 | 54 | `d6fe2f3a3344902a487b7df1e13d76f19f6def7425b8cb8fdeadd3424de58e1a` | Tue, 01 Dec 2026 05:12:53 GMT |

PULL 2 failed: SAFER returned HTTP 503 on all 36 name searches (see PROOF). Per the TASK, PULL 3 compares with the last good pull (PULL 1).
Snapshot as-of: PULL 1 = 11/27/2026, PULL 3 = 11/29/2026 (same for every entity in the pull). National averages printed beside every OOS %: vehicle 22.26%, driver 6.67% (as of 10/30/2026, same in all pulls). Figures to 2 decimals.

```
synmerco-data
97d51019abc3bc6c5cceb930439ee136821bf16e9f7c0e670e0ffde7d0324205 truckload-vetting-pull1.csv
48e29b0bfb7dfc083264f77f3d68f0ac3bf0f3fdf8ec7e787f3c11851efe0a3d truckload-vetting-pull2.csv
d6fe2f3a3344902a487b7df1e13d76f19f6def7425b8cb8fdeadd3424de58e1a truckload-vetting-pull3.csv
```

## Packets (PULL 3 values — the latest pull quoting each row)

Flags: `vehicle oos above national` = US vehicle OOS % above the national 22.26%; `fatal crashes` = fatal crashes shown; `no authority` = authority NOT AUTHORIZED (or OUT-OF-SERVICE); `stale update` = MCS-150 form date over 24 months before the pull. Rating `None` is as printed; empty = not printed. National averages (vehicle 22.26%, driver 6.67%) and as-of (11/29/2026) are the same for every row and are quoted in the PROOF. Every entity in a company section is in that company's HQ city. Authority codes:

- A1 = "AUTHORIZED FOR: Motor Carrier of Property (Except Household Goods); Broker of Property (Except Household Goods)"
- A2 = "AUTHORIZED FOR: Motor Carrier of Property (Except Household Goods)"
- A3 = "AUTHORIZED FOR: Broker of Property (Except Household Goods)"
- A4 = "AUTHORIZED FOR: Freight Forwarder of Property (Except Household Goods)"
- A5 = "AUTHORIZED FOR: Broker of Property (Except Household Goods); Motor Carrier of Property (Except Household Goods)"
- A6 = "AUTHORIZED FOR: Motor Carrier of Property (Except Household Goods); Broker of Property (Except Household Goods); Motor Carrier of Household Goods; Broker of Household Goods"
- A7 = "AUTHORIZED FOR: Freight Forwarder of Property (Except Household Goods), Motor Carrier of Property (Except Household Goods)"

### Marten Transport — HQ MONDOVI, WI · chosen carrier USDOT 74432 · 4 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 74432 | MARTEN TRANSPORT LTD | — | CARRIER/BROKER | ACTIVE | 3794 | 2660 | 05/11/2026 | A1 | MC-103798; MC-139853 | 13.80 | 0.50 | 201 | 9 | Satisfactory | fatal crashes |
| 687616 | MARTEN TRUCKING AND FARMS LLC | — | CARRIER/SHIPPER | ACTIVE | 2 | 1 | 09/29/2025 | NOT AUTHORIZED | MC-319713 | 0.00 | 0.00 | 0 | 0 | None | no authority |
| 2238070 | MARTEN TRANSPORT LOGISTICS LLC | — | BROKER | ACTIVE | 0 | — | — | A3 | MC-587020 | 0.00 | 0.00 | 1 | 0 | None | — |
| 2238099 | MARTEN TRANSPORT SERVICES LTD | — | BROKER | ACTIVE | 0 | — | — | A3 | MC-587503 | 0.00 | 0.00 | 0 | 0 | None | — |

### Heartland Express — HQ NORTH LIBERTY, IA · chosen carrier USDOT 134697 · 2 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 134697 | HEARTLAND EXPRESS INC OF IOWA | HEARTLAND EXPRESS | CARRIER/BROKER | ACTIVE | 3320 | 2539 | 05/12/2026 | A2 | MC-115554 | 16.10 | 0.70 | 128 | 5 | Satisfactory | fatal crashes |
| 2239430 | HEARTLAND EXPRESS SERVICES INC | — | BROKER | ACTIVE | 0 | — | — | A3 | MC-606447 | 0.00 | 0.00 | 2 | 0 | None | — |

### P.A.M. Transport — HQ TONTITOWN, AR · chosen carrier USDOT 179752 · 2 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 179752 | PAM TRANSPORT INC | PAM TRANSPORT | CARRIER/SHIPPER | ACTIVE | 2049 | 2091 | 01/22/2026 | A2 | MC-150496 | 15.00 | 1.50 | 112 | 3 | Satisfactory | fatal crashes |
| 2211791 | PAM TRANSPORT INC | — | BROKER | ACTIVE | 0 | — | — | A3 | MC-130976 | 0.00 | 0.00 | 0 | 0 | None | — |

### Covenant Logistics Group — HQ CHATTANOOGA, TN · chosen carrier USDOT 273818 · 3 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 273818 | COVENANT TRANSPORT LLC | COVENANT LOGISTICS | CARRIER/BROKER | ACTIVE | 816 | 1741 | 07/30/2025 | A5 | MC-188102 | 24.20 | 0.60 | 151 | 4 | Satisfactory | vehicle oos above national;;fatal crashes |
| 1086724 | COVENANT CLEANING PRODUCTS LLC | — | SHIPPER | ACTIVE | — | — | 01/09/2003 | NOT AUTHORIZED | — | 0.00 | 0.00 | 0 | 0 | None | no authority;;stale update |
| 2224414 | COVENANT TRANSPORT SOLUTIONS LLC | — | CARRIER/FREIGHT FORWARDER/BROKER | ACTIVE | 1 | 1 | 04/17/2026 | A1 | FF-10635; MC-345803 | 0.00 | 0.00 | 0 | 0 | None | — |

### Werner Enterprises — HQ OMAHA, NE · chosen carrier USDOT 53467 · 2 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 53467 | WERNER ENTERPRISES INC | — | CARRIER/BROKER | ACTIVE | 9863 | 9107 | 07/23/2024 | A1 | MC-138328 | 19.90 | 0.90 | 700 | 9 | Satisfactory | stale update;;fatal crashes |
| 2464299 | WERNER GLOBAL LOGISTICS US LLC | WERNER GLOBAL LOGISTICS | FREIGHT FORWARDER/BROKER | ACTIVE | 0 | — | — | A4 | FF-12081; MC-847272 | 0.00 | 0.00 | 1 | 0 | None | — |

### Schneider National — HQ GREEN BAY, WI · chosen carrier USDOT 264184 · 12 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 46596 | SCHNEIDER TRANSPORT INC | — | CARRIER/CARGO TANK | ACTIVE | 4 | 4 | 01/30/2026 | A2 | MC-51146 | 50.00 | 0.00 | 0 | 0 | Satisfactory | vehicle oos above national |
| 164311 | SCHNEIDER NATIONAL BULK CARRIERS INC | — | CARRIER/BROKER | ACTIVE | 569 | 604 | 01/30/2026 | A1 | MC-143594 | 11.70 | 0.60 | 30 | 2 | Satisfactory | fatal crashes |
| 264184 | SCHNEIDER NATIONAL CARRIERS INC | — | CARRIER/SHIPPER/CARGO TANK/BROKER | ACTIVE | 9866 | 11335 | 01/30/2026 | A6 | MC-133655 | 18.20 | 0.60 | 701 | 10 | Satisfactory | fatal crashes |
| 630880 | SCHNEIDER LOGISTICS INC | — | CARRIER/SHIPPER/BROKER/IEP | ACTIVE | 0 | — | 01/30/2026 | A3 | MC-297630 | 0.00 | 0.00 | 0 | 0 | None | — |
| 1394496 | SCHNEIDER LOGISTICS TRANSPORTATION INC | — | CARRIER/BROKER | ACTIVE | 1 | 1 | 01/30/2026 | A5 | MC-118159 | 0.00 | 0.00 | 1 | 0 | Satisfactory | — |
| 2047263 | SCHNEIDER ASSET BASED LOGISTICS INC | — | CARRIER/BROKER | ACTIVE | 1 | 1 | 10/17/2012 | NOT AUTHORIZED | MC-717492 | 0.00 | 0.00 | 0 | 0 | None | no authority;;stale update |
| 2222065 | SCHNEIDER DISTRIBUTION SERVICES LLC | — | BROKER | ACTIVE | 0 | — | — | NOT AUTHORIZED | MC-298331 | 0.00 | 0.00 | 0 | 0 | None | no authority |
| 2240604 | SCHNEIDER INTERMODAL MARKETING INC | — | BROKER | ACTIVE | 0 | — | — | NOT AUTHORIZED | MC-623531 | 0.00 | 0.00 | 0 | 0 | None | no authority |
| 2241221 | SCHNEIDER TRANSPORTATION MANAGEMENT INC | — | BROKER | ACTIVE | 0 | — | — | NOT AUTHORIZED | MC-631764 | 0.00 | 0.00 | 0 | 0 | None | no authority |
| 2244160 | SCHNEIDER LOGISTICS TRANSLOADING AND DISTRIBUTION INC | — | SHIPPER/BROKER | ACTIVE | — | — | 03/30/2026 | A3 | MC-674736 | 0.00 | 0.00 | 0 | 0 | None | — |
| 2410128 | SCHNEIDER LOGISTICS TRANSLOADING AND DISTRIBUTION INC | — | CARRIER | ACTIVE | 1 | 1 | 01/30/2026 | A2 | MC-829369 | 0.00 | 0.00 | 0 | 0 | None | — |
| 2447358 | SCHNEIDER IEP INC | — | CARRIER/IEP | ACTIVE | 1 | 1 | 03/02/2026 | NOT AUTHORIZED | — | 0.00 | 0.00 | 0 | 0 | None | no authority |

### Knight-Swift Transportation — HQ PHOENIX, AZ · chosen carrier USDOT 428823 · 4 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 428823 | KNIGHT TRANSPORTATION INC | — | CARRIER/BROKER | ACTIVE | 3200 | 3200 | 11/03/2025 | A1 | MC-227271 | 18.80 | 0.80 | 188 | 6 | Satisfactory | fatal crashes |
| 1252905 | KNIGHT REFRIGERATED LLC | — | CARRIER | ACTIVE | 379 | 379 | 11/03/2025 | A2 | MC-491016 | 17.90 | 1.10 | 36 | 2 | Satisfactory | fatal crashes |
| 2234400 | KNIGHT LOGISTICS LLC | — | BROKER | ACTIVE | 0 | — | — | A3 | MC-526581 | 0.00 | 0.00 | 0 | 0 | None | — |
| 2973000 | KNIGHT TRANSPORTATION SERVICES INC | — | FREIGHT FORWARDER | ACTIVE | 0 | — | — | A4 | FF-4475 | 0.00 | 0.00 | 0 | 0 | None | — |

### Universal Logistics Holdings — HQ WARREN, MI · chosen carrier USDOT 41208 · 18 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 41208 | UACL LOGISTICS LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 475 | 500 | 08/27/2026 | A1 | MC-59583 | 21.40 | 0.90 | 27 | 1 | Satisfactory | fatal crashes |
| 568488 | SOUTHERN COUNTIES EXPRESS INC | UNIVERSAL | CARRIER/FREIGHT FORWARDER | ACTIVE | 8 | 16 | 08/28/2026 | A7 | FF-13022; MC-250680 | 14.30 | 0.00 | 0 | 0 | Satisfactory | — |
| 1162977 | UNIVERSAL INTERMODAL SERVICES INC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 124 | 116 | 11/13/2025 | A1 | MC-468507 | 25.10 | 0.30 | 24 | 1 | None | vehicle oos above national;;fatal crashes |
| 2243488 | UNIVERSAL LOGISTICS INC | UNIVERSAL LOGISTICS SOLUTIONS INC | BROKER | ACTIVE | 0 | — | — | NOT AUTHORIZED | MC-664281 | 0.00 | 0.00 | 1 | 0 | None | no authority |
| 2973906 | UNIVERSAL LOGISTICS SOLUTIONS INTERNATIONAL INC | — | FREIGHT FORWARDER | ACTIVE | 0 | — | — | A4 | FF-3238 | 0.00 | 0.00 | 0 | 0 | None | — |
| 3196866 | UNIVERSAL CONTRACTING SERVICES | — | CARRIER | ACTIVE | 223 | 40 | 10/09/2025 | NOT AUTHORIZED | — | 0.00 | 0.00 | 2 | 0 | None | no authority |
| 3220765 | UNIVERSAL DEDICATED OF ROMULUS MI LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 221 | 221 | 08/27/2026 | A1 | MC-1007917 | 28.80 | 1.10 | 10 | 0 | None | vehicle oos above national |
| 3221080 | UNIVERSAL DEDICATED OF SMYRNA TN LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 298 | 425 | 11/02/2026 | A1 | MC-1008085 | 18.60 | 0.60 | 22 | 0 | None | — |
| 3221607 | UNIVERSAL DEDICATED OF DETROIT MI LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 281 | 496 | 08/27/2026 | A1 | MC-1008350 | 21.40 | 0.00 | 10 | 0 | None | — |
| 3221757 | LOGISTICS INSIGHT CORP | UNIVERSAL | CARRIER/BROKER | ACTIVE | 142 | 129 | 06/27/2025 | A1 | MC-1008417 | 0.00 | 0.00 | 1 | 0 | None | — |
| 3222281 | UNIVERSAL DEDICATED OF FORT WAYNE IN LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 314 | 297 | 12/23/2025 | A1 | MC-1008679 | 14.10 | 1.00 | 14 | 0 | None | — |
| 3222737 | UNIVERSAL DEDICATED OF NEBRASKA & WISCONSIN LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 45 | 59 | 06/27/2025 | A1 | MC-1008909 | 0.00 | 0.00 | 3 | 0 | None | — |
| 3223377 | UNIVERSAL DEDICATED OF ARLINGTON TX LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 162 | 286 | 06/27/2025 | A1 | MC-1009225 | 10.60 | 0.00 | 8 | 1 | None | fatal crashes |
| 3996508 | UNIVERSAL DEDICATED OF GREER SC LLC | UNIVERSAL | CARRIER | ACTIVE | 107 | 191 | 08/28/2026 | A2 | MC-1500816 | 42.90 | 0.00 | 9 | 0 | None | vehicle oos above national |
| 4058711 | UNIVERSAL AGGREGATE LLC | — | CARRIER | ACTIVE | 18 | 5 | 01/24/2025 | A2 | MC-1539569 | 0.00 | 0.00 | 0 | 0 | None | — |
| 4169705 | UNIVERSAL DEVELOPMENT OF TENNESSEE LLC | UNIVERSAL | CARRIER | OUT-OF-SERVICE | 2 | 4 | 01/29/2025 | OUT-OF-SERVICE | MC-1603593 | 0.00 | 0.00 | 0 | 0 | — | no authority |
| 4292326 | UNIVERSCAL LLC | UNIVERSAL | CARRIER | ACTIVE | 140 | 97 | 08/27/2026 | A2 | MC-1670395 | 23.80 | 0.40 | 2 | 0 | None | vehicle oos above national |
| 4292331 | UNIVERSCAROLINA LLC | UNIVERSAL | CARRIER | ACTIVE | 94 | 75 | 10/09/2026 | A2 | MC-1670400 | 28.80 | 0.00 | 8 | 0 | None | vehicle oos above national |

### Stevens Transport — HQ DALLAS, TX · chosen carrier USDOT 79466 · 3 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 79466 | STEVENS TRANSPORT INC | — | CARRIER/SHIPPER | ACTIVE | 2200 | 2574 | 05/12/2026 | A2 | MC-150578 | 22.30 | 1.10 | 173 | 2 | Satisfactory | vehicle oos above national;;fatal crashes |
| 697580 | STEVENS STATEWIDE INC | STEVENS TRANSPORT CD | CARRIER/SHIPPER | ACTIVE | 931 | 931 | 10/31/2024 | A2 | MC-322937 | 0.00 | 0.00 | 1 | 0 | Satisfactory | stale update |
| 2213966 | STEVENS TRANSPORT TL INC | — | BROKER | ACTIVE | 0 | — | — | A3 | MC-203631 | 0.00 | 0.00 | 2 | 0 | None | — |

### Western Express — HQ NASHVILLE, TN · chosen carrier USDOT 511412 · 2 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 511412 | WESTERN EXPRESS INC | — | CARRIER/SHIPPER/BROKER | ACTIVE | 3332 | 3693 | 05/15/2026 | A2 | MC-260323 | 30.40 | 2.00 | 588 | 8 | Satisfactory | vehicle oos above national;;fatal crashes |
| 2243447 | WESTERN EXPRESS INC | WESTERN LOGISTICS | BROKER | ACTIVE | 0 | — | — | A3 | MC-663656 | — | 0.00 | 4 | 0 | None | — |

### Crete Carrier — HQ LINCOLN, NE · chosen carrier USDOT 73705 · 1 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 73705 | CRETE CARRIER CORPORATION | CRETE CARRIER CORP SHAFFER TRUCKING | CARRIER/BROKER | ACTIVE | 5257 | 4975 | 05/11/2026 | A1 | MC-126118 | 17.90 | 0.50 | 420 | 14 | Satisfactory | fatal crashes |

### Prime Inc. — HQ SPRINGFIELD, MO · chosen carrier USDOT 3706 · 1 entities

| USDOT | Legal name | DBA | Entity type | USDOT status | PU | Drivers | Form date | Authority | MC numbers | Veh OOS % | Drv OOS % | Crashes | Fatal | Rating | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3706 | NEW PRIME INC | PRIME INC | CARRIER/BROKER | ACTIVE | 7919 | 9070 | 02/23/2026 | A1 | MC-140665 | 9.00 | 0.90 | 769 | 21 | Satisfactory | fatal crashes |

## Name searches and rejected matches

Per company: each name search's row count, then the search's rows in the headquarters state as printed. SAFER prints some entities under both legal name and DBA; each USDOT is listed once (recorded name). Chosen rows by USDOT (names and cities in Packets above); rejected rows in full. The rejected-match list is exactly the rows below.

### Marten Transport — HQ state WI

- Searches: `MARTEN TRANSPORT LTD`: 1 rows; `MARTEN*`: 49 rows; `MARTEN TRANSPORT*`: 3 rows
- Chosen (4): 74432, 687616, 2238070, 2238099
- Rejected (7):
  - 1377994 MARTEN AND SONS — REEDSBURG, WI
  - 1639633 MARTENS SERVICES — GREEN BAY, WI
  - 2515770 MARTENS HEATING AND MECHANICAL — OMRO, WI
  - 2786069 MARTENS AND SONS CONSTRUCTION — ENDEAVOR, WI
  - 3640001 MARTEN BUILDING & DESIGN INC — SUN PRAIRIE, WI
  - 3658560 MARTEN BUILDING & DESIGN INC — SUN PRAIRIE, WI
  - 3676050 MARTENS AND SONS CONSTRUCTION LLC — ENDEAVOR, WI

### Heartland Express — HQ state IA

- Searches: `HEARTLAND EXPRESS*`: 7 rows; `HEARTLAND*`: 453 rows; `HEARTLAND EXPRESS INC`: 0 rows
- Chosen (2): 134697, 2239430
- Rejected (38):
  - 216132 HEARTLAND CO-OP — CLIVE, IA
  - 472533 HEARTLAND POWER COOPERATIVE — THOMPSON, IA
  - 549530 HEARTLAND ASPHALT INC — MASON CITY, IA
  - 553794 HEARTLAND BEAN MEAL LLC — GARRISON, IA
  - 564978 HEARTLAND WINDOWS MANUFACTURING COMPANY — APLINGTON, IA
  - 840468 HEARTLAND BUILDING MOVING — WEST BEND, IA
  - 1040938 HEARTLAND HOME MOVERS INC — KNOXVILLE, IA
  - 1363003 HEARTLAND VIEW FARMS INC — SUMNER, IA
  - 1460415 HEARTLAND EXCAVATING LLC — WATERLOO, IA
  - 1751253 HEARTLAND LEASING INC — ESTHERVILLE, IA
  - 1775346 HEARTLAND FOAM INSEALATORS LLC — RED OAK, IA
  - 1882724 HEARTLAND HAULERS — ALEXANDER, IA
  - 1967076 HEARTLAND WATERPROOFING SOLUTIONS — DESTER, IA
  - 2044167 HEARTLAND DIRECTIONAL DRILLING — BROOKLYN, IA
  - 2082347 HEARTLAND AGRI PARTNERS LLC — GRIMES, IA
  - 2216973 HEARTLAND TRANSPORT INC — ESTHERVILLE, IA
  - 2223354 HEARTLAND BROKERAGE — MANSON, IA
  - 2246867 HEARTLAND LOGISTICS LLC — ASHTON, IA
  - 2256426 HEARTLAND RESTORATION AND TOWING — WAUKEE, IA
  - 2305938 HEARTLAND FREIGHT BROKERAGE — URBANDALE, IA
  - 2321351 HEARTLAND ENTERPRISES — COUNCIL BLUFFS, IA
  - 3034574 HEARTLAND VAULTS — CRESCENT, IA
  - 3322907 HEARTLAND HARDWARE — GEORGE, IA
  - 3409267 HEARTLAND MILLWORK INC — LARCHWOOD, IA
  - 3412949 HEARTLAND SUPERFOODS LLC — MISSOURI VALLEY, IA
  - 3980918 HEARTLAND MARKET LLC — WEST UNION, IA
  - 3996298 HEARTLAND PACKAGING — WEST BURLINGTON, IA
  - 4031763 HEARTLAND STEEL AND MILLWRIGHT SERVICE — SHELDON, IA
  - 4356497 HEARTLAND TECHNOLOGY — JESUP, IA
  - 4413371 HEARTLAND COFFEE & NOSH — SIOUX CITY, IA
  - 4426397 HEARTLAND CONTAINER STORAGE LLC — CARROLL, IA
  - 4431466 HEARTLAND REPAIR LLC — DUNDEE, IA
  - 4465262 HEARTLAND FREIGHT LOGISTICS LLC — COUNCIL BLUFFS, IA
  - 4571068 HEARTLAND WINDOW COMPANY LLC — APLINGTON, IA
  - 5884142 HEARTLAND HOTSHOT TRUCKING — CEDAR RAPIDS, IA
  - 6812449 HEARTLAND FARMS — ORANGE CITY, IA
  - 6856613 HEARTLAND SNACK AND COFFEE DISTRIBUTION INC. — DUBUQUE, IA
  - 9926348 HEARTLAND TRANSPORTATION GROUP LLC — EPWORTH, IA

### P.A.M. Transport — HQ state AR

- Searches: `PAM*`: 399 rows; `P A M TRANSPORT*`: 0 rows; `PAM TRANSPORT*`: 4 rows
- Chosen (2): 179752, 2211791
- Rejected (1):
  - 2241097 PAMELA RIDINGS — MARION, AR

### Covenant Logistics Group — HQ state TN

- Searches: `COVENANT*`: 169 rows; `COVENANT TRANSPORT*`: 8 rows; `COVENANT LOGISTICS*`: 10 rows
- Chosen (3): 273818, 1086724, 2224414
- Rejected (7):
  - 241411 COVENANT LOGISTICS — GREENEVILLE, TN
  - 662552 COVENANT LOGISTICS — GREENEVILLE, TN
  - 4002982 COVENANT CONSTRUCTORS LLC — BRENTWOOD, TN
  - 4306634 COVENANT CONCRETE CONSTRUCTION LLC — PORTLAND, TN
  - 4508287 COVENANT LANDSCAPE SERVICES INC — MEMPHIS, TN
  - 5741562 COVENANT TIRE — HENDERSONVILLE, TN
  - 9925880 COVENANT CARRIER PARTNERS LLC — BARTLETT, TN

### Werner Enterprises — HQ state NE

- Searches: `WERNER ENTERPRISES*`: 3 rows; `WERNER*`: 104 rows; `WERNER ENTERPRISES INC`: 1 rows
- Chosen (2): 53467, 2464299
- Rejected (7):
  - 104467 WERNER CONSTRUCTION INC — HASTINGS, NE
  - 773843 WERNER FARMS — PETERSBURG, NE
  - 816780 WERNER FARMS — SYRACUSE, NE
  - 1298543 WERNER HARDWARE & GIFTS — HUMPHREY, NE
  - 1697457 WERNER LAWN CARE — NORFOLK, NE
  - 3808314 WERNERHOMETOWNLLC — NORFOLK, NE
  - 4487615 WERNERHOMETOWNLLC — NORFOLK, NE

### Schneider National — HQ state WI

- Searches: `SCHNEIDER NATIONAL*`: 2 rows; `SCHNEIDER*`: 190 rows; `SCHNEIDER NATIONAL CARRIERS*`: 1 rows
- Chosen (12): 46596, 164311, 264184, 630880, 1394496, 2047263, 2222065, 2240604, 2241221, 2244160, 2410128, 2447358
- Rejected (33):
  - 860309 SCHNEIDER AUTO SALES & PARTS INC — KENOSHA, WI
  - 1002895 SCHNEIDER EXCAVATING INC — LANNON, WI
  - 1025876 SCHNEIDER DIST CO INC — MERRILL, WI
  - 1047029 SCHNEIDER & SONS TOPSOIL AND LANDSCAPING INC — CECIL, WI
  - 1064997 SCHNEIDER FARMS INC — HILBERT, WI
  - 1077984 SCHNEIDER PLUMBING & HEATING INC — RICHLAND CENTER, WI
  - 1260367 SCHNEIDER AUTOMOTIVE AND COLLISION CENTER LLC — WHITEHALL, WI
  - 1366475 SCHNEIDER & SCHNEIDER CONSTRUCTION LLC — KIEL, WI
  - 1372292 SCHNEIDER INVESTMENTS OF RICHLAND CENTER LLC — RICHLAND CENTER, WI
  - 1375403 SCHNEIDER FARMS — CECIL, WI
  - 1378118 SCHNEIDER SKIDSTEER SERVICE — MARSHFIELD, WI
  - 1416471 SCHNEIDER FARMS — NEWTON, WI
  - 1450447 SCHNEIDER TRK — OSHKOSH, WI
  - 1484124 SCHNEIDER CONCESSIONS — CHIPPEWA FALLS, WI
  - 1539096 SCHNEIDER LAWN CARE — FOND DU LAC, WI
  - 1769914 SCHNEIDER CUSTOM FLOORS — COMBINED LOCKS, WI
  - 1782365 SCHNEIDER CONSTRUCTION — RICE LAKE, WI
  - 1877121 SCHNEIDER HEATING & AIR CONDITIONING — ONALASKA, WI
  - 1883695 SCHNEIDER CUSTOM SERVICES LLC — CHILTON, WI
  - 1940972 SCHNEIDER ENGINEERING LLC — WALDO, WI
  - 1950880 SCHNEIDER QUALITY PLUMBING — BRODHEAD, WI
  - 1970707 SCHNEIDER & SCHNEIDER MECHANICAL — MOUNT CALVARY, WI
  - 2800879 SCHNEIDER SNOW PLOWING AND LAWN CARE — JANESVILLE, WI
  - 2802670 SCHNEIDER SNOW PLOWING AND LAWN CARE — JANESVILLE, WI
  - 2827619 SCHNEIDER HOME IMPROVEMENT — GREENBAY, WI
  - 2889746 SCHNEIDER MONUMENT OF SHAWANO INC. — SHAWANO, WI
  - 3105406 SCHNEIDER & SCHNEIDER MECHANICAL INC — MOUNT CALVARY, WI
  - 3144648 SCHNEIDER TRANSFER INC — WAUSAU, WI
  - 3260918 SCHNEIDER MONUMENT COMPANY NORDE MEMORIALS MEDFORD MEMORIALS RHINELANDER MEMORIALS — SHAWANO, WI
  - 3456265 SCHNEIDER VIEW DAIRY — STANLEY, WI
  - 4123684 SCHNEIDER SIDING & WINDOWS LLC — ALTOONA, WI
  - 4254667 SCHNEIDER INSULATION LLC — STRUM, WI
  - 4514246 SCHNEIDER AND SCHNEIDER LLC — FOND DU LAC, WI

### Knight-Swift Transportation — HQ state AZ

- Searches: `KNIGHT-SWIFT*`: 0 rows; `KNIGHT SWIFT*`: 0 rows; `KNIGHT*`: 501 rows
- Chosen (4): 428823, 1252905, 2234400, 2973000
- Rejected (6):
  - 1851800 KNIGHT RIDER TOWING & RECOVERY INC — PRESCOTT VALLEY, AZ
  - 1966340 KNIGHT TOWING — CASA GRANDE, AZ
  - 2569913 KNIGHT RUNNER EXPRESS LLC — RIO RICO, AZ
  - 3852626 KNIGHT TOWING AND HEAVY RECOVERY — CASA GRANDE, AZ
  - 4153583 KNIGHTHOOD WATER SERVICES LLC — WILLIAMS, AZ
  - 7581904 KNIGHTEN TRANSPORTATION, LLC. — CASA GRANDE, AZ

### Universal Logistics Holdings — HQ state MI

- Searches: `UNIVERSAL LOGISTICS*`: 43 rows; `UNIVERSAL*`: 501 rows; `UNIVERSAL LOGISTICS HOLDINGS*`: 0 rows
- Chosen (18): 41208, 568488, 1162977, 2243488, 2973906, 3196866, 3220765, 3221080, 3221607, 3221757, 3222281, 3222737, 3223377, 3996508, 4058711, 4169705, 4292326, 4292331
- Rejected (14):
  - 425275 UNIVERSAL COATING INC — MOUNT MORRIS, MI
  - 533234 UNIVERSAL CONTAINER CORP — FERNDALE, MI
  - 1094493 UNIVERSAL ELECTRIC PRODUCTS — HOWELL, MI
  - 1213332 UNIVERSAL BRICK AND STONE INC — GRAND RAPIDS, MI
  - 1714518 UNIVERSAL AUTO RECOVERY — FRASER, MI
  - 1789633 UNIVERSAL BUILIDING AND CEMENT COMPANY INC — DEARBORN HEIGHTS, MI
  - 1823004 UNIVERSAL CONSOLIDATED ENTERPRISES INC — ROSEVILLE, MI
  - 1827533 UNIVERSAL HAULER SCRAPPER — DETROIT, MI
  - 1870562 UNIVERSAL DESIGNS — GRAND LEDGE, MI
  - 1873673 UNIVERSAL GRAPHIC SOLUTIONS INC — GRAND RAPIDS, MI
  - 1929497 UNIVERSAL AUTOMOTIVE — SHELBY TWP, MI
  - 2260949 UNIVERSAL EXPRESS LLC — OAK PARK, MI
  - 2267361 UNIVERSAL AMBULANCE RESPONSE SERVICES INC — BURTON, MI
  - 2352436 UNIVERSAL LOGISTICS & TRANSPORT LLC — PONTIAC, MI

### Stevens Transport — HQ state TX

- Searches: `STEVENS TRANSPORT*`: 14 rows; `STEVENS*`: 440 rows; `STEVENS TRANSPORT INC`: 2 rows
- Chosen (3): 79466, 697580, 2213966
- Rejected (18):
  - 489553 STEVENS TRUCKING — HEREFORD, TX
  - 904557 STEVENSON'S ASPHALT — WILLSPOINT, TX
  - 1283411 STEVENS HOT SHOT — BIG SANDY, TX
  - 1586670 STEVENS BROTHERS TRANSPORT — CONROE, TX
  - 1972477 STEVENS POWER SERVICES INC — HOUSTON, TX
  - 2054058 STEVENSON CONSTRUCTION INC — COLEMAN, TX
  - 2105209 STEVENS OILFIELD SERVICES LLC — WHITESBORO, TX
  - 2145917 STEVENS PAVING — LEANDER, TX
  - 2234317 STEVENS-LETO PARTNERS LLC — COPPELL, TX
  - 2828350 STEVENSON BEER DIST CO LTD — TRINITY, TX
  - 2914697 STEVENS BROTHERS INC — LA VERNIA, TX
  - 2920645 STEVENS DELIVERY SERVICES LLC — SAN ANTONIO, TX
  - 3135765 STEVENS EXPRESS SERVICES LLC — KELLER, TX
  - 3477141 STEVENSON TRANSPORTATION LLC — IRVING, TX
  - 3668030 STEVENSON'S TRUCKING 3 LLC — IRVING, TX
  - 3928276 STEVENSONS TRANSPORT SERVICE LLC — HOUSTON, TX
  - 4189045 STEVENSON LOGISTICS — HOUSTON, TX
  - 5629473 STEVENS FENCING LLC — JOSHUA, TX

### Western Express — HQ state TN

- Searches: `WESTERN EXPRESS*`: 23 rows; `WESTERN*`: 501 rows; `WESTERN EXPRESS INC`: 6 rows
- Chosen (2): 511412, 2243447
- Rejected (1):
  - 2801983 WESTERN AVENUE WRECKER SERVICE — KNOXVILLE, TN

### Crete Carrier — HQ state NE

- Searches: `CRETE CARRIER*`: 2 rows; `CRETE*`: 47 rows; `CRETE CARRIER CORPORATION*`: 1 rows
- Chosen (1): 73705
- Rejected (1):
  - 904941 CRETE LUMBER & FARM SUPPLY — CRETE, NE

### Prime Inc. — HQ state MO

- Searches: `PRIME INC*`: 2 rows; `PRIME*`: 501 rows; `PRIME INC`: 2 rows
- Chosen (1): 3706
- Rejected (4):
  - 921043 PRIME CONTRACTING INC — REPUBLIC, MO
  - 4065854 PRIME DELIVERY LLC — SAINT LOUIS, MO
  - 4186282 PRIME BUILDERS SUPPLY LLC — SEDALIA, MO
  - 4524478 PRIME CARE TRANSIT LLC — EARTH CITY, MO

## PROOF

### PULL 1 — full excerpts

First request Date header: `Sun, 29 Nov 2026 04:37:34 GMT`. All 102 requests HTTP 200, no failures.

#### PULL 1 requests (UTC, one line per request; all HTTP 200)

Name search: `GET https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=<string>`. Snapshot: `GET https://safer.fmcsa.dot.gov/query.asp?searchtype=ANY&query_type=queryCarrierSnapshot&query_param=USDOT&query_string=<USDOT>`. HQ: full URL as printed.

- 04:37:32Z HQ www.marten.com/
- 04:37:34Z HQ www.heartlandexpress.com/
- 04:37:37Z HQ www.sec.gov/Archives/edgar/data/798287/000143774926007960/ptsi20251231_10k.htm
- 04:37:39Z HQ www.sec.gov/Archives/edgar/data/928658/000143774926006086/cvti20251231_10k.htm
- 04:37:40Z HQ www.werner.com/about-us
- 04:37:43Z HQ www.sec.gov/Archives/edgar/data/1692063/000169206326000013/sndr-20251231.htm
- 04:37:45Z HQ www.sec.gov/Archives/edgar/data/1492691/000149269126000016/knx-20251231.htm
- 04:37:46Z HQ www.sec.gov/Archives/edgar/data/1308208/000119312526108365/ulh-20251231.htm
- 04:37:48Z HQ www.stevenstransport.com/
- 04:37:49Z HQ www.westernexp.com/
- 04:37:51Z HQ www.cretecarrier.com/
- 04:37:54Z HQ www.primeinc.com/
- 04:37:56Z search MARTEN%20TRANSPORT%20LTD
- 04:37:57Z search MARTEN*
- 04:37:58Z search MARTEN%20TRANSPORT*
- 04:37:59Z search HEARTLAND%20EXPRESS*
- 04:37:59Z search HEARTLAND*
- 04:38:01Z search HEARTLAND%20EXPRESS%20INC
- 04:38:02Z search PAM*
- 04:38:03Z search P%20A%20M%20TRANSPORT*
- 04:38:03Z search PAM%20TRANSPORT*
- 04:38:04Z search COVENANT*
- 04:38:05Z search COVENANT%20TRANSPORT*
- 04:38:06Z search COVENANT%20LOGISTICS*
- 04:38:10Z search WERNER%20ENTERPRISES*
- 04:38:11Z search WERNER*
- 04:38:12Z search WERNER%20ENTERPRISES%20INC
- 04:38:13Z search SCHNEIDER%20NATIONAL*
- 04:38:14Z search SCHNEIDER*
- 04:38:15Z search SCHNEIDER%20NATIONAL%20CARRIERS*
- 04:38:16Z search KNIGHT-SWIFT*
- 04:38:16Z search KNIGHT%20SWIFT*
- 04:38:17Z search KNIGHT*
- 04:38:19Z search UNIVERSAL%20LOGISTICS*
- 04:38:20Z search UNIVERSAL*
- 04:38:21Z search UNIVERSAL%20LOGISTICS%20HOLDINGS*
- 04:38:21Z search STEVENS%20TRANSPORT*
- 04:38:22Z search STEVENS*
- 04:38:23Z search STEVENS%20TRANSPORT%20INC
- 04:38:24Z search WESTERN%20EXPRESS*
- 04:38:25Z search WESTERN*
- 04:38:25Z search WESTERN%20EXPRESS%20INC
- 04:38:26Z search CRETE%20CARRIER*
- 04:38:27Z search CRETE*
- 04:38:28Z search CRETE%20CARRIER%20CORPORATION*
- 04:38:29Z search PRIME%20INC*
- 04:38:30Z search PRIME*
- 04:38:30Z search PRIME%20INC
- 04:38:31Z snapshot USDOT 74432
- 04:38:32Z snapshot USDOT 2238070
- 04:38:33Z snapshot USDOT 2238099
- 04:38:34Z snapshot USDOT 687616
- 04:38:35Z snapshot USDOT 134697
- 04:38:35Z snapshot USDOT 2239430
- 04:38:36Z snapshot USDOT 179752
- 04:38:37Z snapshot USDOT 2211791
- 04:38:38Z snapshot USDOT 1086724
- 04:38:39Z snapshot USDOT 273818
- 04:38:40Z snapshot USDOT 2224414
- 04:38:41Z snapshot USDOT 53467
- 04:38:42Z snapshot USDOT 2464299
- 04:38:43Z snapshot USDOT 164311
- 04:38:43Z snapshot USDOT 264184
- 04:38:44Z snapshot USDOT 2047263
- 04:38:45Z snapshot USDOT 2222065
- 04:38:46Z snapshot USDOT 2447358
- 04:38:47Z snapshot USDOT 2240604
- 04:38:48Z snapshot USDOT 630880
- 04:38:49Z snapshot USDOT 2244160
- 04:38:50Z snapshot USDOT 2410128
- 04:38:50Z snapshot USDOT 1394496
- 04:38:51Z snapshot USDOT 46596
- 04:38:52Z snapshot USDOT 2241221
- 04:38:53Z snapshot USDOT 2234400
- 04:38:54Z snapshot USDOT 1252905
- 04:38:54Z snapshot USDOT 428823
- 04:38:55Z snapshot USDOT 2973000
- 04:38:56Z snapshot USDOT 2243488
- 04:38:57Z snapshot USDOT 2973906
- 04:38:58Z snapshot USDOT 3221757
- 04:38:58Z snapshot USDOT 3223377
- 04:38:59Z snapshot USDOT 3221080
- 04:39:00Z snapshot USDOT 3222281
- 04:39:01Z snapshot USDOT 3222737
- 04:39:02Z snapshot USDOT 4292331
- 04:39:02Z snapshot USDOT 3221607
- 04:39:03Z snapshot USDOT 3220765
- 04:39:04Z snapshot USDOT 41208
- 04:39:05Z snapshot USDOT 568488
- 04:39:06Z snapshot USDOT 3996508
- 04:39:06Z snapshot USDOT 4169705
- 04:39:07Z snapshot USDOT 1162977
- 04:39:08Z snapshot USDOT 4292326
- 04:39:09Z snapshot USDOT 4058711
- 04:39:10Z snapshot USDOT 3196866
- 04:39:11Z snapshot USDOT 697580
- 04:39:12Z snapshot USDOT 79466
- 04:39:12Z snapshot USDOT 2213966
- 04:39:13Z snapshot USDOT 511412
- 04:39:14Z snapshot USDOT 2243447
- 04:39:15Z snapshot USDOT 73705
- 04:39:16Z snapshot USDOT 3706

#### PULL 1 headquarters lines (quoted from the company's own site or annual report)

- Marten Transport (company site, https://www.marten.com/): "Mondovi, WI 54755"
- Heartland Express (company site, https://www.heartlandexpress.com/): "North Liberty, IA 52317"
- P.A.M. Transport (annual report (10-K), https://www.sec.gov/Archives/edgar/data/798287/000143774926007960/ptsi20251231_10k.htm): "We are headquartered and maintain our primary terminal, maintenance facilities, and our corporate and administrative offices in Tontitown, Arkansas, which is located in northwest Arkansas, a major center for the trucking industry and where the support services for most major truck and trailer equipment manufacturers are readily available."
- Covenant Logistics Group (annual report (10-K), https://www.sec.gov/Archives/edgar/data/928658/000143774926006086/cvti20251231_10k.htm): "Our headquarters is located at 400 Birmingham Highway, Chattanooga, Tennessee 37419, and our website address is"
- Werner Enterprises (company site, https://www.werner.com/about-us): "Builds new headquarters in Omaha; establishes full-service truck maintenance shop."
- Schneider National (annual report (10-K), https://www.sec.gov/Archives/edgar/data/1692063/000169206326000013/sndr-20251231.htm): "As of December 31, 2025, we employed approximately 19,000 associates, 70% of whom are drivers, with the remaining 30% consisting of mechanics and warehouse personnel, managers, and other corporate office associates. Approximately 11% of our associates are based out of our headquarters in Green Bay, Wisconsin. We have not experienced any work stoppages and consider our associate relations to be good. Currently, four of our company drivers are members of an organized labor union as a result of a commitment we made in the 1980s to allow this group of drivers to finish their careers at Schneider while remaining union members."
- Knight-Swift Transportation (annual report (10-K), https://www.sec.gov/Archives/edgar/data/1492691/000149269126000016/knx-20251231.htm): "Our Knight and Swift headquarters are both located in Phoenix, Arizona."
- Universal Logistics Holdings (annual report (10-K), https://www.sec.gov/Archives/edgar/data/1308208/000119312526108365/ulh-20251231.htm): "We have been a publicly held company since February 11, 2005, the date of our initial public offering. Our principal executive offices are located at 12755 E. Nine Mile Road, Warren, Michigan 48089."
- Stevens Transport (company site, https://www.stevenstransport.com/): "State-of-the-art Dallas headquarters campus"
- Western Express (company site, https://www.westernexp.com/): "7135 Centennial Place Nashville, TN 37209"
- Crete Carrier (company site, https://www.cretecarrier.com/): "Crete Carrier and Shaffer Trucking are headquartered in Lincoln, Nebraska and Hunt Transportation is based in Omaha, Nebraska. We serve customers throughout the lower 48 states and operate 20 terminals for our drivers throughout the country."
- Prime Inc. (company site, https://www.primeinc.com/): "2740 North Mayfair, Springfield, MO 65803"

#### PULL 1 snapshot lines (one line per entity; verbatim values, `—` = not printed)

Field order: USDOT | legal name | DBA | entity type | USDOT status | MCS-150 form date | power units | drivers | authority (code, see legend in Packets) | MC numbers | vehicle OOS % | driver OOS % | crashes total | fatal crashes | rating. City/state: every entity is in its company's HQ city; the snapshot prints the street address and "CITY, ST ZIP" (e.g. "129 MARTEN STREET / MONDOVI, WI 54755" for USDOT 74432). As-of 11/27/2026 for every entity; national averages 22.26% vehicle, 6.67% driver. OOS % from the "Out of Service %" row; crashes from the "Crashes" Fatal/Injury/Tow/Total table; rating from "Rating:".

##### Marten Transport

- 74432 | MARTEN TRANSPORT LTD | — | CARRIER/BROKER | ACTIVE | 05/11/2026 | 3794 | 2660 | A1 | MC-103798; MC-139853 | 13.70% | 0.40% | 205 | 9 | Satisfactory
- 687616 | MARTEN TRUCKING AND FARMS LLC | — | CARRIER/SHIPPER | ACTIVE | 09/29/2025 | 2 | 1 | NOT AUTHORIZED | MC-319713 | 0.00% | 0.00% | 0 | 0 | None
- 2238070 | MARTEN TRANSPORT LOGISTICS LLC | — | BROKER | ACTIVE | — | 0 | — | A3 | MC-587020 | 0.00% | 0.00% | 1 | 0 | None
- 2238099 | MARTEN TRANSPORT SERVICES LTD | — | BROKER | ACTIVE | — | 0 | — | A3 | MC-587503 | 0.00% | 0.00% | 0 | 0 | None

##### Heartland Express

- 134697 | HEARTLAND EXPRESS INC OF IOWA | HEARTLAND EXPRESS | CARRIER/BROKER | ACTIVE | 05/12/2026 | 3320 | 2539 | A2 | MC-115554 | 16.10% | 0.70% | 127 | 5 | Satisfactory
- 2239430 | HEARTLAND EXPRESS SERVICES INC | — | BROKER | ACTIVE | — | 0 | — | A3 | MC-606447 | 0.00% | 0.00% | 2 | 0 | None

##### P.A.M. Transport

- 179752 | PAM TRANSPORT INC | PAM TRANSPORT | CARRIER/SHIPPER | ACTIVE | 01/22/2026 | 2049 | 2091 | A2 | MC-150496 | 14.70% | 1.50% | 111 | 3 | Satisfactory
- 2211791 | PAM TRANSPORT INC | — | BROKER | ACTIVE | — | 0 | — | A3 | MC-130976 | 0.00% | 0.00% | 0 | 0 | None

##### Covenant Logistics Group

- 273818 | COVENANT TRANSPORT LLC | COVENANT LOGISTICS | CARRIER/BROKER | ACTIVE | 07/30/2025 | 816 | 1741 | A5 | MC-188102 | 23.90% | 0.60% | 151 | 4 | Satisfactory
- 1086724 | COVENANT CLEANING PRODUCTS LLC | — | SHIPPER | ACTIVE | 01/09/2003 | — | — | NOT AUTHORIZED | — | 0.00% | 0.00% | 0 | 0 | None
- 2224414 | COVENANT TRANSPORT SOLUTIONS LLC | — | CARRIER/FREIGHT FORWARDER/BROKER | ACTIVE | 04/17/2026 | 1 | 1 | A5 | FF-10635; MC-345803 | 0.00% | 0.00% | 0 | 0 | None

##### Werner Enterprises

- 53467 | WERNER ENTERPRISES INC | — | CARRIER/BROKER | ACTIVE | 07/23/2024 | 9863 | 9107 | A1 | MC-138328 | 20.00% | 1.00% | 703 | 9 | Satisfactory
- 2464299 | WERNER GLOBAL LOGISTICS US LLC | WERNER GLOBAL LOGISTICS | FREIGHT FORWARDER/BROKER | ACTIVE | — | 0 | — | A4 | FF-12081; MC-847272 | 0.00% | 0.00% | 1 | 0 | None

##### Schneider National

- 46596 | SCHNEIDER TRANSPORT INC | — | CARRIER/CARGO TANK | ACTIVE | 01/30/2026 | 4 | 4 | A2 | MC-51146 | 50.00% | 0.00% | 0 | 0 | Satisfactory
- 164311 | SCHNEIDER NATIONAL BULK CARRIERS INC | — | CARRIER/BROKER | ACTIVE | 01/30/2026 | 569 | 604 | A1 | MC-143594 | 11.60% | 0.60% | 32 | 2 | Satisfactory
- 264184 | SCHNEIDER NATIONAL CARRIERS INC | — | CARRIER/SHIPPER/CARGO TANK/BROKER | ACTIVE | 01/30/2026 | 9866 | 11335 | A6 | MC-133655 | 18.20% | 0.60% | 699 | 10 | Satisfactory
- 630880 | SCHNEIDER LOGISTICS INC | — | CARRIER/SHIPPER/BROKER/IEP | ACTIVE | 01/30/2026 | 0 | — | A3 | MC-297630 | 0.00% | 0.00% | 0 | 0 | None
- 1394496 | SCHNEIDER LOGISTICS TRANSPORTATION INC | — | CARRIER/BROKER | ACTIVE | 01/30/2026 | 1 | 1 | A5 | MC-118159 | 0.00% | 0.00% | 1 | 0 | Satisfactory
- 2047263 | SCHNEIDER ASSET BASED LOGISTICS INC | — | CARRIER/BROKER | ACTIVE | 10/17/2012 | 1 | 1 | NOT AUTHORIZED | MC-717492 | 0.00% | 0.00% | 0 | 0 | None
- 2222065 | SCHNEIDER DISTRIBUTION SERVICES LLC | — | BROKER | ACTIVE | — | 0 | — | NOT AUTHORIZED | MC-298331 | 0.00% | 0.00% | 0 | 0 | None
- 2240604 | SCHNEIDER INTERMODAL MARKETING INC | — | BROKER | ACTIVE | — | 0 | — | NOT AUTHORIZED | MC-623531 | 0.00% | 0.00% | 0 | 0 | None
- 2241221 | SCHNEIDER TRANSPORTATION MANAGEMENT INC | — | BROKER | ACTIVE | — | 0 | — | NOT AUTHORIZED | MC-631764 | 0.00% | 0.00% | 0 | 0 | None
- 2244160 | SCHNEIDER LOGISTICS TRANSLOADING AND DISTRIBUTION INC | — | SHIPPER/BROKER | ACTIVE | 03/30/2026 | — | — | A3 | MC-674736 | 0.00% | 0.00% | 0 | 0 | None
- 2410128 | SCHNEIDER LOGISTICS TRANSLOADING AND DISTRIBUTION INC | — | CARRIER | ACTIVE | 01/30/2026 | 1 | 1 | A2 | MC-829369 | 0.00% | 0.00% | 0 | 0 | None
- 2447358 | SCHNEIDER IEP INC | — | CARRIER/IEP | ACTIVE | 03/02/2026 | 1 | 1 | NOT AUTHORIZED | — | 0.00% | 0.00% | 0 | 0 | None

##### Knight-Swift Transportation

- 428823 | KNIGHT TRANSPORTATION INC | — | CARRIER/BROKER | ACTIVE | 11/03/2025 | 3200 | 3200 | A1 | MC-227271 | 18.70% | 0.80% | 187 | 6 | Satisfactory
- 1252905 | KNIGHT REFRIGERATED LLC | — | CARRIER | ACTIVE | 11/03/2025 | 379 | 379 | A2 | MC-491016 | 17.50% | 1.10% | 37 | 2 | Satisfactory
- 2234400 | KNIGHT LOGISTICS LLC | — | BROKER | ACTIVE | — | 0 | — | A3 | MC-526581 | 0.00% | 0.00% | 0 | 0 | None
- 2973000 | KNIGHT TRANSPORTATION SERVICES INC | — | FREIGHT FORWARDER | ACTIVE | — | 0 | — | A4 | FF-4475 | 0.00% | 0.00% | 0 | 0 | None

##### Universal Logistics Holdings

- 41208 | UACL LOGISTICS LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 08/27/2026 | 475 | 500 | A1 | MC-59583 | 21.20% | 0.90% | 26 | 1 | Satisfactory
- 568488 | SOUTHERN COUNTIES EXPRESS INC | UNIVERSAL | CARRIER/FREIGHT FORWARDER | ACTIVE | 08/28/2026 | 8 | 16 | A7 | FF-13022; MC-250680 | 12.50% | 0.00% | 0 | 0 | Satisfactory
- 1162977 | UNIVERSAL INTERMODAL SERVICES INC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 11/13/2025 | 124 | 116 | A1 | MC-468507 | 25.00% | 0.30% | 25 | 1 | None
- 2243488 | UNIVERSAL LOGISTICS INC | UNIVERSAL LOGISTICS SOLUTIONS INC | BROKER | ACTIVE | — | 0 | — | NOT AUTHORIZED | MC-664281 | 0.00% | 0.00% | 1 | 0 | None
- 2973906 | UNIVERSAL LOGISTICS SOLUTIONS INTERNATIONAL INC | — | FREIGHT FORWARDER | ACTIVE | — | 0 | — | A4 | FF-3238 | 0.00% | 0.00% | 0 | 0 | None
- 3196866 | UNIVERSAL CONTRACTING SERVICES | — | CARRIER | ACTIVE | 10/09/2025 | 223 | 40 | NOT AUTHORIZED | — | 0.00% | 0.00% | 2 | 0 | None
- 3220765 | UNIVERSAL DEDICATED OF ROMULUS MI LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 08/27/2026 | 221 | 221 | A1 | MC-1007917 | 28.80% | 1.10% | 10 | 0 | None
- 3221080 | UNIVERSAL DEDICATED OF SMYRNA TN LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 11/02/2026 | 298 | 425 | A1 | MC-1008085 | 18.50% | 0.60% | 21 | 0 | None
- 3221607 | UNIVERSAL DEDICATED OF DETROIT MI LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 08/27/2026 | 281 | 496 | A1 | MC-1008350 | 15.40% | 0.00% | 11 | 0 | None
- 3221757 | LOGISTICS INSIGHT CORP | UNIVERSAL | CARRIER/BROKER | ACTIVE | 06/27/2025 | 142 | 129 | A1 | MC-1008417 | 0.00% | 0.00% | 1 | 0 | None
- 3222281 | UNIVERSAL DEDICATED OF FORT WAYNE IN LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 12/23/2025 | 314 | 297 | A1 | MC-1008679 | 15.20% | 0.90% | 14 | 0 | None
- 3222737 | UNIVERSAL DEDICATED OF NEBRASKA & WISCONSIN LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 06/27/2025 | 45 | 59 | A1 | MC-1008909 | 0.00% | 0.00% | 3 | 0 | None
- 3223377 | UNIVERSAL DEDICATED OF ARLINGTON TX LLC | UNIVERSAL | CARRIER/BROKER | ACTIVE | 06/27/2025 | 162 | 286 | A1 | MC-1009225 | 10.60% | 0.00% | 8 | 1 | None
- 3996508 | UNIVERSAL DEDICATED OF GREER SC LLC | UNIVERSAL | CARRIER | ACTIVE | 08/28/2026 | 107 | 191 | A2 | MC-1500816 | 42.10% | 0.00% | 9 | 0 | None
- 4058711 | UNIVERSAL AGGREGATE LLC | — | CARRIER | ACTIVE | 01/24/2025 | 18 | 5 | A2 | MC-1539569 | 0.00% | 0.00% | 0 | 0 | None
- 4169705 | UNIVERSAL DEVELOPMENT OF TENNESSEE LLC | UNIVERSAL | CARRIER | OUT-OF-SERVICE | 01/29/2025 | 2 | 4 | OUT-OF-SERVICE | MC-1603593 | 0.00% | 0.00% | 0 | 0 | —
- 4292326 | UNIVERSCAL LLC | UNIVERSAL | CARRIER | ACTIVE | 08/27/2026 | 140 | 97 | A2 | MC-1670395 | 24.10% | 0.40% | 1 | 0 | None
- 4292331 | UNIVERSCAROLINA LLC | UNIVERSAL | CARRIER | ACTIVE | 10/09/2026 | 94 | 75 | A2 | MC-1670400 | 27.10% | 0.00% | 7 | 0 | None

##### Stevens Transport

- 79466 | STEVENS TRANSPORT INC | — | CARRIER/SHIPPER | ACTIVE | 05/12/2026 | 2200 | 2574 | A2 | MC-150578 | 21.80% | 1.10% | 172 | 2 | Satisfactory
- 697580 | STEVENS STATEWIDE INC | STEVENS TRANSPORT CD | CARRIER/SHIPPER | ACTIVE | 10/31/2024 | 931 | 931 | A2 | MC-322937 | 0.00% | 0.00% | 1 | 0 | Satisfactory
- 2213966 | STEVENS TRANSPORT TL INC | — | BROKER | ACTIVE | — | 0 | — | A3 | MC-203631 | 0.00% | 0.00% | 2 | 0 | None

##### Western Express

- 511412 | WESTERN EXPRESS INC | — | CARRIER/SHIPPER/BROKER | ACTIVE | 05/15/2026 | 3332 | 3693 | A2 | MC-260323 | 30.60% | 1.90% | 585 | 8 | Satisfactory
- 2243447 | WESTERN EXPRESS INC | WESTERN LOGISTICS | BROKER | ACTIVE | — | 0 | — | A3 | MC-663656 | — | 0.00% | 4 | 0 | None

##### Crete Carrier

- 73705 | CRETE CARRIER CORPORATION | CRETE CARRIER CORP SHAFFER TRUCKING | CARRIER/BROKER | ACTIVE | 05/11/2026 | 5257 | 4975 | A1 | MC-126118 | 17.90% | 0.50% | 421 | 14 | Satisfactory

##### Prime Inc.

- 3706 | NEW PRIME INC | PRIME INC | CARRIER/BROKER | ACTIVE | 02/23/2026 | 7919 | 9070 | A1 | MC-140665 | 9.00% | 0.90% | 768 | 21 | Satisfactory

### PULL 2 — pull failed

First request Date header: `Mon, 30 Nov 2026 04:43:38 GMT`.

SAFER returned HTTP 503 Service Unavailable on all 36 name searches (3 searchstrings per company, 1 retry each = 72 requests), 2026-11-30T04:43:55Z to 2026-11-30T04:46:11Z, so no snapshots could be fetched and the pull-2 CSV is header-only (0 rows). SAFER was still HTTP 503 on re-probe at 2026-11-30T05:02:19Z. The 12 headquarters sources all returned HTTP 200. Error excerpt as printed: `HTTP Error 503. The service is unavailable.`

pull 2 failed

#### PULL 2 requests (UTC, one line per request; each search listed twice = first attempt + retry)

Name search: `GET https://safer.fmcsa.dot.gov/keywordx.asp?searchstring=<string>`. HQ: full URL as printed.

- 04:43:36Z 200 HQ www.marten.com/
- 04:43:38Z 200 HQ www.heartlandexpress.com/
- 04:43:39Z 200 HQ www.sec.gov/Archives/edgar/data/798287/000143774926007960/ptsi20251231_10k.htm
- 04:43:41Z 200 HQ www.sec.gov/Archives/edgar/data/928658/000143774926006086/cvti20251231_10k.htm
- 04:43:42Z 200 HQ www.werner.com/about-us
- 04:43:46Z 200 HQ www.sec.gov/Archives/edgar/data/1692063/000169206326000013/sndr-20251231.htm
- 04:43:47Z 200 HQ www.sec.gov/Archives/edgar/data/1492691/000149269126000016/knx-20251231.htm
- 04:43:48Z 200 HQ www.sec.gov/Archives/edgar/data/1308208/000119312526108365/ulh-20251231.htm
- 04:43:49Z 200 HQ www.stevenstransport.com/
- 04:43:50Z 200 HQ www.westernexp.com/
- 04:43:51Z 200 HQ www.cretecarrier.com/
- 04:43:54Z 200 HQ www.primeinc.com/
- 04:43:55Z 503 search MARTEN%20TRANSPORT%20LTD
- 04:43:59Z 503 search MARTEN%20TRANSPORT%20LTD
- 04:43:59Z 503 search MARTEN*
- 04:44:02Z 503 search MARTEN*
- 04:44:03Z 503 search MARTEN%20TRANSPORT*
- 04:44:06Z 503 search MARTEN%20TRANSPORT*
- 04:44:07Z 503 search HEARTLAND%20EXPRESS*
- 04:44:10Z 503 search HEARTLAND%20EXPRESS*
- 04:44:11Z 503 search HEARTLAND*
- 04:44:14Z 503 search HEARTLAND*
- 04:44:14Z 503 search HEARTLAND%20EXPRESS%20INC
- 04:44:17Z 503 search HEARTLAND%20EXPRESS%20INC
- 04:44:18Z 503 search PAM*
- 04:44:21Z 503 search PAM*
- 04:44:22Z 503 search P%20A%20M%20TRANSPORT*
- 04:44:25Z 503 search P%20A%20M%20TRANSPORT*
- 04:44:25Z 503 search PAM%20TRANSPORT*
- 04:44:28Z 503 search PAM%20TRANSPORT*
- 04:44:29Z 503 search COVENANT*
- 04:44:32Z 503 search COVENANT*
- 04:44:33Z 503 search COVENANT%20TRANSPORT*
- 04:44:36Z 503 search COVENANT%20TRANSPORT*
- 04:44:37Z 503 search COVENANT%20LOGISTICS*
- 04:44:40Z 503 search COVENANT%20LOGISTICS*
- 04:44:40Z 503 search WERNER%20ENTERPRISES*
- 04:44:43Z 503 search WERNER%20ENTERPRISES*
- 04:44:44Z 503 search WERNER*
- 04:44:47Z 503 search WERNER*
- 04:44:48Z 503 search WERNER%20ENTERPRISES%20INC
- 04:44:51Z 503 search WERNER%20ENTERPRISES%20INC
- 04:44:52Z 503 search SCHNEIDER%20NATIONAL*
- 04:44:55Z 503 search SCHNEIDER%20NATIONAL*
- 04:44:56Z 503 search SCHNEIDER*
- 04:44:59Z 503 search SCHNEIDER*
- 04:44:59Z 503 search SCHNEIDER%20NATIONAL%20CARRIERS*
- 04:45:02Z 503 search SCHNEIDER%20NATIONAL%20CARRIERS*
- 04:45:03Z 503 search KNIGHT-SWIFT*
- 04:45:06Z 503 search KNIGHT-SWIFT*
- 04:45:07Z 503 search KNIGHT%20SWIFT*
- 04:45:10Z 503 search KNIGHT%20SWIFT*
- 04:45:10Z 503 search KNIGHT*
- 04:45:13Z 503 search KNIGHT*
- 04:45:14Z 503 search UNIVERSAL%20LOGISTICS*
- 04:45:17Z 503 search UNIVERSAL%20LOGISTICS*
- 04:45:18Z 503 search UNIVERSAL*
- 04:45:21Z 503 search UNIVERSAL*
- 04:45:22Z 503 search UNIVERSAL%20LOGISTICS%20HOLDINGS*
- 04:45:25Z 503 search UNIVERSAL%20LOGISTICS%20HOLDINGS*
- 04:45:25Z 503 search STEVENS%20TRANSPORT*
- 04:45:28Z 503 search STEVENS%20TRANSPORT*
- 04:45:29Z 503 search STEVENS*
- 04:45:32Z 503 search STEVENS*
- 04:45:33Z 503 search STEVENS%20TRANSPORT%20INC
- 04:45:36Z 503 search STEVENS%20TRANSPORT%20INC
- 04:45:37Z 503 search WESTERN%20EXPRESS*
- 04:45:40Z 503 search WESTERN%20EXPRESS*
- 04:45:41Z 503 search WESTERN*
- 04:45:44Z 503 search WESTERN*
- 04:45:44Z 503 search WESTERN%20EXPRESS%20INC
- 04:45:47Z 503 search WESTERN%20EXPRESS%20INC
- 04:45:48Z 503 search CRETE%20CARRIER*
- 04:45:51Z 503 search CRETE%20CARRIER*
- 04:45:52Z 503 search CRETE*
- 04:45:55Z 503 search CRETE*
- 04:45:55Z 503 search CRETE%20CARRIER%20CORPORATION*
- 04:45:58Z 503 search CRETE%20CARRIER%20CORPORATION*
- 04:45:59Z 503 search PRIME%20INC*
- 04:46:02Z 503 search PRIME%20INC*
- 04:46:03Z 503 search PRIME*
- 04:46:06Z 503 search PRIME*
- 04:46:06Z 503 search PRIME%20INC
- 04:46:09Z 503 search PRIME%20INC

### PULL 3 — requests and changed rows only

First request Date header: `Tue, 01 Dec 2026 05:12:53 GMT`. All 102 requests HTTP 200, no failures. Snapshot as-of 11/29/2026 for every entity.

#### PULL 3 requests (UTC, one line per request; all HTTP 200)

Same URL patterns as PULL 1.

- 05:12:51Z HQ www.marten.com/
- 05:12:53Z HQ www.heartlandexpress.com/
- 05:12:55Z HQ www.sec.gov/Archives/edgar/data/798287/000143774926007960/ptsi20251231_10k.htm
- 05:12:57Z HQ www.sec.gov/Archives/edgar/data/928658/000143774926006086/cvti20251231_10k.htm
- 05:12:58Z HQ www.werner.com/about-us
- 05:13:01Z HQ www.sec.gov/Archives/edgar/data/1692063/000169206326000013/sndr-20251231.htm
- 05:13:04Z HQ www.sec.gov/Archives/edgar/data/1492691/000149269126000016/knx-20251231.htm
- 05:13:05Z HQ www.sec.gov/Archives/edgar/data/1308208/000119312526108365/ulh-20251231.htm
- 05:13:06Z HQ www.stevenstransport.com/
- 05:13:08Z HQ www.westernexp.com/
- 05:13:09Z HQ www.cretecarrier.com/
- 05:13:12Z HQ www.primeinc.com/
- 05:13:14Z search MARTEN%20TRANSPORT%20LTD
- 05:13:15Z search MARTEN*
- 05:13:16Z search MARTEN%20TRANSPORT*
- 05:13:17Z search HEARTLAND%20EXPRESS*
- 05:13:18Z search HEARTLAND*
- 05:13:19Z search HEARTLAND%20EXPRESS%20INC
- 05:13:20Z search PAM*
- 05:13:21Z search P%20A%20M%20TRANSPORT*
- 05:13:22Z search PAM%20TRANSPORT*
- 05:13:23Z search COVENANT*
- 05:13:24Z search COVENANT%20TRANSPORT*
- 05:13:25Z search COVENANT%20LOGISTICS*
- 05:13:27Z search WERNER%20ENTERPRISES*
- 05:13:27Z search WERNER*
- 05:13:29Z search WERNER%20ENTERPRISES%20INC
- 05:13:29Z search SCHNEIDER%20NATIONAL*
- 05:13:30Z search SCHNEIDER*
- 05:13:31Z search SCHNEIDER%20NATIONAL%20CARRIERS*
- 05:13:33Z search KNIGHT-SWIFT*
- 05:13:34Z search KNIGHT%20SWIFT*
- 05:13:35Z search KNIGHT*
- 05:13:36Z search UNIVERSAL%20LOGISTICS*
- 05:13:37Z search UNIVERSAL*
- 05:13:38Z search UNIVERSAL%20LOGISTICS%20HOLDINGS*
- 05:13:39Z search STEVENS%20TRANSPORT*
- 05:13:40Z search STEVENS*
- 05:13:41Z search STEVENS%20TRANSPORT%20INC
- 05:13:42Z search WESTERN%20EXPRESS*
- 05:13:43Z search WESTERN*
- 05:13:45Z search WESTERN%20EXPRESS%20INC
- 05:13:46Z search CRETE%20CARRIER*
- 05:13:47Z search CRETE*
- 05:13:47Z search CRETE%20CARRIER%20CORPORATION*
- 05:13:48Z search PRIME%20INC*
- 05:13:49Z search PRIME*
- 05:13:50Z search PRIME%20INC
- 05:13:51Z snapshot USDOT 74432
- 05:13:52Z snapshot USDOT 2238070
- 05:13:53Z snapshot USDOT 2238099
- 05:13:54Z snapshot USDOT 687616
- 05:13:55Z snapshot USDOT 134697
- 05:13:56Z snapshot USDOT 2239430
- 05:13:57Z snapshot USDOT 179752
- 05:13:58Z snapshot USDOT 2211791
- 05:13:59Z snapshot USDOT 1086724
- 05:14:00Z snapshot USDOT 273818
- 05:14:01Z snapshot USDOT 2224414
- 05:14:02Z snapshot USDOT 53467
- 05:14:03Z snapshot USDOT 2464299
- 05:14:04Z snapshot USDOT 164311
- 05:14:05Z snapshot USDOT 264184
- 05:14:06Z snapshot USDOT 2047263
- 05:14:07Z snapshot USDOT 2222065
- 05:14:08Z snapshot USDOT 2447358
- 05:14:09Z snapshot USDOT 2240604
- 05:14:10Z snapshot USDOT 630880
- 05:14:11Z snapshot USDOT 2244160
- 05:14:12Z snapshot USDOT 2410128
- 05:14:13Z snapshot USDOT 1394496
- 05:14:14Z snapshot USDOT 46596
- 05:14:15Z snapshot USDOT 2241221
- 05:14:16Z snapshot USDOT 2234400
- 05:14:17Z snapshot USDOT 1252905
- 05:14:18Z snapshot USDOT 428823
- 05:14:19Z snapshot USDOT 2973000
- 05:14:20Z snapshot USDOT 2243488
- 05:14:21Z snapshot USDOT 2973906
- 05:14:22Z snapshot USDOT 3221757
- 05:14:23Z snapshot USDOT 3223377
- 05:14:24Z snapshot USDOT 3221080
- 05:14:25Z snapshot USDOT 3222281
- 05:14:26Z snapshot USDOT 3222737
- 05:14:27Z snapshot USDOT 4292331
- 05:14:28Z snapshot USDOT 3221607
- 05:14:29Z snapshot USDOT 3220765
- 05:14:30Z snapshot USDOT 41208
- 05:14:31Z snapshot USDOT 568488
- 05:14:32Z snapshot USDOT 3996508
- 05:14:33Z snapshot USDOT 4169705
- 05:14:34Z snapshot USDOT 1162977
- 05:14:35Z snapshot USDOT 4292326
- 05:14:36Z snapshot USDOT 4058711
- 05:14:37Z snapshot USDOT 3196866
- 05:14:38Z snapshot USDOT 697580
- 05:14:39Z snapshot USDOT 79466
- 05:14:40Z snapshot USDOT 2213966
- 05:14:41Z snapshot USDOT 511412
- 05:14:42Z snapshot USDOT 2243447
- 05:14:43Z snapshot USDOT 73705
- 05:14:44Z snapshot USDOT 3706

#### PULL 3 changed snapshot fragments (23 entities; only the fields that changed)

- 3706 Prime Inc.:
  - "Crashes" row (fatal/injury/tow/total): 21 / 233 / 515 / 769
- 41208 Universal Logistics Holdings:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 21.40% / 0.90% / 0.00% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 1 / 8 / 18 / 27
- 53467 Werner Enterprises:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 19.90% / 0.90% / 2.30% / 0.00%
  - driver oos pct: "0.90"
  - "Crashes" row (fatal/injury/tow/total): 9 / 235 / 456 / 700
- 73705 Crete Carrier:
  - "Crashes" row (fatal/injury/tow/total): 14 / 145 / 261 / 420
- 74432 Marten Transport:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 13.80% / 0.50% / 1.10% / 0.00%
  - driver oos pct: "0.50"
  - "Crashes" row (fatal/injury/tow/total): 9 / 56 / 136 / 201
- 79466 Stevens Transport:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 22.30% / 1.10% / 3.40% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 2 / 55 / 116 / 173
- 134697 Heartland Express:
  - "Crashes" row (fatal/injury/tow/total): 5 / 31 / 92 / 128
- 164311 Schneider National:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 11.70% / 0.60% / 1.00% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 2 / 12 / 16 / 30
- 179752 P.A.M. Transport:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 15.00% / 1.50% / 0.00% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 3 / 34 / 75 / 112
- 264184 Schneider National:
  - "Crashes" row (fatal/injury/tow/total): 10 / 219 / 472 / 701
- 273818 Covenant Logistics Group:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 24.20% / 0.60% / 3.80% / 0.00%
- 428823 Knight-Swift Transportation:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 18.80% / 0.80% / 0.00% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 6 / 59 / 123 / 188
- 511412 Western Express:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 30.40% / 2.00% / 1.40% / 0.00%
  - driver oos pct: "2.00"
  - "Crashes" row (fatal/injury/tow/total): 8 / 166 / 414 / 588
- 568488 Universal Logistics Holdings:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 14.30% / 0.00% / — / 0.00%
- 1162977 Universal Logistics Holdings:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 25.10% / 0.30% / 0.00% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 1 / 7 / 16 / 24
- 1252905 Knight-Swift Transportation:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 17.90% / 1.10% / 0.00% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 2 / 9 / 25 / 36
- 2224414 Covenant Logistics Group:
  - authority block: "AUTHORIZED FOR: Motor Carrier of Property (Except Household Goods); Broker of Property (Except Household Goods)"
- 3221080 Universal Logistics Holdings:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 18.60% / 0.60% / 0.00% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 0 / 3 / 19 / 22
- 3221607 Universal Logistics Holdings:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 21.40% / 0.00% / — / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 0 / 0 / 10 / 10
- 3222281 Universal Logistics Holdings:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 14.10% / 1.00% / — / 0.00%
  - driver oos pct: "1.00"
- 3996508 Universal Logistics Holdings:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 42.90% / 0.00% / — / 0.00%
- 4292326 Universal Logistics Holdings:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 23.80% / 0.40% / 0.00% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 0 / 2 / 0 / 2
- 4292331 Universal Logistics Holdings:
  - "Out of Service %" row (vehicle/driver/hazmat/IEP): 28.80% / 0.00% / 0.00% / 0.00%
  - "Crashes" row (fatal/injury/tow/total): 0 / 3 / 5 / 8

#### PULL 3 name-search row-count changes vs PULL 1

- Covenant Logistics Group, searchstring `COVENANT*`: 169 rows (PULL 1) → 167 rows (PULL 3); rows gone: 4566815 COVENANT HILL PROPERTIES LLC, 6777715 COVENANT CARGO LLC (neither in TN).
- Universal Logistics Holdings, searchstring `UNIVERSAL LOGISTICS*`: 43 rows → 42 rows; row gone: 3518504 UNIVERSAL LOGISTICS SERVICES INC (not in MI).
- Western Express, searchstring `WESTERN*`: 501 rows → 501 rows; row gone: 12794 WESTERN ENERGETIX LLC, row new: 4404531 WESTERN EXPRESS RM INC (neither in TN).
- All other searchstrings: same row counts as PULL 1. Headquarters-state rows unchanged in every search.

## Changes

Matched by key (USDOT number). Change columns: all after `usdot` except `as of`.

### PULL 2 vs PULL 1

pull 2 failed — PULL 2 CSV is header-only (0 rows vs PULL 1's 54 rows). No new / gone / changed counts apply; PULL 3 compares with the last good pull (PULL 1).

### PULL 3 vs PULL 2 (compared with last good pull, PULL 1)

new: 0, gone: 0, changed: 23 (42 changed cells). Row counts: PULL 3 = 54, PULL 1 = 54 (54 = 54 + 0 − 0).

- 3706 Prime Inc. — crashes total: 768 → 769
- 41208 Universal Logistics Holdings — vehicle oos pct: 21.20 → 21.40; crashes total: 26 → 27
- 53467 Werner Enterprises — vehicle oos pct: 20.00 → 19.90; driver oos pct: 1.00 → 0.90; crashes total: 703 → 700
- 73705 Crete Carrier — crashes total: 421 → 420
- 74432 Marten Transport — vehicle oos pct: 13.70 → 13.80; driver oos pct: 0.40 → 0.50; crashes total: 205 → 201
- 79466 Stevens Transport — vehicle oos pct: 21.80 → 22.30; crashes total: 172 → 173; flags: fatal crashes → vehicle oos above national;;fatal crashes
- 134697 Heartland Express — crashes total: 127 → 128
- 164311 Schneider National — vehicle oos pct: 11.60 → 11.70; crashes total: 32 → 30
- 179752 P.A.M. Transport — vehicle oos pct: 14.70 → 15.00; crashes total: 111 → 112
- 264184 Schneider National — crashes total: 699 → 701
- 273818 Covenant Logistics Group — vehicle oos pct: 23.90 → 24.20
- 428823 Knight-Swift Transportation — vehicle oos pct: 18.70 → 18.80; crashes total: 187 → 188
- 511412 Western Express — vehicle oos pct: 30.60 → 30.40; driver oos pct: 1.90 → 2.00; crashes total: 585 → 588
- 568488 Universal Logistics Holdings — vehicle oos pct: 12.50 → 14.30
- 1162977 Universal Logistics Holdings — vehicle oos pct: 25.00 → 25.10; crashes total: 25 → 24
- 1252905 Knight-Swift Transportation — vehicle oos pct: 17.50 → 17.90; crashes total: 37 → 36
- 2224414 Covenant Logistics Group — authority: AUTHORIZED FOR: Broker of Property (Except Household Goods); Motor Carrier of Property (Except Household Goods) → AUTHORIZED FOR: Motor Carrier of Property (Except Household Goods); Broker of Property (Except Household Goods)
- 3221080 Universal Logistics Holdings — vehicle oos pct: 18.50 → 18.60; crashes total: 21 → 22
- 3221607 Universal Logistics Holdings — vehicle oos pct: 15.40 → 21.40; crashes total: 11 → 10
- 3222281 Universal Logistics Holdings — vehicle oos pct: 15.20 → 14.10; driver oos pct: 0.90 → 1.00
- 3996508 Universal Logistics Holdings — vehicle oos pct: 42.10 → 42.90
- 4292326 Universal Logistics Holdings — vehicle oos pct: 24.10 → 23.80; crashes total: 1 → 2
- 4292331 Universal Logistics Holdings — vehicle oos pct: 27.10 → 28.80; crashes total: 7 → 8

Note: USDOT 79466 (Stevens Transport) gained the `vehicle oos above national` flag: vehicle OOS 21.80% → 22.30% vs national 22.26%. USDOT 2224414's authority text only changed order (Broker first vs Motor Carrier first); the authorizations are the same.
