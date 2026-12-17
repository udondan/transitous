# Realtime findings

These are observations of how the public Transitous API (MOTIS v2.11.4, API `v6`) reports realtime data. They come from live calls made on 2026-11-26 at about 20:00 UTC in Frankfurt am Main. They are the basis for the status rules of `transitous`. A longer observation from 2026-11-26 to 2026-12-01 is summarised in [Observation 2026-11-26 to 2026-12-01](#observation-2026-11-26-to-2026-12-01); its raw data is on the branch `claude/observe-cancellations`.

## Stop IDs

- `geocode?type=STOP` returns matches with a negative `score`, and the higher score is the better match. For "Frankfurt Hauptwache" the station `de-DELFI_de:06412:1_G` scored -29.7, followed by the bus stop "Freßgass/Hauptwache".
- Stop IDs carry the ID of their feed as a prefix, and stops in the same city can come from different feeds. Frankfurt Hbf, for example, is `at-Railway-Current-Reference-Data-2026_de:06412:10:16:16`.
- An unknown stop ID returns HTTP 404 with the body `{"error":"unknown feed id \"\""}`. This is the same for `plan` and `stoptimes`.

## Cancellations in `stoptimes`

- A departure of a cancelled trip has `cancelled: true`, `tripCancelled: true` and `place.pickupType: NOT_ALLOWED`.
- On the same departure, `place.departureTimestampReason` is `NO_RT_DATA`, and `realTime` can be `false`.
- *Corrected after the longer observation:* `cancelled: true` also marks a stop that a running trip skips, with `tripCancelled: false`, and then `realTime` is often `true`. See [Observation 2026-11-26 to 2026-12-01](#observation-2026-11-26-to-2026-12-01).
- **Consequence:** a cancellation must not be dropped because the entry "has no realtime". `cancelled` takes precedence over `no_realtime`.
- At that time Hauptwache had 101 departures (90 with realtime, 1 cancelled) and Hbf had 200 departures (181 with realtime, 2 cancelled). No alerts were present.

## Cancellations in `plan`

For the same query, from Hbf to Hauptwache with `transitModes=SUBURBAN`, there were two cases:

| `realtimeMode` | Cancelled S9 | Delayed trains |
| --- | --- | --- |
| `REALTIME` (default) | **missing** from the results | offered at their actual time (e.g. S2 scheduled 19:39, actual 20:02) |
| `REALTIME_ANNOTATION_ONLY` | **included**, with `leg.cancelled`, `from.cancelled`, `from.pickupType: NOT_ALLOWED`, `realTime: false` | only offered at their scheduled slot |

What this means:

- With the default mode, a planned connection whose trip is cancelled silently disappears. A caller polling "its" connection would not learn about the cancellation. The `trip` command therefore uses `REALTIME_ANNOTATION_ONLY` by default.
- In `REALTIME_ANNOTATION_ONLY`, `itinerary.startTime`/`endTime` are **schedule-based**. In one case a leg actually departed at 20:24 while the itinerary said 20:06. Actual departure and arrival times of a connection must therefore be taken from its legs.
- `REALTIME_ANNOTATION_ONLY` does not show alternatives that exist only because of delays, such as an earlier train running late. `--realtime-routing` switches to `REALTIME` for those cases.
- Missed transfers are not marked in either mode. They have to be computed from the actual times of consecutive legs.

### Confirmed on 2026-11-27

A local observer (stoptimes at four Frankfurt stops, among them Hauptwache, Hauptbahnhof and Konstablerwache, every 30 minutes, plus a `plan` comparison per new cancelled trip) confirmed the behaviour. Cancelled S-Bahn and U-Bahn trips showed up in `stoptimes`; by 07:00 UTC the `plan` comparison had run for six cancelled trips, among them five S-Bahn trains from Hauptwache and Konstablerwache (for example the S1 `20261127_06:43_de-DELFI_3490141369`), with the same result for all.

- In `stoptimes` every cancelled entry had `cancelled: true`, `tripCancelled: true`, `realTime: false` and `pickupType`/`dropoffType` `NOT_ALLOWED`. (*Corrected:* this holds for cancelled trips. The longer observation also found skipped stops of running trips, with `tripCancelled: false` and often `realTime: true`.)
- `plan` from the stop to the next one, two minutes before the scheduled departure:
  - `REALTIME`: the cancelled trip was missing; the results were the trains before and after it.
  - `REALTIME_ANNOTATION_ONLY`: the trip was included, with `cancelled: true`, `from.cancelled`/`to.cancelled: true`, `pickupType`/`dropoffType` `NOT_ALLOWED` and `realTime: false`.
- **Consequence:** `realTime: false` on a cancelled ride does not mean that realtime data is missing; the cancellation is realtime data. The status rules therefore neither list `no_realtime` for a cancelled ride nor count it against `realtime`. A trimmed `REALTIME_ANNOTATION_ONLY` response for the S1 of 08:23 from Hauptwache to Taunusanlage, with the S6 after it, is the fixture `crates/transitous-core/tests/data/plan-cancelled.json`.

## Observation 2026-11-26 to 2026-12-01

A collector ran from 2026-11-26 20:08 UTC to 2026-12-01 21:00 UTC, every 30 minutes between 05:00 and 21:00 UTC (33 runs a day, none at night). Each run asked `stoptimes` (`n=100`) at four Frankfurt stops: Hauptwache (`de-DELFI_de:06412:1_G`), Hauptbahnhof (`at-Railway-Current-Reference-Data-2026_de:06412:10:16:16`), Konstablerwache (`de-DELFI_de:06412:510_G`) and, from 2026-11-27 07:00 UTC, Bockenheimer Warte (`de-DELFI_de:06412:1201`). A different fourth stop was used before that; its three samples are included in the totals below but not listed by stop. For each cancelled trip seen for the first time, the collector fetched the trip and asked `plan` from the stop to the next one, two minutes before the scheduled departure, once with `realtimeMode=REALTIME` and once with `REALTIME_ANNOTATION_ONLY` (`numItineraries=4`).

### Runs and calls

- 167 runs: 2 on 2026-11-26 and 33 on each day from 2026-11-27 to 2026-12-01. 163 runs have data.
- 4 runs have no data at all. In each, the collector's sandbox proxy refused the connection to the API (HTTP 403 from the proxy, not from Transitous) on the first call, a `geocode`, and the run stopped.
- 1 run (2026-11-27 06:30 UTC) lost one `stoptimes` call to a 20 s connect timeout; its other three stops are recorded.
- `calls.log` has 1,106 calls: 652 `stoptimes` (651 with HTTP 200 and the timeout), 300 `plan`, 150 `trip` and 4 `geocode`. 1,101 returned HTTP 200. The other 5 (the 4 `geocode` calls and the timeout) never reached the API. The API returned no HTTP error in the whole period.

### `stoptimes`

- 651 stop samples with 65,762 departures, 61,009 (92.8 %) of them with `realTime: true`. 27 entries had the timestamp reason `INCONSISTENT_RT`.
- 518 cancelled entries. Without repeats across runs, that is 216 distinct trips and 417 (trip, stop) pairs. The flags of a (trip, stop) pair never changed from one run to the next.
- Distinct trips by mode: 134 `SUBURBAN`, 28 `REGIONAL_RAIL`, 22 `SUBWAY`, 16 `TRAM`, 8 `BUS`, 8 `HIGHSPEED_RAIL`.

| Stop | Cancelled trips | Stops skipped by running trips |
| --- | ---: | ---: |
| Hauptwache | 137 | 6 |
| Hauptbahnhof | 101 | 20 |
| Konstablerwache | 129 | 6 |
| Bockenheimer Warte (from 2026-11-27 07:00) | 8 | 7 |

(One trip can appear at several stops.)

`cancelled` marks a stop at which boarding, alighting or both are not possible; `pickupType` and `dropoffType` tell which. `tripCancelled` marks the whole trip. All three combinations seen:

| Entries | Trips | `tripCancelled` | `realTime` | `place.cancelled` | `pickupType` / `dropoffType` | Times | Meaning |
| ---: | ---: | --- | --- | --- | --- | --- | --- |
| 471 | 186 | `true` | `false` | `true` | `NOT_ALLOWED` / `NOT_ALLOWED` | schedule, `NO_RT_DATA` | The trip is cancelled. `tripFrom.cancelled` and `tripTo.cancelled` are `true`. |
| 45 | 28 | `false` | `true` (34) or `false` (11) | `true` | `NOT_ALLOWED` / `NOT_ALLOWED` | `PROPAGATED`/`PREDICTED` with `realTime`, else schedule | The trip runs but skips this stop. `tripFrom`/`tripTo` are not cancelled. |
| 2 | 2 | `false` | `true` | `false` | `NOT_ALLOWED` / `NORMAL` | `PREDICTED` | The trip ends early here: two ICEs whose `tripTo` was Frankfurt Hbf. Passengers can alight, but not board. |

- `cancelled: true` came with `pickupType: NOT_ALLOWED` every time, and `place.cancelled: true` with both types `NOT_ALLOWED`.
- On a cancelled trip, `departure` always equalled `scheduledDeparture`.
- A skipped stop can carry a large delay that the train has elsewhere: an S8 skipping Hauptwache on 2026-11-30 had `scheduledDeparture` 04:48 and `departure` 06:07, `PROPAGATED`.
- Alerts: 10 cancelled entries (5 tram trips at Hauptbahnhof on 2026-11-30) carried one alert each, with `UNKNOWN_EFFECT` and `UNKNOWN_CAUSE`. All other cancellations had no alert.

Skipped stop, trimmed (S8 at Hauptwache, 2026-12-01):

```json
{
  "displayName": "S8", "mode": "SUBURBAN",
  "realTime": true, "cancelled": true, "tripCancelled": false,
  "place": {
    "name": "Frankfurt (Main) Hauptwache",
    "scheduledDeparture": "2026-12-01T05:43:00Z", "departure": "2026-12-01T05:43:00Z",
    "departureTimestampReason": "PROPAGATED",
    "cancelled": true, "pickupType": "NOT_ALLOWED", "dropoffType": "NOT_ALLOWED"
  },
  "tripFrom": { "name": "Hanau Hauptbahnhof", "cancelled": false },
  "tripTo": { "name": "Wiesbaden Hauptbahnhof", "cancelled": false }
}
```

Trip ending early, trimmed (ICE 1654 at Hauptbahnhof, 2026-11-27):

```json
{
  "displayName": "ICE 1654", "realTime": true, "cancelled": true, "tripCancelled": false,
  "place": {
    "name": "Frankfurt (Main) Hauptbahnhof",
    "scheduledArrival": "2026-11-27T09:37:00Z", "arrival": "2026-11-27T11:14:00Z",
    "arrivalTimestampReason": "INCONSISTENT_RT",
    "cancelled": false, "pickupType": "NOT_ALLOWED", "dropoffType": "NORMAL"
  },
  "tripFrom": { "name": "Dresden Hauptbahnhof" },
  "tripTo": { "name": "Frankfurt (Main) Hauptbahnhof" }
}
```

### `plan` comparisons

150 cancelled trips were compared. The collector recorded the start side of each leg (`cancelled`, `from.cancelled`, `from.pickupType`, `realTime`, `startTime`, `scheduledStartTime`) and the times of each itinerary. It did not record `to.cancelled`, `to.dropoffType` or the end times of legs.

| | Trips | With `REALTIME` | With `REALTIME_ANNOTATION_ONLY` |
| --- | ---: | --- | --- |
| Cancelled trip | 134 | missing | included: `leg.cancelled: true`, `from.cancelled: true`, `pickupType: NOT_ALLOWED`, `realTime: false` |
| Stop skipped by a running trip | 10 | missing | included: `leg.cancelled: false`, `from.cancelled: true`, `pickupType: NOT_ALLOWED`, `realTime: true` (8) or `false` (2) |
| Not found in either mode | 6 | missing | missing |

- With `REALTIME`, none of the 150 trips was in the results, and no leg of any result was cancelled or had a cancelled stop.
- In every included case, `startTime` of the cancelled leg equalled `scheduledStartTime`, also for the 8 skipped stops with `realTime: true`. This was observed for these `plan` legs only: in `stoptimes`, a skipped stop can carry a propagated delay (see the S8 above).
- `from.cancelled: true` came with `pickupType: NOT_ALLOWED` every time. None of the 1,494 other legs had either.
- The 6 trips missing in both modes were 4 regional trains from Hauptbahnhof, a tram and a bus. Their `REALTIME_ANNOTATION_ONLY` results held other connections around the same time, for example a U5 with a change to the U8 that left at the same minute as a cancelled RB58. The router returns only the best connections by the timetable, so `REALTIME_ANNOTATION_ONLY` keeps a cancelled trip in the result only when that trip would have been among them.
- Itinerary times confirm the earlier finding: of 610 single-ride `REALTIME_ANNOTATION_ONLY` itineraries with `realTime`, 159 had an itinerary `startTime` other than the actual start of the leg, and 158 of those equalled the scheduled start. With `REALTIME` the itinerary start equalled the actual start of the leg in 781 of 783.

Skipped stop in `plan`, trimmed (the S8 above, Hauptwache to the next stop, `REALTIME_ANNOTATION_ONLY`; with `REALTIME` it was missing):

```json
{
  "startTime": "2026-12-01T05:43:00Z", "endTime": "2026-12-01T05:44:00Z",
  "legs": [{
    "displayName": "S8", "mode": "SUBURBAN",
    "scheduledStartTime": "2026-12-01T05:43:00Z", "startTime": "2026-12-01T05:43:00Z",
    "realTime": true, "cancelled": false,
    "from": { "cancelled": true, "pickupType": "NOT_ALLOWED" }
  }]
}
```

### What this means for the status rules

The rules of `crates/transitous-core/src/status.rs` give the right status in every case observed:

- **Cancelled trip:** `leg.cancelled` gives `leg_cancelled`. The ride counts as having realtime data although `realTime` is `false`.
- **Skipped stop:** `leg.cancelled` is `false`, so `leg_cancelled` would miss it, but `from.cancelled`/`pickupType: NOT_ALLOWED` gives `stop_cancelled` (`side: departure`). The same rule on the arrival side (`to.cancelled`, `dropoffType: NOT_ALLOWED`) covers a skipped alighting stop. `stoptimes` shows both types `NOT_ALLOWED` at skipped stops, but the collector did not record the arrival side in `plan`.
- **Trip ending early:** only seen in `stoptimes`, not in a `plan` comparison. `place.cancelled` is `false`, but a leg boarding there would get `stop_cancelled` (`side: departure`) from `pickupType: NOT_ALLOWED`, because the rules check the pickup type and not only the cancelled flag. A leg alighting there is not affected, since `dropoffType` is `NORMAL`.
- **`realTime: true` on a skipped stop:** its recorded start time equals the schedule, so it adds no departure `delayed` reason. Leg end times were not recorded, so the arrival delay and `max_delay_minutes` of such a leg remain unconfirmed. The status is `cancelled` in any case.
- **No false `cancelled` on the departure side:** none of the 1,494 legs without a cancellation (all recorded legs except the 150 with a cancelled trip or boarding stop) had `from.cancelled` or `pickupType: NOT_ALLOWED`. `to.cancelled` and `dropoffType` were not recorded, so the arrival side is unchecked.
- **Missed transfers:** the comparisons were from one stop to the next. Only 27 of the 1,615 recorded itineraries had more than one leg, and leg end times were not recorded, so they cannot confirm or refute the transfer rule.

One limit is not a status rule: even with `REALTIME_ANNOTATION_ONLY`, 6 of 150 cancelled trips (4 %) were not in the result at all, because other connections ranked ahead of them on the timetable. A caller polling a connection must treat one that is missing from the result as unknown, not as fine. See [status.md](status.md#polling-a-fixed-trip).

## `arriveBy`

- `arriveBy=true` with `numItineraries=3` returned 7 itineraries arriving before the deadline, sorted by departure, including ones with transfers.
- `previousPageCursor`/`nextPageCursor` have the form `EARLIER|<unix seconds>` / `LATER|<unix seconds>`.
- `requestParameters` was empty (`{}`). `debugOutput` contains only routing statistics.

## `trip` and `reverse-geocode`

- `trip?tripId=...` returns a single itinerary with one leg, which carries all `intermediateStops`.
- `reverse-geocode?place=<lat>,<lon>&type=STOP` returns the same `Match` objects as `geocode`.
