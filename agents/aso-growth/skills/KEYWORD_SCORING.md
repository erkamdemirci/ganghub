# Skill: Keyword Scoring

## Purpose
Score all tracked keywords using a composite formula, categorize them, tier locales by revenue, and recommend keyword rotations for the next optimization cycle.

## Serves Goals
- Improve keyword rankings
- Grow organic installs
- Grow organic MRR

## Inputs
- `aso-data/reports/daily_report_*.json` — last 7+ days of daily performance data
- `aso-data/baseline/current_keywords_*.json` — current keyword baseline
- `aso-data/scores/keyword_scores_*.json` — previous scores (for trend comparison)
- RevenueCat MCP — revenue by country (for locale tiering)
- `aso-data/config/locales.json` — active locales
- `MEMORY.md` — known patterns about keyword performance

## Process
1. Read daily reports from `aso-data/reports/` for the last 7 days minimum
2. Read current keyword baseline from `aso-data/baseline/`
3. For each tracked keyword, compute composite score:
   ```
   score = popularity * 0.4 + (100 - difficulty) * 0.3 + rank_improvement * 0.3
   ```
   Where `rank_improvement` = (previous_rank - current_rank), capped at 0-100 range
4. Categorize each keyword:
   - **WINNER** (score >= 70 AND rank improving or stable in top 10): Keep, protect — never remove
   - **POTENTIAL** (score >= 50 AND rank improving): Optimize placement — consider moving to subtitle or title
   - **UNDERPERFORMER** (score < 40 OR rank declining for 2+ consecutive weeks): Replace in next optimization cycle
   - **NEW_OPPORTUNITY** (not yet tracked, discovered via research, estimated score >= 50): Add in next cycle
5. Call RevenueCat MCP for revenue by country — tier locales:
   - **Tier 1** (top 5 revenue locales): Optimize aggressively every cycle
   - **Tier 2** (locales 6-15 by revenue): Optimize on rotation (every other cycle)
   - **Tier 3** (remaining locales): Optimize quarterly
6. Update `aso-data/config/locales.json` with current tier assignments if changed
7. Generate rotation recommendations:
   - Replace each UNDERPERFORMER with the highest-scoring NEW_OPPORTUNITY or POTENTIAL keyword
   - Never remove WINNER keywords under any circumstances
   - Flag if last metadata update was 14+ days ago (rotation overdue)
8. Compare scores to previous scoring cycle — flag any keyword that changed category
9. Save scores to `aso-data/scores/keyword_scores_{date}.json`
10. Write markdown summary to `outputs/YYYY-MM-DD_aso-growth_keyword-scores.md`

## Fallback
- If less than 7 days of data: produce scores with `[INSUFFICIENT DATA — {N} DAYS AVAILABLE]` flag, skip rotation recommendations
- If RevenueCat is unavailable: use previous tier assignments from `aso-data/config/locales.json`, note `[TIERS FROM CACHED DATA]`
- If no previous scores exist (first run): score all keywords but skip category change analysis

## Outputs
- `aso-data/scores/keyword_scores_{date}.json` — per-keyword scores and categories (JSON)
- `outputs/YYYY-MM-DD_aso-growth_keyword-scores.md` — human-readable score summary (markdown)

Score JSON format:
```json
{
  "date": "2026-03-25",
  "locale_tiers": {
    "tier_1": ["us", "gb", "de", "jp", "au"],
    "tier_2": ["fr", "ca", "br", "kr", "es"],
    "tier_3": ["...remaining..."]
  },
  "keywords": [
    {
      "keyword": "...",
      "locale": "us",
      "popularity": 45,
      "difficulty": 22,
      "current_rank": 8,
      "rank_improvement": 12,
      "score": 72.4,
      "category": "WINNER",
      "previous_category": "POTENTIAL",
      "recommendation": "keep"
    }
  ],
  "rotation_recommendations": [
    {
      "locale": "us",
      "remove": { "keyword": "old-keyword", "score": 28, "category": "UNDERPERFORMER" },
      "add": { "keyword": "new-keyword", "estimated_score": 55, "category": "NEW_OPPORTUNITY" }
    }
  ]
}
```

## Quality Bar
- Every keyword must have all 3 scoring components (popularity, difficulty, rank_improvement)
- No keyword categorized without at least 7 days of ranking data (unless flagged)
- Rotation recommendations must preserve all WINNER keywords — zero exceptions
- Locale tiers must be based on actual revenue data (not assumptions)
- Score summary must include category change highlights (promoted/demoted keywords)

## Tools
- Astro MCP: `get_app_keywords` (current rankings for scoring)
- RevenueCat MCP: revenue by country (locale tiering)

## Integration
- Receives from PERFORMANCE_MONITORING — uses daily rank data as primary scoring input
- Feeds into METADATA_OPTIMIZATION — rotation recommendations drive the next metadata push
- Feeds into KEYWORD_RESEARCH — UNDERPERFORMER keywords signal gaps to research
