---
name: rising-prices
description: "Rising prices on Ticker: events whose lowest all-in resale price rose this week, with little left on the primary market and resale tickets falling. Use when the user asks which events have rising prices, or where prices and listed inventory are changing."
---

# Rising prices

**Plan:** Max

**Usual cost:** 1 request (one screener run). `list_screen_columns` is free.

Events where the lowest all-in resale price (the cheapest ticket, fees included: what a buyer pays to get in) rose this week, the primary market has little left, and resale supply is shrinking. These are observed price and availability changes; they do not establish why listings left the market or predict the next price move.

## Parameters

Every threshold of this skill is in this table.

| Parameter | Default | Range | Leaf it sets |
|---|---|---|---|
| city | every city | city names; a metro takes all its cities (New York is also Brooklyn, Flushing, Elmont, Newark) | `{"col": "v.city", "op": "in", "val": [<cities>]}` |
| category | every category | a league or genre id (list below), or an act or team name | `{"col": "e.sub_category_id", "op": "in", "val": [<ids>]}`, or `{"col": "p.name", "op": "contains", "val": "<name>"}` |
| days to event | 0 to 365 | 0 to 365 | `{"col": "ea.days_to_event", "op": "between", "val": [<from>, <to>]}` |
| price rise | 10% | 5 to 100% | `{"col": "ea.lowest_aip_price_pct_7d", "op": ">", "val": <price rise>}` |
| primary remaining under | 10% | 1 to 50% | `{"col": "ea.tm_percent_remaining", "op": "<", "val": <primary remaining under>}` |
| rows | 20 | 5 to 50 | `limit` |

League and genre ids: NFL 1, MLB 2, NBA 3, NHL 4, NCAA football 5, NCAA basketball 6, soccer 34, MLS 87, WNBA 83, country 14, hip hop 15, pop 17, rock 18, R&B 20, Latin 52, alternative 74, comedy 11, musical 23, Broadway 64, family 10.

Fixed leaves, always in the screen:

| App column | Leaf |
|---|---|
| Tickets Δ7d, falling | `{"col": "ea.tickets_delta_7d", "op": "<", "val": 0}` |
| Priced as of, within a day | `{"col": "ea.last_price_snapshot_date", "op": ">=", "val": {"days_ago": 1}}` |
| Primary read, within 2 days | `{"col": "ea.tm_asof_at", "op": ">=", "val": {"days_ago": 2}}` |

Sort: Lowest all-in %Δ7d, biggest rise first: `{"col": "ea.lowest_aip_price_pct_7d", "dir": "desc"}`.

## Steps

1. **Check the plan** with `list_screen_columns` `{}`. The answer is long (over 200 columns); you need only the rows for `ea.tm_percent_remaining` and `ea.tm_asof_at`. If either has `locked: true`, or a later screen answers that one of them "is locked on your plan", the account's plan does not read the primary market. Start the answer with this sentence, exactly as written:
   ```text
   Rising prices reads the primary market, which the Max plan opens: https://findticker.com/plans?utm_source=ticker_skills&utm_medium=skill. Here is final-week demand, the closest screen on your plan.
   ```
   Then load the `final-week-demand` skill and run it with this request's city, category, days to event and rows (if it is not installed, stop here). The plan sentence stays the first line of the whole answer, above the values line of the skill you hand over to. Show no primary number: never guess one and never take one from the web.
   Done when you know the plan reads the primary market, or you have handed over to `final-week-demand`.

2. **Read the parameters** from the user's words ("in Boston", "over 15 percent", "next two weeks", "top 10"); keep the default for the rest. Leave out the leaf of a parameter left at "every". A value outside its range: do not run; say the range and ask for a value inside it.
   Done when every parameter has a value inside its range.

3. **Run the screen** with `screen_events`:
   ```json
   {"predicate": {"all": [<every leaf>]},
    "sort": {"col": "ea.lowest_aip_price_pct_7d", "dir": "desc"},
    "columns": ["e.event_name", "e.local_date", "v.city", "ea.lowest_aip_price_current",
                "ea.lowest_aip_price_pct_7d", "ea.median_price_current", "ea.tm_percent_remaining",
                "ea.tickets_current", "ea.tickets_delta_7d", "ea.last_price_snapshot_date",
                "ea.tm_asof_at"],
    "count": true, "diagnostics": true, "limit": <rows>}
   ```
   Use the server's eligible results and coverage diagnostics. Add no eligibility filter of your own.
   Done when the page is back.

4. **Read the counts.** `diagnostics.root.passed` is how many events match (`total` stops at 1,000). In `diagnostics.legs`, the leg on `ea.tm_asof_at` has `passed`: how many events had a fresh primary reading, so how many this screen could look at. Primary data covers only part of the events; say so with that number. If `diagnostics.status` is `unavailable`, call the same screen once more with `"limit": 1`, `"columns": ["e.event_name"]` and `"diagnostics": true`. If it is unavailable again, give `total` ("1,000 or more" when `countCapped` is true) and say the coverage count was not available on this run.
   Done when you hold the match count and the primary coverage count.

5. **Report.** First line, the values used: "Values: city every city, category every category, days to event 0 to 365, price rise 10%, primary remaining under 10%, rows 20." Then one sentence names the screen in the app's words, with the values used: "Lowest all-in %Δ7d up more than 10%, Primary remaining under 10%, Tickets Δ7d falling". Then the counts ("230 events match, of 21,645 with a fresh primary reading"), then a table of the rows: event (linked), date, city, Lowest all-in, Lowest all-in %Δ7d, Median, Primary remaining, Tickets, Tickets Δ7d. Close with the time of the numbers: resale priced on the `last_price_snapshot_date` values, primary read between the earliest and the latest `tm_asof_at` on the page.
   Done when every row is in the table and the answer says when each side was read.

## Reporting rules

- Quote each stamp as the tool gave it. Give the stamp, not an age: you do not know the current time.
- Link each event with the `event_url` on its row; never search again to find it.
- Rising prices means the lowest all-in price rose: the price a buyer pays for the cheapest ticket. The median can move the other way when the mix of listings changes; never call an event rising from the median alone.
- Say the primary market and resale. Describe numbers by market (primary market or resale), not by source code, and do not guess provider names.
- Primary remaining is the share of the room still on sale on the primary market. It can read above 100 when the capacity figure is wrong; flag any such row.
- Never write "sold", "sold out" or "tickets sold": say "Primary remaining 0.4%".
- To get these events as alerts, the `build-view` skill saves this screen as a View.
- Use "primary market" and "resale" in answers. Explain a plan requirement when it blocks the task; avoid unsolicited plan recommendations.

## Example

User: "Which events in Boston have rising prices, up over 15 percent?"

`list_screen_columns` shows the primary columns open. One screen. Answer: "Values: city Boston, Cambridge, Foxborough, category every category, days to event 0 to 365, price rise 15%, primary remaining under 10%, rows 20. Lowest all-in %Δ7d up more than 15%, Primary remaining under 10%, Tickets Δ7d falling: 9 events match, of 21,645 with a fresh primary reading." Then the rows, then "Resale priced 2026-09-29; primary read 2026-09-28 06:10 to 2026-09-29 21:40 UTC."
