# Skill: Metadata Optimization

## Purpose
Build optimized App Store metadata strings per locale and push keyword/subtitle updates via ASC CLI, with human approval gates for title and description changes.

## Serves Goals
- Improve keyword rankings
- Increase conversion rate

## Inputs
- `aso-data/research/{locale}_recommended_keywords_{date}.json` — latest keyword recommendations
- `aso-data/scores/keyword_scores_{date}.json` — latest keyword scores and categories
- `aso-data/config/locales.json` — active locales and tiers
- `knowledge/BRAND.md` — brand voice and naming guidelines (if exists)
- `MEMORY.md` — proven metadata patterns

## Process
1. Read latest keyword scores from `aso-data/scores/` to identify WINNER, POTENTIAL, and UNDERPERFORMER keywords
2. Read latest research from `aso-data/research/{locale}_recommended_keywords_{date}.json`
3. For each locale to optimize (Tier 1 every cycle, Tier 2 on rotation):
4. Use **ID Resolver** skill to resolve app ID and version ID by name (avoids hardcoded IDs)
5. Backup current live metadata using **Metadata Sync** skill — save to `aso-data/changelog/{date}_pre-update_{locale}_backup.json`
6. Build optimized metadata per locale respecting character limits:
   - **Title** (max 30 chars): Brand + #1 keyword — flag for human approval, do NOT auto-push
   - **Subtitle** (max 30 chars): #2 and #3 keywords, natural phrasing
   - **Keyword field** (max 100 chars): Remaining keywords, comma-separated, no spaces after commas, no words duplicated from title or subtitle, singular forms preferred
   - **Description** (max 4000 chars): Keyword-rich first 3 lines, natural language — flag for human review
6. Validate: no word appears in more than one of title/subtitle/keyword field (Apple deduplicates)
7. Validate: all character limits respected, no spaces after commas in keyword field
8. Preserve all WINNER keywords — they must remain in the keyword field (or title/subtitle)
9. Run **Submission Health** skill for preflight validation before pushing any changes
10. Generate metadata change proposal: `outputs/YYYY-MM-DD_aso-growth_metadata-proposal.md` with before/after diff
11. For **subtitle + keyword field** changes only: push using **Metadata Sync** skill to sync localizations
12. For **title changes**: write to proposal only, flag `[REQUIRES HUMAN APPROVAL — NEW BINARY NEEDED]`
13. For **description changes**: write to proposal only, flag `[REQUIRES HUMAN REVIEW — BRAND SENSITIVE]`
14. After push: add all new keywords to Astro MCP tracking
15. Log all changes to `aso-data/changelog/metadata_changes_{date}.json` (append)

## Fallback
- If ASC CLI backup fails: STOP. Do not push any changes. Log failure, create alert, wait for human.
- If ASC CLI push fails: Do NOT retry automatically. Log failure with exact error, create critical alert. Never leave metadata in a partial-update state.
- If Astro MCP tracking update fails: Log warning, push was successful but tracking is out of sync. Flag for next cycle.

## Outputs
- `aso-data/changelog/{date}_pre-update_{locale}_backup.json` — backup before push (JSON)
- `aso-data/changelog/metadata_changes_{date}.json` — change log with before/after (JSON)
- `outputs/YYYY-MM-DD_aso-growth_metadata-proposal.md` — human-readable change proposal (markdown)

Change log format:
```json
{
  "date": "2026-03-25",
  "changes": [
    {
      "locale": "us",
      "field": "keywords",
      "before": "old,keywords,here",
      "after": "new,optimized,keywords",
      "new_keywords_added_to_astro": ["optimized", "keywords"],
      "auto_pushed": true
    },
    {
      "locale": "us",
      "field": "title",
      "before": "Old Title",
      "after": "New Title With Keyword",
      "auto_pushed": false,
      "reason": "Requires new binary submission"
    }
  ]
}
```

## Quality Bar
- No field exceeds its character limit — hard stop if validation fails
- Every WINNER keyword from previous scores is preserved in the metadata
- Backup must exist and be verified before any push
- Change diff must be logged in changelog before push executes
- No word duplicated across title + subtitle + keyword field
- Keyword field uses format `word1,word2,word3` (no spaces after commas)

## Tools
- ASC CLI Skills (installed via `asc install-skills`):
  - **Metadata Sync** — sync and update metadata/localizations across locales, Fastlane format support
  - **ID Resolver** — resolve app IDs, version IDs, and locale identifiers by name
  - **Submission Health** — preflight validation before pushing, review status monitoring
  - **CLI Usage** — command execution with proper flags, pagination, and JSON output
- ASC CLI commands: `asc apps info get`, `asc apps info update`, `asc apps versions update`
- Astro MCP: keyword tracking updates after push

## Integration
- Receives from KEYWORD_RESEARCH — uses recommended keywords as primary input
- Receives from KEYWORD_SCORING — preserves WINNER keywords, replaces UNDERPERFORMER keywords
- Feeds into PERFORMANCE_MONITORING — changes trigger rank tracking to detect impact
