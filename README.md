# Job Seeker Agent

A multi-phase job search agent built with Claude Code as the runtime. Each phase teaches a distinct agentic design pattern — from single-tool use to multi-agent handoffs.

---

## What it does

Searches for jobs using semantic search, enriches listings with salary and skills data by scraping live pages, deduplicates across runs using persistent state, and scores every job on a rubric to produce a ranked shortlist.

---

## Architecture

```
User prompt
    │
    ▼
Claude Code (runtime)
    │
    ├── Phase 1 ──▶ Exa (semantic search) ──▶ jobs/raw.json
    │
    ├── Phase 2 ──▶ Firecrawl (conditional scrape) ──▶ jobs/enriched.json
    │
    ├── Phase 3 ──▶ state.json (dedup filter) ──▶ skips seen URLs
    │
    └── Phase 4 ──▶ LLM scoring (no tools) ──▶ jobs/scored.json
```

---

## Phases

### Phase 1 — Search
**Trigger:** "Search for [role] jobs"  
**Tool:** Exa semantic search (3–4 queries, 20+ results)  
**Output:** `jobs/raw.json`  
**Pattern:** Single-tool orchestration

### Phase 2 — Enrich
**Trigger:** "Enrich the jobs"  
**Tool:** Firecrawl (conditional — only called when salary is missing)  
**Output:** `jobs/enriched.json`  
**Pattern:** Multi-tool conditional logic (`if salary == null → scrape, else skip`)

### Phase 3 — State Management
**Built into every search run automatically**  
**Mechanism:** Reads `state.json` before writing, skips any URL already seen  
**Output:** Updated `state.json` after each run  
**Pattern:** Read-before-write external memory

### Phase 4 — Scoring
**Trigger:** "Score the jobs" / "Rank the jobs" / "Which should I apply to"  
**Tools:** None — pure LLM reasoning  
**Output:** `jobs/scored.json` (sorted by score, highest first)  
**Pattern:** Multi-agent handoff (Agent 1 collects, Agent 2 judges)

---

## File Structure

```
job-seeker/
├── CLAUDE.md           ← Agent instructions (the "program")
├── state.json          ← Persistent memory: all seen job URLs across runs
└── jobs/
    ├── raw.json        ← Current run's new jobs (from Exa, after dedup)
    ├── enriched.json   ← Current run's jobs with salary/skills filled in
    └── scored.json     ← Current run's jobs ranked by fit score
```

`state.json` grows permanently across runs. `raw.json`, `enriched.json`, and `scored.json` are overwritten each run with only the current batch.

---

## Scoring Rubric (Phase 4)

| Dimension | Weight | Description |
|---|---|---|
| Salary | 30 pts | Disclosed salary vs market rate |
| Remote / Location | 20 pts | Fully remote → hybrid → onsite |
| Role Relevance | 20 pts | Exact product/growth analytics match |
| Company Tier | 15 pts | Tier 1 (FAANG/unicorn) → Tier 2 → Tier 3 |
| Experience Fit | 15 pts | Assumes 3–6 years experience |

**Recommendation thresholds:** `apply` ≥70 · `consider` 50–69 · `skip` <50

---

## Setup

### 1. Install Claude Code
```bash
npm install -g @anthropic/claude-code
```

### 2. Add MCP servers

**Exa** (semantic search):
```bash
claude mcp add --transport http exa https://mcp.exa.ai/mcp?exaApiKey=YOUR_EXA_KEY
```

**Firecrawl** (web scraper):
```bash
claude mcp add --transport stdio firecrawl npx -y firecrawl-mcp
# Set env var: FIRECRAWL_API_KEY=your_key
```

### 3. Run
```bash
cd job-seeker
claude
```

Then type any of the trigger phrases below.

---

## Usage

| What you type | What runs |
|---|---|
| `Search for product analyst jobs` | Phase 1 + Phase 3 (search + dedup) |
| `Enrich the jobs` | Phase 2 (Firecrawl for missing salaries) |
| `Score the jobs` | Phase 4 (rank by fit) |
| `Search and enrich product manager jobs` | Phase 1 + 2 + 3 back to back |

**To start fresh** (forget all seen jobs):
Reset `state.json` to:
```json
{ "seen_urls": [], "last_run": null, "total_jobs_seen": 0 }
```

---

## Key Design Patterns

**Agent boundary** — Phase 4 (Scorer) only reads `raw.json`. It never calls Exa or Firecrawl. You can swap the scoring rubric without touching the collection logic. This is the multi-agent handoff pattern used in LangGraph, AutoGen, and CrewAI — agents communicate via structured files, not direct calls.

**Conditional tool use** — Phase 2 calls Firecrawl only when salary is missing. This is what separates an agent from a script: decision-making about which tools to invoke based on current data state.

**External memory** — `state.json` is the agent's memory between sessions. Without it, every run re-finds and re-scrapes the same jobs. This read-before-write pattern is standard in production agents (ticket trackers, paper readers, code reviewers).

---

## Credits / APIs used

- [Exa](https://exa.ai) — semantic web search (1,000 free searches/month)
- [Firecrawl](https://firecrawl.dev) — web scraping (500 free credits on signup)
- [Claude Code](https://claude.ai/code) — agent runtime
