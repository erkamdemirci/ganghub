# Skill: Keyword Research

## Purpose
Research and identify high-opportunity keywords across all supported locales using Astro MCP and competitor analysis.

## Serves Goals
- Improve keyword rankings
- Grow organic installs

## Inputs
- `aso-data/config/locales.json` — active locale list with tier classification
- `aso-data/config/competitors.json` — competitor app IDs to analyze
- `aso-data/baseline/current_keywords_*.json` — most recent baseline snapshot
- `aso-data/scores/keyword_scores_*.json` — latest keyword scores (if available)
- `knowledge/STRATEGY.md` — current priorities and MRR targets
- `knowledge/AUDIENCE.md` — user segments and language patterns
- `MEMORY.md` — proven keyword patterns and locale insights

## Process
1. Read `aso-data/config/locales.json` for the active locale list and tier classification
2. Read `aso-data/config/competitors.json` for tracked competitor app IDs
3. Call Astro MCP `list_apps` to get current app ID and keyword count
4. Call Astro MCP `get_app_keywords` to export all current keywords with rank, popularity, difficulty, and rank change — save to `aso-data/baseline/current_keywords_{date}.json`
5. For each **Tier 1** locale: call Astro MCP `search_rankings` with category-relevant seed terms — find top 50 keywords by popularity where difficulty < 60
6. For each **Tier 2** locale (if this is a rotation cycle): same as step 5
7. For each locale researched: identify top 5 competitors via `search_rankings`, then call `get_app_keywords` on each competitor to find keywords they rank for that we don't track
8. Cross-reference findings with `MEMORY.md` — exclude known anti-patterns, boost known winners
9. Score each candidate: `opportunity = popularity * 0.5 + (100 - difficulty) * 0.5` (pre-tracking score, before rank data exists)
10. Save per-locale results to `aso-data/research/{locale}_keyword_opportunities_{date}.json`
11. Save competitor analysis to `aso-data/research/{locale}_competitor_analysis_{date}.json`
12. Generate recommended keywords list: `aso-data/research/{locale}_recommended_keywords_{date}.json`
13. Write markdown summary to `outputs/YYYY-MM-DD_aso-growth_keyword-research.md`

## Fallback
- If Astro MCP is unavailable: log to journal, use last cached research from `aso-data/research/`, mark output as `[STALE DATA]`
- If a specific locale fails: skip it, note in output, continue with remaining locales
- If competitor app data is unavailable: proceed with keyword research only, flag competitor gap in output

## Outputs
- `aso-data/baseline/current_keywords_{date}.json` — snapshot of all current keywords (JSON)
- `aso-data/research/{locale}_keyword_opportunities_{date}.json` — per-locale opportunities (JSON)
- `aso-data/research/{locale}_competitor_analysis_{date}.json` — per-locale competitor data (JSON)
- `aso-data/research/{locale}_recommended_keywords_{date}.json` — prioritized recommendations (JSON)
- `outputs/YYYY-MM-DD_aso-growth_keyword-research.md` — human-readable summary (markdown)

JSON format per locale:
```json
{
  "locale": "us",
  "date": "2026-03-25",
  "app_id": "...",
  "opportunities": [
    {
      "keyword": "...",
      "popularity": 45,
      "difficulty": 22,
      "current_rank": null,
      "competitor_ranks": { "competitor_app_id": 3 },
      "opportunity_score": 61.5,
      "priority": "high"
    }
  ]
}
```

## Quality Bar
- Minimum 20 keyword candidates per Tier 1 locale
- Every candidate must have both popularity and difficulty scores
- No duplicate keywords across title/subtitle/keyword field within a locale
- Every recommendation must include at least one competitor data point or trend signal
- Output must note which locales were skipped and why

## Tools
- Astro MCP: `list_apps`, `get_app_keywords`, `search_rankings`

## Integration
- Feeds into METADATA_OPTIMIZATION — recommended keywords become the input for metadata building
- Feeds into KEYWORD_SCORING — new keywords are added to tracking for future scoring cycles
- Reads from KEYWORD_SCORING — avoids recommending keywords already categorized as UNDERPERFORMER
