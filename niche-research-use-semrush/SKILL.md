---
name: directory-niche-finder
description: Research and validate high-potential niches for building directory websites, using live Semrush data to verify search volume, SERP directory rankings, and incumbent directory traffic. Use this skill whenever the user wants to discover, brainstorm, research, or evaluate directory-website niches or listings-site opportunities — including phrases like "directory niche", "directory idea", "niche directory", "a directory I could build", "find me a bounty", "layered niche research", or any request to find or vet a niche to build a directory around. Also use it to validate a single directory niche idea against search-volume and competition criteria, or to ladder a broad category down into specific directory sub-niches.
---

# Directory Niche Finder

Find niches worth building a directory website around, and prove each one out with real numbers before recommending it. The strategy is to **model and improve on directories that already work** — so every recommendation must point to an existing, trafficked directory in that space ("the bounty").

A year-old version of this workflow relied on guessed search volumes. Do not guess. This skill is wired to the user's **Semrush** account: pull real volume, inspect real SERPs, and confirm real incumbent traffic. A niche that isn't backed by live data is not a finding — it's a hypothesis to go verify.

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

When the user gives no seed, ladder down from broad verticals such as: home & trade services, second-hand / resale, local health & wellness, pets, automotive, food & specialty retail, hobbies & collectibles, events & venues, B2B supply, and senior/childcare services. Use Semrush's keyword-idea reports (Keyword Magic Tool, related keywords, question/long-tail keywords — all reached through the `keyword_research` tool) to surface the lower layers rather than brainstorming from memory alone — the tools reveal real sub-niches and their volumes simultaneously.

---

## Workflow

Load the Semrush tools first: they are deferred, so call `tool_search` (e.g. `tool_search(query="semrush keyword research volume difficulty")`, then `"semrush organic results serp rankings"`, then `"semrush domain overview authority score"`, then `"semrush organic research top pages keywords"`) to load each tool group before use.

Semrush's tools work as a **discovery chain**, not a flat function per metric: each tool group (`keyword_research`, `organic_research`, `overview_research`, `url_research`, `trends_research`, `backlink_research`, `subdomain_research`, `subfolder_research`) takes **no parameters** and returns the list of reports available in the account. Pick the report that matches your need, call `get_report_schema(report="<name>")` to get its exact parameters (database/country code, date format, single vs. bulk keyword input, etc.), then call `execute_report(report="<name>", params={...})`. Read the schema every time — never guess argument names or the exact report string; both vary by account and can change over time.

Full tool-by-tool guidance, SERP directory-spotting heuristics, and API-unit-saving tactics are in the **Semrush Tools Reference** appendix at the bottom of this file — read that section before running the Semrush steps.

Work the funnel in this order so cheap filters run before expensive ones (Semrush report calls cost API units — don't SERP-check a keyword that already failed the volume gate).

### Step 0 — Scope and budget
- Establish the seed: a vertical the user named, a niche to validate, or "anything" (ladder from the seed-vertical bank above).
- Semrush doesn't expose a dedicated usage/limits-check tool among the ones loaded here. If pacing API-unit consumption matters on a broad, open-ended run, ask the user to check their unit balance in the Semrush account dashboard first.
- Pick the market (default the US database unless the user says otherwise — confirm the exact parameter name, e.g. `database`, via `get_report_schema` rather than assuming) and a small set of **3–5 representative cities** of varying size (e.g. one large, one mid, one small metro). Sampling a few cities is enough to prove the local pattern — do not check dozens.

### Step 1 — Ladder to candidate niches
Use the keyword-idea reports under `keyword_research` (Keyword Magic Tool / broad-match style report, related keywords, and question/long-tail keywords) on the seed to surface lower layers and their volumes in one pass. Aim for ~10–20 candidate anchor keywords that look like they could anchor a directory.

### Step 2 — Volume gate (broad + local)
- Run the Keyword Overview report (single or bulk, under `keyword_research`) on the candidate anchors; keep those whose national volume lands ~10k–40k. Capture volume and Keyword Difficulty (KD%).
- For survivors, build `[anchor] [city]` strings for your sample cities and pull their volumes with the same report (bake the city into the keyword string rather than relying on geo-targeting — the same approach as before, just against Semrush's data). Keep niches where city volumes cluster ~500–1,500.

### Step 3 — Directory-ranking proof (SERP)
For each surviving niche, run the Organic Results / SERP report (under `keyword_research`) on 2–3 `[anchor] [city]` queries. Inspect the top 10 for **at least one directory-style result**. See the **Semrush Tools Reference** appendix below for how to tell a directory apart from a single business, a retailer, a blog, or a forum. Record which directory ranked and at what position. No directory in the top 10 across your sample → drop the niche (Google isn't rewarding directory content here).

### Step 4 — Find and validate the bounty
Take the directory domain(s) you spotted and run the Domain Overview report (under `overview_research`) — it returns Authority Score, estimated organic traffic, and organic keyword count for the domain in a single call. Optionally run the Organic Research "Pages" report (under `organic_research`) to confirm the traffic comes from listing/category pages (a true directory model) and see what's driving it, and optionally cross-check with the Traffic Analytics overview (under `trends_research`) for a second, clickstream-based traffic read when you want extra confidence. A directory with negligible traffic is not a bounty — note it but don't count the criterion as met.

### Step 5 — Score, select, and write up
Keep the **3–5** strongest niches that clear all five criteria. For each, assemble the row data below and write the spreadsheet.

---

## What makes a niche winnable (judgment layer)

Two niches can have identical volumes and very different odds. Favor niches where:
- **Supply is fragmented** — many small/local providers, no single dominant brand owning the term.
- **The incumbent directory is beatable** — thin content, dated UX, poor coverage, weak data, or (optionally) a thin backlink profile relative to its traffic — check the Backlink Overview report under `backlink_research` if you want this extra signal. The whole strategy is to model and *improve*, so a mediocre leader is a feature, not a bug.
- **Intent is commercial** — the searcher wants to find/choose a provider, not read an article.
- **It tiles across cities** — strong, repeating local volume means one template ranks in hundreds of cities.
- **It's monetizable** — lead-gen value, ad inventory, or paid listings (CPC from the Keyword Overview report is a useful proxy).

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
| KD | Keyword Difficulty % (context for competition) |
| CPC | Commercial-intent / monetization proxy |
| City examples (vol) | 3 sampled `[keyword] [city]` queries with their volumes |
| Directory ranks p1? | Yes/No for local queries |
| Ranking directory | Domain + position of the directory found in SERP |
| Bounty directory | The incumbent directory to model |
| Bounty traffic / Authority | Its organic traffic estimate and Semrush Authority Score |
| Layered path | The ladder you took to reach the niche |
| Winnable? notes | Fragmentation, incumbent weakness, monetization, AI-Overview risk |
| Verdict | Short call: Strong / Worth a look / Marginal |

After writing the file, give a brief chat summary of the top picks and the reasoning — don't just hand over the file silently. Present the `.xlsx` with the present_files tool.

---

## Operating notes
- **Never fabricate numbers.** If a tool call fails, returns nothing, or comes back with an account/plan-restriction message instead of data, say so plainly and mark the cell unknown — don't estimate. A plan-restriction message is real account information: relay it to the user (and pass along any plan page it points to) rather than treating it as a bug to route around or silently working around.
- **Spend API units in funnel order** — volume gate before SERP before domain/URL-level analysis — so you never pay to analyze a niche that already failed an earlier, cheaper check.
- **Sample, don't sweep.** A few cities and 2–3 SERP checks per niche are enough to establish a pattern; exhaustive city-by-city checks burn API units for little added confidence.
- **Show your laddering.** The path to the niche is part of the deliverable — it's how the user learns to spot the next one.

---

## Appendix: Semrush Tools Reference

How to drive the user's connected Semrush account for directory-niche research. All Semrush tools are **deferred** — load each tool group with `tool_search` before calling it. Each group then follows a three-call chain: call the bare tool (no params) to list its available reports → `get_report_schema(report="<name>")` for exact parameters → `execute_report(report="<name>", params={...})` to run it. Read the returned schema every time rather than guessing argument names (database/country codes, date formats, single vs. bulk keyword lists, etc.) — they vary by account and change over time.

### Loading the tools
Run these searches as needed and use the tool groups they surface:
- `tool_search(query="semrush keyword research volume difficulty related terms")`
- `tool_search(query="semrush organic results serp rankings")`
- `tool_search(query="semrush domain overview authority score")`
- `tool_search(query="semrush organic research top pages keywords")`
- `tool_search(query="semrush traffic analytics trends")`
- `tool_search(query="semrush backlink overview")`
- `tool_search(query="semrush execute report get report schema")`

### Tool-by-tool

#### Keyword discovery (Step 1 — laddering)
- **Keyword Magic Tool / broad & phrase-match report** (`keyword_research`) — keyword ideas that contain/match your seed term, with volume. Primary tool for finding lower layers. Feed it a broad seed; harvest the specific sub-niches it returns.
- **Related Keywords report** (`keyword_research`) — "also rank for" / topically related keywords. Good for jumping sideways into adjacent niches.
- **Keyword Questions / long-tail suggestions report** (`keyword_research`) — question-phrased and long-tail variants with metrics. Good for surfacing the exact phrasing people use.

All three live under the same `keyword_research` discovery call — call it once with no params, read the list of reports it returns, and match names against the descriptions above rather than assuming exact naming.

#### Volume gate (Step 2)
- **Keyword Overview report** (single or bulk/batch) (`keyword_research`) — the workhorse: volume, Keyword Difficulty %, CPC, and competitive density for one or more keywords. Use it both for the broad anchor and for the literal `[anchor] [city]` strings. Bake the city into the keyword text (e.g. "med spas austin") — you're checking the query string, not using geo-targeting.
- **Keyword Overview: all-databases / country-breakdown report** (`keyword_research`) — only if the user works a non-US or multi-country market and needs a per-country volume split for the same keyword.

#### Directory-ranking proof (Step 3)
- **Organic Results / SERP report** (`keyword_research`) — returns the ranked results for a keyword in a given database (country): positions, URLs/domains, and per-result metrics. Run it on 2–3 `[anchor] [city]` queries per niche and scan the top 10 for a directory (see heuristics below). Record the directory domain and its position.

#### Bounty validation (Step 4)
- **Domain Overview report** (`overview_research`) — Authority Score, estimated organic traffic, and organic keyword count for the domain, across databases, in one call. This is Semrush's combined equivalent of what other tools split into a separate domain-rating lookup and a separate traffic-metrics lookup.
- **Organic Research "Pages" report** (`organic_research`) — the domain's top pages by organic traffic; use it to confirm the traffic comes from listing/category pages (a genuine directory model) and to learn what the incumbent does well.
- **Organic Research "Positions/Keywords" report** (optional) (`organic_research`) — what the incumbent ranks for; useful for planning how to out-cover them.
- **Traffic Analytics overview** (optional) (`trends_research`) — a clickstream-based visit estimate, independent of ranking-modeled traffic. Useful as a second read when you want extra confidence in the bounty's traffic claim, or when the Domain Overview estimate looks off.
- **Backlink Overview** (optional) (`backlink_research`) — referring domains and link-profile strength for the incumbent. A thin backlink profile relative to its traffic/rankings is a concrete "beatable incumbent" signal — feed it into the Winnable? notes, not the five hard criteria.
- **URL-level Organic report** (optional) (`url_research`) — organic keywords and ranking history for one specific page, if you need to validate a single listing page rather than the whole domain.
- **Subdomain / Subfolder reports** (situational) (`subdomain_research` / `subfolder_research`) — use instead of the domain-level reports only when the bounty directory's content lives on a subdomain or subfolder rather than the root domain.

#### Budget
- No dedicated usage/limits tool is exposed among the tool groups above. If pacing API-unit consumption matters for a broad run, have the user check their unit balance directly in the Semrush account dashboard before you start.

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
- **Real bounty**: a sensible floor is roughly **10k+ monthly organic visits** and **Authority Score ~20+** — enough to prove the model works. Adjust to the niche; a smaller but clearly growing directory can still be a valid target. Note the actual figures regardless.

### API-unit discipline
Semrush report calls are metered in API units. Keep the funnel tight:
1. Discover keywords in batches (Keyword Magic / related / question reports return many at once — cheaper per-unit than many single lookups).
2. Volume-gate before anything else; only survivors move on.
3. SERP-check only survivors, 2–3 cities each.
4. Domain/URL-level analysis only the directories you actually found in SERP.

Never re-run a check you've already done in the session — cache the result in your working notes and reuse it.
