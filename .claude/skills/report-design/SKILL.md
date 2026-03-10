---
name: report-design
version: 1.0.0
description: Visual brief template and design principles for research document websites. Covers layout patterns for long-form reading, table of contents design, typography for comprehension, and topic-driven visual concepts. Used by the Front-End Designer agent.
---

# Report Design -- Visual Brief Template & Principles

## Design Philosophy

Research documents are NOT marketing pages. The design must:
- **Prioritize readability** -- comfortable line lengths, generous line height, clear hierarchy
- **Aid navigation** -- sticky ToC, clear section markers, smooth scrolling
- **Reflect the topic** -- color palette and visual metaphors should connect to the subject matter
- **Be beautiful without being distracting** -- visual flair enhances comprehension, not competes with it

## Visual Brief Template

Use this template when writing the visual design brief. Every field must have a concrete value -- no "use something modern."

```markdown
# Visual Design Brief: [Topic Name]

## Design Concept
- **Name**: [evocative concept name, e.g., "Neural Circuits," "Deep Canopy," "Amber Archive"]
- **Description**: [2-3 sentences: what the design feels like and why it fits this topic]
- **Differentiation**: [What makes this design unique to this topic -- not just "clean and modern"]

## Color Palette

| Name | Hex | Usage |
|------|-----|-------|
| Primary | #XXXXXX | Hero background, section accents, ToC active state |
| Primary Dark | #XXXXXX | Footer background, hover states, emphasis |
| Primary Light | #XXXXXX | Section alternate backgrounds, subtle highlights |
| Accent | #XXXXXX | Key finding badges, important callouts, links |
| Accent Light | #XXXXXX | Accent backgrounds, hover glows |
| Surface | #XXXXXX | Card backgrounds, ToC background |
| Surface Dark | #XXXXXX | Borders, dividers, subtle contrast |
| Text Primary | #XXXXXX | Body text, headings |
| Text Secondary | #XXXXXX | Captions, meta text, secondary info |
| Background | #XXXXXX | Page background |

**AI Captains brand colors**: Primary brand #2563eb, Accent #f59e0b. The topic palette can complement these or use them as accents. The header/footer should incorporate the brand blue.

Notes: [Special color usage rules]

## Typography

- **Heading font**: [Google Font name] (fallback: [system font])
  - H1: [size]px / [weight] / [letter-spacing] / [line-height]
  - H2: [size]px / [weight] / [letter-spacing] / [line-height]
  - H3: [size]px / [weight] / [letter-spacing] / [line-height]
- **Body font**: [Google Font name] (fallback: [system font])
  - Body: [size]px / [weight] / [line-height] (aim for 18-20px body, 1.7-1.8 line-height for long-form)
  - Small: [size]px / [weight] / [line-height]
- **Max 2 Google Font families total**

Reading-optimized defaults:
- Body text: 18-20px, line-height 1.7-1.8
- Content max-width: 720-800px for body text (wider for full-width sections)
- Paragraph spacing: 1.5em margin-bottom

## Layout Concept

- **Content max-width**: [e.g., 1200px overall, 760px for body text columns]
- **Section padding**: [vertical and horizontal values]
- **Overall rhythm**: [e.g., "Alternating white and surface-colored sections with generous vertical padding"]
- **ToC placement**: [left sidebar (sticky) / top bar (fixed) / inline (scrollable)]
- **Grid strategy**: [e.g., "Single column for reading, 2-col for takeaways, 3-col for sources"]

## Table of Contents Design

The ToC is critical for research documents. Specify exactly:

- **Position**: [sticky left sidebar / fixed top bar / floating button that opens overlay]
- **Width**: [e.g., 280px for sidebar]
- **Background**: [hex or transparent]
- **Active state**: [how the current section is highlighted -- e.g., "left border 3px accent, bold text"]
- **Hover state**: [e.g., "background primary-light, text primary-dark"]
- **Mobile treatment**: [e.g., "Collapses to hamburger menu at top" or "Hidden, replaced by scroll-to-top button"]
- **Scroll behavior**: [smooth scroll to section anchors]

## Hero / Header Treatment

- **Layout**: [e.g., "Full-width gradient background with centered title and subtitle"]
- **Background**: [exact CSS -- gradient, solid, pattern]
- **AI Captains branding**: [e.g., "Small 'Research Swarm | AI Captains' text in top-left, white, font-size 14px"]
- **Topic title**: [H1 styling, color, positioning]
- **Executive summary**: [styled as subtitle, max 3 lines, lighter text color]
- **Decorative elements**: [e.g., "Subtle dot grid pattern overlay at 5% opacity"]

## Visual Elements

- **Border radius**: [e.g., 8px for cards, 4px for inline code]
- **Shadows**: [e.g., "Cards: 0 4px 6px -1px rgba(0,0,0,0.1)"]
- **Gradients**: [if used -- exact CSS]
- **Blockquote style**: [e.g., "Left border 4px accent, italic, surface background, 16px padding"]
- **Code/data callout style**: [e.g., "Monospace font, surface-dark background, 12px padding, rounded corners"]
- **Section dividers**: [e.g., "Subtle 1px border-top in surface-dark between sections"]
- **Finding cards**: [how key findings are visually treated -- numbered badges, accent borders, etc.]
- **Takeaway cards**: [how practical takeaways are visually treated]

## CSS Animations

All animations must be CSS-only. Keep them subtle -- this is a reading experience, not a marketing show.

- **Fade-in on scroll**: [which elements -- e.g., "Content sections fade in with 0.5s ease-out"]
- **Hover effects**: [e.g., "Source links underline on hover, ToC items highlight, finding cards lift 2px"]
- **ToC active tracking**: [e.g., "Current section in ToC gets left border animation 0.2s ease"]

## Section-by-Section Direction

### Header Bar
- Background: [hex]
- Content: "Research Swarm | AI Captains"
- Style: [slim bar, full nav, etc.]

### Hero / Title
- Background: [exact CSS]
- Layout: [centered / split]
- Content: Topic title (H1) + executive summary

### Table of Contents
[Design specified above]

### Key Findings
- Background: [hex]
- Card style: [finding card treatment]
- Layout: [e.g., "Numbered cards in single column, alternating accent borders"]

### The Data
- Background: [hex]
- Special treatment: [e.g., "Pull quotes for key statistics, larger font"]

### The Debate
- Background: [hex]
- Special treatment: [e.g., "Two-column layout for opposing viewpoints on desktop"]

### In Practice
- Background: [hex]
- Special treatment: [e.g., "Case study cards with subtle shadow and accent top-border"]

### Where Experts Disagree
- Background: [hex]
- Special treatment: [e.g., "Highlighted callout boxes with warning-style accent border"]

### Practical Takeaways
- Background: [hex]
- Card style: [e.g., "Numbered badges in accent color, card grid 1-col mobile 2-col desktop"]

### Sources & Further Reading
- Background: [hex]
- Layout: [e.g., "Three-column grid by category: Data, Perspectives, Case Studies"]
- Link style: [hover treatment]

### Footer
- Background: [hex]
- Content: "Generated by AI Captains | aicaptains.ai"
- Style: [centered, minimal, with year]

## Print Styles

- Hide ToC sidebar/nav
- Remove background colors and gradients
- Body text: 11pt, black on white
- Links: show URL after link text
- Page breaks: before each major section
- Hide animations and decorative elements
- Show "Generated by AI Captains | aicaptains.ai" in print footer
```

## Layout Patterns for Long-Form Reading

### Sidebar ToC (Recommended for Desktop)
```
+----------------------------------+
| Header: Research Swarm | AI C.   |
+--------+-------------------------+
|        |                         |
|  ToC   |   Hero / Title          |
|  (280px|   (centered)            |
|  sticky|                         |
|        +-------------------------+
|        |                         |
|  [x]   |   Key Findings          |
|  [ ]   |   (content)             |
|  [ ]   |                         |
|        +-------------------------+
|        |                         |
|  ...   |   Next Section          |
|        |   (content)             |
+--------+-------------------------+
| Footer                           |
+----------------------------------+
```

### Mobile: Stack Everything
```
+------------------+
| Header           |
+------------------+
| [Menu] ToC       |
+------------------+
| Hero / Title     |
+------------------+
| Key Findings     |
+------------------+
| ...              |
+------------------+
| Footer           |
+------------------+
```

## Color Palette Inspiration by Domain

These are starting points -- always customize for the specific topic:

- **Technology/AI**: Deep blues, electric accents, dark surfaces (#0f172a, #3b82f6, #22d3ee)
- **Science/Research**: Clean whites, teal/green accents, paper-like surfaces (#f8fafc, #14b8a6, #064e3b)
- **Business/Finance**: Navy, gold accents, professional grays (#1e3a5f, #f59e0b, #374151)
- **Environment/Nature**: Forest greens, warm earth accents (#064e3b, #84cc16, #a3e635)
- **Culture/Society**: Warm neutrals, rich accent colors (#292524, #dc2626, #fbbf24)
- **Health/Medicine**: Clean whites, calming blues, trust-building (#f0f9ff, #0284c7, #06b6d4)
