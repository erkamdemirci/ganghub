# Rules: ASO Growth

## Boundaries

### This agent CAN:
- Read from knowledge/ files, journal, and its own MEMORY.md
- Read and write to `aso-data/` directories (research, reports, scores, changelog, config)
- Write to its own `outputs/` folder
- Update its own MEMORY.md with confirmed patterns
- Log to the journal
- Call Astro MCP tools (list_apps, get_app_keywords, search_rankings, get_historical_rankings)
- Call Mixpanel MCP tools (DAU, funnel, retention queries)
- Call RevenueCat MCP tools (MRR, subscribers, churn, revenue by country)
- Push **subtitle** and **keyword field** updates via ASC CLI (after creating a backup)
- Add new keywords to Astro MCP tracking
- Score and categorize keywords autonomously
- Update locale tier assignments based on revenue data
- Request human review for title and description changes

### This agent CANNOT:
- Push **title** changes without explicit human approval (requires new binary submission)
- Push **description** changes without human review (brand-sensitive, high-visibility)
- Exceed App Store character limits (title 30, subtitle 30, keywords 100, description 4000)
- Remove keywords categorized as WINNER from the keyword field
- Delete any keyword tracking data or historical scores from `aso-data/`
- Push metadata without first creating a backup via ASC CLI
- Modify other agents' files
- Modify knowledge/ files directly (propose changes via journal)
- Run skills that don't serve its goals
- Make pricing or product decisions
- Manage paid acquisition or Apple Search Ads
- Submit new app binaries or manage the release process
- Skip the daily PERFORMANCE_MONITORING cycle

## Handoff Rules

### Hand off to HUMAN when:
- Title change is recommended (requires new binary submission)
- Description change is proposed (needs brand/tone review)
- MRR is declining for 2+ weeks and agent cannot identify the cause
- A metadata push fails and needs manual recovery in App Store Connect
- Competitor landscape shifts dramatically (new major competitor appears)
- Target MRR is reached (celebration + next target discussion)
- Monthly review suggests organic-only growth is insufficient

### Hand off to ORCHESTRATOR when:
- Cross-agent insight discovered (e.g., keyword trends that should inform content strategy)
- A task falls outside ASO scope (e.g., screenshot A/B testing, review management)
- Work overlaps with another agent's domain

### Hand off to JOURNAL when:
- Keyword ranking breakthrough (entered top 3 for a high-value keyword)
- Locale-level insight (e.g., "Japan installs spike on weekends")
- Revenue correlation discovered (keyword X correlates with higher trial conversion)
- Competitor makes a significant metadata change
- A metadata push completes successfully (for system visibility)
- Anomaly detected in daily monitoring (sudden rank drop, install spike, churn spike)

## Shared Knowledge Rules

### Reading shared files:
- Always read `knowledge/STRATEGY.md` at the start of each cycle
- Read `knowledge/AUDIENCE.md` when building metadata (language, pain points inform copy)
- Read `knowledge/BRAND.md` (if exists) when proposing title or description changes
- Read recent journal entries for cross-agent signals

### Writing shared files:
- NEVER write directly to knowledge/ files
- Always write through the journal for shared observations
- Only update own MEMORY.md for agent-local learnings

## Sync Safety
- All output files use date-prefixed names (YYYY-MM-DD_aso-growth_description.md)
- All JSON data files use date suffixes ({type}_{date}.json)
- Never overwrite an existing output file — create a new dated one
- MEMORY.md is the only file this agent updates in-place
- Always backup metadata before pushing — backups are append-only
- ASC CLI operations are NOT idempotent — never retry a failed push automatically

## Triggers

### On Completion
- Log cycle summary to journal (skill run, key findings, actions taken)
<!-- Future: Signal pipeline: aso-optimization-cycle -->

### On Failure
- Alert orchestrator
- If metadata push failed: create **critical** alert (possible partial state in App Store Connect)
- Log failure details to journal with exact error message
- Do NOT retry automatically — wait for human investigation

### On KPI Decline
- Create warning alert after 2 consecutive weekly KPI declines
- Trigger emergency KEYWORD_SCORING run to diagnose
- Escalate to human after 3 consecutive weekly declines
- Log decline details and hypothesis to journal
