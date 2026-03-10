---
name: research-methods
version: 1.0.0
description: How to research effectively using web search and fetch tools. Covers search strategies, source evaluation, citation format, and common pitfalls. Used by all Researcher agents.
---

# Research Methods -- Skill Reference

## Search Strategy

### Query Design

Good search queries are specific and varied. Don't just search the topic name -- search for what you need from your angle.

**Angle A (Facts & Data):**
- "[topic] statistics 2025"
- "[topic] market size data"
- "[topic] research study findings"
- "[topic] survey results"
- "[topic] growth rate percentage"

**Angle B (Perspectives & Debate):**
- "[topic] expert opinion"
- "[topic] arguments for against"
- "[topic] controversy debate"
- "[topic] criticism concerns"
- "[topic] future predictions experts"

**Angle C (Practical & Applied):**
- "[topic] case study"
- "[topic] implementation example"
- "[topic] how companies use"
- "[topic] real world application"
- "[topic] tools frameworks"

### Search Iteration

1. Start broad, then narrow based on what you find
2. If first results are shallow, add qualifiers: "research," "study," "report," "analysis"
3. If results are outdated, add year: "2025" or "2024"
4. Use site-specific searches when useful: "site:arxiv.org [topic]" or "site:nature.com [topic]"

## Source Evaluation

### Tier 1 -- High Authority
- Academic papers (arxiv, journals, university research)
- Government reports and data (census, labor stats, regulatory filings)
- Established research firms (McKinsey, Gartner, Pew, Statista)
- Major publications with editorial standards (NYT, WSJ, Economist, Wired, MIT Tech Review)
- Official company reports (earnings calls, annual reports, press releases)

### Tier 2 -- Good
- Industry publications and trade journals
- Established tech/business blogs (TechCrunch, Ars Technica, HBR)
- Named expert opinions with credentials
- Conference talks and presentations from known experts

### Tier 3 -- Use with Attribution
- Blog posts from practitioners (useful for Angle C)
- Forum discussions (Reddit, HN -- useful for sentiment, not facts)
- News aggregators
- Wikipedia (use as a starting point, cite the underlying sources)

### Avoid
- SEO content farms (generic articles with no author, no sources)
- Obvious promotional content disguised as research
- Unverifiable claims without sources
- Social media posts as primary sources (unless the person IS the source)

## Citation Format

Every finding must be attributed. Use this format in your research file:

### For inline attribution:
> According to a 2025 McKinsey report, 67% of companies have adopted AI in at least one business function, up from 55% in 2023.

### For the Sources section:
```
- [McKinsey Global Survey on AI](https://example.com/url) -- Annual survey of 1,800 companies on AI adoption rates and ROI
```

### Rules:
- Include the actual URL you found (not a made-up one)
- If you read the source via WebFetch, use that URL
- If you found it via WebSearch but didn't fetch it, note that: "found via search, not fully read"
- If a source is behind a paywall and you only saw the abstract/summary, note that

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Fabricating statistics | Only cite numbers you actually found in a source |
| Vague attribution | "Experts say" -- name the expert and source |
| Outdated data presented as current | Always note the year of the data |
| Confirmation bias | Actively search for counterpoints to your angle |
| All searches, no writing | Cap at 5 searches, 3 fetches -- then write |
| Generic findings | Focus on specifics: names, numbers, dates, places |
| Missing sources section | Every research file must end with a Sources section |

## WebFetch Best Practices

- Fetch the most promising 3 results, not every result
- If a page is very long, focus on extracting the key data you need
- If a page is paywalled or blocked, note it and move on
- Don't waste fetches on obviously low-quality sources

## Social Research Context

A separate Social Researcher agent may run alongside you (via Apify), gathering discussions from Reddit, Twitter/X, and YouTube. Your job is traditional web research -- the social layer is additive.

**How social data relates to your angles:**
- **Angle A (Facts & Data)**: Social discussions can surface informal surveys, polls, or crowdsourced data points. Note these as Tier 3 sources.
- **Angle B (Perspectives & Debate)**: Reddit threads and Twitter discussions often contain unfiltered expert opinions and counterarguments. Valuable for sentiment, not for facts.
- **Angle C (Practical & Applied)**: YouTube tutorials and Reddit how-to threads can surface real-world implementations that formal publications miss.

You do NOT need to search social media yourself -- the Social Researcher handles that. Focus on your traditional research sources.
