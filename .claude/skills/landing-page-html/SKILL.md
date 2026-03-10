---
name: landing-page-html
version: 2.0.0
description: Technical requirements reference for building single-file, Tailwind-based research websites from scratch. Covers Tailwind setup with extended palettes, Google Fonts integration, responsive strategy, accessibility, performance constraints, and print optimization. Used by the Page Builder and Front-End Designer agents.
---

# Landing Page HTML -- Technical Requirements Reference

Every research website is a single, self-contained HTML file. No build step, no external dependencies beyond Tailwind CDN and Google Fonts. The Page Builder reads a visual design brief (`design/visual-brief.md`) and briefing content (`synthesis/briefing.md`), then constructs `index.html` from scratch.

**There is no fixed template.** Layout patterns, color palettes, and visual treatments are specified per-topic in the visual design brief. This document covers the technical constraints that every page must meet regardless of design.

## Tailwind CSS Setup

Every generated page starts with this `<head>` structure, customized per the visual design brief:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Topic] -- Research Swarm | AI Captains</title>
  <meta name="description" content="[Executive summary from briefing]">

  <!-- Google Fonts (max 2 families) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=[Font1]:wght@[weights]&family=[Font2]:wght@[weights]&display=swap" rel="stylesheet">

  <!-- Tailwind CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary: 'var(--color-primary)',
            'primary-dark': 'var(--color-primary-dark)',
            'primary-light': 'var(--color-primary-light)',
            accent: 'var(--color-accent)',
            'accent-light': 'var(--color-accent-light)',
            surface: 'var(--color-surface)',
            'surface-dark': 'var(--color-surface-dark)',
          },
          fontFamily: {
            heading: ['[Heading Font]', /* fallback stack */],
            body: ['[Body Font]', /* fallback stack */],
          }
        }
      }
    }
  </script>

  <style>
    :root {
      --color-primary: #XXXXXX;
      --color-primary-dark: #XXXXXX;
      --color-primary-light: #XXXXXX;
      --color-accent: #XXXXXX;
      --color-accent-light: #XXXXXX;
      --color-surface: #XXXXXX;
      --color-surface-dark: #XXXXXX;
      --color-text-primary: #XXXXXX;
      --color-text-secondary: #XXXXXX;
      --color-background: #XXXXXX;
    }

    html { scroll-behavior: smooth; }

    /* Custom CSS from visual design brief:
       - Gradients
       - CSS animations (@keyframes)
       - Decorative elements
       - Hover transitions
       - Print styles
    */

    @media print {
      /* Hide ToC sidebar, navigation, decorative elements */
      /* Remove background colors */
      /* Adjust font sizes for print */
      /* Show URLs after links */
      /* Page breaks before major sections */
    }
  </style>
</head>
```

Key points:
- CSS custom properties in `:root` set the full palette from the visual design brief
- Tailwind config extends colors so utility classes like `bg-primary`, `text-accent-light` work
- Font families configured in Tailwind so `font-heading` and `font-body` utility classes work
- Google Fonts loaded via `<link>` with `display=swap` for performance
- Custom CSS in `<style>` block handles gradients, animations, decorative elements, and print styles
- `scroll-behavior: smooth` enables smooth scroll for ToC anchor links

## Performance Constraints

Hard limits:

1. **Single file**: The page is one self-contained HTML file. No external CSS, no external JS.
2. **Max 2 Google Font families**: Multiple weights per family are fine.
3. **No JavaScript beyond Tailwind config**: No custom JS. No animation libraries. All animations CSS-only.
4. **Tailwind CDN only**: `https://cdn.tailwindcss.com`. No PostCSS, no build step.
5. **No external images**: All visuals must be CSS-only (gradients, shapes, shadows, borders).
6. **Under ~50KB**: Avoid excessive inline SVGs or deeply nested elements.

## Responsive Strategy

- Mobile-first: base styles target phones (< 768px)
- `md:` breakpoint (768px) for tablets
- `lg:` breakpoint (1024px) for desktops
- Common patterns:
  - Section padding: `py-16 px-6` minimum
  - Content containment: `max-w-[value] mx-auto`
  - Grid layouts: stack on mobile, expand on desktop
  - Typography scales: `text-3xl md:text-4xl lg:text-5xl`
  - ToC sidebar: visible on `lg:`, collapsed/hidden on mobile
  - Hide decorative elements on mobile if they crowd: `hidden md:block`

## Accessibility Requirements

- Semantic structure: `<html lang="en">`, `<main>`, `<section>`, `<footer>`
- Single `<h1>`, proper `<h2>`/`<h3>` hierarchy
- Color contrast: WCAG AA (4.5:1 normal text, 3:1 large text)
- Focus states visible on all interactive elements
- `prefers-reduced-motion`: wrap animations in `@media (prefers-reduced-motion: no-preference) { }`
- All links have descriptive text (not "click here")

## Print Optimization

Every research page must include print styles:

```css
@media print {
  /* Layout */
  body { font-size: 11pt; color: #000; background: #fff; }
  .toc-sidebar, .toc-nav, nav { display: none; }
  .no-print { display: none; }

  /* Typography */
  h1 { font-size: 24pt; }
  h2 { font-size: 18pt; page-break-before: always; }
  h3 { font-size: 14pt; }
  p { orphans: 3; widows: 3; }

  /* Links */
  a[href]:after { content: " (" attr(href) ")"; font-size: 9pt; color: #666; }
  a { color: #000; text-decoration: underline; }

  /* Visuals */
  section { background: none !important; }
  .gradient-bg, .decorative { display: none; }
  img { max-width: 100%; }

  /* Page breaks */
  section { page-break-inside: avoid; }
  h2, h3 { page-break-after: avoid; }
}
```

## Table of Contents Requirements

Every research page must have a navigable table of contents:

- Each section has an `id` attribute matching the ToC link's `href`
- `scroll-behavior: smooth` on `<html>` for smooth scrolling
- Active state tracking via CSS (`:target` pseudo-class or scroll-position-based)
- Mobile: collapsible or replaced with a simpler navigation pattern
- Desktop: sticky sidebar (recommended) or fixed top bar

## What NOT to Do

- **Do not use a fixed template.** Build from scratch following the design brief.
- **Do not hard-code colors.** Use CSS custom properties.
- **Do not add JavaScript.** All interactivity CSS-only or native HTML.
- **Do not skip the design brief.** If no brief exists, report the issue.
- **Do not skip print styles.** Research documents are frequently printed.
- **Do not skip the ToC.** Long-form documents need navigation.
