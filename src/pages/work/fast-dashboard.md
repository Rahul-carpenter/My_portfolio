---
layout: ../../layouts/CaseStudy.astro
title: Making a slow dashboard fast
summary: A brand-monitoring page took about 38 seconds to load for a large client. I rewrote the query behind it so it loads in 2.4 seconds, with the same results.
metric: 38 s → 2.4 s
metricLabel: on 1.6 million rows
stack: [Python, Flask, PostgreSQL, ClickHouse]
order: 1
---

## The problem

Analysts open a list of a company's brand keywords to see how many suspicious domains each keyword has found. For a large company with **1.6 million results**, that page took **about 38 seconds** to load.

The cause was one query that grouped and counted every result row, every time the page opened, only to show one line per keyword.

## What I did

- **Walked the index instead of the table.** The keywords come from an existing index on *(company, keyword, updated time)*, so the database never reads the result rows themselves.
- **Reused a count that already existed.** Each keyword's total is the same number the keyword's own page computes, so both pages now share it, cached for two minutes.
- **Fetched only what the page shows.** The latest result per keyword is one `LIMIT 1` lookup, not a full sort.
- **Checked before shipping.** I ran the old and new queries side by side on production data (read-only) and compared them: same keywords, same counts, same times.

<div class="flow"><span class="bad">GROUP BY over 1.6M rows</span>→<span>index walk per keyword</span>→<span>shared cached count</span>→<span>LIMIT 1 latest</span>→<span class="ok">2.4 s</span></div>

## The same idea, elsewhere

- Pages that loaded **every** scan or result now load one page at a time, newest first.
- A scan page that re-fetched every result every 1.5 seconds now polls a small status endpoint and reloads results only when a batch finishes.
- Dashboard search over the **billion-row** domain table in ClickHouse now uses a projection sorted by last-seen time, so recent-domain searches skip most of the data.

## What I learned

Measure first, then fix the query that the page actually waits on. And prove the fast version returns the same answers as the slow one before anyone relies on it.
