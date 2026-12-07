# Social Fetch discount: is there a working code, which plan is actually cheapest, and what happened to the double credits? (full plan and pack price table)

There is no Social Fetch promo code, and there never was one to type in. The double-credits promotion that ran through Black Friday and Cyber Monday closed on 1 December 2026 at 08:00 UTC, and the official page says it won't be extended. Prices did not go up afterwards; the plans and packs cost the same as they did during the sale, you just don't get the bonus credits any more.

So the discount question becomes a pricing question. Three things still lower what you pay: 100 free credits on signup with no card, annual billing at roughly 10% below monthly, and choosing between a one-off credit pack and a monthly plan based on whether your usage ends or continues. Below are the full current prices, the arithmetic behind each option, and the rules that decide whether a plan is worth it at all.

> **Quick pick**
> - Continuous production or agent calls: **Growth monthly, $79 for 50,000 credits** ($1.58 per 1,000).
> - One-off project, a few thousand lookups: **Project pack, $29 for 5,000 credits**, never expires.
> - Heavy pipeline or a team: **Scale annual, $2,430 for 1,800,000 credits a year**, the lowest listed rate at $1.35 per 1,000.
>
> 👉 [Start with 100 free credits and check current plans](https://socialfetch.dev/r/cash20)

## Every Social Fetch plan and credit pack, at current prices

Social Fetch sells public social data as JSON through one API and a hosted MCP server for AI agents, covering 87 platforms including TikTok, Instagram, YouTube, X, Reddit and LinkedIn. You get profiles, posts, comments, search results and transcripts in one schema, with one key. Most endpoints cost 1 credit per request, and the exact cost is shown on the endpoint's docs page and returned in `meta.creditsCharged` before you commit.

| Option | Credits included | Price and billing | Per 1,000 credits | Get it |
| --- | --- | --- | --- | --- |
| Starter pack | 1,000 | $14 one-time | $14.00 | [Buy the Starter pack](https://socialfetch.dev/r/cash20) |
| Project pack | 5,000 | $29 one-time | $5.80 | [Buy the Project pack](https://socialfetch.dev/r/cash20) |
| Growth pack | 25,000 | $59 one-time | $2.36 | [Buy the Growth pack](https://socialfetch.dev/r/cash20) |
| Scale pack | 230,000 | $379 one-time | $1.64 | [Buy the Scale pack](https://socialfetch.dev/r/cash20) |
| Starter plan | 18,000 / month | $29 monthly, $310 annual | $1.61 monthly, $1.44 annual | [Open Starter](https://socialfetch.dev/r/cash20) |
| Growth plan | 50,000 / month | $79 monthly, $850 annual | $1.58 monthly, $1.42 annual | [Open Growth](https://socialfetch.dev/r/cash20) |
| Scale plan | 150,000 / month | $225 monthly, $2,430 annual | $1.50 monthly, $1.35 annual | [Open Scale](https://socialfetch.dev/r/cash20) |
| Free credits | 100 on signup, 250 more if you save a card (nothing is charged) | $0 | n/a | [Create an account](https://socialfetch.dev/r/cash20) |
| Enterprise | 1M+ credits, invoicing, custom terms | Quoted | n/a | [Ask about Enterprise terms](https://socialfetch.dev/r/cash20) |

Two facts about the packs matter more than the per-unit rate. They are one-time purchases, and pack credits never expire. A $29 Project pack bought now is still spendable next year, which makes it the only way to lock in today's price without a subscription.

Plans work the other way. Included credits reset each billing period, and the plan renews at the same price you signed up at. Seats come with the plan: 1 on Starter, 5 on Growth, 25 on Scale, with extra seats at $5 per seat per month on Growth and Scale.

## What the Black Friday double-credits deal actually was

The official promotion started on 19 November 2026 at 00:00 UTC and ended on 1 December 2026 at 08:00 UTC, timed to the end of Cyber Monday in US Pacific time. It applied automatically at checkout, with no code, and the dollar prices stayed exactly as listed above. What doubled was the included credits.

On a monthly plan you got double credits in month one only: Starter 36,000, Growth 100,000, Scale 300,000. On an annual plan you got double credits for the first three months: an extra 54,000 on Starter, 150,000 on Growth and 450,000 on Scale across those months. The Growth pack delivered 25,000 credits plus 25,000 free for $59, which the official page valued at $118 for the same 50,000 credits. The Scale pack went from 230,000 to 280,000 credits for $379.

The exclusions were narrow and worth remembering if a similar promotion returns. Existing plans, the Starter pack, refill packs and auto top-up were all outside the deal. It could not be combined with any other offer, and on the Growth pack the sale bonus replaced the usual first-purchase bonus rather than stacking with it. Each workspace got one plan with double credits, plus one Growth pack and one Scale pack. A refund would have ended the plan and every credit attached to it, including the bonus.

As of today the official page displays the closed state, and third-party deal trackers have marked the offer expired from 2 December 2026. Any article still describing the double credits as live is working from a stale page. The prices in those articles are still correct; the bonus is not.

## The real cost of annual versus monthly

Annual billing is a flat discount, and the size is easy to state. Starter costs $310 a year against $348 for twelve monthly payments, a saving of $38, or about 10.9%, which works out to $25.83 a month. Growth is $850 against $948, saving $98 (10.3%, $70.83 a month). Scale is $2,430 against $2,700, saving $270 (10%, $202.50 a month).

The per-1,000-credit rate is where the plan tiers separate. Monthly billing runs $1.61 on Starter, $1.58 on Growth and $1.50 on Scale. Annual billing drops those to $1.44, $1.42 and $1.35. The gap between Starter and Growth is small in percentage terms, so the reason to move up a tier is the 50,000-credit ceiling, not the unit price. Scale at $1.35 per 1,000 is the cheapest listed rate anywhere on the page, and it is only reachable by paying $2,430 up front.

👉 [Compare the annual plans and their included credits](https://socialfetch.dev/r/cash20)

Annual billing also changes how unused credits behave. Monthly plans do not roll over: whatever you don't spend in a billing period is gone. Annual plans carry unused credits into the next month, capped at one month's allowance. If your workload swings between 20,000 and 70,000 requests depending on the week, that carry-over is worth more than the 10% price difference.

## Pack or plan at the same $29

The two cheapest entry points cost the same and buy completely different things. $29 gets you a Project pack with 5,000 credits that never expire. $29 also gets you one month of the Starter plan at 18,000 credits, which vanish at the end of the month if unused.

Run the numbers for your own case. If you are validating an idea and expect to make a few thousand lookups over the next quarter, the pack is the better buy: 5,000 credits at $5.80 per 1,000, no renewal to cancel, nothing to remember. If you expect steady traffic every week, Starter's 18,000 credits at $1.61 per 1,000 is three and a half times the credits for the same money, and the plan auto-renews so you don't hit a 402 mid-pipeline.

The same logic scales up. The Growth pack at $59 gives 25,000 credits at $2.36 per 1,000. The Growth plan at $79 gives 50,000 credits a month at $1.58 per 1,000. Anyone running continuous jobs should be on the plan. Anyone buying capacity for a one-time backfill should buy the pack and keep the leftovers.

## Five rules that change the maths

**Failed lookups are not always free.** This is the one most people get wrong. A query that returns `lookupStatus` of `not_found`, `private` or `restricted` still costs credits, because it comes back as a 200 response rather than an error. If you are querying handles that may not exist or accounts that may be private, budget for those calls. Only `GET /v1/whoami` and `GET /v1/balance` are free.

**An empty balance returns an error, not a soft stop.** Metered routes respond with `402 insufficient_credits`. Auto-refill buys a prepaid refill pack when the balance runs low, so a long-running job doesn't die halfway through.

**Extra seats cost money.** Seats are included up to 1 on Starter, 5 on Growth and 25 on Scale. Beyond that it is $5 per seat per month, which matters if you are pricing this for a team of eight on Growth.

**There is no contractual SLA.** Uptime is published on the reliability page rather than guaranteed in a contract. Teams that need a signed SLA should be talking to Enterprise, not buying a self-serve plan and hoping.

**Renewal pricing is fixed.** The company's own FAQ states that the renewal price is the same as the price you signed up at. A money-back guarantee applies on the usual terms, and a refund ends the plan along with its credits.

👉 [Check the current Growth plan and what 50,000 credits cover](https://socialfetch.dev/r/cash20)

## Who should not buy a plan

If you want to pull a few dozen profiles to see what the data looks like, the 100 free credits on signup cover about 100 ordinary requests, more than enough to inspect the JSON shape. Add the $14 Starter pack for 1,000 credits and you have a full evaluation budget for the price of lunch, with no subscription and no expiry date.

If you are running at a million credits a month or more, stacking packs is the wrong move. That volume belongs in an Enterprise conversation about invoicing and custom terms, where the per-unit rate is negotiated rather than listed.

The middle is where the listed plans make sense. A team making between roughly 20,000 and 150,000 requests a month will find the published tiers cheaper than assembling the same volume from packs.

## FAQ

**Is there a Social Fetch coupon code?**
No. The Black Friday promotion applied automatically at checkout and explicitly required no code, and no code has ever been published. Anyone offering you a Social Fetch promo code is either describing the expired sale or making one up.

**Will my price go up at renewal?**
No. The stated renewal price is the same as your signup price, on both monthly and annual billing.

**Monthly or annual?**
Monthly if you are testing whether the data quality fits your use case and want to stop at any time. Annual if you already know you will be calling the API for a year, or if your volume fluctuates enough that the one-month credit carry-over matters.

**Do credit packs expire?**
No. Pay-as-you-go pack credits never expire, which is why the Project and Growth packs are reasonable purchases even when you have no immediate plan to use them all.

**Am I charged for requests that find nothing?**
Yes, for `not_found`, `private` and `restricted` results. Those are billed as normal lookups.

**Can I use the API from an AI agent?**
Yes. Alongside the REST API there is a hosted MCP server, so an agent can call the same 87-platform schema directly.

## How to decide in under a minute

Match your expected monthly volume to a tier and ignore the rest. Under about 15,000 requests a month, or anything one-off, buy a pack: Project at $29 if the job is small, Growth at $59 if it isn't. Between 15,000 and 60,000 requests a month, Growth monthly at $79 is the tier that fits, and annual saves $98 if you are staying. Above 100,000 requests a month with a team attached, Scale annual at $1.35 per 1,000 credits is the cheapest listed option, and above a million credits you should be asking for a quote instead.

Before you check out, confirm two things on the page itself: whether any new promotion has replaced the expired one, and whether you are buying a recurring monthly allowance or a one-time block of credits that never expires. Those two answers decide which of the rows above you should be clicking.

👉 [See the current Social Fetch prices and start with the free credits](https://socialfetch.dev/r/cash20)
