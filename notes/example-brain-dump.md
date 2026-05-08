# Pricing rules for the new tier

Quick brain dump from the meeting last week — figure out what to do with
this. Mixes a few things on purpose; treat boundary decisions as the
first task.

## What's blocking us

Pro tier launch was supposed to be Q1 but legal flagged the discount
ladder. We can't offer >40% off list price to enterprise unless the deal
goes through manual review. The cap was hardcoded to 50% in the pricing
module — that's why the audit caught it.

EU customers also have to see VAT-inclusive prices on the public-facing
calculator. Today we strip VAT in the API response; legacy clients
depend on this. We need a feature flag here, not a flip.

## Tables / where the numbers live

- `prod.billing.price_list` — current list prices, one row per (sku, region)
- `prod.billing.discounts` — applied discounts per deal; updated by sales,
  not engineering. Has a "manual_override" boolean nobody documented but
  it skips the cap check.
- The Stripe sync job reads both and reconciles on Sundays at 03:00 UTC.

## Gotchas

- The 50% cap mentioned above is on line 42 of the discounts module.
  Don't forget to update the test fixture too.
- "manual_override" + the 40% legal cap interact badly. If override is
  true the legal cap is bypassed silently. We should log this.
- The Sunday job has no retry — if it fails, finance notices Monday
  morning when the dashboard is empty. There's a Slack alert but it
  doesn't escalate.

## Random stuff that came up

- Question from Tom: should we expose discount_percent in the public API?
  Tabling for now.
- Latency on the price calculator went up 30% last month. Suspecting the
  new currency conversion call. Needs investigation — separate topic.
