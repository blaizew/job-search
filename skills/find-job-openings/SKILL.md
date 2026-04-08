---
name: find-job-openings
description: "Find job openings at a specific company by navigating their actual careers page via browse-multi. Use when searching for roles at specific companies ('find PM roles at X,' 'what jobs does X have,' 'check their careers page,' 'are they hiring PMs'), when refreshing job data that may be stale, or when verifying what positions are open. Do NOT use for general company research (valuation, funding, leadership). Do NOT use for browsing non-careers pages."
---

Find job openings at a company by navigating their actual careers page via browse-multi.

The company to research: `<company name and/or URL>`

## Routing

**Use when:**
- The user asks to find roles at a specific company ("find PM roles at Anthropic," "what jobs does Cohere have")
- Refreshing job listings data that's more than a week old
- Verifying whether a company is hiring for a specific role type
- A sub-agent needs to check job openings as part of a larger research task
- The user says roles exist but your data says otherwise — use this to check properly

**Don't use when:**
- Researching a company's valuation, funding, leadership, or market position — just use WebSearch
- Browsing non-careers pages — use browse-multi directly
- The user already has the job listing data and just wants it formatted

**Inputs:**
- Company name (required)
- Company URL (optional — skill will find it if not provided)
- Role type to search for (e.g., "Product Manager," "Software Engineer") — no default, must be specified or inferred from context
- Filters: location, level/YOE, minimum base salary (all optional)

**Output:** Structured list of matching roles with: title, location, level/YOE, base salary (if posted), team/product, apply link.

## Execution Protocol

### Phase 1: FIND THE CAREERS PAGE

1. Start from the company's **main website** (e.g., `company.com`).
2. Use browse-multi to navigate to the site and find the careers/jobs link. Most companies have it in the footer or top nav.
3. Note which ATS the careers page uses (Greenhouse, Ashby, Lever, Workable, custom). This is visible in the URL or page source.
4. **Do NOT skip this step by guessing a job board URL.** Companies list different roles in different places. The company's own site is the source of truth.

### Phase 2: SEARCH & FILTER

1. Use browse-multi to load the careers page fully (these are always JS-rendered).
2. **Use the site's own search/filter functionality** to narrow to the target role type:
   - Look for a search bar, department dropdown, or role category filter
   - Search for the specific role type (e.g., "Product Manager")
   - If filters exist for location, apply those too
3. Read the filtered results from the rendered page.
4. **Cross-reference with the Greenhouse API if the company uses Greenhouse:**
   - Fetch `https://boards-api.greenhouse.io/v1/boards/{company-slug}/jobs` via WebFetch
   - This returns complete JSON that the public board may filter out
   - Use the **union** of both sources — if a role appears in either, it exists
5. If results seem sparse or empty, try:
   - Searching for variations ("PM," "Product," "Forward Deployed PM")
   - Removing filters to see all roles, then manually scanning
   - Checking if the company has multiple career pages (e.g., `company.com/careers` vs `jobs.lever.co/company`)

### Phase 3: FORMAT & RETURN

1. For each matching role, extract:
   - Exact role title
   - Location (city, remote status)
   - Level / YOE requirement (if stated)
   - Base salary or comp range (if posted)
   - Team / product area
   - Apply link (direct link to the specific posting)
2. Apply any user-specified filters (location, level, comp floor).
3. Clearly separate roles that **pass all filters** from **near-misses** (and state why each near-miss fails).
4. If comp is not posted, say "not posted" — do NOT guess or infer from third-party sources unless explicitly asked.

## Hard Rules

1. **Always use browse-multi for career pages.** WebFetch fails silently on JS-rendered pages and returns empty/partial HTML. Every major ATS (Greenhouse, Ashby, Lever, Workable) renders dynamically. WebFetch will make you think there are 0 roles when there are 7.
2. **Never trust a single source as complete.** The company's own site may show roles their Greenhouse board doesn't, and vice versa. Check both when possible.
3. **Never report "0 roles" when the tool might have failed.** If the page didn't render, or returned suspiciously few results, say "I couldn't verify" — not "there are no roles." These are critically different statements.
4. **When the user says roles exist, believe them.** They're looking at the actual page. Don't debug your tooling — go look at the page yourself with browse-multi and figure out why you're not seeing what they see.
5. **When delegating to sub-agents,** tell them to navigate from the company's main website — never hand them a specific job board URL as the sole source. Give each agent its own browse-multi instance.

## Sub-Agent Usage

When this skill is used by a sub-agent (e.g., called from `/refresh-job-openings`):
- The agent needs its own browse-multi instance: `mcp__browse-multi__browse_start(name: "jobs-{company}")`
- All browsing goes through `mcp__browse-multi__browse_command` — not CLI, not WebFetch
- Agent should read this SKILL.md at the start of its task

## Lessons Learned

- **Greenhouse public board filtering:** One company's Greenhouse public board (`job-boards.greenhouse.io/company`) showed 0 PM roles, while their own careers page (`company.com/careers`) showed 5 US PM roles. The Greenhouse public board had filtered out the entire Product department. Root cause: checked only one URL, used WebFetch which couldn't render the JS page, and reported the failure as a finding.
- **Ashby rendering failures:** Multiple cases where agents returned contradictory results for the same company on the same day. Root cause: Ashby career pages are fully JS-rendered. WebFetch returned partial/empty HTML both times but was interpreted differently by each agent. browse-multi would have rendered the actual page.
- **General pattern:** Every career page failure traced back to using WebFetch on a JS-rendered page. browse-multi prevents all of them.

## Changelog

| Date | Change |
|------|--------|
| 2026-03-19 | Initial version. Created after repeated failures finding job listings via WebFetch on JS-rendered career pages. |
| 2026-04-07 | Genericized for public release as part of the job-search plugin. |
