---
name: gtm-outreach-agent
description: Finds leads, gets their emails and writes an opener from a recent post. Your agent needs another tool for sending email. Use when the user says things like "find 50 heads of growth at B2B SaaS companies, get each work email, and write a two-line opener for each from their recent post", "build an outreach agent" or "outreach agent, find to opener". Runs through looot, billed per call.
---

# Outreach agent, find to opener

Finds leads, gets their emails and writes an opener from a recent post. Your agent needs another tool for sending email.

Needs looot connected (MCP server `https://api.looot.ai/mcp`, or the `looot` skill from `npx skills add loootai/looot-skills`). Setup: https://looot.ai/skill.md

## Ask for these inputs

- What to run on: a list of leads (or one, to try it first).
- The goal, in the user's words. Example: find 50 heads of growth at B2B SaaS companies, get each work email, and write a two-line opener for each from their recent post.

## Steps and prices

Job ids are run as `job:<id>` with `fallback`, so looot tries the next provider when one misses, inside one cost cap. `inspect` shows the live price; the live price is the only price.

| # | Job id | Step | Calls | Price |
|---|---|---|---|---|
| 1 | `people.search` | Find the people (Find people matching a filter) | 1 search per lead | read it with `looot inspect` |
| 2 | `people.email.find` | Find the work email (Find a work email from a name and domain) | 1 lookup per lead | read it with `looot inspect` |
| 3 | `web.search` | Read a recent post (Search the web and get ranked results) | 1 search per lead | read it with `looot inspect` |

## Quote before you run

1. Count the runs: leads × the calls per lead in the table. Read each job's price with `inspect` or `search_catalog`.
2. Tell the user the total and the `balance`; wait for a yes. More than 100 runs: an explicit yes.
3. Cap each run with `fallback.maxCostUsd`.

## Run it

Inspect `people.search` once: providers differ on the input they take, and `jobInputs` in a `search_catalog` answer lists it. Then run one lead before the rest:

```tool
run {"endpointId": "job:people.search", "input": {"<field from jobInputs>": "<value>"}, "idempotencyKey": "outreach-agent-<lead>-1", "fallback": {"maxAttempts": 3, "maxCostUsd": "<cap from the quote>"}}
```

The same key retries the same request without paying twice. Use a new key for a new input.

Then inspect and run each next job the same way, feeding it the answer of the step before. Stop a row at the first step that finds nothing.

## Output format

A table with one row per lead: the input, one column per step's answer, the source endpoint and the cost of the row. Then the rows with no answer, and the total `actualCost`.

## Cost and stop rules

- Searching and inspecting are free. Running is billed per call at the price `looot inspect` shows.
- Say the price before the first run, and the total after a batch.
- Two failures on the same input: mark it `error`, move on. Never loop a failing call.
- A search that finds nothing is a normal answer, not a failure. Say so and do not retry it on other inputs. Whether it is billed depends on the provider, so read `billed` on the run.

## When not to use this skill

looot returns data and does not do sending email. Use another tool for that part.

Page for people: https://looot.ai/recipes/outreach-agent
