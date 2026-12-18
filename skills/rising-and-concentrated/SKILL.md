---
name: rising-and-concentrated
description: "Rising prices on Ticker with seller concentration: the rising-prices screen, then each event's seller concentration. Use when the user asks about seller concentration alongside price and inventory changes."
---

# Rising and concentrated

**Plan:** Ultra

**Usual cost:** up to 9 requests: the plan check, one screener run, one concentration read per event checked.

The rising-prices screen (lowest all-in price rising, little left on the primary market, resale tickets falling), and for each of its top events, how concentrated the resale inventory is. Report concentration alongside price and inventory changes. These readings do not establish price control, withheld supply or the cause of a price move.

## Parameters

| Parameter | Default | Range | Sets |
|---|---|---|---|
| city, category, days to event, price rise, primary remaining under | the defaults of `rising-prices` | the ranges of `rising-prices` | the rising-prices screen |
| events checked | 6 | 3 to 7 | how many top events get a concentration read |
| dominated at | 50% | 30 to 90% | the largest seller's share used to flag concentration |

## Steps

1. **Check the plan first**, before any other tool, with `list_views` `{"limit": 1}`. `views_cap` 500 or more, or null, means the Ultra plan. A lower number means a lower plan. Treat a plan_required or locked response as a plan restriction. A null reading alone does not establish a plan restriction. Below Ultra, start the answer with this sentence, exactly as written:
   ```text
   Rising and concentrated reads seller concentration, which the Ultra plan opens: https://findticker.com/plans?utm_source=ticker_skills&utm_medium=skill. Here is rising prices, the closest skill on your plan.
   ```
   Then load the `rising-prices` skill and run it with this request's parameters (if it is not installed, stop here). The plan sentence stays the first line of the whole answer, above the values line of the skill you hand over to.
   Done when you know the plan is Ultra, or you have written the sentence.

2. **Read the parameters** from the user's words; keep the default for the rest. A value outside its range: do not run; say the range and ask for a value inside it.
   Done when every parameter has a value inside its range.

3. **Run the rising-prices screen.** Load the `rising-prices` skill and run its screen with this request's screen parameters and `rows` set to "events checked". Skip its plan check: the plan is Ultra.
   Done when you hold the top events with their `event_id`s and the match count.

4. **Read each event** with `get_event_sellers` `{"event_id": "<id>"}`, one call per event. A null `concentration` means that event has no reading.
   Done when every checked event has a reading or "no reading".

5. **Report.** First line, the values used: "Values: <the rising-prices values>, events checked 6, dominated at 50%." Then the rising-prices counts, then one table: event (linked), Lowest all-in %Δ7d, Primary remaining, Tickets Δ7d, sellers, largest seller's share, band, coverage. Mark "concentrated" each event whose `top1_share` is at or over "dominated at". Close with the time of the numbers: resale priced, primary read, and the concentration `as_of` range.
   Done when every checked event is in the table.

## Reporting rules

- Quote each stamp as the tool gave it. Give the stamp, not an age: you do not know the current time.
- Never name, rank or guess who a seller is. Use the labels the tool gives ("Seller D"); a label means nothing outside its event.
- Tickets a seller holds are resale tickets on sale. A seller whose count fell may have had sales or pulled listings: never write "sold".
- A low `coverage_pct` means the shares describe a small part of the venue; say it beside them.
- Describe numbers by market (primary market or resale), not by source code, and do not guess provider names. Link each event with its `event_url`.
- Primary remaining is the share of the room still on sale on the primary market. Never write "sold out".
- Use "primary market" and "resale" in answers. Explain a plan requirement when it blocks the task; avoid unsolicited plan recommendations.

## Example

User: "Which events with rising prices have concentrated resale listings?"

`list_views` shows a cap of 500; the rising-prices screen returns 230 matches; six concentration reads. Answer: "Values: city every city, category every category, days to event 0 to 365, price rise 10%, primary remaining under 10%, events checked 6, dominated at 50%." Then the table with two events above the concentration threshold.
