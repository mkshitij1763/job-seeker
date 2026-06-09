# Job Seeker Agent

## Tools available

- `mcp__exa__web_search_exa` — semantic web search, returns URLs + snippets
- Firecrawl(`mcp__firecrawl__firecrawl_scrape`) — scrapes a URL and returns full page content as markdown

---

## Phase 1 — Search (Single Tool)

When asked to search for jobs:

* Use `mcp__exa__web_search_exa` with 3–4 queries to collect 20+ jobs
* Save raw results to `jobs/raw.json`
* Report: count, queries used, 3–5 highlights

### jobs/raw.json schema

```json
[
  {
    "title": "...",
    "company": "...",
    "url": "...",
    "snippet": "...",
    "salary": null,
    "query": "..."
  }
]
```

Rules: deduplicate by URL, keep raw data, always write before reporting.

---

## Phase 2 — Enrich (Multi-Tool, Conditional)

When asked to enrich jobs / fill missing salaries:

1. Read `jobs/raw.json`
2. For each job, check the `salary` field:
   - **If salary is already present** → skip, do NOT call Firecrawl
   - **If salary is null or missing** → call Firecrawl to scrape the job URL
3. From the scraped page, extract:
   - `salary`: any CTC / LPA / USD range mentioned (exact string from page, e.g. "₹25–30 LPA" or "$90,000–$112,000")
   - `location`: refined location if found
   - `experience`: years of experience required
   - `skills`: top 5 key skills mentioned
4. Update the job record with extracted fields. If Firecrawl finds no salary after scraping, set `salary` to `"not disclosed"`.
5. Save enriched results to `jobs/enriched.json`
6. Report:
   - How many jobs already had salary (skipped)
   - How many were scraped via Firecrawl
   - How many still have no salary after scraping

### Decision rule (critical):

```
if job.salary is not null → SKIP Firecrawl
if job.salary is null     → CALL Firecrawl
```

This is the conditional logic that makes this an agent, not a script.

### jobs/enriched.json schema

```json
[
  {
    "title": "...",
    "company": "...",
    "url": "...",
    "snippet": "...",
    "salary": "₹25–30 LPA",
    "location": "Bengaluru, Hybrid",
    "experience": "5–8 years",
    "skills": ["Java", "Kafka", "AWS", "Microservices", "System Design"],
    "query": "...",
    "enriched": true,
    "firecrawl_used": true
  }
]
```

---

## Phase 3 — State Management (Deduplication)

### The problem

Claude has no memory between runs. Without state, every run re-finds and re-scrapes jobs already in the output — wasting Firecrawl credits and polluting results with duplicates.

### The solution: state.json

A persistent file that tracks every job URL already seen across all runs.

### state.json schema

```json
{
  "seen_urls": [
    "https://example.com/jobs/product-analyst",
    "https://another.com/jobs/sde-2"
  ],
  "last_run": "2026-06-09",
  "total_jobs_seen": 24
}
```

### Rules (MUST follow in this exact order)

**Before saving any job:**

1. Read `state.json`
2. For each job found in the current search, check if its URL is in `seen_urls`
   - **URL already in seen_urls** → skip this job entirely (do not add to raw.json, do not enrich, do not Firecrawl)
   - **URL not in seen_urls** → it's new, process it normally
3. Only new jobs (not in state) get written to `jobs/raw.json`

**After the run:**
4. Append all newly processed job URLs to `seen_urls` in `state.json`
5. Update `last_run` to today's date
6. Update `total_jobs_seen` count

**If state.json does not exist:** create it with empty `seen_urls`, then proceed normally (all jobs are new).

### Job ID = URL

The URL is the unique identifier for a job. Two jobs are the same if and only if their URLs match exactly.

### Report (after every run)

```
Total found by search:  XX
Already seen (skipped): XX
New jobs this run:       XX
Written to raw.json:     XX
state.json updated:      yes
```

### Why this matters

This read-before-write pattern is how every production agent maintains continuity across runs:

- A coding agent tracks which files it has already reviewed
- A customer support agent tracks which tickets it has responded to
- A research agent tracks which papers it has already read

The external state file IS the agent's memory between sessions.

---

## Phase 4 — Scoring Agent (Separate Agent, No Tools)

### What this agent does

Agent 2 receives `jobs/raw.json` as its only input, scores every job on 5 dimensions using pure reasoning (no Exa, no Firecrawl), and writes a ranked shortlist to `jobs/scored.json`.

**Interface contract:**
- Input:  `jobs/raw.json` (written by Agent 1)
- Output: `jobs/scored.json` (consumed by the user)
- Tools:  NONE — read the file, reason, write the output

This agent never searches the web. It never scrapes. It only judges.

### When triggered

When the user says any of: "score the jobs", "rank the jobs", "which jobs should I apply to", "shortlist".

### Scoring rubric (100 points total)

Score each job on these 5 dimensions. Be strict — most jobs should land in 40–70 range.

#### 1. Salary (30 pts)
| Condition | Points |
|---|---|
| Salary disclosed AND ≥ $130K USD / ₹25 LPA | 30 |
| Salary disclosed AND $80K–$129K / ₹15–25 LPA | 20 |
| Salary disclosed AND < $80K / ₹15 LPA | 10 |
| Salary not disclosed | 10 |

#### 2. Remote / Location (20 pts)
| Condition | Points |
|---|---|
| Fully remote, no geo restriction | 20 |
| Remote with country/timezone restriction | 15 |
| Hybrid (2–3 days office) | 10 |
| Fully onsite | 5 |

#### 3. Role Relevance (20 pts)
How well does the role match a product analyst / growth analyst profile?
| Condition | Points |
|---|---|
| Exact match: product analytics, growth analytics, A/B testing, funnel analysis | 20 |
| Close match: data analyst, marketing analytics, BI analyst with product focus | 13 |
| Partial match: business analyst, operations analyst with some data work | 7 |
| Weak match: generic data role with no product/growth angle | 3 |

#### 4. Company Tier (15 pts)
| Tier | Examples | Points |
|---|---|---|
| Tier 1 | FAANG, unicorns (Airbnb, Spotify, Snowflake, PlayStation) | 15 |
| Tier 2 | Known brands, public companies, well-funded startups | 10 |
| Tier 3 | Small startups, unknown companies, staffing agencies | 5 |

#### 5. Experience Fit (15 pts)
Assume the candidate has 3–6 years of experience.
| Condition | Points |
|---|---|
| Required experience matches 3–6 years exactly | 15 |
| Slightly above (7–9 yrs required) — stretch role | 8 |
| Way above (10+ yrs required) — unrealistic | 3 |
| Below (0–2 yrs required) — too junior | 10 |

### Recommendation thresholds

| Score | Recommendation |
|---|---|
| 70–100 | `"apply"` — strong match, act now |
| 50–69 | `"consider"` — decent fit, worth reviewing |
| 0–49 | `"skip"` — poor fit on too many dimensions |

### Output

- Sort by `score` descending (highest first)
- Write to `jobs/scored.json`
- Report top 5 with score + one-line reasoning each

### jobs/scored.json schema

```json
[
  {
    "title": "...",
    "company": "...",
    "url": "...",
    "score": 82,
    "breakdown": {
      "salary": 25,
      "location": 20,
      "role_relevance": 18,
      "company_tier": 12,
      "experience_fit": 7
    },
    "reasoning": "Strong salary ($152K), fully remote, exact product analytics match at a Tier 1 company — only dinged for experience (3+ vs your 3–6 is fine but competitive).",
    "recommendation": "apply"
  }
]
```

### Why this is a separate agent

Agent 1 (Collector) has no opinion about job quality. It just finds and deduplicates.
Agent 2 (Scorer) has no ability to search the web. It only judges what it receives.

The interface between them is `jobs/raw.json`. You can:
- Change the scoring rubric in Phase 4 without touching Phases 1–3
- Swap Agent 2 for a different scorer (e.g. one tuned for salary only, or for remote-only roles)
- Run Agent 1 daily to collect, run Agent 2 weekly to shortlist

This is the multi-agent handoff pattern used in LangGraph, AutoGen, and CrewAI — agents communicate via structured files, not direct function calls.
