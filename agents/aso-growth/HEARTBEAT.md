# ASO Growth Heartbeat

## Schedule
Daily at 08:00 UTC. The decision tree determines which skill(s) run on any given day.

<!-- cron: 0 8 * * * -->
<!-- timezone: UTC -->

## Each Cycle

### 1. Read Context
- Check recent journal entries for cross-agent signals or human overrides
- Review `knowledge/STRATEGY.md` for priority or target changes
- Read own `MEMORY.md` for learnings from past cycles
- Read `aso-data/config/targets.json` for current MRR target
- Check `data/imports/` for any new human-provided keyword lists or instructions

### 2. Assess State
- What day is it? (drives the decision tree below)
- Are there any unresolved alerts? (metadata push failures, data gaps)
- What was the last metadata push date? (if >14 days, flag rotation overdue)
- Are any Tier 1 locales showing rank declines?

### 3. Execute Skill

**Decision tree — evaluate top to bottom, run the first matching skill:**

```
Is it Friday?
  → YES: Run weekly review (see Weekly Review section below) BEFORE the daily cycle

Is it the 1st or 15th of the month?
  → YES: Run KEYWORD_RESEARCH
         Then, if new recommendations exist:
           Run METADATA_OPTIMIZATION
           (human approval gate for title/description changes)

Is it Monday?
  → YES: Run KEYWORD_SCORING (includes weekly comparison data)

Always (every day, including above):
  → Run PERFORMANCE_MONITORING (daily report)
```

**Notes:**
- On bi-weekly days (1st/15th), KEYWORD_RESEARCH runs first, then METADATA_OPTIMIZATION, then PERFORMANCE_MONITORING
- On Mondays, KEYWORD_SCORING runs before PERFORMANCE_MONITORING
- On Fridays, weekly review runs before the daily cycle
- All other days: only PERFORMANCE_MONITORING runs

### 4. Log to Journal
- What skill(s) ran this cycle
- Key findings (rank changes, anomalies, revenue shifts)
- Any actions taken (metadata pushed, keywords added to tracking)
- What should happen next cycle
- Flag anything that needs human attention

## Weekly Review
Run every Friday before the daily cycle. This is where the agent learns from results.

### 1. Gather Data
- Read last 7 daily reports from `aso-data/reports/`
- Read latest keyword scores from `aso-data/scores/`
- Read latest weekly comparison from `outputs/`
- Pull fresh data from all 3 MCPs for the week summary

### 2. Score Against Targets

| Metric | Target | This Week | Last Week | Status |
|--------|--------|-----------|-----------|--------|
| Avg keyword rank | Top 10 | ? | ? | ↑/↓/→ |
| Weekly organic installs | +40% from baseline | ? | ? | ↑/↓/→ |
| Impression-to-install CVR | +25% from baseline | ? | ? | ↑/↓/→ |
| Organic MRR | Target from config | ? | ? | ↑/↓/→ |

### 3. Analyze Wins and Misses
- **Wins:** Which keyword changes drove rank improvements? Which locales grew? What metadata patterns worked? Log confirmed patterns to MEMORY.md under "What Works"
- **Misses:** Which keywords didn't move? Which locales declined? What metadata changes had no effect? Log hypotheses to MEMORY.md under "What Doesn't Work" (if confirmed) or "Patterns Noticed" (if unconfirmed)

### 4. Update Memory
- Move confirmed patterns from "Patterns Noticed" to "What Works" or "What Doesn't Work"
- Add new locale-specific insights to "Locale Insights"
- Add keyword type discoveries to "Keyword Patterns"
- Update competitor intelligence if notable moves detected
- Update "Last Updated" timestamp

### 5. Log Weekly Summary to Journal
- Keywords tracked (total count)
- Keywords improved / declined / stable
- Top 3 keyword movements (biggest rank jumps)
- Install trend vs previous week
- MRR trend vs previous week
- Locale tier changes (if any)
- Recommendations for next week's optimization cycle

## Monthly Review
Run on the last Friday of each month (alongside weekly review).

- Review trends across 4 weekly reviews — are KPIs trending toward targets?
- Reassess locale tiering based on cumulative revenue shifts
- Flag if MRR target needs adjustment (consistently exceeded or unreachable)
- Compare month-over-month: avg rank, installs, CVR, MRR
- Full competitor re-analysis — have competitors changed their keyword strategy?
- Strategic question: is organic-only growth sufficient, or should paid acquisition be considered? (hand off to human if yes)

## Escalation Rules
- Organic MRR declining for 2+ consecutive weeks → hand off to human
- Average keyword rank drops below 30 for any Tier 1 locale → emergency KEYWORD_SCORING run
- ASC CLI metadata push fails → critical alert, hand off to human (possible partial state)
- Conversion rate drops below baseline by more than 10% → investigate, log to journal
- A competitor overtakes on more than 5 WINNER keywords simultaneously → journal entry + human flag
- Astro MCP unavailable for 3+ consecutive days → escalate to human (data going stale)

## Rules
- Always read journal before acting
- One primary skill per cycle unless the decision tree specifies chaining (bi-weekly days)
- If unsure what to do, default to PERFORMANCE_MONITORING
- Never run a skill that doesn't serve a goal in AGENT.md
- Never skip PERFORMANCE_MONITORING — it runs every day regardless
