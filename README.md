# Research Swarm

A multi-agent research rig that takes a topic, deploys a swarm of researchers in parallel, synthesizes findings, and publishes a polished website.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/setup) CLI
- [Git](https://git-scm.com/downloads), to copy the rig
- For full mode: Node.js 22.13 or newer and a free Netlify account. The deploy runs through `npx netlify-cli`. Run `npx netlify-cli login` once in your terminal before your first full run.
- Optional, for social research: Node.js 22.13 or newer (for the Apify script) and an Apify API token (see Social Intelligence)

Light mode (`--light`) without social research needs no Node.js and no Netlify account.

## Setup

1. Copy the rig and open it in Claude Code:

   ```bash
   git clone https://github.com/AI-Captains-Academy/research-swarm.git
   cd research-swarm
   claude
   ```

2. Optional: configure your branding. In Claude Code, run:

   ```
   /setup
   ```

3. Run your first research:

   ```
   /research [topic] --light
   ```

Without setup, the rig uses its default branding ("Research Swarm"). Social research stays off until you add an Apify token.

## Usage

```
/research [topic] --light      # Light mode -- briefing only, no HTML, nothing published
/research [topic]              # Full mode -- research + website + deploy to a public page
/research [topic] --no-social  # Skip social media research
```

## Modes

**Full mode** (default): 3 parallel researchers + optional social intelligence + synthesis + design + HTML build + design review + QA + Netlify deploy. Produces a live website. Full mode publishes the site as a public page on your own Netlify account.

**Light mode** (`--light`): 3 parallel researchers + optional social intelligence + synthesis. Produces a briefing document. No HTML, no deploy.

## Social Intelligence (Optional)

When an Apify API token is set in `.env`, the rig automatically runs social media research after the main swarm:
- **Reddit**: Public discussions, sentiment, common questions
- **YouTube**: Educational content, analysis, how-to coverage

To turn it on, copy `.env.example` to `.env` and replace `your_token_here` with your token. Get one at https://console.apify.com/account/integrations. The token can spend Apify credit, so keep it in this file, never in the chat. Git skips `.env`, so it stays on your machine.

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
    raw-reddit.json           # if social enabled
    raw-youtube.json          # if social enabled
  synthesis/
    briefing.md
  design/
    visual-brief.md           # full mode only
  site/
    index.html                # full mode only
```

## Credits

Inspired by the [safe-agentic-workflow](https://github.com/bybren-llc/safe-agentic-workflow) pattern by Bybren LLC.
