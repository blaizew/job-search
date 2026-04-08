---
name: refresh-job-openings
description: "Refresh a job listings markdown file by browsing target companies' careers pages in parallel, diffing against existing listings, and applying status transitions (New/Active/Possibly Closed/Closed). Use when the user says 'refresh the job listings,' 'update the job listings,' 'check for new roles,' 'run the job search,' 'refresh [filename],' or when job listing data is more than a week old. Works with ANY job listings file. Requires a companion .yaml config file (same basename as the .md). Do NOT use for one-off job searches at a single company (use /find-job-openings instead). Do NOT use for creating a new job listings file from scratch."
---

Refresh a job listings file by browsing target companies' careers pages in parallel, comparing results against existing listings, and applying status transitions.

The input: path to a job listings `.md` file (e.g., `job-listings.md`)

## Routing

**Use when:**
- The user says "refresh the job listings," "update job listings," "check for new roles"
- Job listing data is more than a week old and needs refreshing
- The user wants to do a sweep across all target companies for open roles
- Any request to update an existing job listings file with fresh data

**Don't use when:**
- Searching for jobs at a single specific company — use `/find-job-openings` directly
- Creating a job listings file from scratch — do that manually first, then use this skill to maintain it
- Researching companies (valuation, funding, etc.) — that's not job listings

**Inputs:**
- Path to job listings `.md` file (required)
- The skill expects a companion `.yaml` config file with the same basename (e.g., `job-listings.md` → `job-listings.yaml`)

**Output:** The same `.md` file, updated in place with:
- Fresh "Last refreshed" timestamp
- Status transitions applied per the state machine
- New roles added, stale roles tracked

**Edge cases:**
- If the companion `.yaml` doesn't exist, abort and tell the user to create one
- If a company's careers page is unreachable, note it in the output — don't mark all its roles as closed
- If the `.md` file doesn't exist yet, abort — use `/find-job-openings` manually first

## Status State Machine

```
Found on first scan ──────────────────────► New
                                              │
Found again on next run ──────────────────► Active
                                              │
Not found in careers page scan ───────────► (tentative — goes to Verify phase)
                                              │
Verified: link is dead/redirects ─────────► Possibly Closed
Verified: link still live ────────────────► Active (stays)
                                              │
Still not found on NEXT run ──────────────► Closed
                                              │
Reappears at any point ──────────────────► Active
```

**Transitions per run:**
- **New** → (found again) → **Active**
- **New** → (not found, link dead) → **Possibly Closed**
- **Active** → (found again) → **Active**
- **Active** → (not found, link dead) → **Possibly Closed**
- **Possibly Closed** → (found again OR link live) → **Active**
- **Possibly Closed** → (still not found, link dead) → **Closed**
- **Closed** → (reappears) → **Active**

## Companion Config Format

The `.yaml` file must be in the same directory as the `.md` file, with the same basename:

```yaml
title: "Senior PM Roles — Fintech"

# Natural-language description of who you are and what you're looking for.
# Agents use this to exercise judgment — no rigid keyword matching.
profile: |
  Senior product manager with 8 years of experience in B2B SaaS and fintech.
  Looking for Staff PM, GPM, Director of Product, or VP Product roles.
  Target level: L6-8. Minimum comp: $200K+ base.

  Examples of relevant roles:
  - Group Product Manager, Payments
  - Director, Product Management
  - Staff Product Manager, Platform

  Use your judgment. Err on the side of inclusion.
  Near-misses are valuable too (flag them as such).

companies:
  - name: Stripe
    careers_url: https://stripe.com/jobs
  - name: Square
    careers_url: https://block.xyz/careers/jobs
  # ... more companies
```

The `profile` field replaces rigid keyword/level/focus_area filters. Opus agents read this
and decide what's relevant — they are not regex engines. The profile should describe the
person, the target seniority, comp expectations, and give a few example titles as guidance.
Agents should err on the side of inclusion and flag near-misses.

## Execution Protocol

### Phase 1: PARSE

1. Read the target `.md` file.
2. Read the companion `.yaml` config (same directory, same basename, `.yaml` extension). If it doesn't exist, **stop and tell the user to create one.**
3. Check for a **persistent parsed state file** at `{same directory as .md}/{basename}.json` (e.g., `job-listings.json`). If it exists and its `last_refreshed` date matches the `.md` file's "Last refreshed" date, **skip reparsing** — use the JSON directly. This saves significant time on repeat runs.
4. If the JSON doesn't exist or is stale, parse existing listings from the `.md` file into a structured map. For each listing, extract:
   - Company name
   - Role title
   - Level
   - Team/Focus
   - Location
   - Salary
   - Apply link (this is load-bearing — needed for verification)
   - Current status (New/Active/Possibly Closed/Closed) — if no status column exists yet, treat all existing listings as Active
5. Flag any listings missing an apply link — these can't be verified. Log a warning.
6. Write/update the parsed state to **both** locations:
   - `{same directory as .md}/{basename}.json` — **persistent across sessions** (the primary copy)
   - `temp/refresh-job-openings/{run-id}/existing-listings.json` — for compaction safety during this run

### Phase 2: DISPATCH

For each company in the config, spawn a parallel sub-agent (Opus model). Batch if there are more than 15 companies — run in waves of 10-12 to avoid overwhelming browse-multi.

**Sub-agent prompt template:**

> You are searching for job openings at {company_name}. Read and follow the find-job-openings skill (at ~/.claude/skills/find-job-openings/SKILL.md) for the browsing protocol.
>
> You have full access to all files under ~/.claude/skills/. Use Read, Write, Edit, Glob, and Grep for all file operations — prefer these over Bash to avoid unnecessary permission prompts. Only use Bash for commands that genuinely require shell execution. Do not ask for permission — just proceed.
>
> **Your browse-multi instance:** Start one with name "jobs-{company_slug}" via mcp__browse-multi__browse_start with `headed: false` (headless). Use mcp__browse-multi__browse_command for ALL browsing. Read ~/.claude/skills/browse-multi/SKILL.md for command reference.
>
> **Company:** {company_name}
> **Careers URL:** {careers_url}
>
> **Who you're searching for:**
> {profile from config — paste the full profile text}
>
> **Instructions:**
> 1. Navigate to the company's careers page at {careers_url}
> 2. Browse their open roles and use your judgment to identify positions that match the profile above
> 3. For each role you think is relevant, extract: role title, level, team/focus, location, salary (if posted), direct apply link
> 4. **LINK VALIDATION (MANDATORY):** Every apply link MUST point to a specific role page, NOT a generic careers/job board URL. Generic URLs like `jobs.ashbyhq.com/company`, `boards.greenhouse.io/company` are INVALID. Use the Greenhouse API (`https://boards-api.greenhouse.io/v1/boards/{slug}/jobs`) or Ashby API (`https://api.ashbyhq.com/posting-api/job-board/{slug}`) to get role-specific URLs with job IDs. If you can't find a role-specific URL, note it with `<!-- GENERIC_LINK -->` so the assembler can flag it.
> 5. Write your results as a markdown table to: `temp/refresh-job-openings/{run-id}/{company_slug}.md`
>    Format: `| Role Title | Level | Team/Focus | Location | Salary | Link |`
> 6. If the careers page is unreachable or returns no results despite appearing functional, write a file noting that: `temp/refresh-job-openings/{run-id}/{company_slug}.md` with content `<!-- NO_RESULTS: {reason} -->`
> 7. Stop your browse-multi instance when done.
>
> **Judgment guidelines:** You are an Opus agent, not a keyword matcher. Read the profile, understand what this person does, and find roles where their experience would be valued. Include near-misses and flag why they're borderline. Err on the side of inclusion — it's better to surface a role that turns out to be slightly off-level than to miss a perfect fit because the title was unexpected.

Wait for all agents to complete. Do NOT read their output inline — verify completion via file existence on disk.

### Phase 3: DIFF

Spawn an assembler sub-agent (Opus) to perform the diff. This agent reads all output files from disk and the existing listings, then produces the diff.

**Assembler instructions:**

1. Read `temp/refresh-job-openings/{run-id}/existing-listings.json` for current state
2. Read all company result files from `temp/refresh-job-openings/{run-id}/`
3. For each company:
   - If the company file says `NO_RESULTS` with a reason indicating the page was unreachable: **do NOT mark that company's roles as possibly closed** — the absence is a data quality issue, not a real signal. Note the failure in the output.
   - Match fresh results against existing listings using `company + role title` as the primary key. Use fuzzy matching for title variations (e.g., "GPM, Stablecoins" ≈ "Group Product Manager, Stablecoins & Payments"). The apply link is a secondary disambiguator.
4. **Validate links.** Flag any apply link that is a generic careers page URL (e.g., `jobs.ashbyhq.com/company`, `boards.greenhouse.io/company`) instead of a role-specific URL with a job ID. For flagged links, attempt to resolve to a specific URL using the Greenhouse API (`boards-api.greenhouse.io/v1/boards/{slug}/jobs`) or Ashby API (`api.ashbyhq.com/posting-api/job-board/{slug}`), matching by role title. Log any links that couldn't be resolved.
5. Apply status transitions:
   - Existing listings found in fresh results → **Active** (or stays Active/New→Active)
   - Existing Active/New listings NOT found → **tentatively Possibly Closed** (goes to Verify phase)
   - Existing Possibly Closed listings NOT found → **Closed** (no need to verify again)
   - Existing Closed listings found again → **Active** (resurrection)
   - Fresh results not matching any existing listing → **New**
6. Write the diff results to `temp/refresh-job-openings/{run-id}/diff.json` with:
   - All listings with their new status
   - A list of listings tentatively marked Possibly Closed (with their apply links) for verification
   - A summary of changes (X new, Y still active, Z possibly closed, W closed)

### Phase 4: VERIFY

For listings tentatively marked Possibly Closed that have direct apply links, spawn verification agents. Batch 3-5 URLs per agent to minimize agent count.

**Verification agent prompt:**

> You are verifying whether specific job listings are still live. For each URL below, navigate to it using browse-multi and determine if the listing is:
> - **LIVE**: The page shows a specific job posting with a title, description, and apply button
> - **DEAD**: The page 404s, redirects to a generic careers page, shows "position filled/closed," or shows an error
>
> Your browse-multi instance: Start with name "verify-{batch-id}" via mcp__browse-multi__browse_start with `headed: false` (headless).
>
> URLs to verify:
> {list of URLs with company+role for context}
>
> Write results to: `temp/refresh-job-openings/{run-id}/verify-{batch-id}.md`
> Format: one line per URL: `| {company} | {role_title} | {url} | LIVE or DEAD | {notes} |`
>
> Stop your browse-multi instance when done.

After all verification agents complete:
- LIVE listings → keep as **Active** (false alarm from the careers page scan)
- DEAD listings → confirm as **Possibly Closed**

### Phase 5: WRITE

Write the updated `.md` file in place. Use this standardized format:

```markdown
# {title from config}

*Last refreshed: {today's date}*
*Config: {relative path to .yaml}*
*Profile: {one-line summary from config}*

## Active Roles

| Status | Company | Role Title | Level | Team/Focus | Location | Salary | Link |
|--------|---------|-----------|-------|------------|----------|--------|------|
| **New** | ... | ... | ... | ... | ... | ... | [Apply](...) |
| Active | ... | ... | ... | ... | ... | ... | [Apply](...) |

## Near Misses

*Roles that partially match the profile but fall outside the target criteria. Included for visibility.*

| Status | Company | Role Title | Level | Team/Focus | Location | Salary | Link | Why Near-Miss |
|--------|---------|-----------|-------|------------|----------|--------|------|---------------|

## Possibly Closed

*Roles not found in the most recent careers page scan and confirmed unreachable at their direct link. Will be marked Closed if still absent on next refresh.*

| Company | Role Title | Level | Location | Salary | Link | Last Seen |
|---------|-----------|-------|----------|--------|------|-----------|

## Closed

*Roles that were Possibly Closed on a prior run and still not found.*

| Company | Role Title | Level | Location | Link | Last Seen |
|---------|-----------|-------|----------|------|-----------|

## Companies With No Matching Roles

*Companies in the config that had no roles matching the profile.*

- **{Company}** — [Careers page]({url}). {Note if page was unreachable.}

## Refresh Summary

- **New roles found:** X
- **Active (confirmed):** Y
- **Possibly Closed:** Z
- **Closed:** W
- **Companies checked:** N
- **Companies unreachable:** M
```

### Phase 6: CLEANUP

Delete the `temp/refresh-job-openings/{run-id}/` directory. The `.md` file and the persistent `.json` are the durable outputs — temp files are intermediate artifacts. Do NOT delete the `.json` file next to the `.md` — it persists across sessions to avoid reparsing.

## Compaction Safety

- All intermediate state goes to `temp/refresh-job-openings/{run-id}/` on disk
- Each agent writes its own output file — no results held in context
- The diff and verification phases read from disk, not from agent output
- If context is compacted mid-run, the coordinator can resume by reading the temp directory state

## Important Notes

- **One browse-multi instance per company agent.** Never share instances.
- **Always use browse-multi for careers pages** — WebFetch fails on JS-rendered ATS pages (Greenhouse, Ashby, Lever, Workday).
- **Never report "0 roles" with confidence** when a page might have failed to render. Mark as unreachable instead.
- **Fuzzy title matching is critical.** Companies rename roles between postings. "Senior Product Manager" and "Sr. Product Manager" are the same role. "GPM" and "Group Product Manager" are the same level.
- **The companion .yaml is required.** The skill will not guess which companies to check.
- **First run migration:** If the existing `.md` file doesn't have a Status column, all existing listings are treated as Active. The first run adds status tracking.

## Hard Rule: Careers Pages Only

**Sub-agents must ONLY browse the company's actual careers/jobs page.** Do NOT:
- Search Google for blog posts, announcements, or news about the company's hiring
- Search LinkedIn for people with specific titles at the company
- Browse third-party job boards (Indeed, Glassdoor) as a primary source
- Read blog posts, press releases, or Twitter for hiring signals

The skill follows `/find-job-openings`, which is explicit: navigate to the careers page, use their search/filter, extract matching roles, done. Indirect searching wastes agent time and produces unreliable data. If the careers page doesn't show a role, it's not there — don't go hunting for it elsewhere.

## Lessons Learned

- **Careers pages only.** Early runs wasted agent time searching Google, LinkedIn, and blog posts. The skill and `/find-job-openings` are both clear: go to the careers page, browse roles, extract matches. Indirect searching produces unreliable data.
- **browse-multi defaults to headed (visible), not headless.** Launching 38 agents simultaneously each opened a visible Chromium window. You MUST pass `headed: false` to `browse_start` for background agent work.
- **Persist parsed JSON alongside the .md file.** Save as `{basename}.json` next to the `.md` file, keyed by `last_refreshed` date. Next run checks for this file first and skips reparsing if current.
- **Validate apply links.** Agents sometimes write generic board URLs (e.g., `jobs.ashbyhq.com/company`) instead of role-specific URLs. Mandatory link validation via ATS APIs catches these.

## Changelog

| Date | Change |
|------|--------|
| 2026-03-31 | Initial version. Companion .yaml config, parallel browse-multi agents, 4-status state machine, verification round for possibly-closed roles. |
| 2026-04-02 | Added "Careers Pages Only" hard rule. |
| 2026-04-06 | browse-multi `headed: false` required. Persistent JSON state. Link validation via ATS APIs. |
| 2026-04-07 | Genericized for public release as part of the job-search plugin. |
