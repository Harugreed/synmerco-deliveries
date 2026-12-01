# Hawaii's August 2026 seismic month: where the shaking clustered, how deep, and the felt events

Source: USGS earthquake catalog (earthquake.usgs.gov), /fdsnws/event/1/query, format geojson, starttime 2026-08-01, endtime 2026-09-01, minmagnitude 1.5, latitude 18–23, longitude -161 to -154, pulled 2026-12-02. All 418 events are type "earthquake".

## Raw count (from /fdsnws/event/1/count with the same parameters)

`{"count":418,"maxAllowed":20000}`

The count (418) matches the 418 features the query returned.

## Events by area (events highest first; ties: area)

Area is the text after the last " of " in place (the whole place when it has none). Areas with 20 or more events are marked SWARM.

| Area | Events | Largest mag | Median depth (km) | Swarm |
|---|---|---|---|---|
| Pāhala, Hawaii | 233 | 3.22 | 30.45 | SWARM |
| Volcano, Hawaii | 57 | 3.73 | 28.30 | SWARM |
| Naalehu, Hawaii | 56 | 5.20 | 10.47 | SWARM |
| Honaunau-Napoopoo, Hawaii | 24 | 4.06 | 30.78 | SWARM |
| Fern Forest, Hawaii | 9 | 2.06 | 6.48 |  |
| Leilani Estates, Hawaii | 8 | 2.80 | 7.56 |  |
| Honoka‘a, Hawaii | 4 | 2.82 | 31.47 |  |
| Kailua-Kona, Hawaii | 3 | 3.42 | 36.30 |  |
| Laupāhoehoe, Hawaii | 3 | 2.14 | 29.88 |  |
| Waimea, Hawaii | 3 | 2.46 | 5.42 |  |
| Captain Cook, Hawaii | 2 | 2.43 | 14.81 |  |
| Hawaiian Ocean View, Hawaii | 2 | 1.95 | 7.55 |  |
| Honomu, Hawaii | 2 | 2.52 | 26.32 |  |
| Kukuihaele, Hawaii | 2 | 2.61 | 28.07 |  |
| Pa‘auilo, Hawaii | 2 | 2.28 | 36.75 |  |
| Puako, Hawaii | 2 | 2.85 | 30.16 |  |
| Hala‘ula, Hawaii | 1 | 3.03 | 41.14 |  |
| Hilo, Hawaii | 1 | 1.80 | 9.25 |  |
| Kapaau, Hawaii | 1 | 2.59 | 23.05 |  |
| Mākena, Hawaii | 1 | 2.46 | 5.41 |  |
| Wai‘ōhinu, Hawaii | 1 | 1.91 | 4.84 |  |
| Waikoloa, Hawaii | 1 | 2.59 | 31.75 |  |

## Time of day (UTC) and depth

Events per 6-hour block of the UTC day:

| Block (UTC) | Events |
|---|---|
| 00:00–05:59 | 97 |
| 06:00–11:59 | 112 |
| 12:00–17:59 | 108 |
| 18:00–23:59 | 101 |

Share of events deeper than 20 km: **67.94%** (284 of 418).

## Felt events (every event with a felt value: 19 events)

| ID | Time (UTC) | Mag | Place | Felt reports |
|---|---|---|---|---|
| hv75012027 | 2026-08-02T23:04:57.960Z | 2.49 | 10 km WNW of Kukuihaele, Hawaii | 1 |
| hv75013362 | 2026-08-05T14:20:14.800Z | 2.82 | 2 km WSW of Honoka‘a, Hawaii | 5 |
| hv75013382 | 2026-08-05T15:00:30.170Z | 1.54 | 1 km W of Pāhala, Hawaii | 2 |
| hv75014637 | 2026-08-07T20:44:24.290Z | 2.31 | 12 km S of Honaunau-Napoopoo, Hawaii | 1 |
| hv75016931 | 2026-08-10T00:37:56.810Z | 3.89 | 42 km SE of Naalehu, Hawaii | 2 |
| hv75017001 | 2026-08-10T05:13:06.240Z | 3.07 | 43 km SE of Naalehu, Hawaii | 3 |
| hv75017861 | 2026-08-11T13:55:55.630Z | 3.32 | 44 km ESE of Naalehu, Hawaii | 1 |
| hv75018276 | 2026-08-12T03:16:55.850Z | 3.25 | 40 km ESE of Naalehu, Hawaii | 0 |
| hv75018296 | 2026-08-12T03:48:33.980Z | 5.20 | 42 km ESE of Naalehu, Hawaii | 35 |
| hv75018311 | 2026-08-12T04:21:35.660Z | 2.31 | 42 km ESE of Naalehu, Hawaii | 1 |
| hv75018322 | 2026-08-14T00:19:02.690Z | 1.89 | 10 km S of Honaunau-Napoopoo, Hawaii | 1 |
| hv75019117 | 2026-08-15T06:38:23.830Z | 3.05 | 20 km SSE of Pāhala, Hawaii | 1 |
| hv75019242 | 2026-08-15T17:09:29.280Z | 3.42 | 44 km WSW of Kailua-Kona, Hawaii | 5 |
| hv75019342 | 2026-08-15T22:32:05.830Z | 3.73 | 11 km SSW of Volcano, Hawaii | 13 |
| hv75019372 | 2026-08-16T00:32:06.750Z | 3.01 | 12 km W of Volcano, Hawaii | 4 |
| hv75019812 | 2026-08-17T19:24:08.290Z | 4.06 | 16 km SSE of Honaunau-Napoopoo, Hawaii | 116 |
| hv75022847 | 2026-08-23T12:25:17.190Z | 3.17 | 18 km N of Pāhala, Hawaii | 1 |
| hv75023942 | 2026-08-25T23:58:02.870Z | 2.61 | 11 km WSW of Pāhala, Hawaii | 1 |
| us7000tcid | 2026-08-28T08:20:52.570Z | 2.80 | 116 km SSE of Leilani Estates, Hawaii | 1 |

No event in the month had tsunami = 1.

## 5 largest events (ties: earlier time)

| Rank | ID | Time (UTC) | Mag | Place | Depth |
|---|---|---|---|---|---|
| 1 | hv75018296 | 2026-08-12T03:48:33.980Z | 5.20 | 42 km ESE of Naalehu, Hawaii | 10.73 km |
| 2 | hv75019812 | 2026-08-17T19:24:08.290Z | 4.06 | 16 km SSE of Honaunau-Napoopoo, Hawaii | 23 km |
| 3 | hv75016931 | 2026-08-10T00:37:56.810Z | 3.89 | 42 km SE of Naalehu, Hawaii | 9.78 km |
| 4 | hv75019342 | 2026-08-15T22:32:05.830Z | 3.73 | 11 km SSW of Volcano, Hawaii | 30.64 km |
| 5 | hv74000239 | 2026-08-10T06:22:27.480Z | 3.43 | 45 km ESE of Naalehu, Hawaii | 10.81 km |

## Data file

- D2: hi-quakes.csv — one row per event returned (418 rows), sorted by time then id; time written as ISO 8601 UTC with milliseconds.

```
synmerco-data
1fa301308f39c7a7c74416d4405201582be2f197425deb76fb7672394a267487 hi-quakes.csv
```

## PROOF

- https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&starttime=2026-08-01&endtime=2026-09-01&minmagnitude=1.5&minlatitude=18&maxlatitude=23&minlongitude=-161&maxlongitude=-154 — 2026-12-01T23:03:07.406Z UTC — HTTP 200
- https://earthquake.usgs.gov/fdsnws/event/1/count?format=geojson&starttime=2026-08-01&endtime=2026-09-01&minmagnitude=1.5&minlatitude=18&maxlatitude=23&minlongitude=-161&maxlongitude=-154 — 2026-12-01T23:03:08.721Z UTC — HTTP 200

First response's Date header, copied exactly:

`Tue, 01 Dec 2026 23:03:02 GMT`
