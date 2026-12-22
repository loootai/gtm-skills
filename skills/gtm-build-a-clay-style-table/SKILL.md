---
name: gtm-build-a-clay-style-table
description: Fills a table of target companies with domain, headcount, tech stack and CEO email. Your agent needs another tool for a grid UI. Use when the user says things like "build a table of 100 Series A SaaS companies with columns for domain, headcount, tech stack and CEO email, and fill every cell" or "build a clay-style table". Runs through looot, billed per call.
---

# Build a Clay-style table

Fills a table of target companies with domain, headcount, tech stack and CEO email. Your agent needs another tool for a grid UI.

Needs looot connected (MCP server `https://api.looot.ai/mcp`, or the `looot` skill from `npx skills add loootai/looot-skills`). Setup: https://looot.ai/skill.md

## Ask for these inputs

- What to run on: a list of company rows (or one, to try it first).
- The goal, in the user's words. Example: build a table of 100 Series A SaaS companies with columns for domain, headcount, tech stack and CEO email, and fill every cell.
- Where to keep the rows: the user's own Supabase project and the table name.

## Steps and prices

Job ids are run as `job:<id>` with `fallback`, so looot tries the next provider when one misses, inside one cost cap. `inspect` shows the live price; the live price is the only price.

| # | Job id | Step | Calls | Price |
|---|---|---|---|---|
| 1 | `company.search` | List the companies (Find companies matching a filter) | 1 search per company row | read it with `looot inspect` |
| 2 | `company.technographics` | Add the tech stack (List the tech stack and technologies a company's website uses) | 1 lookup per company row | read it with `looot inspect` |
| 3 | `people.email.find` | Find the CEO email (Find a work email from a name and domain) | 1 lookup per company row | read it with `looot inspect` |

## Quote before you run

1. Count the runs: company rows × the calls per company row in the table. Read each job's price with `inspect` or `search_catalog`.
2. Tell the user the total and the `balance`; wait for a yes. More than 100 runs: an explicit yes.
3. Cap each run with `fallback.maxCostUsd`.

## Run it

Inspect `company.search` once: providers differ on the input they take, and `jobInputs` in a `search_catalog` answer lists it. Then run one company row before the rest:

```tool
run {"endpointId": "job:company.search", "input": {"<field from jobInputs>": "<value>"}, "idempotencyKey": "build-a-clay-style-table-<company-row>-1", "fallback": {"maxAttempts": 3, "maxCostUsd": "<cap from the quote>"}}
```

The same key retries the same request without paying twice. Use a new key for a new input.

Then inspect and run each next job the same way, feeding it the answer of the step before. Stop a row at the first step that finds nothing.

Keep the rows in the user's own Supabase: upsert on a natural key, never overwrite the user's edits, and store source, endpoint, cost and fetched_at on every row.

## Output format

A table with one row per company row: the input, one column per step's answer, the source endpoint and the cost of the row. Then the rows with no answer, and the total `actualCost`.

## Cost and stop rules

- Searching and inspecting are free. Running is billed per call at the price `looot inspect` shows.
- Say the price before the first run, and the total after a batch.
- Two failures on the same input: mark it `error`, move on. Never loop a failing call.
- A search that finds nothing is a normal answer, not a failure. Say so and do not retry it on other inputs. Whether it is billed depends on the provider, so read `billed` on the run.

## When not to use this skill

looot returns data and does not do a grid UI. Use another tool for that part.

Page for people: https://looot.ai/recipes/build-a-clay-style-table
