# buildbase.app Annual Discount: What Ten Months for Twelve Saves on Each Plan, Whether Annual Billing Pays Off, and What Cancelling Really Costs (Full Plan Table)

BuildBase's annual discount is ten months for twelve. Launch costs $190 a year instead of $228, Grow $490 instead of $588, and Scale $990 instead of $1,188. That is about 16.7% off, or two months free, or $38, $98 and $198 you keep depending on the tier. The discount lives in the published price list, so there is no promo code to find and nothing to type at checkout.

Below is the arithmetic behind those numbers, the full plan table, the cancellation and downgrade rules that matter when you hand over twelve months of cash at once, and the revenue level at which a flat annual fee beats a billing platform that takes a percentage of what you earn.

> **Deciding in a hurry?** Pick by what runs out first. Launch annual at $190 suits a project that mainly needs authentication plus a handful of workflows. Grow annual at $490 buys more workspaces, seats and headroom. Scale annual at $990 is the top self-serve tier, and it's the one to take when monthly active users or storage are the binding constraint. 👉 [See all four plans with current prices](https://buildbase.app/pricing?via=cash20)

## All BuildBase plans, monthly and annual

Five plans sit on the pricing page. Every paid one starts with a 7-day free trial that does not require a credit card; the Free plan has no trial because there is nothing to trial.

| Plan | What changes between tiers | Monthly | Annual | Get it |
| --- | --- | --- | --- | --- |
| Free | $0 with no card and no trial. Stops dead at its allowance and never produces an invoice. | $0 | $0 | [Start on the Free plan](https://buildbase.app/pricing?via=cash20) |
| Launch | Entry paid tier. Lowest allowances, highest overage rate on workflow runs at $0.25 per 1,000. | $19 | $190 | [Take Launch annual at $190](https://buildbase.app/pricing?via=cash20) |
| Grow | Higher ceilings on monthly active users, workspaces, storage and team members. Workflow overage drops to $0.15 per 1,000. | $49 | $490 | [Take Grow annual at $490](https://buildbase.app/pricing?via=cash20) |
| Scale | Top self-serve tier. Workflow overage falls to $0.10 per 1,000. | $99 | $990 | [Take Scale annual at $990](https://buildbase.app/pricing?via=cash20) |
| Enterprise | Custom, priced per deal by conversation. No public figure. | Custom | Custom | [Ask about Enterprise pricing](https://buildbase.app/pricing?via=cash20) |

The exact MAU, workspace, storage and team-member ceilings per tier are laid out in the comparison table on the pricing page. What matters for the annual decision is that the quota numbers scale with price while the overage mechanics stay identical across the three paid plans.

One structural detail that catches people: plan limits apply per organization, and each organization you create in the console is its own app with its own users, data and plan. Two products means two plans, not one plan with two apps inside it. Budget accordingly before you commit to a year.

## The annual discount, plan by plan

Yearly billing is ten months for twelve. Multiply the monthly price by twelve, subtract the annual price, and the saving is what you'd expect from knocking two months off.

| Plan | 12 × monthly | Annual price | You save | Effective monthly |
| --- | --- | --- | --- | --- |
| Launch | $228 | $190 | $38 | $15.83 |
| Grow | $588 | $490 | $98 | $40.83 |
| Scale | $1,188 | $990 | $198 | $82.50 |

Two years on annual billing comes to $380 for Launch, $980 for Grow and $1,980 for Scale. The percentage is flat across tiers at roughly 16.7%, so there is no tier where annual suddenly becomes a much better deal than the others. Grow's annual price of $490 divides to $40.83 a month, which is the number BuildBase itself shows as "$41 per month, billed annually" in its own copy.

Nothing here requires a coupon. The pricing page, the changelog entry that introduced the Free plan, and the Chargebee comparison page all quote the same four monthly prices and the same three annual prices, and none of them mention a promo code, a launch discount or a seasonal sale. If you land on a page promising a BuildBase voucher, it is not coming from the vendor.

## Paying for a year doesn't lock you in, but the downgrade rule bites

You can cancel from the billing dashboard at any time, there is no cancellation fee, and the plan stays active until the end of the current billing period. Upgrades are prorated and take effect immediately.

Downgrades are where annual buyers get caught. BuildBase's own FAQ states that on a downgrade you keep your current features until the billing period ends, and your usage allowances move to the lower plan straight away. Read that twice if you're on Scale annual and thinking about dropping to Launch in month two. You keep Scale's features for the rest of the year, but your monthly active users, workspaces, storage and team members are measured against Launch limits from that moment. Time a downgrade to the end of your billing period and the mismatch never happens.

The other annual-specific rule is monthly allowances reset every month whatever the interval. Paying for twelve months does not hand you twelve months of email quota or twelve months of webhook deliveries in one lump. Each month gets its own bucket, and unused allowance does not roll forward.

👉 [Start a paid plan with the 7-day, no-card trial](https://buildbase.app/pricing?via=cash20)

## What bills over the allowance, and what simply stops

Three things bill past their allowance on paid plans. The rest are hard caps that stop working rather than adding a charge.

| Plan | Workflow runs (per 1,000) | Analytics events (per 100,000) | Storage (per GB-month) |
| --- | --- | --- | --- |
| Launch | $0.25 | $2 | $0.10 |
| Grow | $0.15 | $2 | $0.10 |
| Scale | $0.10 | $2 | $0.10 |

Emails, webhook deliveries, web push and monthly active users are hard allowances. They stop at the limit. The Free plan never bills at all, at any limit, which is why it can be a permanent home for a side project rather than a countdown timer.

Notice the direction of the workflow-run rate: it gets cheaper as you go up, from $0.25 per 1,000 on Launch to $0.10 on Scale. If your app is workflow-heavy, the tier jump can pay for itself in overage alone. Run your last month's run count against the three rates before picking a plan, and do it before you pick a billing interval, because the interval changes the price but not the allowance.

## Flat annual fee vs a percentage of revenue

Billing platforms that charge a share of what you process look cheap on a rate card and behave like a tax on growth. Rates checked against each vendor's public pricing page on 24 September 2026 put the three that publish a number between 0.65% and 0.8%: Stripe Billing at 0.7% of billing volume pay-as-you-go, Metronome at 0.8% on its Startup plan, and Chargebee at 0.80% with no platform fee or $99 a month plus 0.65%. Orb prices on billings without publishing a rate. Paddle charges 5% plus $0.50 per checkout as a merchant of record, which bundles payment processing, tax registration and chargeback liability into that cut.

Those rates move without announcement, so re-check before you rely on them. The crossover math against BuildBase's flat annual prices looks like this:

| Assumed rate | vs Launch ($190/yr) | vs Grow ($490/yr) | vs Scale ($990/yr) |
| --- | --- | --- | --- |
| 0.25% | $76,000 | $196,000 | $396,000 |
| 0.50% | $38,000 | $98,000 | $198,000 |
| 0.75% | $25,300 | $65,300 | $132,000 |
| 1.00% | $19,000 | $49,000 | $99,000 |

Below the crossover, percentage pricing is genuinely cheaper, and that is a real advantage for a pre-revenue project. Above it, the flat fee wins and keeps winning. At 0.7%, $1M in ARR costs about $7,000 a year against $990 for Scale annual. At $10M, a 0.5% fee is $50,000, a gap of $49,010 against the same $990. Since every published rate sits between the 0.50% and 0.75% rows, most SaaS companies cross the line somewhere under $1M ARR.

One thing to keep straight: BuildBase's billing module does not process payments. It runs subscription lifecycle, plan versioning and usage metering on top of a Stripe account you connect yourself, so Stripe's own processing fees are a separate line you pay either way. Paddle's 5% buys tax and chargeback work that a flat-fee platform sitting on your own Stripe account does not take on. If you need a merchant of record, that is a different purchase and the comparison above does not apply to it.

👉 [Compare the flat annual prices against your own numbers](https://buildbase.app/pricing?via=cash20)

## When monthly billing is the better buy

Annual makes sense when three things hold: you expect to still be running the app in twelve months, your usage sits comfortably inside a tier, and you'd rather have $38 to $198 back than the flexibility of stopping.

Stay monthly, or stay on Free, if any of these describes you:

- **You're under the crossover.** A percentage-based billing platform costs less than $190 a year while your ARR is below roughly $19,000 to $76,000, depending on the rate. Paying a year up front to save $38 is the wrong optimisation at that size.
- **Your revenue is lumpy.** Annual is a fixed cost you carry whether or not the product earns anything that quarter.
- **You need tax and chargeback handling bundled.** BuildBase's billing module leaves that with Stripe and with you.
- **You're still deciding between tiers.** Take the 7-day trial, watch which quota actually binds, then commit. Annual is cheaper per month but harder to reverse cleanly given the immediate allowance cut on downgrade.
- **You're running more than one app.** Limits apply per organization, so a second product needs its own plan and its own annual fee.

## Picking a plan in one pass

Match the plan to the constraint that hits first, not to the price you'd like to pay.

- Auth plus a few workflows, one workspace, small team: **Launch annual, $190**. The $38 saving is small in absolute terms, but so is the commitment.
- Several workspaces, more seats, workflow volume that would hit Launch's $0.25 per 1,000 rate: **Grow annual, $490**, where the run rate drops by 40% and the allowance rises.
- Monthly active users or storage are the ceiling, or workflow volume is heavy enough that $0.10 per 1,000 matters: **Scale annual, $990**. It stays flat no matter how much revenue flows through your connected Stripe account.
- Not sure yet: **Free**, or a paid plan on the 7-day trial with no card. Both let you watch real usage before a year's worth of money leaves your account.
- Compliance, procurement or a contract that needs negotiating: **Enterprise**, priced per deal, no public number to plan around.

Two checks before you pay. Confirm your MAU, workspace, storage and team-member numbers against the tier you're buying, since those limits are per organization and won't stretch. And if you ever plan to move down a tier, put that decision at the end of a billing period, because the allowance drops the day you click and the features don't.

👉 [Start on Free or take any paid plan for a 7-day trial](https://buildbase.app/pricing?via=cash20)
