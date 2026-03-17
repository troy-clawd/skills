---
name: growth-sprint
description: Generate a complete growth marketing sprint for any company or product. Produces a growth audit, ad variants with A/B test plans, quantitative experiment proposals, and a landing page mockup. Use when asked to create a marketing plan, growth strategy, ad campaign, A/B tests, landing pages, or demand generation system for a company or product.
---

# Growth Sprint Generator

Generate a full growth sprint package for any company/product in one session.

## Inputs

Gather before starting (ask if not provided):
- **Company name** and website URL
- **Product(s)** to focus on (or "all")
- **Target audience** (developers, enterprise, consumers, etc.)
- **Goal** (awareness, signups, demo requests, purchases)
- **Budget range** (bootstrap <$500/mo, growth $500-5K/mo, scale $5K+/mo)

## Workflow

### Phase 1: Research (automated)

1. Fetch company website, extract product descriptions and positioning
2. Fetch GitHub org (if applicable) for repos, stars, activity
3. Check for existing content: blog, Twitter/X, LinkedIn, newsletter
4. Identify what exists vs what's missing — this becomes the audit

Store findings in working notes before proceeding.

### Phase 1b: Ad Trend Research (automated, browser required)

Research currently trending ad creative on Meta (Instagram) and TikTok to inform ad variant generation. This phase uses browser automation — spawn a subagent if running in main session.

Read `references/ad-trend-research.md` for detailed instructions. Summary:

1. **TikTok Creative Center — Top Ads:**
   - Navigate to https://ads.tiktok.com/business/creativecenter/inspiration/topads/pc/en
   - Filter by the product's industry/vertical (e.g., Tech & Electronics, App, Business Services)
   - Filter by region (match target audience geography) and last 30 days
   - Capture 8-10 top-performing ads: note the hook (first 3 seconds), format, CTA style, pacing, text overlay style, and engagement metrics
   - Look for recurring patterns: hook types (question, shock stat, problem), visual styles, music/sound choices, CTA placement

2. **Meta Ad Library — Competitor & Category Ads:**
   - Navigate to https://www.facebook.com/ads/library/
   - Search for direct competitors identified in Phase 1 research
   - Search for category keywords (e.g., "API payments", "developer tools", "crypto payments")
   - Capture 8-10 active ads: note copy structure, visual format (static/video/carousel), headline patterns, CTA text, landing page approach
   - Pay attention to ads that have been running longest (indicates strong performance)

3. **Instagram Reels Trends (optional, consumer products):**
   - Check trending Reels formats and audio relevant to the product category
   - Note any UGC (user-generated content) patterns that could be adapted

4. **Synthesis — Trend Brief:**
   Save findings to `{company}-growth-sprint/00-trend-research.md`:
   - Top 5 hook patterns observed (with examples)
   - Top 3 visual/format patterns (static vs video vs carousel, aspect ratios)
   - Common CTA approaches that appear in top performers
   - Platform-specific observations (what works on TikTok ≠ Instagram ≠ Meta feed)
   - **Adaptation notes:** How each pattern could be applied to this specific product
   - Links/screenshots of the most relevant reference ads

This trend brief becomes required input for Phase 3 (Ad Variants). Every generated variant must reference at least one observed trend pattern and explain how it's being adapted.

### Phase 2: Growth Audit

Read `references/audit-template.md`. Fill in each section:
- Current marketing assets inventory (website, social, content, email, paid, SEO)
- What's working organically (traction without marketing)
- Gaps and missed opportunities
- Target persona definitions (3-4 max)
- Competitive landscape (3-5 competitors, positioning differences)
- Top 5 quick wins ranked by effort/impact

Output: `{company}-growth-sprint/01-growth-audit.md`

### Phase 3: Ad Variants

Read `references/ad-framework.md` AND the trend brief from Phase 1b (`00-trend-research.md`). For each target persona, generate:
- 2-3 messaging angles (e.g., pain point, social proof, vision)
- 2 variants per angle (A/B test pairs)
- Platform recommendation per variant (Twitter, LinkedIn, Reddit, Google, Instagram, TikTok)
- For each variant, cite which trend pattern from the trend brief inspired it and how it was adapted
- Include IG/TikTok-specific variants where applicable (short-form video scripts with hook timing, text overlay copy, CTA placement)
- Suggested budget allocation and test duration
- Success metrics and statistical significance thresholds

Output: `{company}-growth-sprint/02-ad-variants.md`

### Phase 4: Experiment Proposals

Read `references/experiment-template.md`. Design 3-4 experiments:
- Each has: hypothesis, methodology, variants, metrics, sample size, timeline, budget
- Include a 90-day timeline showing experiment sequencing
- Include monthly reporting template

Experiment types to consider (pick most relevant):
- Landing page A/B test
- Content angle discovery
- Email nurture sequence
- Community/SEO seeding
- Paid channel comparison
- Referral/viral loop test

Output: `{company}-growth-sprint/03-experiment-proposals.md`

### Phase 5: Landing Page

Read `references/landing-page-guide.md` and `references/audience-adapters.md`. Build a single-file HTML page:
- Use `assets/landing-base.html` as the starting template
- Select an audience adapter based on the target audience identified in Phase 2
- Adapt copy, colors, sections to match the company/product
- Must include: hero + value prop, code/product demo, social proof, comparison, use cases, CTA
- Mobile responsive, dark/light based on brand
- Give each product a unique accent color (avoid reusing across sibling products)

Output: `{company}-growth-sprint/04-landing-page.html`

If the company has **multiple products**, generate a separate landing page per product:
- `04a-{product1}-landing.html`
- `04b-{product2}-landing.html`
- Each page follows the same template but uses its own audience adapter, accent color, and product-specific research

### Phase 6: Launch Kit

Read `references/launch-kit.md`. Generate execution-ready assets that eliminate manual setup:

1. **Deploy-ready landing page** — inject analytics snippet, meta tags, and OG images into the HTML
2. **UTM link sheet** — pre-built tracking URLs for every ad variant × platform combination
3. **Campaign briefs** — platform-specific ad setup instructions (audience targeting, bid strategy, daily budget, duration) ready to paste into Twitter Ads / LinkedIn / Google Ads
4. **Experiment tracker** — CSV or markdown table to track each experiment's status, dates, metrics, and results
5. **Automated debrief template** — pre-filled with hypothesis and methodology from Phase 4, blank fields for results and learnings
6. **Email sequences** — if email nurture was proposed in Phase 4, generate the full email copy (subject lines, body, CTAs) ready to paste into an email tool
7. **Deploy script** — shell script that deploys landing page(s) to Vercel or Netlify via CLI

Output files:
```
{company}-growth-sprint/
├── launch/
│   ├── deploy.sh              ← one-command deploy script
│   ├── utm-links.md           ← every tracking URL pre-built
│   ├── campaign-briefs/
│   │   ├── twitter-ads.md     ← copy + targeting + budget per variant
│   │   ├── linkedin-ads.md
│   │   └── google-ads.md
│   ├── experiment-tracker.csv ← track status, dates, metrics
│   ├── debrief-template.md    ← pre-filled from experiment proposals
│   └── email-sequences/       ← if applicable
│       ├── email-1-welcome.md
│       ├── email-2-quickstart.md
│       ├── email-3-social-proof.md
│       ├── email-4-comparison.md
│       └── email-5-conversion.md
```

### Phase 7: Package

Create `{company}-growth-sprint/README.md` summarizing all deliverables and a quick-start checklist.

Final output structure (single product):
```
{company}-growth-sprint/
├── README.md
├── 00-trend-research.md
├── 01-growth-audit.md
├── 02-ad-variants.md
├── 03-experiment-proposals.md
└── 04-landing-page.html
```

Multi-product output:
```
{company}-growth-sprint/
├── README.md
├── 00-trend-research.md
├── 01-growth-audit.md
├── 02-ad-variants.md
├── 03-experiment-proposals.md
├── 04a-{product1}-landing.html
└── 04b-{product2}-landing.html
```

## Quality Checks

Before delivering, verify:
- [ ] All metrics have specific numeric targets (not "increase engagement")
- [ ] All experiments have hypotheses written as falsifiable statements
- [ ] Ad variants have clear A vs B differentiation (one variable changed)
- [ ] Every ad variant cites a trend pattern from the trend brief
- [ ] At least 2 variants are short-form video scripts (IG/TikTok format) with hook timing
- [ ] Landing page renders correctly (open in browser to verify)
- [ ] Budget estimates are realistic for the stated budget range
- [ ] Personas are specific (job title + pain point), not generic
