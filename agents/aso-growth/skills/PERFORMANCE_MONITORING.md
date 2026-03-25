# Skill: Performance Monitoring

## Purpose
Collect daily performance data from Astro MCP, Mixpanel MCP, and RevenueCat MCP to produce actionable daily and weekly reports across all 4 KPIs.

## Serves Goals
- Improve keyword rankings (track rank changes)
- Grow organic installs (track install volume)
- Increase conversion rate (track CVR)
- Grow organic MRR (track revenue)

## Inputs
- Previous daily reports from `aso-data/reports/daily_report_*.json`
- `aso-data/config/locales.json` — active locales for locale-level reporting
- `aso-data/config/targets.json` — MRR target and thresholds
- `MEMORY.md` — known patterns to watch for

## Process

### Daily Report (every cycle)
1. Call Astro MCP `get_app_keywords` for all tracked keywords — current ranks
2. Call Astro MCP `get_historical_rankings` — compare today vs 7 days ago
3. Call Mixpanel MCP for: DAU, new organic installs (today vs 7-day avg), onboarding completion rate, key conversion events (trial_started, subscription_started)
4. Call Mixpanel MCP for retention: D1, D7, D30 cohorts
5. Call RevenueCat MCP for: current MRR, active subscriber count, trial-to-paid conversion rate, churn rate, revenue by country
6. Compute daily deltas vs previous day and vs 7-day rolling average
7. Flag anomalies:
   - Any keyword moved more than 5 positions (up or down)
   - Any locale where installs changed more than 20%
   - MRR dropped day-over-day
   - Churn rate spiked above baseline + 2 standard deviations
8. Save structured data to `aso-data/reports/daily_report_{date}.json`
9. Write markdown report to `outputs/YYYY-MM-DD_aso-growth_daily-report.md`

### Weekly Comparison (Monday cycles)
10. Read last 7 daily reports from `aso-data/reports/`
11. Compare this week vs last week across all KPIs:
    - Total keywords tracked, improved, declined
    - Keywords entered top 10 / dropped out of top 50
    - Install-to-keyword correlation: which keyword improvements drove install growth?
    - MRR delta week-over-week
    - Organic install → trial → paid funnel comparison
12. Generate action items:
    - Keywords to double down on (improving + high potential)
    - Keywords to replace (not moving after 2+ weeks)
    - Locales to re-optimize (declining installs)
    - Metadata changes to test next cycle
13. Write weekly comparison to `outputs/YYYY-MM-DD_aso-growth_weekly-comparison.md`

## Fallback
- If Astro MCP is down: produce partial report with `[ASO DATA UNAVAILABLE]` markers, use cached ranks from last daily report
- If Mixpanel MCP is down: produce partial report with `[ANALYTICS DATA UNAVAILABLE]` markers
- If RevenueCat MCP is down: produce partial report with `[REVENUE DATA UNAVAILABLE]` markers
- Never skip the report entirely — a partial report is better than none
- Log any data gaps to journal for visibility

## Outputs
- `aso-data/reports/daily_report_{date}.json` — structured daily data (JSON)
- `outputs/YYYY-MM-DD_aso-growth_daily-report.md` — human-readable daily report (markdown)
- `outputs/YYYY-MM-DD_aso-growth_weekly-comparison.md` — weekly comparison (markdown, Mondays only)

Daily report markdown structure:
```markdown
# ASO Daily Report — {date}

## Keyword Rankings (Astro)
- Keywords improved: [list with old → new rank]
- Keywords declined: [list with old → new rank]
- New rankings entered: [list]
- Average rank change: +/- N

## User Analytics (Mixpanel)
- DAU: X (trend: ↑/↓ Y%)
- Organic installs: X (trend: ↑/↓ Y%)
- Trial start rate: X%
- Conversion rate: X%

## Revenue (RevenueCat)
- MRR: $X (target: $Xk)
- MRR growth: +$X this week
- Active subs: X
- Trial conversion: X%
- Churn: X%
- Top revenue locales: [ranked list]

## Anomalies
- [any flagged items from step 7]
```

## Quality Bar
- Report must include data from all 4 KPI dimensions (or explicit unavailability markers)
- No report without at least one data source responding
- Every anomaly must include the threshold that triggered it
- Weekly comparison must include actionable recommendations (not just data)

## Tools
- Astro MCP: `get_app_keywords`, `get_historical_rankings`, `search_rankings`
- Mixpanel MCP: DAU queries, funnel analysis, retention cohorts
- RevenueCat MCP: MRR overview, subscriber details, revenue by country

## Integration
- Feeds into KEYWORD_SCORING — daily rank data is the primary input for scoring
- Feeds into weekly review — weekly comparison drives MEMORY.md updates
- Anomaly flags may trigger escalation per HEARTBEAT.md escalation rules
