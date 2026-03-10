# /research -- Research Swarm

Deploy a swarm of researchers to investigate a topic from different angles, optionally gather social media intelligence, synthesize findings, and publish a polished website.

## Usage

```
/research [topic]              # Full mode, social auto-enabled if token exists
/research [topic] --light      # Light mode (briefing only, no HTML)
/research [topic] --no-social  # Skip Apify even if token configured
```

If no topic is provided, ask the user for one.

## Examples

```
/research the future of AI agents
/research quantum computing breakthroughs --light
/research how solopreneurs are using AI --no-social
```

## Flag Parsing

Parse `$ARGUMENTS` for:
1. **Topic**: Everything that isn't a flag
2. **`--light`**: If present, set mode to light (skip HTML build, design, deploy)
3. **`--no-social`**: If present, skip social research even if Apify token exists

## Pipeline

This command runs a multi-phase pipeline. Follow the phases in CLAUDE.md exactly:

1. **Input & Planning** -- Collect topic, parse flags, check for Apify token, check for member branding, create slug, create directories, present plan, get approval
2. **Research Swarm** -- Spawn 3 researchers IN PARALLEL (facts, perspectives, practical)
3. **Social Intelligence** -- If Apify token exists and no `--no-social`: spawn Social Researcher
4. **Synthesis** -- Merge all research (+ social if available) into unified briefing
5. **Mode Branch** -- Light mode stops here with a report. Full mode continues.
6. **Design** -- Create a unique visual brief for the website (full mode only)
7. **Page Build** -- Build a polished HTML website (full mode only)
8. **Design Review** -- Visual QA of HTML (full mode only)
9. **Quality Gate** -- Validate everything (full mode only, mandatory)
10. **Deploy** -- Push to Netlify, get a live URL (full mode only)
11. **Output** -- Report results with all file paths and the live URL

## Important

- All 3 researchers MUST run in parallel (use 3 simultaneous Task calls)
- Social Researcher runs AFTER the 3 researchers complete (Phase 2.5, not parallel with Phase 2)
- The topic comes from $ARGUMENTS -- if empty, ask the user
- Follow all context engineering rules in CLAUDE.md (pass paths, not content)
- Do NOT skip the quality gate (full mode)
- Do NOT read agent or skill files yourself -- agents read their own
- Include branding info from plan.md when spawning Page Builder
