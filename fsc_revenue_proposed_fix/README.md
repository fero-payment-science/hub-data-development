# FSC revenue: proposed fix

`fsc_revenue_final_proposed_fix.ipynb` holds the proposed fix for how the Fero Hub reports FSC revenue by day.

- **The data team** owns the logic.
- **Platform engineering (PET)** builds `fsc_revenue_fact` and `fsc_revenue_daily`.
- **The Hub team (HUB)** points the revenue endpoints at them.

Every query in the notebook is a read-only `SELECT`.

## The problem

The Hub counts every order with a successful status at the value the shop reported, whether or not the money was
taken. So the FSC performance page over-reports revenue at almost every shop: the median is +10% across 115 shops over
60 days. The level-one "Revenue per period" chart is erratic in both directions.

## The fix

Revenue becomes the money FSC orders actually brought in, on the day each order was placed.

1. **Orders:** FSC and FSC express orders, matched to their checkout, dated and locked at 01:30 UTC the next day,
   exactly as in the conversion fix. The order SQL is read from
   [`../fsc_conversion_proposed_fix`](../fsc_conversion_proposed_fix), never copied.
2. **Paid with Adyen or Mollie:** revenue is the captured amount, in the shop's currency, minus refunds.
   - Each refund is deducted once, never above the capture, from the day the order was placed.
   - If the PSP saw the payment but took nothing, there's no revenue.
   - Authorised but not captured yet: shown as `awaiting_capture`, not counted as revenue.
   - Chargebacks: shown, not deducted.
3. **No Adyen or Mollie record (other gateways):** the order counts at its reported value as `revenue_unverified`,
   `pending` included, unless the plugin's `payment_transactions` reports the payment as `failed`. A negative value
   (discounts above the order value) counts as 0.00.
4. **Cancelled later (no PSP record only):** deducted on the day it was cancelled. No day ever goes below 0.00; what a
   day can't absorb is shown as `cancellations_not_deducted`.
5. **Refund columns:** `revenue` is after refunds. `revenue_before_refunds`, `refunds` and `refunded_at` (time of the
   latest refund, Adyen only) are given alongside. How to display them is product's call.

Each order gets a `revenue_state`: `confirmed` (captured), `awaiting capture`, `unverified` (no PSP record),
`unpaid (plugin)` (the plugin reports failed) or `unpaid` (the PSP took nothing).

## What changes

| Where | Change |
|---|---|
| New table `fsc_revenue_fact` | One row per FSC order: its revenue state, captured, refunded and charged-back amounts, and revenue |
| New table `fsc_revenue_daily` | Revenue per day, keyed like the FSC performance rollup (`shop`, `day`, `os_family`, `is_express_checkout`); every row ≥ 0.00 |
| analytics-service `queries/revenue.py` | The two revenue-by-period queries read `fsc_revenue_daily`, with the same parameters. `revenue` keeps its meaning, so `views.py` is unchanged; `revenue_before_refunds` and `refunds` are added |
| FSC performance page | Takes `revenue` from `fsc_revenue_daily` and its order count from the conversion rollup |

On manual-capture shops, a revenue day should be treated as final after `capture_grace_days` (7), not at 01:30: until
then, captures are still arriving. This is visible in the last run, where Shop B's most recent day is far below its
value at lock.

## Results on the validation shops

The notebook was last run with data up to 2026-12-11, on Shops A, B, C and E. Over 60 days, today's Hub reports more
than the fix:

| | Shop A | Shop B | Shop C | Shop E |
|---|---|---|---|---|
| FSC performance v2 vs fix (60 days) | +3.3% | +18.5% | +13.3% | +18.5% |
| Conversion v3 at its reported value vs fix (60 days) | +2.2% | +9.9% | +10.0% | +3.8% |
| Level-one vs fix (last 13 days) | −60.5% | +79.7% | +3.3% | +49.5% |

Level-one covers all of the shop's orders, not only FSC orders, so its gap goes both ways.

The notebook ends with 16 consistency checks per shop. In the last run, all passed except one at Shop E: "days sum to
the orders, less cancellations". **This is still open.** Shop E is the only shop with a Mollie refund and no refund
time, which may be the cause.

## Known limits, outside this fix

- `unified_payments_view` returns an arbitrary row per Mollie payment, so a Mollie refund can differ between two runs,
  and some are stale.
- Mollie payments are assigned to shops by profile, so shops sharing a Mollie profile (Shop F under Shop G) lose their
  payments.
- SEK and DKK order values at Shop F are stored ×100.

## What's in the notebook

| Section | Contents |
|---|---|
| Setup | Connection, settings, validation shops and the analysis window (pinned to 2026-12-12 06:00 UTC so reruns compare) |
| 1 | `fsc_order_fact_v3`, loaded from the conversion notebook |
| 2 | `PAYMENT_FACT_SQL`: what Adyen or Mollie captured, refunded and charged back per order |
| 3 | `REVENUE_FACT_SQL`: `fsc_revenue_fact` |
| 4 | `REVENUE_DAILY_SQL`: `fsc_revenue_daily` |
| 5 | Replacement level-one queries for `queries/revenue.py` |
| 6–8 | Build on the validation shops, compare with today's Hub, and the last 14 days per shop |
| 9 | Consistency checks |

## Running the notebook

The notebook reads its settings from the repo root's `.env`; see [`../.env.sample`](../.env.sample):

- `CLICKHOUSE_HOST`, `CLICKHOUSE_PORT`, `CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD`, `CLICKHOUSE_DATABASE`
- `ANALYTICS_SERVICE_DIR`: a local analytics-service checkout, used to run today's Hub queries for the comparison
- `VALIDATION_SHOPS`: comma-separated shop names, in the order the text calls Shop A, B, C, E

It also needs `../fsc_conversion_proposed_fix/fsc_conversion_fix_final.ipynb`, from which it reads the order SQL.

Outputs are cleared before committing: they contain per-merchant revenue.
