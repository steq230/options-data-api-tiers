# Best Options Data API: What Do You Actually Need — Quotes, Greeks, or a Feed? (Plans, Real Costs, and License Limits Compared)

The best options data API depends on the question you need answered. If you need to know whether a spread would have filled at the mid, you need recorded bid/ask quotes. If you need implied volatility behavior before earnings, cleaned analytics will do. If you need to build a product that shows options data to other people, you need a redistribution license, and that changes the price by an order of magnitude. MarketData.app sits in the middle of that list: a free tier of 100 credits a day with 24-hour delayed options, a Starter plan at $12/month on annual billing that includes implied volatility and full Greeks on current chains, and a credit model that is the most misunderstood part of its pricing.

This article sorts the market by data type first, then by price, then by license. Along the way it covers the per-contract billing math almost nobody explains before you sign up, which tiers at other vendors actually contain quotes, and the one check to run before you pay for any historical Greeks.

> **Quick take:** most individual researchers comparing APIs for backtests and scripts should start on MarketData.app's Starter annual plan ($12/month, current-chain Greeks and IV included). If you only need to prove a concept, run the free tier first: 100 credits/day, 24-hour delayed. If you intend to display the data in an app or dashboard for anyone else, you need the Commercial plan, and its price steps up over 18 months.

👉 [See MarketData.app's plans and current pricing](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## MarketData.app plans at a glance

MarketData.app sells one product family across five tiers plus a commercial license. The two high-volume plans are monthly-only; annual billing is not offered on them.

| Plan | Who it suits | Core limits and data | Price and billing | Get it |
| --- | --- | --- | --- | --- |
| **Free** | Testing endpoints, one-off pulls, spreadsheet experiments | 100 credits/day, options delayed 24 hours | $0 | [Start on the free tier](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Starter** | Solo researchers running scripts and backtests | Current-chain IV and full Greeks, 5 years of history, 15-minute delayed options | $12/mo billed annually ($30 month-to-month) | [Check the Starter plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Trader** | Active traders who want real-time options | Real-time options and stock data, unlimited history, 100,000 daily credits, 100,000 Sheets formulas | $30/mo billed annually ($75 month-to-month) | [Compare the Trader plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Quant** | API power users pulling bulk chains | 10,000 API credits per minute, unlimited Sheets formulas, real-time data | $125/mo, monthly billing only | [See the Quant plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Prime** | Heavy bulk consumers | 100,000 API credits per minute, otherwise as Quant | $250/mo, monthly billing only | [See the Prime plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| **Commercial** | Apps, dashboards, anything shown to end users | Redistribution and display rights | $333/mo for 6 months, then $666/mo for 6 months, then $999/mo; 14-day free trial | [Check Commercial licensing](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Every plan, including Free, includes the Google Sheets add-on. The free tier allows 100 formulas a day; Trader raises that to 100,000; Quant and Prime are unlimited.

Two things in that table are worth pausing on. The first is the jump from Starter to Trader: $12 to $30 a month on annual billing buys you real-time options instead of 15-minute delayed, unlimited history instead of five years, and 1,000 times the daily credit allowance. If you are deciding between those two, the question is not whether real-time is nice; it is whether your workflow breaks with a 15-minute lag. For end-of-day backtests, it does not. For anything that reacts to today's chain, it does.

The second is the license line. Free, Starter, Trader, Quant and Prime are all internal use. That means you can compute on the data and trade on it, but you cannot show it to someone else, embed it in a product, or redistribute it. Commercial is the only tier that changes that, and its pricing is deliberately back-loaded: $333/month for the first six months, $666/month for the next six, $999/month after that. The 14-day free trial applies here, and it is the only way to test the display rights without committing to a quarterly-billed contract.

## The billing rule that decides your real monthly cost

MarketData.app charges credits per request, and how many credits a request costs depends on what you ask for.

A **current** options chain costs one credit per contract. A large index chain can consume hundreds of credits in a single call. On the free tier's 100 credits a day, that means one SPX chain and you are done. This is the part that catches people: a $12 Starter plan is generous for single-contract quotes and thin for full-chain pulls.

A **dated historical** chain is billed differently: one credit per 1,000 contracts. In a trial run on December 10, 2026, a 30,366-contract SPX chain for a past date cost 31 credits. The same chain priced as current data would have cost 30,366.

That is a 1,000x difference between two requests that return the same rows. If your backtest pulls full historical chains, budget in thousands of contracts per credit, not contracts per credit. If your script polls the current chain on a timer, the opposite applies, and the free tier will run out fast.

There is one lever that changes the current-chain math: the `columns` parameter. Strip bid, ask, mid and last from the response and a 10-contract current chain drops from 10 credits to 1. You lose the quote fields, so this only works when you want strikes, expirations, Greeks and IV without pricing. For a screener that ranks contracts by delta and IV, that is most of what you need.

A single-credit full-chain snapshot also exists, but it runs in cached mode and is available on paid plans only. A trial account requesting it was refused, so do not plan a free-tier workflow around it.

## Do the Greeks actually come back on historical dates?

This is the question to test before you pay, and the honest answer from published trial records is: sometimes it depends on the date.

On November 24, 2026, a trial request for a dated chain returned empty values for Greeks and IV. On December 10, 2026, the same kind of request came back populated. Both observations come from the same published comparison, and there is no vendor statement explaining the difference. It may have been a fix, a data gap on that date, or a difference in how the request was formed.

What that means practically: before you commit to an annual plan for a historical Greeks workflow, pull your actual target date and confirm the fields are populated. If your research needs 2020 through 2024, test a date in each year, not just the most recent one. A populated response for last month says nothing about a chain from four years ago.

Current-chain Greeks are a different story. Full Greeks on current snapshots are included from Starter up, and that is the use case the plan is priced around.

## Pick the tier by the question you are asking

The vendors in this market sell four different products, and comparing their entry prices directly is misleading.

- **Recorded bid/ask quotes you build a pipeline around.** ThetaData is the reference here. Its Options Value plan at $40/month has one-minute data from 2020; recorded quotes and real-time streaming start on Options Standard at $80/month. The catch is delivery: data is served through a local Terminal application you have to run.
- **Cleaned, pre-computed analytics.** ORATS sells this. The Delayed Data API at $199/month includes end-of-day history back to 2007, 15-minute delayed data, proprietary indicators and a smoothed volatility surface. It does not sell raw tick-by-tick quote history; that is not the product.
- **A flat-rate multi-asset API.** Massive (formerly Polygon.io) is the obvious entry point at $29/month, but quotes are reserved for the top options tier: Options Advanced at $199/month. Starter and Developer are 15-minute delayed and do not include recorded quotes.
- **Institutional feeds priced per dataset.** Databento's OPRA plans start at Standard, $199/month with one year of L1 history, up to Unlimited at $4,000/month with 13+ years.

So where does MarketData.app fit? It is the cheapest route to a working REST API with current Greeks and IV on a full chain, plus the Google Sheets add-on, at $12/month annual. It is not the right choice if your core need is recorded NBBO history for fill simulation, or if you need streaming push. MarketData.app's "real-time" means a live quote returned synchronously in a REST response; there is no documented WebSocket or server-sent-events endpoint, and its official SDKs are HTTP clients.

A rough decision rule by workload:

| Your workload | Cheapest tier that actually works |
| --- | --- |
| End-of-day backtest on chains and Greeks | MarketData.app Starter, $12/mo annual |
| Backtest that must model fills at the bid/ask | ThetaData Options Standard, $80/mo, or Massive Advanced, $199/mo |
| Simple screener ranking contracts by IV and delta | MarketData.app Starter with the `columns` parameter |
| Live trading bot reacting to today's chain | MarketData.app Trader, $30/mo annual, or ThetaData Standard at $80/mo for raw streaming quotes |
| Volatility surface and cleaned indicators | ORATS Delayed Data API, $199/mo |
| Flow, dark pool, dealer exposure (GEX) | Unusual Whales API Basic, $150/mo; its $99 Starter tier does not include GEX |
| Displaying data in your own product | MarketData.app Commercial, or a Databento Plus/Unlimited license |

## How the main competitors compare

All figures below are entry prices for the options product, not the cheapest plan a vendor sells overall.

| Vendor | Entry paid options plan | What you are buying | History on that plan | License |
| --- | --- | --- | --- | --- |
| Massive (formerly Polygon.io) | Options Starter, $29/mo ($24 annual) | Multi-asset REST and WebSocket API with aggregates, Greeks, snapshots; 15-minute delayed | 2 years; quotes only on Advanced at $199/mo | Individual use |
| ThetaData | Options Value, $40/mo ($32 annual) | Raw recorded market data via a local Terminal app | 6 years of one-minute data; quotes and streaming from Standard, $80/mo | Personal use, no redistribution |
| ORATS | Delayed Data API, $199/mo | End-of-day and intraday data with proprietary indicators and smoothed vol surface | End-of-day back to 2007; one-minute from August 2020 | Not sold as raw quote history |
| Databento | Standard (OPRA), $199/mo | Institutional OPRA feeds, billed per dataset | 1 year of L1 top-of-book | Personal on Standard; commercial on Plus and above |
| Unusual Whales | API Options Starter, $99/mo ($1,020/yr) | Flow, chains, Greeks, exposure endpoints; 25,000 requests/month | 1 year; no GEX on this tier | Personal use, no redistribution |

A few notes that matter more than the headline prices.

Massive's paid plans do not meter per request; they limit requests per minute and concurrent connections, and annual billing saves 20%. The free Basic tier allows 5 calls per minute, roughly 300 an hour, which caps a script at about 7,200 calls a day if it runs continuously.

ThetaData's free tier exists but requires running the local Terminal, and it only covers end-of-day options from June 1, 2023, with a one-day delay. Its published history depth was corrected on November 6, 2026 to 6, 10 and 14 years across the three paid tiers, with prices unchanged.

Databento's billing depends on how you pull data. Streaming historical or live data is billed per outbound byte, so every re-pull costs again. A batch download is billed once for the request, and you can re-download it as many times as you want within 30 days. For backtest data, request batches and keep each request tightly scoped.

Unusual Whales' $99 Starter is the cheapest way into its flow data, but GEX is excluded there. The Basic tier at $150/month removes the daily request cap, and Advanced at $375/month adds WebSocket streaming and SPX market-maker exposure. Its API plans are data only and do not include the website or app.

One more datapoint for anyone shopping on price alone: EODHD's options add-on is listed at $39.99/month in the most recent comparison, while an older page states $29.99/month as a beta price. The newer figure is the one to budget for.

## Can you build a product on it?

This is where the cheap tiers stop being cheap, and where most comparisons go quiet.

MarketData.app's internal-use license covers Free through Prime. If you want to show options data to users of your app, publish it in a newsletter, or embed it in a dashboard someone else pays for, you need Commercial. That runs $333/month for the first six months, $666/month for months seven through twelve, and $999/month afterward, billed quarterly, with a 14-day free trial. Budget the third number, not the first.

The commercial paths at the other vendors differ in shape:

- **Databento** includes commercial use and redistribution on Plus ($1,500/month) and Unlimited ($4,000/month) as annual agreements, with exchange licensing fees added separately. Standard permits personal use on two devices.
- **Massive** labels all options plans individual use; commercial display requires a separate arrangement.
- **ThetaData** marks its personal plans as personal use only, with no redistribution or business use.
- **Unusual Whales** states redistribution is not allowed on its API plans.

If your project is a personal research tool, none of this applies and the internal-use tiers are fine. The moment someone else sees the data, the license becomes the largest line item in your budget, larger than the data itself.

## Three checks before you enter a card number

**Test the exact date you need.** Historical Greeks came back empty on one trial date in November 2026 and populated in December 2026. Pull your target symbol and date, confirm the fields are populated, and check whether the response includes what you expect for IV and each Greek.

**Run your real query against the credit math.** Take your heaviest request, estimate contracts, and see whether it fits your tier's daily or per-minute allowance. A backtest that pulls 200 full chains a day is a different plan than one that polls 20 single contracts. The `columns` parameter can cut a current-chain request by an order of magnitude when you do not need quotes.

**Decide the license before the plan.** If the data stays in your own notebook, internal use is enough. If it goes into anything another person sees, price Commercial from the start and use the 14-day trial to confirm the data quality before the quarterly billing kicks in.

For most readers comparing options data APIs for personal research, the sequence is simple: free tier to confirm the endpoints return what you need, Starter annual at $12/month once the data checks out, Trader at $30/month annual only if the 15-minute delay blocks your workflow. If your backtest lives and dies on fill prices, go to a vendor that sells recorded quotes on a plan you can afford, and come back to MarketData.app for the Greeks and IV layer.

👉 [Start with MarketData.app's free tier, then upgrade to Starter annual](https://www.marketdata.app/marketdata/aff/go/frvpsa)
