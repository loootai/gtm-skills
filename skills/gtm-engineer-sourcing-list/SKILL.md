---
name: gtm-engineer-sourcing-list
description: Finds engineers by skill and city and lists current employer, title and public profile link as a sourcing list. Use when the user says things like "find 100 backend engineers in Berlin who use Rust, with current employer, title and public profile link, as a sourcing list", "build an engineer sourcing list" or "engineer sourcing list". Runs through looot, billed per call.
---

# Engineer sourcing list

Finds engineers by skill and city and lists current employer, title and public profile link as a sourcing list.

Needs looot connected (MCP server `https://api.looot.ai/mcp`, or the `looot` skill from `npx skills add loootai/looot-skills`). Setup: https://looot.ai/skill.md

## Ask for these inputs

- What to run on: a list of candidates (or one, to try it first).
- The goal, in the user's words. Example: find 100 backend engineers in Berlin who use Rust, with current employer, title and public profile link, as a sourcing list.
- Where to keep the rows: the user's own Supabase project and the table name.

## Steps and prices

Job ids are run as `job:<id>` with `fallback`, so looot tries the next provider when one misses, inside one cost cap. `inspect` shows the live price; the live price is the only price.

| # | Job id | Step | Calls | Price |
|---|---|---|---|---|
| 1 | `people.search` | Search for engineers (Find people matching a filter) | 1 lookup per candidate | read it with `looot inspect` |

## Quote before you run

1. Count the runs: candidates × the calls per candidate in the table. Read each job's price with `inspect` or `search_catalog`.
2. Tell the user the total and the `balance`; wait for a yes. More than 100 runs: an explicit yes.
3. Cap each run with `fallback.maxCostUsd`.

## Run it

Inspect `people.search` once: providers differ on the input they take, and `jobInputs` in a `search_catalog` answer lists it. Then run one candidate before the rest:

```tool
run {"endpointId": "job:people.search", "input": {"<field from jobInputs>": "<value>"}, "idempotencyKey": "engineer-sourcing-list-<candidate>-1", "fallback": {"maxAttempts": 3, "maxCostUsd": "<cap from the quote>"}}
```

The same key retries the same request without paying twice. Use a new key for a new input.

Keep the rows in the user's own Supabase: upsert on a natural key, never overwrite the user's edits, and store source, endpoint, cost and fetched_at on every row.

## Output format

A table with one row per candidate: the input, one column per step's answer, the source endpoint and the cost of the row. Then the rows with no answer, and the total `actualCost`.

## Cost and stop rules

- Searching and inspecting are free. Running is billed per call at the price `looot inspect` shows.
- Say the price before the first run, and the total after a batch.
- Two failures on the same input: mark it `error`, move on. Never loop a failing call.
- A search that finds nothing is a normal answer, not a failure. Say so and do not retry it on other inputs. Whether it is billed depends on the provider, so read `billed` on the run.

Page for people: https://looot.ai/recipes/engineer-sourcing-list
