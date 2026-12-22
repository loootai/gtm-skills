---
name: gtm-product-hunt-launch-tracker
description: Lists the top Product Hunt launches in a category each day by votes, with maker, tagline and link. Use when the user says things like "track Product Hunt launches in developer tools and list the top ten by votes with maker, tagline and link", "track product hunt launches" or "product hunt launch tracker". Runs through looot, billed per call.
---

# Product Hunt launch tracker

Lists the top Product Hunt launches in a category each day by votes, with maker, tagline and link.

Needs looot connected (MCP server `https://api.looot.ai/mcp`, or the `looot` skill from `npx skills add loootai/looot-skills`). Setup: https://looot.ai/skill.md

## Ask for these inputs

- What to run on: a list of days (or one, to try it first).
- The goal, in the user's words. Example: track Product Hunt launches in developer tools and list the top ten by votes with maker, tagline and link.
- Where to keep the rows: the user's own Supabase project and the table name.

## Steps and prices

Job ids are run as `job:<id>` with `fallback`, so looot tries the next provider when one misses, inside one cost cap. `inspect` shows the live price; the live price is the only price.

| # | Job id | Step | Calls | Price |
|---|---|---|---|---|
| 1 | `web.search` | Fetch the day's launches (Search the web and get ranked results) | 1 page per day | read it with `looot inspect` |
| 2 | `web.scrape.markdown` | Read each top launch (Scrape a web page into markdown) | 10 pages per day | read it with `looot inspect` |

## Quote before you run

1. Count the runs: days × the calls per day in the table. Read each job's price with `inspect` or `search_catalog`.
2. Tell the user the total and the `balance`; wait for a yes. More than 100 runs: an explicit yes.
3. Cap each run with `fallback.maxCostUsd`.

## Run it

Inspect `web.search` once: providers differ on the input they take, and `jobInputs` in a `search_catalog` answer lists it. Then run one day before the rest:

```tool
run {"endpointId": "job:web.search", "input": {"<field from jobInputs>": "<value>"}, "idempotencyKey": "product-hunt-launch-tracker-<day>-1", "fallback": {"maxAttempts": 3, "maxCostUsd": "<cap from the quote>"}}
```

The same key retries the same request without paying twice. Use a new key for a new input.

Then inspect and run each next job the same way, feeding it the answer of the step before. Stop a row at the first step that finds nothing.

This is a watch. looot has no scheduled runs yet, so run it by hand each time and report only what changed since the last run.

Keep the rows in the user's own Supabase: upsert on a natural key, never overwrite the user's edits, and store source, endpoint, cost and fetched_at on every row.

## Output format

A table with one row per day: the input, one column per step's answer, the source endpoint and the cost of the row. Then the rows with no answer, and the total `actualCost`.

## Cost and stop rules

- Searching and inspecting are free. Running is billed per call at the price `looot inspect` shows.
- Say the price before the first run, and the total after a batch.
- Two failures on the same input: mark it `error`, move on. Never loop a failing call.
- A search that finds nothing is a normal answer, not a failure. Say so and do not retry it on other inputs. Whether it is billed depends on the provider, so read `billed` on the run.

Page for people: https://looot.ai/recipes/product-hunt-launch-tracker
