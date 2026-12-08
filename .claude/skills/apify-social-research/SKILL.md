---
name: apify-social-research
version: 1.0.0
description: Social media research via Apify actors. Covers Reddit and YouTube scraping for topic intelligence. Used by the Social Researcher agent.
---

# Apify Social Research -- Skill Reference

## Prerequisites

- `.env` file with `APIFY_TOKEN` in the rig root
- Node.js 22.13 or newer

## Actor Registry

| Platform | Actor ID | Cost Estimate | Best For |
|----------|----------|---------------|----------|
| Reddit | `apify/reddit-scraper` | ~$0.10 (20 posts) | Public discussions, sentiment, Q&A |
| YouTube | `streamers/youtube-scraper` | ~$0.10 (10 videos) | Educational content, analysis, reviews |

**Total budget cap: $0.50 per research run.**

## Script Usage

Run actors using the `run_actor.js` script:

```bash
node --env-file=.env .claude/skills/apify-social-research/reference/scripts/run_actor.js \
  --actor "ACTOR_ID" \
  --input 'JSON_INPUT' \
  --output output/<topic-slug>/research/raw-<platform>.json \
  --format json
```

Run actors **sequentially** (not in parallel) to stay within budget and avoid rate limits.

## Input Templates

### Reddit

```json
{
  "scrapeMode": "posts",
  "searchQueries": ["<topic>"],
  "maxSearchResultsPerQuery": 20,
  "searchSort": "relevance",
  "searchTimeFilter": "year"
}
```

`scrapeMode` is required. Adjust `searchQueries` with 2-3 topic-specific queries. `maxSearchResultsPerQuery` counts per query, so lower it to keep about 20 posts in total (2 queries: 10 each). Use `searchTimeFilter: "month"` for trending topics. This mode returns posts only, not comments.

### YouTube

```json
{
  "searchQueries": ["<topic>"],
  "maxResults": 10,
  "sortingOrder": "relevance",
  "dateFilter": "year"
}
```

Use `sortingOrder: "date"` for recent coverage. `maxResults` counts per search term, so lower it to keep about 10 videos in total. Add qualifying terms like "explained", "analysis", "review".

## Platform Selection Guide

| Topic Type | Reddit | YouTube |
|------------|--------|---------|
| Technology/AI | Yes | Yes |
| Business/Startups | Yes | Maybe |
| Science/Research | Yes | Yes |
| Politics/Policy | Yes | Maybe |
| Health/Medicine | Yes | Yes |
| Culture/Trends | Yes | Yes |
| Niche/Technical | Yes | Maybe |
| Breaking News | Maybe | No |

**Default: Reddit, plus YouTube when it fits the topic.**

## Result Parsing

### Reddit Results

Key fields to extract:
- `title` -- post title (the question/topic being discussed)
- `body` -- post content (empty for link posts)
- `communityName` -- which community is discussing this
- `score` -- upvotes (proxy for agreement/interest)
- `commentCount` -- discussion depth
- `url` -- link to post

An item with `reasonCode` and `reasonDescription` is not a post. It explains why a query returned nothing.

Look for: recurring themes across posts, highly upvoted posts (community interest), questions people are asking, skepticism or pushback.

### YouTube Results

Key fields to extract:
- `title` -- video title
- `channelName` -- creator
- `viewCount` -- reach
- `text` -- video description
- `url` -- link to video
- `date` -- publish date (recency)

Look for: educational content from credible creators, videos with high view counts, diverse perspectives, content gaps (what's NOT being covered).

## Graceful Degradation

- **Empty results**: Write "No significant [platform] discussion found" in the report. Continue with other platforms.
- **Actor failure**: Write "[Platform] research failed: [error]" in the report and list it in your return. Continue with the other platform. A failed actor is not an empty result -- never report it as "no discussion found". Never block the pipeline.
- **All platforms empty**: Write a minimal report: "Limited social media discussion found for [topic]. This may indicate the topic is too niche, too new, or primarily discussed in closed/private channels."
- **All platforms failed**: Write a minimal report: "Social research failed for [topic]", with each platform's error. Return FAILED. Do not write "Limited social media discussion found".
- **Budget exceeded**: Stop running additional actors. Report what you have.

## Error Handling

| Error | Fix |
|-------|-----|
| `APIFY_TOKEN not found` | This shouldn't happen -- the orchestrator checks before spawning you. Report as FAILED. |
| `Actor not found` | Check actor ID spelling against the registry table above. If it still fails, report the platform as failed. |
| `API request failed` | Apify refused the request. Report the platform as failed with the error. |
| `Run FAILED` | Report the platform as failed with the error, continue with others. |
| `Timeout` | Reduce result count and retry once. If still fails, report the platform as failed. |
| `Empty dataset` | Normal for niche topics. Note it and move on. |
