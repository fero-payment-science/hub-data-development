# FSC conversion: proposed fix

`fsc_conversion_fix_final.ipynb` holds the proposed fix for how the Fero Hub counts FSC conversion.

- **Platform engineering (PET)** builds and runs the new tables.
- **The Hub team (HUB)** points the FSC performance endpoint at them.

The notebook doesn't connect to ClickHouse or write to it. Its last cell prints the full deployment script for review.

## The problem

The Hub works out FSC conversion by matching each checkout to the order it led to. The current pipeline
(`fsc_pipeline_b_v2`) processes each checkout once, about 25 hours after it started, and only looks for an order in a
short, fixed window after the checkout **started**. In practice, it only links orders placed within about 1–2 hours of
the start.

Many shoppers start a checkout, leave, and come back later to finish. On the four shops checked:

- 99% of FSC orders are placed within an hour of the shopper's **last** checkout activity.
- Only 87–92% are placed within an hour of the checkout **starting**.
- 2–6% are placed more than a day after the checkout started.

Late orders fall outside the window. They are either dropped, so the checkout reads as not converted, or come back as
an extra "cart" checkout or express order. As a result, both halves of the conversion rate are wrong: there are too few
conversions everywhere and, at some shops, too many checkouts.

| Last 30 days | Checkouts: Hub today → fixed | Conversions: Hub today → fixed |
|---|---|---|
| Shop A | 56,270 → 56,506 | 34,837 → 39,368 (+13%) |
| Shop B | 8,701 → 8,342 (−4%) | 5,238 → 5,217 |
| Shop C | 566 → 578 | 228 → 267 (+17%) |
| Shop D | 2,162 → 2,180 | 1,420 → 1,619 (+14%) |

The error differs per merchant, so it can't be corrected by hand. Merchant comparisons and A/B test readouts are off by
different amounts.

## The fix

1. **Start from the orders, not the checkouts.** Every order is counted once, on the day it was placed.
2. **Link each order to the checkout session that placed it.** The look-back runs up to 30 days from the session's
   **last** checkout activity, not a fixed window from its start. A late order adds a conversion to the day it arrives;
   it never adds an extra checkout.
3. **Count an order if its last status before the day locks** is in `fsc_successful_order_statuses`. Failed, expired
   or cancelled orders at that point aren't counted.
4. **Lock each day at 01:30 UTC the next day** and never rewrite it, so later status changes don't move past days.
5. **Count each checkout session once**, on the day of its first successful FSC order. Conversion = converted checkout
   sessions ÷ checkout sessions.
6. **Exclude** test traffic and bots, as today, and Linux devices (new).

Three other rule changes also raise the figures: Linux devices are excluded (0.1–1.0 points), an order no longer needs
both an email and a zip to count, and each session converts once. The projections below include all of them and
haven't been split.

### Projected effect

| Shop | Hub today, 30 days (excl. express) | Fixed, 30 days | Change, 30 days | Change, 60 days |
|---|---|---|---|---|
| Shop A | 61.9% | 69.7% | +7.8 points | +4.6 points |
| Shop B | 60.2% | 62.5% | +2.3 points | +1.4 points |
| Shop C | 40.3% | 46.2% | +5.9 points | +3.6 points |
| Shop D | 65.7% | 74.3% | +8.6 points | +5.8 points |

Daily figures become reliable too. At Shop A (September–November), each day was compared with a reference that credits
every order back to its own checkout's day. The fixed figures were within 0.4 points a day on average; the Hub today is
about 2 points off.

## What changes in the pipeline

| Today (v2) | Fixed (v3) |
|---|---|
| `fsc_pipeline_b_v2` → `fsc_checkout_fact_final_b_v2` / `_recent_b_v2` | `fsc_order_fact_v3` (one row per order) and `fsc_checkout_fact_v3` (one row per checkout session), each built by a `*_build` view |
| `fsc_daily_rollup_final_v2` / `_recent_v2` | `fsc_daily_rollup_final_v3` / `_recent_v3`, same columns as v2 |
| `fsc_hourly_rollup_final_v2` / `_recent_v2` | `fsc_hourly_rollup_final_v3` / `_recent_v3`, same columns as v2 |
| analytics-service `fsc_performance.sql`, `fsc_performance_hourly.sql` | Read the v3 tables: table names, `FINAL`, and a guard so the recent and final days don't overlap |
| analytics-service `utils.py`, `schemas.py` | No change |

`n_order` now counts checkout sessions that converted, so `orderCount` and AOV (`revenue / orderCount`) are per
converting session. Customer insights and revenue are not part of this change; revenue has its own fix in
[`../fsc_revenue_proposed_fix`](../fsc_revenue_proposed_fix).

## What's in the notebook

| Section | Contents |
|---|---|
| Summary | The problem, its effect, the fix, and implementation instructions for PET and HUB |
| 1 | `ORDER_FACT_SQL`: `fsc_order_fact_v3`, one row per order (this is where the fix is) |
| 2 | `CHECKOUT_FACT_SQL`: `fsc_checkout_fact_v3`, one row per checkout session |
| 3 | `ROLLUP_DAILY_SQL`: `fsc_daily_rollup_final_v3` |
| 4 | `ROLLUP_HOURLY_SQL`: `fsc_hourly_rollup_final_v3` |
| 5 | Replacement Hub service queries |
| 6 | Deployment script: tables, build views, scheduled jobs and backfill (printed, not run) |

## Rollout, in short

Create everything in a non-production database first, time the build views, backfill in weekly chunks, then turn on the
jobs. Run v3 alongside v2 for 2–4 weeks before the Hub switches, and tell customer success first, because the figures
go up and the backfill changes history. The notebook's summary has the full steps.

## Running the notebook

No `.env` settings or database connection are needed: run all cells, and the last one prints the deployment script.

The revenue notebook reads `ORDER_FACT_SQL` from this notebook by name. If you rename that variable or move this file,
update `CONVERSION_NB` in `../fsc_revenue_proposed_fix/fsc_revenue_final_proposed_fix.ipynb`.
