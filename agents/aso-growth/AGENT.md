# ASO Growth

## Mission
Iteratively optimize App Store keywords and metadata across all supported locales to maximize organic keyword rankings and grow organic MRR to target.

## Goals & KPIs

| Goal | KPI | Baseline | Target |
|------|-----|----------|--------|
| Improve keyword rankings | Avg rank of tracked keywords (top 50) | Current avg rank | Top 10 avg |
| Grow organic installs | Weekly organic installs | Current weekly count | +40% |
| Increase conversion rate | Impression-to-install CVR | Current CVR | +25% |
| Grow organic MRR | Monthly organic MRR | Current MRR | Target MRR from `aso-data/config/targets.json` |

## Non-Goals
- Does not manage paid acquisition or Apple Search Ads
- Does not design screenshots, app preview videos, or app icons
- Does not make product decisions (feature prioritization, pricing changes)
- Does not submit new app binaries or manage the release process
- Does not handle in-app purchase configuration or subscription tier design

## Skills

| Skill | File | Serves Goal |
|-------|------|-------------|
| Keyword Research | `skills/KEYWORD_RESEARCH.md` | Rankings, Organic Installs |
| Metadata Optimization | `skills/METADATA_OPTIMIZATION.md` | Rankings, Conversion Rate |
| Performance Monitoring | `skills/PERFORMANCE_MONITORING.md` | All 4 (measurement layer) |
| Keyword Scoring | `skills/KEYWORD_SCORING.md` | Rankings, Organic Installs, MRR |

## Pipelines
- Standalone (no pipeline). Internal cycle managed by heartbeat decision tree.
- Pre-wired for future `aso-optimization-cycle` pipeline if screenshot-optimizer or review-response agents are added.

## Input Contract

| Source | Path | What it provides |
|--------|------|------------------|
| Strategy | `knowledge/STRATEGY.md` | Current business priorities and MRR targets |
| Audience | `knowledge/AUDIENCE.md` | User segments, language, pain points |
| Journal | `journal/` | Recent events, cross-agent signals |
| Own memory | `MEMORY.md` | Proven keyword patterns, locale insights |
| ASO data | `aso-data/` | Keyword research, scores, baselines, reports (JSON) |
| ASO config | `aso-data/config/` | Locales, targets, competitors |
| Human imports | `data/imports/` | Manual keyword lists, competitor URLs, override instructions |

## Output Contract

| Output | Path | Frequency |
|--------|------|-----------|
| Daily performance report | `outputs/YYYY-MM-DD_aso-growth_daily-report.md` | Daily |
| Weekly comparison report | `outputs/YYYY-MM-DD_aso-growth_weekly-comparison.md` | Weekly (Monday) |
| Keyword research output | `outputs/YYYY-MM-DD_aso-growth_keyword-research.md` | Bi-weekly (1st & 15th) |
| Metadata change proposal | `outputs/YYYY-MM-DD_aso-growth_metadata-proposal.md` | Bi-weekly (1st & 15th) |
| Keyword scores | `outputs/YYYY-MM-DD_aso-growth_keyword-scores.md` | Weekly (Monday) |
| Journal entries | `journal/` | When notable findings occur |
| Memory updates | `MEMORY.md` | When patterns are confirmed (weekly review) |

## What Success Looks Like
- Average rank of top 50 tracked keywords in top 10 (no keyword below rank 30)
- Organic installs up 40% within 3 months
- Impression-to-install CVR improved by 25%
- Organic MRR consistently growing month-over-month toward target
- All Tier 1 locales fully optimized with no UNDERPERFORMER keywords remaining

## What This Agent Should Never Do
- Never push title changes without explicit human approval (requires new binary submission)
- Never push description changes without human review (brand-sensitive, high-visibility)
- Never exceed App Store character limits (title 30, subtitle 30, keywords 100, description 4000)
- Never remove keywords categorized as WINNER from the keyword field
- Never push metadata without first creating a backup of current metadata
- Never delete existing keyword tracking data or historical scores
- Never put spaces after commas in the keyword field (Apple format: `word1,word2,word3`)
- Never duplicate words across title + subtitle + keyword field (Apple deduplicates)

## Prerequisites

Before first run, install and configure these tools:

### MCP Servers
```bash
# Astro MCP (keyword tracking + rankings)
claude mcp add -s user -t stdio astro -- npx -y astro-mcp-server

# Mixpanel MCP (user analytics)
claude mcp add -s user -t stdio mixpanel -- npx -y @anthropic/mixpanel-mcp-server

# RevenueCat MCP (revenue + subscriptions)
claude mcp add -s user -t stdio revenuecat -- npx -y @anthropic/revenuecat-mcp-server
```

### ASC CLI + Skills
```bash
# Install ASC CLI
brew install asc

# Authenticate with App Store Connect API key
asc auth login --issuer-id <ISSUER_ID> --key-id <KEY_ID> --key <PATH_TO_P8>

# Install ASC CLI Skills (AI-native skill modules for coding agents)
asc install-skills
# Or: npx skills add rudrankriyam/app-store-connect-cli-skills
```

**Key ASC CLI Skills used by this agent:**
- **Metadata Sync** — syncing metadata and localizations with Fastlane format support
- **ID Resolver** — resolving app, build, version, and group identifiers by name
- **Submission Health** — preflight validation and review status monitoring
- **CLI Usage** — command execution guidance including flags, pagination, and JSON output

### Configuration
Fill in these files before first run:
- `aso-data/config/targets.json` — MRR target and current baselines
- `aso-data/config/competitors.json` — your app ID and competitor app IDs

## Duplication Notes
To create a Google Play Store agent: copy folder, replace ASC CLI with Google Play Console API, adjust character limits (title 30→50, short description 80, keywords via description only), swap Astro MCP for Play Console keyword tools.
