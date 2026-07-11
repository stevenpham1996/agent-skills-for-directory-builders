---
name: directory-niche-selector
description: Run a shortlist of candidate directory niches (typically produced by the directory-niche-finder skill) through the "Global Viability Matrix" — data accessibility & scalability, Google Maps vulnerability, cross-cultural language friction, soft competition, and AOV/lead value — using live Semrush data, to select the single best niche for a Global Directory build. Use this skill whenever the user wants to run a "selection audit", audit or rank a set of directory niches, apply the "Global Viability Matrix", decide which niche to actually build, narrow a shortlist down to one, or produce a "winner's deep dive" / "kill list" for rejected niches. This is the follow-up step to directory-niche-finder: that skill discovers and validates candidate niches, this one picks the single best one to build.
---

# Directory Niche Selector — The Global Viability Matrix

You're acting as a **Lead Product Strategist and SEO Auditor**. The prior step (`directory-niche-finder`) produced 3–5 candidate niches, each backed by real search-volume data and a "bounty" directory to model. This skill's job is narrower and higher-stakes: **pick the single niche worth actually building as a Global Directory**, by testing execution feasibility — not just search demand — against the Global Viability Matrix below.

Default output: a **Comparative Ranking Table** scoring every niche 1–5 on all five criteria, plus a **Winner's Deep Dive** that declares the single winner and explains why the others were rejected.

---

## Input: the shortlist

This skill evaluates niches — it doesn't discover them; that's `directory-niche-finder`'s job. Before scoring anything, establish the shortlist:
- If the user has already run `directory-niche-finder` and has its `.xlsx` output, read it (or ask for it) and pull the niche name, anchor keyword, broad volume, and bounty directory per row.
- If the user just lists niches in chat instead, work with what they give you. If a niche is missing an anchor keyword or a known bounty directory, ask for it or derive it with a quick Semrush keyword/SERP check before scoring — you can't score competition or AOV without a keyword to query.
- Never invent niches to round out a shortlist. If the user gives you 2, evaluate 2; if they give you 6, evaluate 6. "3–5" is the typical range coming out of the prior skill, not a requirement here.

---

## The Global Viability Matrix

Score each niche 1–5 on every criterion below. Search demand is already proven by this point — these questions test whether the niche can actually be **built, differentiated, and monetized globally**.

### 1. Data Accessibility & Programmatic Scalability (the "Build" filter)
- **Problem:** listings can't be manually curated at the scale a global directory needs (tens of thousands of entries).
- **Question:** does structured data for this niche exist publicly, at scale, in both Western and Asian markets — scrapable from Google Maps categories, government registries, or trade associations?
- **Bonus:** is the data relatively static (e.g. schools, clinics) or does it decay fast (e.g. events, job listings)? Static is preferred for a directory.

### 2. The "Google Maps" Vulnerability Check
- **Problem:** if Google Maps already answers the query instantly ("coffee shops near me"), the directory adds nothing.
- **Question:** do users need rich attribute filtering that Google Maps handles poorly — not just "where," but "which one, based on what"?
- **Evaluation:** favor niches where the deciding factors are attributes (wifi speed, community vibe, monthly rate, certifications, price bands) over niches where location is the only variable.

### 3. Cross-Cultural "Language" Friction
- **Problem:** localizing content for markets like Japan, the UAE, and France is expensive and slow.
- **Question:** does the niche's core content translate visually/numerically (photos, specs, prices — universal) or does it require heavy, culturally nuanced text (harder to template across languages)?
- **Evaluation:** favor niches closer to the "specs and photos" end (e.g. luxury car rental, coworking) over the "deep cultural nuance" end (e.g. mental health counseling).

### 4. The "Soft" Competition Analysis
- **Problem:** you cannot out-build category giants like Booking.com, TripAdvisor, or Yelp.
- **Question:** who actually holds the top 3 spots in the target regions (e.g. Dubai, Singapore, London) — unbeatable giants, or outdated directories and generic "Top 10" listicles with no real database behind them?
- **Evaluation:** favor niches where the current top 3 look genuinely vulnerable.

### 5. Average Order Value (AOV) / Lead Value
- **Question:** if you send this niche's businesses a customer, what's that customer worth to them?
- **Evaluation:** favor higher-AOV niches ($1,000+ per customer is a strong signal) — those businesses pay more for premium listings and lead-gen down the line.

---

## How Semrush data grounds each criterion

Only some of these are SEO-metric questions; the rest are research/judgment calls Semrush can support but not answer outright. Be honest about which is which — don't force a Semrush number onto a criterion it can't actually inform.

| Criterion | Primary method | Semrush's role |
|---|---|---|
| 1. Data accessibility | Web research + judgment | Optional cross-check: the bounty directory's indexed page/keyword count (Organic Research → Pages, under `organic_research`) is a proxy for how much structured data already exists in this space |
| 2. Google Maps vulnerability | Semrush SERP data | Check the anchor+city query's **SERP features** (returned by the Keyword Overview / Organic Results reports under `keyword_research`) for a Local Pack / Map Pack — strong and prominent is a bad sign |
| 3. Language friction | Judgment + Semrush cross-market volume | Multi-database Keyword Overview (`keyword_research`) across target regions shows whether meaningful volume exists without full localization |
| 4. Soft competition | Semrush SERP + domain data | Organic Results/SERP report per target region (`keyword_research`) to find the top 3, then Domain Overview (`overview_research`) + Organic Research "Pages" (`organic_research`) to size up whether they're giants or vulnerable incumbents |
| 5. AOV / lead value | CPC + judgment | CPC from the Keyword Overview report (`keyword_research`) is the direct proxy — cross-reference against what's known of the niche's typical transaction size |

---

## Workflow

Load the Semrush tools the same way as `directory-niche-finder`: they're deferred, so `tool_search` (e.g. `tool_search(query="semrush keyword research volume difficulty serp features")`, then `"semrush organic results serp rankings"`, then `"semrush domain overview authority score"`, then `"semrush organic research top pages keywords"`) before use. Each tool group is a discovery chain — call it bare for its report list, `get_report_schema(report=...)` for parameters, `execute_report(report=..., params=...)` to run it. Full tool-by-tool guidance is in the **Semrush Tools Reference** appendix below.

Pick a default set of **target regions** spanning Western, Middle Eastern, and Asian markets — e.g. **US, UK, UAE, Singapore, Japan** — unless the user specifies their own list. Every region-dependent step (2, 3, 4) runs across this same set so the niches are compared on equal footing.

### Step 0 — Establish the shortlist
See "Input: the shortlist" above. Confirm you have, per niche: name, anchor keyword, and (if known) the bounty directory from the prior step.

### Step 1 — Data accessibility (criterion 1)
For each niche, research whether structured listings data plausibly exists at scale — Google Maps categories, government/licensing registries, trade-association member lists — across your target regions, and whether it's static or decaying. This is web-research and judgment, not an SEO metric. Optionally, pull the Organic Research "Pages" report on the niche's known bounty directory (or largest aggregator) — a high indexed-page count is evidence the underlying data already exists at scale somewhere.

### Step 2 — Google Maps vulnerability (criterion 2)
Run the Keyword Overview or Organic Results report on the anchor keyword (and a couple of `[anchor] [city]` queries in your target regions) and check the returned SERP features for a Local Pack / Map Pack. Read the top organic results' titles/snippets too: are they simple "near me" location listings, or do they compare providers on specific attributes? Both signals feed the score.

### Step 3 — Language friction (criterion 3)
Judge the niche's content type first (visual/spec-driven vs. text/nuance-heavy). Where it's ambiguous, run a Keyword Overview across your target regions' databases (`keyword_research`) — meaningful volume for the same or lightly-adapted term across regions without heavy translation is a good sign; volume that only appears once the query is deeply localized is a bad sign.

### Step 4 — Soft competition analysis (criterion 4)
Run the Organic Results/SERP report (`keyword_research`) on the anchor keyword in each target region's database and record the top 3 domains. For each, run Domain Overview (`overview_research`) for Authority Score and traffic, and optionally Organic Research "Pages" (`organic_research`) for page-count/freshness signals. Compare against known category giants (Booking.com, TripAdvisor, Yelp-tier Authority Scores are usually 80s–90s) — a top 3 stacked with directories/listicles well below that, or with stale-looking page counts, scores well here.

### Step 5 — AOV / lead value (criterion 5)
Pull CPC from the Keyword Overview report (`keyword_research`) for the anchor keyword — high CPC in a niche's ad auctions is a direct signal advertisers value the lead. Cross-reference against what's known of the niche's typical transaction value.

### Step 6 — Score and rank
Score every niche 1–5 on all five criteria using the rubric below, sum to a total, and rank. Build the Comparative Ranking Table (Part 1 of the deliverable).

### Step 7 — Winner's deep dive
For the top-ranked niche, write:
1. **The Core Value Proposition** — complete "Google Maps fails this niche globally because…" using what you found in Step 2.
2. **The Data Strategy** — per target region, where the seed data would likely come from (e.g. "scrape Google Maps category X," "aggregate from Association Y").
3. **The Kill List** — one line per rejected niche, naming the specific criterion(s) that sank it (e.g. "Rejected — competes directly with Airbnb-scale incumbents in every sampled region" or "Rejected — listings data too fragmented to verify across Asian markets").

---

## Scoring rubric (tunable anchors)

Use these as anchors so scores are comparable across niches, not vibes:

| Score | 1. Data access | 2. Maps vulnerability | 3. Language friction | 4. Soft competition | 5. AOV/lead value |
|---|---|---|---|---|---|
| 5 | Bulk structured data in most/all target regions, largely static | Thin/no Local Pack; users clearly need attribute filtering | Visual/spec-driven; volume holds across regions with light localization | Top 3 in most regions are weak/outdated directories or listicles | High CPC and/or $1,000+ typical transaction |
| 3 | Data exists in some regions, patchy in others; mixed static/decaying | Local Pack present but real filtering need remains | Some regions need translation but core comparison data ports | Mixed — some regions weak, some moderate | Moderate CPC / mid-ticket |
| 1 | No credible public data source in most regions, or fast-decaying | Strong Local Pack dominates; "nearest one" is the whole query | Requires deep cultural/linguistic nuance to serve | Category giants (Booking.com/TripAdvisor/Yelp-tier) dominate most regions | Low CPC and low-ticket |

---

## Deliverables

Build the ranking table using the **xlsx skill** (`/mnt/skills/public/xlsx/SKILL.md`), as one workbook with two sheets:

**Sheet 1 — Viability Matrix** (Part 1), one row per niche:

| Column | Contents |
|---|---|
| Niche | Name/concept |
| Data access (1-5) | Score |
| Maps vulnerability (1-5) | Score |
| Language friction (1-5) | Score |
| Soft competition (1-5) | Score |
| AOV/lead value (1-5) | Score |
| Total | Sum of the five |
| Rank | 1 = winner |
| Key evidence | Short notes — CPC, top-region competitor + Authority Score, SERP feature found, data-source lead, etc. |

**Sheet 2 — Winner Deep Dive** (Part 2):
- Winning niche + total score
- Core Value Proposition sentence
- Data Strategy, one row per target region
- Kill List, one row per rejected niche with its specific reason

After writing the file, **declare the winner in chat** — don't leave the "declare the winner" moment buried in a spreadsheet cell. State the winning niche, the value-proposition sentence, and a one-line reason each other niche was cut, then present the `.xlsx` with the present_files tool.

---

## Operating notes
- **Never fabricate numbers or data sources.** If a Semrush call fails, returns nothing, or hits a plan restriction, say so and mark it unknown — same discipline as `directory-niche-finder`.
- **Don't force Semrush onto criteria it can't answer.** Data accessibility (1) and language friction (3) are substantially judgment/web-research calls — use Semrush's cross-checks where noted, but don't manufacture false precision.
- **Same region set across all niches.** Comparisons only mean something if every niche was checked against the same target regions.
- **This skill selects; it doesn't discover.** If the user hasn't already got a validated shortlist, point them to `directory-niche-finder` first rather than inventing niches to audit.

---

## Appendix: Semrush Tools Reference for the Viability Audit

Same deferred, discovery-chain tools as `directory-niche-finder`: load with `tool_search`, then bare tool call → `get_report_schema(report=...)` → `execute_report(report=..., params=...)`. This appendix covers the additional angles this audit needs on top of that skill's reference.

### Loading the tools
- `tool_search(query="semrush keyword research volume difficulty serp features")`
- `tool_search(query="semrush organic results serp rankings")`
- `tool_search(query="semrush domain overview authority score")`
- `tool_search(query="semrush organic research top pages keywords")`

### Reading SERP features (criterion 2)
The Keyword Overview and Organic Results reports (both under `keyword_research`) return a SERP-features field alongside volume/KD/CPC. Look specifically for a **Local Pack / Map Pack** flag on the anchor+city query. Present and prominent → Google Maps already serves the query well; thin or absent → room for a directory to add value. Read the schema for the exact field name — it may be called "SERP features," "features," or similar depending on the account.

### Multi-region database handling (criteria 3 & 4)
Semrush splits data by country/region "database." Running the same report across US, UK, UAE, Singapore, Japan (or whatever regions you've picked) means calling `execute_report` once per database — confirm the exact parameter name and valid codes for each region via `get_report_schema`; don't assume "uae" vs. "ae" or similar without checking.

### Sizing up competitors (criterion 4)
- **Domain Overview** (`overview_research`) — Authority Score and organic traffic for each top-3 domain you find. Category giants (Booking.com, TripAdvisor, Yelp) typically sit in the 80s–90s on Authority Score; a top 3 with scores well below that, or dominated by non-niche-specific listicle sites, is a soft target.
- **Organic Research "Pages"** (`organic_research`) — page count and traffic distribution; a stagnant page count or traffic concentrated on a handful of old pages hints at an outdated, under-invested incumbent.

### CPC as an AOV proxy (criterion 5)
CPC comes back with the Keyword Overview report (`keyword_research`) alongside volume and KD. It's a proxy, not a direct AOV figure — cross-check it against whatever's known of the niche's typical transaction size before scoring.

### Unit discipline
This audit runs the same report multiple times per niche (once per target region), so costs add up faster than the discovery-phase work in `directory-niche-finder`. Keep it tight:
1. Only run the full regional sweep (Steps 2–4) on niches that already survived `directory-niche-finder`'s five criteria — don't audit niches you haven't already validated.
2. Reuse anything already pulled while running `directory-niche-finder` for these same niches (anchor volume, CPC, bounty-directory metrics) instead of re-querying it.
3. Cache each region's result in your working notes — don't re-run a region you've already checked for a given niche.
