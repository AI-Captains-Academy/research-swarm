# Research Swarm

A multi-agent research rig that takes a topic, deploys a swarm of researchers in parallel, synthesizes findings, and publishes a polished website.

## Setup

```bash
# Optional: configure your branding and Apify token
/setup
```

Without setup, the rig works with AI Captains defaults and no social research.

## Usage

```bash
/research [topic]              # Full mode -- research + website + deploy
/research [topic] --light      # Light mode -- briefing only, no HTML
/research [topic] --no-social  # Skip social media research
```

## Modes

**Full mode** (default): 3 parallel researchers + optional social intelligence + synthesis + design + HTML build + design review + QA + Netlify deploy. Produces a live website.

**Light mode** (`--light`): 3 parallel researchers + optional social intelligence + synthesis. Produces a briefing document. No HTML, no deploy.

## Social Intelligence (Optional)

When an Apify API token is configured (via `/setup` or `.env`), the rig automatically runs social media research alongside the main swarm:
- **Reddit**: Public discussions, sentiment, common questions
- **Twitter/X**: Trending conversations, expert takes
- **YouTube**: Educational content, analysis, how-to coverage

Social research adds a "Social Pulse" section to the briefing. Skip it with `--no-social`.

**Cost**: ~$0.50 per run for social research. Free Apify tier ($5/mo) covers 5-10 runs.

## Output

Full mode produces a deployed Netlify site. Light mode produces markdown files.

```
output/<topic-slug>/
  plan.md
  research/
    angle-a-facts.md
    angle-b-perspectives.md
    angle-c-practical.md
    social-intelligence.md    # if social enabled
  synthesis/
    briefing.md
  design/
    visual-brief.md           # full mode only
  site/
    index.html                # full mode only
```

## Requirements

- Claude Code CLI
- Node.js 20.6+ (for Apify script, if using social research)
- Netlify CLI (`npx netlify-cli`) for deployment (full mode)
- Apify API token (optional, for social research)
