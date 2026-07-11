---
name: directory-niche-finder
description: Research and validate high-potential niches for building directory websites, using live Ahrefs data to verify search volume, SERP directory rankings, and incumbent directory traffic. Use this skill whenever the user wants to discover, brainstorm, research, or evaluate directory-website niches or listings-site opportunities — including phrases like "directory niche", "directory idea", "niche directory", "a directory I could build", "find me a bounty", "layered niche research", or any request to find or vet a niche to build a directory around. Also use it to validate a single directory niche idea against search-volume and competition criteria, or to ladder a broad category down into specific directory sub-niches.
---

# Directory Niche Finder

Find niches worth building a directory website around, and prove each one out with real numbers before recommending it. The strategy is to **model and improve on directories that already work** — so every recommendation must point to an existing, trafficked directory in that space ("the bounty").

A year-old version of this workflow relied on guessed search volumes. Do not guess. This skill is wired to the user's **Ahrefs** account: pull real volume, inspect real SERPs, and confirm real incumbent traffic. A niche that isn't backed by live data is not a finding — it's a hypothesis to go verify.

Default output: **3–5 fully-validated niches per run**, written to a sortable `.xlsx` (override if the user asks for more/fewer or a different format).

---

## The five criteria

A niche qualifies when it clears all five. Treat the volume bands as the user's sweet spot, not hard cutoffs — flag near-misses rather than silently dropping them.

1. **Search volume is in the buildable band.**
   - Broad / national anchor keyword: **~10,000–40,000** monthly searches. Big enough to be worth the build, small enough that a focused directory can actually rank. Above ~40k usually means national brands and heavy competition; below ~10k often isn't worth the effort.
   - Local / city variations (`[keyword] [city]`): **~500–1,500** monthly searches per city. This proves the demand repeats across cities — which is what makes a multi-city directory (programmatic SEO) viable.

2. **A directory already ranks page one for local queries.** Search `[keyword] [city]` (e.g. "med spas Austin") and confirm **at least one directory-style result** appears in the top 10. This is the signal that Google *favors* directory content for the query — the most important green light.

3. **The niche was reached by layered thinking.** Every niche should sit a few layers down from a broad category (see below). Record the path you took to get there.

4. **There's a real "bounty."** A directory already exists in the space **with verified organic traffic and traction** — not just any ranking page, but a site with a real audience you can study and out-execute.

5. **It's actually winnable.** Beyond the raw criteria, sanity-check that a better directory could realistically take share (see "What makes a niche winnable").

Reference winning example the user has done: **Scratch and Dent Appliances** (appliances → discount appliances → scratch-and-dent appliances).

---

## Layered thinking (the engine)

Good directory niches live a few layers below a broad head term, where competition thins out but city-level demand still repeats. Ladder downward:

```
Shopping → second-hand goods → thrifting → "Salvation Army locations"
Appliances → discount appliances → scratch-and-dent appliances
Home services → outdoor → "mobile dog grooming" / "gutter cleaning"
Health → aesthetic → "med spas" → "lip filler near me"
```

Each step down trades search volume for rankability and intent specificity. The target zone is the layer where:
- volume has dropped into the buildable band (criterion 1),
- the query is concrete enough that a *directory* answers it better than a single business or a blog post,
- and there are many small, fragmented providers to list (no single dominant brand).

When the user gives no seed, ladder down from broad verticals such as: home & trade services, second-hand / resale, local health & wellness, pets, automotive, food & specialty retail, hobbies & collectibles, events & venues, B2B supply, and senior/childcare services. Use Ahrefs keyword tools (matching terms, related terms, search suggestions) to surface the lower layers rather than brainstorming from memory alone — the tools reveal real sub-niches and their volumes simultaneously.

---

## Workflow

Load the Ahrefs tools first: they are deferred, so call `tool_search` (e.g. `tool_search(query="ahrefs keywords explorer search volume")`, then `"ahrefs serp overview"`, then `"ahrefs site explorer traffic domain rating")`) to load each before use, and read each tool's real parameter schema rather than guessing argument names or country-code/date formats. Full tool-by-tool guidance, SERP directory-spotting heuristics, and credit-saving tactics are in the **Ahrefs Tools Reference** appendix at the bottom of this file — read that section before running the Ahrefs steps.

Work the funnel in this order so cheap filters run before expensive ones (Ahrefs calls cost credits — don't SERP-check a keyword that already failed the volume gate).

### Step 0 — Scope and budget
- Establish the seed: a vertical the user named, a niche to validate, or "anything" (ladder from the seed-vertical bank above).
- Optionally check `subscription-info-limits-and-usage` so you can pace credit use, especially on broad open-ended runs.
- Pick the market (default US / `country=us` unless the user says otherwise) and a small set of **3–5 representative cities** of varying size (e.g. one large, one mid, one small metro). Sampling a few cities is enough to prove the local pattern — do not check dozens.

### Step 1 — Ladder to candidate niches
Use `keywords-explorer-matching-terms`, `keywords-explorer-related-terms`, and `keywords-explorer-search-suggestions` on the seed to surface lower layers and their volumes in one pass. Aim for ~10–20 candidate anchor keywords that look like they could anchor a directory.

### Step 2 — Volume gate (broad + local)
- Run `keywords-explorer-overview` on the candidate anchors; keep those whose national volume lands ~10k–40k. Capture volume and difficulty (KD).
- For survivors, build `[anchor] [city]` strings for your sample cities and pull their volumes (overview works on the literal city query — bake the city into the keyword string rather than relying on geo-targeting). Keep niches where city volumes cluster ~500–1,500.

### Step 3 — Directory-ranking proof (SERP)
For each surviving niche, run `serp-overview` on 2–3 `[anchor] [city]` queries. Inspect the top 10 for **at least one directory-style result**. See the **Ahrefs Tools Reference** appendix below for how to tell a directory apart from a single business, a retailer, a blog, or a forum. Record which directory ranked and at what position. No directory in the top 10 across your sample → drop the niche (Google isn't rewarding directory content here).

### Step 4 — Find and validate the bounty
Take the directory domain(s) you spotted and run `site-explorer-domain-rating` + `site-explorer-metrics` to confirm real organic traffic and a non-trivial DR. Optionally `site-explorer-top-pages` to confirm the traffic comes from listing/category pages (a true directory model) and to see what's driving it. A directory with negligible traffic is not a bounty — note it but don't count the criterion as met.

### Step 5 — Score, select, and write up
Keep the **3–5** strongest niches that clear all five criteria. For each, assemble the row data below and write the spreadsheet.

---

## What makes a niche winnable (judgment layer)

Two niches can have identical volumes and very different odds. Favor niches where:
- **Supply is fragmented** — many small/local providers, no single dominant brand owning the term.
- **The incumbent directory is beatable** — thin content, dated UX, poor coverage, or weak data. The whole strategy is to model and *improve*, so a mediocre leader is a feature, not a bug.
- **Intent is commercial** — the searcher wants to find/choose a provider, not read an article.
- **It tiles across cities** — strong, repeating local volume means one template ranks in hundreds of cities.
- **It's monetizable** — lead-gen value, ad inventory, or paid listings (CPC from Ahrefs is a useful proxy).

Call these out per niche so the user can judge fit, not just see numbers.

### 2026 context note
SERPs now include AI Overviews on many informational queries, which can suppress click-through. Local, provider-finding directory queries (`[service] [city]`, "near me") are comparatively insulated — they're still dominated by the local pack and directory listings. When a niche's queries are informational rather than provider-finding, flag the AI-Overview risk in the notes.

---

## Deliverable (.xlsx)

Build the spreadsheet using the **xlsx skill** (consult `/mnt/skills/public/xlsx/SKILL.md` for how to create it cleanly — formatting, headers, frozen header row, sensible column widths). One row per niche, sortable/filterable, with these columns:

| Column | Contents |
|---|---|
| Niche | The directory concept (e.g. "Scratch & Dent Appliances directory") |
| Anchor keyword | The broad/national term |
| Broad volume | National monthly searches |
| KD | Keyword difficulty (context for competition) |
| CPC | Commercial-intent / monetization proxy |
| City examples (vol) | 3 sampled `[keyword] [city]` queries with their volumes |
| Directory ranks p1? | Yes/No for local queries |
| Ranking directory | Domain + position of the directory found in SERP |
| Bounty directory | The incumbent directory to model |
| Bounty traffic / DR | Its organic traffic estimate and Domain Rating |
| Layered path | The ladder you took to reach the niche |
| Winnable? notes | Fragmentation, incumbent weakness, monetization, AI-Overview risk |
| Verdict | Short call: Strong / Worth a look / Marginal |

After writing the file, give a brief chat summary of the top picks and the reasoning — don't just hand over the file silently. Present the `.xlsx` with the present_files tool.

---

## Operating notes
- **Never fabricate numbers.** If a tool call fails or returns nothing, say so and mark the cell unknown rather than estimating. The entire point of the rebuild is real data.
- **Spend credits in funnel order** — volume gate before SERP before Site Explorer — so you never pay to analyze a niche that already failed an earlier, cheaper check.
- **Sample, don't sweep.** A few cities and 2–3 SERP checks per niche are enough to establish a pattern; exhaustive city-by-city checks burn credits for little added confidence.
- **Show your laddering.** The path to the niche is part of the deliverable — it's how the user learns to spot the next one.

---

## Appendix: Ahrefs Tools Reference

How to drive the user's connected Ahrefs account for directory-niche research. All Ahrefs tools are **deferred** — load each with `tool_search` before calling it, and read the returned schema for exact parameter names (country codes, date formats, list vs. single keyword, etc.). Don't assume argument shapes; they change.

### Loading the tools
Run these searches as needed and use the tools they surface:
- `tool_search(query="ahrefs keywords explorer volume difficulty")`
- `tool_search(query="ahrefs matching terms related terms suggestions")`
- `tool_search(query="ahrefs serp overview")`
- `tool_search(query="ahrefs site explorer domain rating metrics top pages")`
- `tool_search(query="ahrefs subscription limits usage")`

### Tool-by-tool

#### Keyword discovery (Step 1 — laddering)
- **keywords-explorer-matching-terms** — keyword ideas that contain/match your seed term, with volume. Primary tool for finding lower layers. Feed it a broad seed; harvest the specific sub-niches it returns.
- **keywords-explorer-related-terms** — "also rank for" / related keywords. Good for jumping sideways into adjacent niches.
- **keywords-explorer-search-suggestions** — autocomplete-style suggestions with metrics. Good for surfacing the exact phrasing people use.

#### Volume gate (Step 2)
- **keywords-explorer-overview** — the workhorse: volume, difficulty (KD), CPC, and ranking data for one or more keywords. Use it both for the broad anchor and for the literal `[anchor] [city]` strings. Bake the city into the keyword text (e.g. "med spas austin") — you're checking the query string, not using geo-targeting.
- **keywords-explorer-volume-by-country** — only if the user works a non-US or multi-country market and you need per-country splits.

#### Directory-ranking proof (Step 3)
- **serp-overview** — returns the top results for a keyword in a country: positions, URLs/domains, and per-result metrics. Run it on 2–3 `[anchor] [city]` queries per niche and scan the top 10 for a directory (see heuristics below). Record the directory domain and its position.

#### Bounty validation (Step 4)
- **site-explorer-domain-rating** — DR of the directory domain you found.
- **site-explorer-metrics** — organic traffic, traffic value, keyword count for the domain/URL. This is what confirms "real traffic and traction."
- **site-explorer-top-pages** — the domain's top pages by traffic; use it to confirm the traffic comes from listing/category pages (a genuine directory model) and to learn what the incumbent does well.
- **site-explorer-organic-keywords** (optional) — what the incumbent ranks for; useful for planning how to out-cover them.

#### Budget
- **subscription-info-limits-and-usage** — check at the start of broad/open-ended runs so you can pace credit consumption.

### Spotting a directory in the SERP

You're looking for **at least one** result in the top 10 that is a directory/listings page rather than a single provider. Signals it's a directory:
- **Aggregator domains**: Yelp, Yellow Pages, Angi, Thumbtack, Bark, Mapquest, Nextdoor, plus niche-specific aggregators (the niche directory you're hunting for often *is* the bounty).
- **Listing-style URLs / titles**: `/best-…`, `/…-near-me`, `/city/…`, `/directory/`, `/listings/`, "Top 10 …", "Best … in [city]", "… near you".
- **The page lists many businesses** rather than describing one.

Not directories (don't count these):
- A single business's own site (one provider, booking/contact focused).
- Major retailers / brand e-commerce.
- Blog posts or news articles (informational, not a listings page) — though their presence hints the query may be informational; weigh that against criterion 5.
- Wikipedia, Reddit, Quora, forums — these signal intent ambiguity, not directory favorability.

If you're unsure from domain + title alone, infer from the URL pattern and the SERP snippet. A quick `web_fetch` of a borderline result is acceptable, but usually the domain and listing-style title settle it.

### Thresholds (tunable defaults)
- **Buildable broad volume**: ~10k–40k/mo. Flag near-misses (e.g. 8k or 45k) rather than discarding.
- **Local volume**: ~500–1,500/mo per sampled city; the key is that it *repeats* across cities.
- **Real bounty**: a sensible floor is roughly **10k+ monthly organic visits** and **DR ~20+** — enough to prove the model works. Adjust to the niche; a smaller but clearly growing directory can still be a valid target. Note the actual figures regardless.

### Credit discipline
Ahrefs API calls are metered. Keep the funnel tight:
1. Discover keywords in batches (matching/related/suggestions return many at once — cheaper than many singletons).
2. Volume-gate before anything else; only survivors move on.
3. SERP-check only survivors, 2–3 cities each.
4. Site-Explorer only the directories you actually found in SERP.

Never re-run a check you've already done in the session — cache the result in your working notes and reuse it.
