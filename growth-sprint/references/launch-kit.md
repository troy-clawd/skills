# Launch Kit Reference

The launch kit turns the growth sprint from "a folder of documents" into "a folder of things you execute." Every output should be copy-paste ready or one-command deployable.

## 1. Deploy Script (deploy.sh)

Generate a shell script that:
```bash
#!/bin/bash
# Deploy {company} landing page(s)
# Requires: npm i -g vercel (or netlify-cli)

SITE_DIR="$(dirname "$0")/.."

echo "Deploying landing page..."
vercel deploy "$SITE_DIR/04-landing-page.html" --prod --yes 2>/dev/null || \
  npx netlify deploy --dir="$SITE_DIR" --prod 2>/dev/null || \
  echo "Install vercel or netlify-cli: npm i -g vercel"

echo "Done. Update UTM links in utm-links.md with your live URL."
```

Keep it simple. Support Vercel and Netlify with fallback. Print next step.

## 2. UTM Link Sheet

For every ad variant, pre-build the full tracking URL:

```markdown
## UTM Links

Base URL: https://YOUR-DEPLOYED-URL.vercel.app

| Ad Variant | Platform | Full URL |
|-----------|----------|----------|
| 1A - Pain Point | Twitter | {base}?utm_source=twitter&utm_medium=paid&utm_campaign=launch&utm_content=1a-pain |
| 1B - Pain Point | Twitter | {base}?utm_source=twitter&utm_medium=paid&utm_campaign=launch&utm_content=1b-pain |
| 2A - Technical | LinkedIn | {base}?utm_source=linkedin&utm_medium=paid&utm_campaign=launch&utm_content=2a-tech |
```

Rules:
- `utm_source` = platform name (twitter, linkedin, google, reddit)
- `utm_medium` = paid, organic, email, community
- `utm_campaign` = sprint name or launch
- `utm_content` = variant ID + angle shorthand
- User fills in base URL after deploying

## 3. Campaign Briefs

One file per platform. Each file contains everything needed to create the campaign in the ad platform's UI:

```markdown
# Twitter/X Ads — Campaign Brief

## Campaign: {Company} Launch Sprint

### Ad Set 1: {Angle Name}
**Objective:** Website traffic / Conversions
**Daily budget:** ${amount}
**Duration:** {days} days
**Audience:**
- Interests: {relevant interests}
- Keywords: {relevant keywords}
- Followers of: {competitor/adjacent accounts}
- Location: {geo targeting}
- Age: {if relevant}

**Variant A:**
- Copy: {full ad text}
- CTA: {button text}
- URL: {UTM link from utm-links.md}

**Variant B:**
- Copy: {full ad text}
- CTA: {button text}
- URL: {UTM link from utm-links.md}

**How to set up:**
1. Go to ads.twitter.com → Create Campaign
2. Select objective: {objective}
3. Set daily budget to ${amount}
4. Under targeting, add: {interests/keywords}
5. Create two ads with the copy above
6. Set end date to {date}
7. Launch
```

Be specific enough that someone who's never run ads could follow along.

## 4. Experiment Tracker

Generate as CSV (importable to Google Sheets) and markdown:

```csv
Experiment,Status,Start Date,End Date,Hypothesis,Primary Metric,Target,Actual,Result,Notes
Landing Page A/B,Not Started,,,"Developer copy converts higher than newbie copy",CTA CTR,>8%,,,
Content Angles,Not Started,,,"AI agent angle gets 3x engagement",Engagements per post,>3x baseline,,,
```

Columns:
- Experiment name
- Status: Not Started → Running → Analyzing → Complete
- Start/End dates (blank — user fills in)
- Hypothesis (from Phase 4)
- Primary metric + target (from Phase 4)
- Actual result (blank — user fills in)
- Result: Win / Loss / Inconclusive
- Notes

## 5. Debrief Template

Pre-fill everything known from the experiment proposal:

```markdown
# Experiment Debrief: {Name}

## Hypothesis
{copied from experiment proposal}

## Methodology
{copied from experiment proposal — control, variants, traffic source, split method}

## Metrics
| Metric | Target | Actual | Δ |
|--------|--------|--------|---|
| {primary} | {target} | ___ | ___ |
| {secondary} | {target} | ___ | ___ |

## Results
_To be filled after experiment completes._

## Statistical Significance
- Sample size: ___
- p-value: ___
- Confidence: ___

## Takeaways
1. ___
2. ___
3. ___

## Next Experiment
Based on these results, the next experiment should test: ___
```

## 6. Email Sequences

If an email nurture experiment was proposed, write the full emails:

Each email file:
```markdown
# Email {N}: {Subject Line}

**Send day:** Day {N} after signup
**Subject:** {subject line}
**Preview text:** {first 90 chars visible in inbox}

---

{Full email body in markdown}

---

**CTA Button:** {text} → {URL with UTM}
```

Rules:
- Keep emails under 200 words
- One CTA per email
- Each email has a single job (educate, activate, prove, convert)
- Include UTM parameters on all links
- Write 2 subject line variants for A/B testing

## 7. Quick-Start Checklist (for README.md)

Include this at the top of the README:

```markdown
## Quick Start — Get Live in 1 Hour

- [ ] Review the growth audit (01-growth-audit.md)
- [ ] Deploy the landing page: `cd launch && bash deploy.sh`
- [ ] Update base URL in launch/utm-links.md
- [ ] Set up Google Analytics on the deployed page
- [ ] Create ad accounts (Twitter Ads, LinkedIn, etc.)
- [ ] Follow campaign briefs in launch/campaign-briefs/
- [ ] Import launch/experiment-tracker.csv into Google Sheets
- [ ] Set calendar reminders for experiment end dates
- [ ] After experiments end, fill in launch/debrief-template.md
```
