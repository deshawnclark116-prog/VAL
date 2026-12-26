# VAL next-draw report

Updated: 2026-12-26T08:09:39.954732-05:00 · Eastern time

Paper picks for research. These weights are not proven winning probabilities.

## Picks

Only the next scheduled drawing for each game is shown, as of the update time above. The Target column is the drawing these picks are for. After that time, the row is expired until this report refreshes.

Picks use previous completed results from ALL sessions of the same game: today's Day result is included when preparing Night picks. No future draw or other game's results are used. Batches stay fixed for their target; refreshes do not replace losing picks.

**Exactly one prediction and one independent random control per upcoming game draw.** Pick 3/4/5 target complete Any Order (Box) digit sets, not partial-position matches. Box v4 evaluates cumulative and recent evidence; without a proven signal it returns one clearly labeled random paper Box selection, not an asserted edge. All tickets are hypothetical; none are purchased. Older multi-ticket batches are preserved unchanged in the ledger, but only each original first ticket is shown and counted in the one-pick comparison. Missing latest results withhold new picks.

| Game | Target draw (ET) | Session | Batch | One prediction | Latest result used (ET) | Latest winning numbers used |
| --- | --- | --- | --- | --- | --- | --- |
| Pick 3 | 2026-12-26T13:59:00-05:00 | Day | #413 | **Paper:** `2 3 5` | 2026-12-25T23:00:00-05:00 | `7 6 5` (Night) |
| Pick 4 | 2026-12-26T13:59:00-05:00 | Day | #414 | **Paper:** `0 2 6 9` | 2026-12-25T23:00:00-05:00 | `3 7 0 5` (Night) |
| Pick 5 | 2026-12-26T13:59:00-05:00 | Day | #415 | **Paper:** `0 2 3 5 6` | 2026-12-25T23:00:00-05:00 | `8 1 6 1 1` (Night) |
| Cash 5 | 2026-12-26T23:00:00-05:00 | Main | #416 | **Primary:** `5 24 27 31 33` | 2026-12-25T23:00:00-05:00 | `6 14 16 26 31` (Main) |
| Powerball | 2026-12-26T22:59:00-05:00 | Main | #399 | **Primary:** `4 21 50 60 65 + 6` | 2026-12-23T22:59:00-05:00 | `31 41 46 55 64 + 19` (Main) |
| Mega Millions | 2026-12-29T23:00:00-05:00 | Main | #417 | **Primary:** `10 16 31 59 68 + 5` | 2026-12-25T23:00:00-05:00 | `3 18 30 42 65 + 6` (Main) |
| Millionaire for Life | 2026-12-26T23:15:00-05:00 | Main | #418 | **Primary:** `23 33 37 47 57 + 4` | 2026-12-25T23:15:00-05:00 | `1 15 17 35 45 + 3` (Main) |
| Bank a Million | 2026-12-26T23:00:00-05:00 | Main | #401 | **Primary:** `2 7 13 16 22 33` | 2026-12-23T23:00:00-05:00 | `15 19 20 22 25 28` (Main) |

## Complete Any Order (Box) results — PRIMARY METRIC

A Box match requires ALL selected digits, including repeated digits, regardless of their order. A one-way all-identical pattern is Straight-only. Every settled batch is rescored using only its FIRST originally saved ticket and the FIRST original random control. Old three-ticket ledgers stay immutable, but their alternatives do not count toward this one-pick score. Historical picks were not necessarily purchased as Box tickets.

Payout and net are **hypothetical** $1 Any Order paper-wagers using published no-FIREBALL prize tables, one ticket per side per settled batch. No tickets were bought. Historical first-choice tickets may have different digit multiplicities.

| Digit game | Settled batches | Model Box wins | Control Box wins | Model Straight | Control Straight | Model paper net | Control paper net |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pick 3 | 85 | 0 | 1 | 0 | 0 | $-85 | $-5 |
| Pick 4 | 85 | 2 | 0 | 1 | 0 | $315 | $-85 |
| Pick 5 | 85 | 0 | 0 | 0 | 0 | $-85 | $-85 |

## Fallback watch — one original ticket per drawing

Only settled Pick 3/4/5 batches explicitly tagged as a no-signal fallback are included. Each row uses the first saved ticket and its original first random control; alternatives are never counted. Grouping by formula version avoids combining distinct experiments. Fair-expected wins come from the exact digit-multiplicity odds of those tickets, not estimated predictive probabilities. **These results do not demonstrate an edge**, especially when examining a version after its early wins.

| Game | Fallback formula | Settled picks | Box wins | Random-control wins | Fair expected Box wins |
| --- | --- | ---: | ---: | ---: | ---: |
| Pick 3 | `digit_box_v3` | 1 | 0 | 0 | 0.0060 |
| Pick 3 | `digit_box_v4` | 65 | 0 | 1 | 0.3900 |
| Pick 3 | `digit_conditional_v2` | 4 | 0 | 0 | 0.0240 |
| Pick 4 | `digit_box_v3` | 1 | 0 | 0 | 0.0024 |
| Pick 4 | `digit_box_v4` | 65 | 2 | 0 | 0.1560 |
| Pick 4 | `digit_conditional_v2` | 4 | 0 | 0 | 0.0060 |
| Pick 5 | `digit_box_v3` | 1 | 0 | 0 | 0.0012 |
| Pick 5 | `digit_box_v4` | 65 | 0 | 0 | 0.0780 |
| Pick 5 | `digit_conditional_v2` | 4 | 0 | 0 | 0.0042 |

## Other game results

| Game | Settled batches | Model tickets | Model exact hits | Random tickets | Random exact hits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Cash 5 | 45 | 45 | 0 | 45 | 0 |
| Powerball | 19 | 19 | 0 | 19 | 0 |
| Mega Millions | 14 | 14 | 0 | 14 | 0 |
| Millionaire for Life | 45 | 45 | 0 | 45 | 0 |
| Bank a Million | 13 | 13 | 0 | 13 | 0 |
| Cash Pop | 18 | 18 | 3 | 18 | 3 |

Pending batches: 9. This report retains the original saved picks and controls; no retrospective replacement.

## Historical checks

100 rolling test draws per game, with only earlier data used for training. These are historical tests, separate from the prospective ledger. Frequency p-values test dispersion only; they are not win probabilities. Multiple comparisons can produce chance findings.

| Game (all sessions) | Ensemble full Box wins | Random full Box wins | Ensemble exact wins | Random exact wins | Frequency p-value |
| --- | ---: | ---: | ---: | ---: | ---: |
| Pick 3 | 1 | 2 | 0 | 0 | 0.2677 |
| Pick 4 | 0 | 0 | 0 | 0 | 0.8651 |
| Pick 5 | 0 | 0 | 0 | 0 | 0.8681 |
| Cash 5 | — | — | 0 | 0 | 0.8122 |
| Powerball | — | — | 0 | 0 | 0.7033 |
| Mega Millions | — | — | 0 | 0 | 0.1269 |
| Millionaire for Life | — | — | 0 | 0 | 0.7283 |
| Bank a Million | — | — | 0 | 0 | 0.5315 |

Full five-method statistics and simulation details: [analysis.json](analysis.json).

## Coverage and update status

Nine recurring games update from Virginia Lottery official downloads. Same-day Pick 3/4/5 results are supplemented from the official latest-result cards. Box scoring uses published no-FIREBALL $1 Any Order prize tables for paper-only payout and net estimates; no actual wagering occurs. Fireball, 50/50, and Combo are excluded. Other games have no payout/ROI calculation. Keno needs a CSV import, and seasonal raffle ticket numbers are assigned.

[Official Virginia game rules and results](https://www.valottery.com/alldrawgames)

### Update / analysis failures

- Cash Pop: Waiting for latest completed After Hours result (2026-12-25T23:59:00-05:00); new picks withheld
