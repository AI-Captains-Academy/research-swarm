---
name: apify-social-research
version: 1.0.0
description: Social media research via Apify actors. Covers Reddit, Twitter/X, and YouTube scraping for topic intelligence. Used by the Social Researcher agent.
---

# Apify Social Research -- Skill Reference

## Prerequisites

- `.env` file with `APIFY_TOKEN` in the rig root
- Node.js 20.6+ (for native `--env-file` support)

## Actor Registry

| Platform | Actor ID | Cost Estimate | Best For |
|----------|----------|---------------|----------|
| Reddit | `apify/reddit-scraper` | ~$0.10 (20 posts) | Public discussions, sentiment, Q&A |
| Twitter/X | `apify/twitter-scraper` | ~$0.15 (50 tweets) | Trending takes, expert opinions, breaking news |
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
  "searchMode": "community",
  "searches": ["<topic>"],
  "maxPostCount": 20,
  "maxComments": 5,
  "sort": "relevance",
  "time": "year"
}
```

Adjust `searches` with 2-3 topic-specific queries. Use `time: "month"` for trending topics.

### Twitter/X

```json
{
  "searchTerms": ["<topic>"],
  "maxTweets": 50,
  "sort": "Top",
  "tweetLanguage": "en"
}
```

Use specific search terms. Add `"filter:links"` to find tweets with sources. Use `"min_faves:10"` to filter for engagement.

### YouTube

```json
{
  "searchKeywords": ["<topic>"],
  "maxResults": 10,
  "sortBy": "relevance",
  "uploadDate": "year"
}
```

Use `sortBy: "date"` for recent coverage. Add qualifying terms like "explained", "analysis", "review".

## Platform Selection Guide

| Topic Type | Reddit | Twitter/X | YouTube |
|------------|--------|-----------|---------|
| Technology/AI | Yes | Yes | Yes |
| Business/Startups | Yes | Yes | Maybe |
| Science/Research | Yes | Maybe | Yes |
| Politics/Policy | Yes | Yes | Maybe |
| Health/Medicine | Yes | Maybe | Yes |
| Culture/Trends | Yes | Yes | Yes |
| Niche/Technical | Yes | No | Maybe |
| Breaking News | Maybe | Yes | No |

**Default: Reddit + one other platform.** Only run all 3 if the topic clearly spans all.

## Result Parsing

### Reddit Results

Key fields to extract:
- `title` -- post title (the question/topic being discussed)
- `selftext` or `body` -- post content
- `subreddit` -- which community is discussing this
- `score` -- upvotes (proxy for agreement/interest)
- `numComments` -- discussion depth
- `url` -- link to post
- `comments[].body` -- top comments (the actual insights)

Look for: recurring themes across posts, highly upvoted comments (community consensus), questions people are asking, skepticism or pushback.

### Twitter/X Results

Key fields to extract:
- `text` or `full_text` -- tweet content
- `user.name` / `user.screen_name` -- who's talking
- `user.followers_count` -- reach/authority proxy
- `favorite_count` -- engagement
- `retweet_count` -- spread
- `urls` -- linked sources

Look for: expert accounts weighing in, tweets with high engagement, linked articles/threads, emerging narratives.

### YouTube Results

Key fields to extract:
- `title` -- video title
- `channelName` -- creator
- `viewCount` -- reach
- `description` -- video summary
- `url` -- link to video
- `publishedAt` -- recency

Look for: educational content from credible creators, videos with high view counts, diverse perspectives, content gaps (what's NOT being covered).

## Graceful Degradation

- **Empty results**: Write "No significant [platform] discussion found" in the report. Continue with other platforms.
- **Actor failure**: Note the error, skip the platform. Never block the pipeline.
- **All platforms empty**: Write a minimal report: "Limited social media discussion found for [topic]. This may indicate the topic is too niche, too new, or primarily discussed in closed/private channels."
- **Budget exceeded**: Stop running additional actors. Report what you have.

## Error Handling

| Error | Fix |
|-------|-----|
| `APIFY_TOKEN not found` | This shouldn't happen -- the orchestrator checks before spawning you. Report as FAILED. |
| `Actor not found` | Check actor ID spelling against the registry table above. |
| `Run FAILED` | Note the failure, skip the platform, continue with others. |
| `Timeout` | Reduce result count and retry once. If still fails, skip. |
| `Empty dataset` | Normal for niche topics. Note it and move on. |
