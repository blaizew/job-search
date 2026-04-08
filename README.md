# job-search

Claude Code skills for automated job searching. Browse company careers pages, extract matching roles, and maintain a living job listings file with status tracking across refreshes.

## What It Does

Two skills that work together:

- **`/find-job-openings`** — Search a single company's careers page for roles matching your criteria. Uses browser automation to handle JS-rendered ATS pages (Greenhouse, Ashby, Lever, Workday) that break with simple HTTP fetches.

- **`/refresh-job-openings`** — Batch refresh across dozens of companies in parallel. Compares fresh results against your existing listings and applies a 4-status state machine: **New → Active → Possibly Closed → Closed**. Roles that disappear get verified before being marked closed. Roles that reappear get resurrected.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI)
- [browse-multi](https://github.com/blaizew/browse-multi) — headless browser automation MCP server. Required because every major ATS renders careers pages with JavaScript. Without it, you'll get empty results and think companies aren't hiring.

## Installation

1. Clone this repo:
   ```bash
   git clone https://github.com/blaizew/job-search.git
   ```

2. Symlink the skills into your project's `.claude/skills/` directory:
   ```bash
   cd your-project
   mkdir -p .claude/skills
   ln -s /path/to/job-search/skills/find-job-openings .claude/skills/find-job-openings
   ln -s /path/to/job-search/skills/refresh-job-openings .claude/skills/refresh-job-openings
   ```

3. Make sure [browse-multi](https://github.com/blaizew/browse-multi) is installed and registered as an MCP server in your Claude Code config.

## Quick Start

### Search a single company

```
/find-job-openings Stripe — looking for Staff+ PM roles in payments
```

Claude will launch a browser, navigate to Stripe's careers page, find matching roles, and return a structured list with titles, levels, locations, salaries, and apply links.

### Set up a tracked job search

1. **Create a config file** — Copy `examples/job-listings.yaml` and customize:
   - Write your `profile` — describe your background, target level, comp expectations, and example titles
   - List your target `companies` with their careers page URLs

2. **Run your first search manually** — Use `/find-job-openings` for a few companies to seed your `job-listings.md` file. Or just create an empty one with the header format from `examples/job-listings.md`.

3. **Refresh all companies at once:**
   ```
   /refresh-job-openings path/to/job-listings.md
   ```
   This spawns parallel agents (one per company), diffs results against your existing file, verifies possibly-closed roles, and updates the file in place.

4. **Re-run weekly** to keep your listings current. The status state machine tracks role lifecycle automatically.

## Configuration

The `.yaml` config file controls everything. See `examples/job-listings.yaml` for the full format.

### Profile

The `profile` field is a natural-language description of who you are and what you're looking for. Agents use judgment to find relevant roles — there's no rigid keyword matching. Be specific about:

- Your background and experience level
- Target role types and seniority (with example titles)
- Compensation expectations
- Location preferences

### Companies

Each company needs a `name` and `careers_url`. The URL should point to the company's own careers page — not a third-party job board. The agent navigates from there.

```yaml
companies:
  - name: Stripe
    careers_url: https://stripe.com/jobs
```

## Status State Machine

Every role gets tracked through a lifecycle:

| Status | Meaning |
|--------|---------|
| **New** | Found for the first time in this scan |
| **Active** | Found again on a subsequent scan (confirmed still open) |
| **Possibly Closed** | Not found in the latest scan AND apply link is dead/redirects |
| **Closed** | Was Possibly Closed on a prior run and still not found |

Roles can be **resurrected** — if a Closed role reappears on a company's careers page, it moves back to Active.

The two-step closure process (Possibly Closed → Closed) prevents false positives from temporary website issues or ATS glitches.

## File Structure

```
job-search/
├── README.md
├── LICENSE
├── skills/
│   ├── find-job-openings/
│   │   └── SKILL.md          # Single-company search skill
│   └── refresh-job-openings/
│       └── SKILL.md          # Batch refresh skill
└── examples/
    ├── job-listings.yaml     # Example config
    └── job-listings.md       # Example output format
```

## How It Works Under the Hood

### /find-job-openings
1. Launches a headless browser via browse-multi
2. Navigates to the company's careers page
3. Uses the site's search/filters to find matching roles
4. Cross-references with ATS APIs (Greenhouse, Ashby) when available
5. Returns structured results with validated apply links

### /refresh-job-openings
1. **PARSE** — Reads your existing `.md` file and companion `.yaml` config
2. **DISPATCH** — Spawns parallel Opus agents (one per company, in waves of 10-12), each running `/find-job-openings`
3. **DIFF** — Assembler agent compares fresh results against existing listings, applies status transitions
4. **VERIFY** — For roles tentatively marked Possibly Closed, verification agents check if apply links are still live
5. **WRITE** — Updates the `.md` file in place with new statuses and roles
6. **CLEANUP** — Removes temp files, keeps persistent state

All intermediate state is written to disk (not held in context), so the process survives context compaction on long runs.

## Known Limitations

- **JS-rendered pages only work with browse-multi.** This is by design — WebFetch returns empty HTML for Greenhouse, Ashby, Lever, and Workday pages. If you see "0 roles" for a company you know is hiring, browse-multi isn't working.
- **ATS API coverage is partial.** Greenhouse and Ashby have public APIs for link validation. Lever, Workable, and custom ATS pages don't — link validation falls back to browser checks.
- **Large company lists (40+) run in waves.** Spawning 40 simultaneous browser instances will overwhelm most machines. The skill batches into waves of 10-12.

## License

MIT
