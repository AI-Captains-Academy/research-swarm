---
name: qas-checklist
version: 2.0.0
description: Consolidated validation criteria for the Quality Reviewer agent. Covers research accuracy, synthesis quality, HTML quality, design brief adherence, and content specificity. This is the ONLY skill file the QAS needs to read.
---

# QAS Checklist -- Research Swarm

Consolidated validation criteria for the Quality Reviewer agent.

## Review Priority Order

1. Grep for placeholders first: `PLACEHOLDER`, `TODO`, `Lorem`, `[X]`, `{{` in `site/index.html`
2. Read `output/<topic-slug>/site/index.html` (the shipped artifact)
3. Read `output/<topic-slug>/synthesis/briefing.md` (verify content made it into HTML)
4. Read `output/<topic-slug>/design/visual-brief.md` (verify HTML matches brief)
5. Skim `output/<topic-slug>/research/angle-*.md` (verify synthesis accuracy)
6. If social research was enabled: skim `output/<topic-slug>/research/social-intelligence.md` (verify social claims)

## Validation Checklist

### Research Accuracy (CRITICAL -- block if any fail)

- [ ] No fabricated statistics, studies, or quotes
- [ ] Claims are attributed to named sources with URLs
- [ ] All 3 research angles produced substantive findings (not thin/generic)
- [ ] Sources are real publications/sites (not made-up URLs)
- [ ] Data is attributed with dates/years (not presented as timeless facts)

### Social Data Validation (if social-intelligence.md exists -- IMPORTANT)

- [ ] Social findings are attributed to specific platforms (Reddit, Twitter/X, YouTube)
- [ ] Sentiment claims supported by actual discussion examples (quotes or paraphrases)
- [ ] Social data supplements traditional research (not used as primary evidence for factual claims)
- [ ] No fabricated Reddit posts, tweets, or YouTube references
- [ ] Social Pulse section present in briefing if social data has substantive findings
- [ ] Raw JSON files referenced exist in research/ directory

### Synthesis Quality (CRITICAL -- block if major gaps)

- [ ] Executive summary present (2-3 sentences, captures the key takeaway)
- [ ] Table of contents present and matches actual sections
- [ ] All 3 angles woven together (not just concatenated -- findings cross-reference)
- [ ] "Where Experts Disagree" section has genuine disagreements (not manufactured)
- [ ] Practical takeaways are grounded in the research (not generic advice)
- [ ] Sources section is deduplicated and organized

### HTML Quality (CRITICAL -- block if broken)

- [ ] Valid self-contained HTML (Tailwind CDN + Google Fonts, no other external deps)
- [ ] No placeholder text: `[X]`, `[PLACEHOLDER]`, `[TODO]`, `Lorem ipsum`, `{{`
- [ ] Table of contents with working anchor links (every `href="#id"` has a matching `id=""`)
- [ ] All briefing sections present in the HTML (nothing missing from the synthesis)
- [ ] Source links present with real `href` values
- [ ] Responsive classes present (md: and lg: breakpoints on grids and text)
- [ ] Print styles present (`@media print` block)
- [ ] Semantic heading hierarchy: one `<h1>`, `<h2>` per section, `<h3>` for subsections
- [ ] Valid HTML structure (proper nesting, all tags closed)
- [ ] `prefers-reduced-motion` media query present

### Design Brief Adherence (IMPORTANT -- note deviations)

- [ ] CSS custom properties match brief's palette table (check `:root` block)
- [ ] Google Fonts match brief (check `<link>` tags against brief's typography)
- [ ] Content max-width matches brief (check `max-w-*` classes)
- [ ] ToC design matches brief (sidebar vs inline vs floating)
- [ ] Hero/header treatment matches brief (background, layout, decorative elements)
- [ ] Section backgrounds match brief (alternating colors, gradients)
- [ ] CSS animations present (fade-in, hover effects as specified in brief)
- [ ] Decorative elements present (shadows, borders, gradients as specified)

### Branding (CRITICAL)

- [ ] Header contains correct branding (check plan.md for header_text -- member branding or AI Captains default)
- [ ] Footer contains correct branding (check plan.md for footer_text -- member branding or AI Captains default)
- [ ] Brand colors used appropriately (#2563eb primary, #f59e0b accent -- or as adapted by brief)

### Content Specificity (IMPORTANT)

- [ ] Content is specific to the requested topic (not generic filler)
- [ ] Examples reference real things (not made up)
- [ ] Statistics have sources
- [ ] Practical takeaways are actionable, not platitudes
- [ ] No section could be copy-pasted to a different topic unchanged

## Severity Levels

- **CRITICAL**: Must fix. Block the review. Examples: fabricated data, broken HTML, placeholder text visible, missing sections, no ToC links, no branding.
- **IMPORTANT**: Should fix. Note but don't block if overall quality is strong. Examples: design brief deviations, generic language, minor layout issues, one missing source link.

## Common Failure Patterns

| Pattern | Where to Check | Fix |
|---------|---------------|-----|
| Placeholder text in HTML | Grep for `[X]`, `TODO`, `PLACEHOLDER`, `Lorem` in site/ | Page Builder must replace all |
| Broken ToC links | Check each `href="#id"` has matching `id` in HTML | Add missing `id` attributes |
| Missing sections | Compare briefing.md headings to HTML headings | Page Builder must add missing sections |
| Fabricated sources | Cross-ref source URLs against research files | Remove or flag unverified sources |
| Generic synthesis | Check if "Key Findings" could apply to any topic | Synthesizer must be more specific |
| Color mismatch | Compare CSS custom properties to brief's palette table | Page Builder must use exact hex codes |
| Missing print styles | Search for `@media print` in HTML | Page Builder must add print block |
| No animations | Search for `@keyframes` in HTML | Page Builder must add per brief |
| Missing branding | Search for header_text value from plan.md in HTML | Must appear in header and footer |
| Fabricated social data | Cross-ref social claims against social-intelligence.md | Remove or flag unverified social claims |

## Output Format

Always return in this exact format:

```
## QAS REVIEW: APPROVED
- research/angle-a-facts.md: [one-line summary]
- research/angle-b-perspectives.md: [one-line summary]
- research/angle-c-practical.md: [one-line summary]
- synthesis/briefing.md: [one-line summary]
- site/index.html: [one-line summary]
```

OR

```
## QAS REVIEW: BLOCKED

### Issues

#### [file path]
- Issue: [specific description]
- Fix: [what to change]
- Severity: CRITICAL / IMPORTANT
```
