# How to Provide Data to the ASO Growth Agent

This folder is for human-provided data drops that the agent cannot fetch automatically.

## What to Put Here

### Manual Keyword Lists
If you have keyword ideas from external research (forums, customer feedback, competitor apps you've manually reviewed):
- File format: One keyword per line, or CSV with columns: `keyword, locale, source`
- Naming: `manual_keywords_{date}.csv`

### Competitor App IDs
If you discover new competitors to track:
- Add their App Store IDs to `aso-data/config/competitors.json`
- Or drop a file here: `new_competitors_{date}.txt` (one App Store URL or ID per line)

### Override Instructions
If you want to force specific keywords into the next optimization cycle:
- File: `override_{date}.md`
- Format: List keywords with locale and reason
- These override the scoring system — use sparingly

## What NOT to Put Here
- App Store Connect credentials (use ASC CLI auth)
- API keys for MCP servers (configure in Claude MCP settings)
- Screenshots or binary files (this agent doesn't handle visual assets)

## After Dropping Files
The agent checks this folder at the start of each cycle. No need to notify — it will pick up new files automatically and log what it found in the journal.
