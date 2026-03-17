# Ad Trend Research — Reference Guide

## Purpose

Before generating ad variants, research what's actually working right now on Meta (Instagram/Facebook) and TikTok. Ad creative trends shift fast — what worked 3 months ago may be stale. This phase ensures every ad variant is informed by current top-performing creative patterns.

## Step 1: TikTok Creative Center — Top Ads

**URL:** https://ads.tiktok.com/business/creativecenter/inspiration/topads/pc/en

### How to navigate:
1. Open the Top Ads dashboard
2. Set filters:
   - **Country/Region:** Match the target audience (US, Global, etc.)
   - **Industry:** Pick the closest match (Technology, App, Business Services, Finance)
   - **Objective:** Conversions or Traffic (most relevant for growth sprints)
   - **Duration:** Last 30 days
   - **Likes:** Sort by engagement to find top performers
3. Browse at least 15-20 ads, capture details on the top 8-10

### What to capture for each ad:
- **Hook (first 3 seconds):** What grabs attention? Question? Bold claim? Visual surprise? Problem statement?
- **Format:** Talking head, screen recording, UGC-style, motion graphics, text-on-screen, green screen
- **Pacing:** Fast cuts vs. slow build? How many scenes?
- **Text overlays:** Style, font size, positioning, word count per screen
- **CTA:** When does it appear? What's the copy? Verbal or text?
- **Sound/Music:** Trending audio, voiceover, original sound?
- **Length:** 15s, 30s, 60s?
- **Engagement signals:** Likes, comments, shares if visible

### Patterns to look for:
- Are question hooks outperforming statement hooks?
- Is UGC-style beating polished production?
- What text-on-screen density works (minimal vs. heavy)?
- Are CTAs mid-roll or end-roll performing better?
- Any recurring visual techniques (split screen, before/after, list format)?

## Step 2: Meta Ad Library — Competitor & Category Research

**URL:** https://www.facebook.com/ads/library/

### How to navigate:
1. Set country filter and select "All ads"
2. Search for:
   - **Direct competitors** (by company name or page name)
   - **Category keywords** (e.g., "developer tools", "API", "payments", "SaaS")
   - **Adjacent products** (similar audience, different product)
3. For competitor ads, note which ones have been running longest (longevity = performance)
4. Capture 8-10 most relevant active ads

### What to capture for each ad:
- **Ad format:** Single image, video, carousel, collection
- **Headline:** What's the primary hook?
- **Primary text:** Length, structure (paragraph vs. bullets vs. one-liner)
- **CTA button:** What text? (Learn More, Sign Up, Get Started, etc.)
- **Visual style:** Photography, illustration, screenshot, gradient, text-heavy
- **Landing page:** What URL are they sending traffic to? (Note but don't need to deeply analyze)
- **Run duration:** How long has this ad been active? (Longer = likely performing)

### Patterns to look for:
- Are competitors leading with features, benefits, or social proof?
- Static image vs. video — which do competitors invest more in?
- Short copy vs. long copy — what's the trend?
- Any carousel patterns (problem → solution → CTA)?
- What CTAs are most common in this category?

## Step 3: Instagram Reels Trends (for consumer-facing products)

Skip this step for purely B2B/developer products unless there's a consumer angle.

### What to check:
- Trending audio that could be adapted (search Reels in the product category)
- Trending formats: POV, storytime, tutorial, transformation, "things I wish I knew"
- UGC patterns that established brands are using

## Step 4: Synthesize into Trend Brief

Create `00-trend-research.md` with this structure:

```markdown
# Ad Trend Research — [Company Name]
*Researched: [Date]*

## TikTok Top Ads — Key Findings

### Top Performing Ads Reviewed
1. [Brand/Ad description] — [Hook type] — [Format] — [Engagement]
2. ...

### Hook Patterns (ranked by frequency in top performers)
1. **[Pattern name]:** [Description + example] — seen in X/10 top ads
2. ...

### Format Patterns
1. **[Format]:** [Why it works] — seen in X/10 top ads
2. ...

## Meta Ad Library — Key Findings

### Competitor Ads Reviewed
1. [Competitor] — [# active ads] — [Longest running ad description]
2. ...

### Copy Patterns
1. **[Pattern]:** [Description + example]
2. ...

### Visual Patterns
1. **[Pattern]:** [Description]
2. ...

## Cross-Platform Synthesis

### Top 5 Hook Patterns to Adapt
1. **[Pattern]:** [How to adapt for this product]
2. ...

### Top 3 Format/Visual Patterns to Adapt
1. **[Pattern]:** [How to adapt for this product]
2. ...

### CTA Best Practices Observed
- [Finding 1]
- [Finding 2]

### Platform-Specific Notes
- **TikTok:** [What's unique here]
- **Instagram:** [What's unique here]
- **Meta Feed:** [What's unique here]

## Reference Ads
[Links to the most relevant ads that should directly inspire variants]
```

## Important Notes

- **Browser automation required:** Meta Ad Library and TikTok Creative Center are JS-heavy. Use the browser tool, not web_fetch.
- **Don't just list ads** — the value is in the pattern synthesis. What's the *meta-pattern* across top performers?
- **Adaptation > copying:** The goal isn't to copy trending ads. It's to understand what's working and adapt those patterns to the product.
- **Freshness matters:** Always filter to last 30 days. Trends from 3+ months ago may be stale.
- **B2B products still benefit:** Even for developer tools, TikTok/IG trends inform hook structures and pacing that translate to Twitter video ads and LinkedIn video.
