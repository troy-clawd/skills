# Ad Variant Framework

## Principles

1. **One variable per A/B pair** — change the hook OR the CTA OR the visual, not all three
2. **Specific > generic** — "$0.001 minimum" beats "low cost"
3. **Each angle targets a different motivation** — pain, aspiration, proof
4. **Platform matches persona** — devs on Twitter/Reddit, executives on LinkedIn, broad on Google

## Messaging Angles

Pick 2-3 most relevant for the product:

### Pain Point
Lead with a frustration the audience already feels. Name the enemy (complexity, cost, time).
- Format: Problem → contrast → solution
- Example: "Stripe takes 2.9% + 30¢. x402 takes 0%."
- Best on: Twitter, Reddit, HN

### Vision / Narrative
Paint the future. Works when the product enables a new paradigm.
- Format: Trend → implication → this product
- Example: "In 2025, AI agents got smart. In 2026, they're getting wallets."
- Best on: Twitter, LinkedIn

### Social Proof / Traction
Let numbers do the talking. Works when real adoption data exists.
- Format: Stats → credibility signal → CTA
- Example: "75M transactions. $24M volume. Zero fees."
- Best on: LinkedIn, Twitter

### Technical Hook
Lead with code or a concrete implementation detail. Earns developer respect.
- Format: Code snippet or specific technical claim → "that's it"
- Example: "1 line of Express middleware. Your API now accepts payments."
- Best on: Twitter, Reddit, HN, dev newsletters

### Comparison
Direct or indirect contrast with the incumbent. High click-through, can be polarizing.
- Format: Old way (list of pain) vs new way (list of wins)
- Example: Side-by-side Stripe vs x402 feature table
- Best on: Twitter, blog posts, Google Ads

## Trend-Informed Creative

Before writing any variant, review the trend brief (`00-trend-research.md`) from Phase 1b. Every variant must:
1. **Cite a trend pattern** — reference which observed pattern inspired the creative approach
2. **Adapt, don't copy** — explain how the trend was tailored to this product and audience
3. **Include IG/TikTok variants** where the product has visual or demo potential:
   - Write as a short-form video script: hook (0-3s), body (3-20s), CTA (last 3-5s)
   - Specify text overlay copy, suggested format (UGC, screen recording, motion graphics)
   - Note recommended aspect ratio (9:16 for Reels/TikTok, 1:1 for feed)

## Variant Structure

For each variant, specify:
```
Angle: [pain / vision / proof / technical / comparison]
Platform: [Twitter/X, LinkedIn, Reddit, Google, Newsletter, Instagram, TikTok]
Format: [text post, image + text, video, carousel, short-form video script]
Trend Reference: [Which pattern from 00-trend-research.md this adapts]
Hook (first line / first 3 seconds): 
Body:
CTA:
Landing URL:
```

For short-form video variants, add:
```
Video Script:
  [0-3s] Hook: 
  [3-15s] Body: 
  [15-20s] CTA: 
Text Overlays: 
Format: [UGC / screen recording / motion graphics / talking head]
Aspect Ratio: [9:16 / 1:1 / 16:9]
Sound: [trending audio / voiceover / original]
```

## Test Plan Template

| Test | Variants | Platform | Daily Budget | Duration | Primary Metric | Success Threshold |
|------|----------|----------|-------------|----------|---------------|-------------------|
| | A vs B | | $/day | days | CTR / conv rate | >X% |

**Minimum sample:** 1,000 impressions per variant before calling winner
**Significance:** p < 0.05
**Round 2:** Combine winning elements from different angles into new variants
