# Landing Page Construction Guide

## Principles

1. **One page, one goal** — every element drives toward a single CTA
2. **Above the fold matters most** — hero + value prop + CTA visible without scrolling
3. **Show, don't tell** — code snippets, screenshots, demos beat bullet points
4. **Social proof near CTA** — stats, logos, or testimonials adjacent to action buttons

## Section Order (proven high-conversion flow)

1. **Hero** — Badge/context line + headline + subtitle + primary CTA
2. **Proof bar** — 3-4 key stats (transactions, users, uptime, etc.)
3. **How it works** — 3 steps or code example showing simplicity
4. **Comparison** — Old way vs new way (2-column, checkmarks vs X marks)
5. **Use cases** — 3-6 cards showing what you can build
6. **Social proof** — Testimonials, logos, ecosystem partners
7. **Final CTA** — Repeat primary CTA with urgency/benefit reminder
8. **Footer** — Links, legal, brand

## Technical Requirements

- Single HTML file (no external dependencies for portability)
- Inline CSS (no build step needed)
- Mobile responsive (flexbox/grid + media query at 640px)
- System font stack (no font loading delay)
- Dark theme default (modern tech aesthetic) unless brand dictates otherwise

## Color Strategy

- Background: near-black (#0a0a0a)
- Text: light gray (#e0e0e0) with white (#fff) for headings
- Accent: single brand color for CTAs and highlights
- Success: green (#4ade80) for positive comparisons
- Error: red (#f87171) for negative comparisons
- Muted: gray (#666-888) for secondary text

## CTA Best Practices

- Primary: High-contrast button, action verb + arrow ("Get Started →", "Read the Docs →")
- Secondary: Ghost/outline button for lower-commitment action ("View on GitHub")
- Place both primary and secondary together for choice
- Repeat CTA pair at hero and final section minimum

## Copy Guidelines

- Headline: <10 words, specific benefit or capability
- Subtitle: 1-2 sentences expanding on headline
- Section headers: What the reader gets, not what the product does
- Body text: Short paragraphs, concrete numbers, no jargon without explanation
