# VAL next-draw report

Updated: 2027-01-02T09:31:18.771969-05:00 · Eastern time

Paper picks for research. These weights are not proven winning probabilities.

## Picks

Only the next scheduled drawing for each game is shown, as of the update time above. The Target column is the drawing these picks are for. After that time, the row is expired until this report refreshes.

Picks use previous completed results from ALL sessions of the same game: today's Day result is included when preparing Night picks. No future draw or other game's results are used. Batches stay fixed for their target; refreshes do not replace losing picks.

**Exactly one prediction and one independent random control per upcoming game draw.** Pick 3/4/5 target complete Any Order (Box) digit sets, not partial-position matches. Box v4 evaluates cumulative and recent evidence; without a proven signal it returns one clearly labeled random paper Box selection, not an asserted edge. All tickets are hypothetical; none are purchased. Older multi-ticket batches are preserved unchanged in the ledger, but only each original first ticket is shown and counted in the one-pick comparison. Missing latest results withhold new picks.

| Game | Target draw (ET) | Session | Batch | One prediction | Latest result used (ET) | Latest winning numbers used |
| --- | --- | --- | --- | --- | --- | --- |
| Pick 3 | 2027-01-02T13:59:00-05:00 | Day | #476 | **Paper:** `0 5 6` | 2027-01-01T23:00:00-05:00 | `4 9 7` (Night) |
| Pick 4 | 2027-01-02T13:59:00-05:00 | Day | #477 | **Paper:** `3 7 8 9` | 2027-01-01T23:00:00-05:00 | `0 9 2 9` (Night) |
| Pick 5 | 2027-01-02T13:59:00-05:00 | Day | #478 | **Paper:** `0 2 4 5 9` | 2027-01-01T23:00:00-05:00 | `8 3 2 3 5` (Night) |
| Cash 5 | 2027-01-02T23:00:00-05:00 | Main | #479 | **Primary:** `15 21 23 26 33` | 2027-01-01T23:00:00-05:00 | `8 18 28 30 36` (Main) |
| Powerball | 2027-01-02T22:59:00-05:00 | Main | #462 | **Primary:** `17 20 46 57 68 + 11` | 2026-12-30T22:59:00-05:00 | `8 11 22 30 58 + 10` (Main) |
| Mega Millions | 2027-01-05T23:00:00-05:00 | Main | #480 | **Primary:** `3 32 38 48 50 + 20` | 2027-01-01T23:00:00-05:00 | `15 17 21 41 69 + 4` (Main) |
| Millionaire for Life | 2027-01-02T23:15:00-05:00 | Main | #481 | **Primary:** `16 22 34 38 45 + 1` | 2027-01-01T23:15:00-05:00 | `22 23 41 45 53 + 4` (Main) |
| Bank a Million | 2027-01-02T23:00:00-05:00 | Main | #464 | **Primary:** `3 6 12 17 36 40` | 2026-12-30T23:00:00-05:00 | `8 24 26 28 31 34` (Main) |

## Complete Any Order (Box) results — PRIMARY METRIC

A Box match requires ALL selected digits, including repeated digits, regardless of their order. A one-way all-identical pattern is Straight-only. Every settled batch is rescored using only its FIRST originally saved ticket and the FIRST original random control. Old three-ticket ledgers stay immutable, but their alternatives do not count toward this one-pick score. Historical picks were not necessarily purchased as Box tickets.

Payout and net are **hypothetical** $1 Any Order paper-wagers using published no-FIREBALL prize tables, one ticket per side per settled batch. No tickets were bought. Historical first-choice tickets may have different digit multiplicities.

| Digit game | Settled batches | Model Box wins | Control Box wins | Model Straight | Control Straight | Model paper net | Control paper net |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pick 3 | 99 | 0 | 1 | 0 | 0 | $-99 | $-19 |
| Pick 4 | 99 | 2 | 0 | 1 | 0 | $301 | $-99 |
| Pick 5 | 99 | 0 | 0 | 0 | 0 | $-99 | $-99 |

## Fallback watch — one original ticket per drawing

Only settled Pick 3/4/5 batches explicitly tagged as a no-signal fallback are included. Each row uses the first saved ticket and its original first random control; alternatives are never counted. Grouping by formula version avoids combining distinct experiments. Fair-expected wins come from the exact digit-multiplicity odds of those tickets, not estimated predictive probabilities. **These results do not demonstrate an edge**, especially when examining a version after its early wins.

| Game | Fallback formula | Settled picks | Box wins | Random-control wins | Fair expected Box wins |
| --- | --- | ---: | ---: | ---: | ---: |
| Pick 3 | `digit_box_v3` | 1 | 0 | 0 | 0.0060 |
| Pick 3 | `digit_box_v4` | 79 | 0 | 1 | 0.4740 |
| Pick 3 | `digit_conditional_v2` | 4 | 0 | 0 | 0.0240 |
| Pick 4 | `digit_box_v3` | 1 | 0 | 0 | 0.0024 |
| Pick 4 | `digit_box_v4` | 79 | 2 | 0 | 0.1896 |
| Pick 4 | `digit_conditional_v2` | 4 | 0 | 0 | 0.0060 |
| Pick 5 | `digit_box_v3` | 1 | 0 | 0 | 0.0012 |
| Pick 5 | `digit_box_v4` | 79 | 0 | 0 | 0.0948 |
| Pick 5 | `digit_conditional_v2` | 4 | 0 | 0 | 0.0042 |

## Other game results

| Game | Settled batches | Model tickets | Model exact hits | Random tickets | Random exact hits |
| --- | ---: | ---: | ---: | ---: | ---: |
| Cash 5 | 52 | 52 | 0 | 52 | 0 |
| Powerball | 22 | 22 | 0 | 22 | 0 |
| Mega Millions | 16 | 16 | 0 | 16 | 0 |
| Millionaire for Life | 52 | 52 | 0 | 52 | 0 |
| Bank a Million | 15 | 15 | 0 | 15 | 0 |
| Cash Pop | 18 | 18 | 3 | 18 | 3 |

Pending batches: 9. This report retains the original saved picks and controls; no retrospective replacement.

## Historical checks

100 rolling test draws per game, with only earlier data used for training. These are historical tests, separate from the prospective ledger. Frequency p-values test dispersion only; they are not win probabilities. Multiple comparisons can produce chance findings.

| Game (all sessions) | Ensemble full Box wins | Random full Box wins | Ensemble exact wins | Random exact wins | Frequency p-value |
| --- | ---: | ---: | ---: | ---: | ---: |
| Pick 3 | 1 | 1 | 0 | 0 | 0.4995 |
| Pick 4 | 1 | 1 | 0 | 0 | 0.8302 |
| Pick 5 | 0 | 0 | 0 | 0 | 0.7353 |
| Cash 5 | — | — | 0 | 0 | 0.8392 |
| Powerball | — | — | 0 | 0 | 0.7483 |
| Mega Millions | — | — | 0 | 0 | 0.1449 |
| Millionaire for Life | — | — | 0 | 0 | 0.6454 |
| Bank a Million | — | — | 0 | 0 | 0.4456 |

Full five-method statistics and simulation details: [analysis.json](analysis.json).

## Coverage and update status

Nine recurring games update from Virginia Lottery official downloads. Same-day Pick 3/4/5 results are supplemented from the official latest-result cards. Box scoring uses published no-FIREBALL $1 Any Order prize tables for paper-only payout and net estimates; no actual wagering occurs. Fireball, 50/50, and Combo are excluded. Other games have no payout/ROI calculation. Keno needs a CSV import, and seasonal raffle ticket numbers are assigned.

[Official Virginia game rules and results](https://www.valottery.com/alldrawgames)

### Update / analysis failures

- Cash Pop: Waiting for latest completed Coffee Break result (2027-01-02T09:00:00-05:00); new picks withheld
