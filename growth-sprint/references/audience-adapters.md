# Audience Adapters

Select the adapter that matches the primary target audience. Each adapter modifies how the landing page template is populated.

## How to Choose

Based on the personas identified in Phase 2 (Growth Audit), pick the **primary** audience for the landing page. If the product serves multiple audiences, build separate pages with different adapters.

---

## Adapter: Newbie / Non-Technical

**Use when:** Target audience has little or no technical background, or the product involves unfamiliar concepts (crypto, blockchain, protocols, APIs).

**Modifications to base template:**

### Add: Jargon Buster Section
After the hero, add a section that defines every domain-specific term in plain English. Format:

```html
<div class="jargon-item">
  <div class="jargon-term">TERM NAME</div>
  <div class="jargon-plain">Plain English explanation. <em>Real-world analogy.</em></div>
</div>
```

Rules for jargon busting:
- Identify every term a newcomer wouldn't know
- Explain in one sentence max
- End with an analogy from everyday life (italicized)
- Examples: "Like a vending machine for API calls", "Like Venmo, but for machines"

### Add: Visual Step-by-Step Flow
Replace any protocol diagrams with a visual flow using icons + plain language:
- Use emoji icons in styled boxes (not technical diagrams)
- Each step: icon + one-line title + one-line explanation
- Connect steps with simple arrows (↓)
- Max 4-5 steps

### Modify: Hero
- Lead with outcome, not technology ("Get paid for your API" not "x402 payment middleware")
- Subtitle explains what happens in plain terms
- Numbered steps (3 max) as the primary structure

### Modify: Code Examples
- Add tabbed view showing both sides (buyer + seller, or client + server)
- Add inline comments explaining every line
- Keep examples under 15 lines each

### Modify: Comparison Section
- Compare against something the audience already knows (Stripe, PayPal, Shopify)
- Use "Why not just use [known thing]?" as the header — meets them where they are

### Accent Color
Pick a friendly, approachable color: greens (#34d399), blues (#60a5fa), or warm tones.

---

## Adapter: Developer / Technical

**Use when:** Target audience writes code and evaluates tools by technical merit.

**Modifications to base template:**

### Hero
- Lead with the technical capability ("Add payments to any API in 1 line of code")
- Show a real code snippet as the hero element (above the fold)
- Stats bar with hard numbers (transactions, latency, uptime)

### Code Examples
- Show real, copy-pasteable code (not pseudocode)
- Use the product's actual package names and import paths
- Minimal comments — developers read code, not explanations
- Include install command prominently (`npm install`, `pip install`, etc.)

### Skip: Jargon Buster
Developers know the terminology. Don't patronize.

### Add: "How it Works" Protocol Section
- Show the technical flow (request → response → verification)
- Include actual HTTP headers, status codes, payload examples
- Keep it factual, not metaphorical

### Comparison Section
- Compare against technical alternatives (framework vs framework, protocol vs protocol)
- Include specific metrics: latency, fees, lines of code to integrate
- Table format works well for developers

### Accent Color
Cool, technical tones: blue-purple (#7b8cff), cyan (#22d3ee), or monochrome with one accent.

---

## Adapter: Enterprise / Decision-Maker

**Use when:** Target audience is a VP, CTO, or founder evaluating solutions for their company.

**Modifications to base template:**

### Hero
- Lead with business outcome ("Reduce payment processing costs by 90%")
- Subtitle focuses on risk reduction and ROI
- No code in the hero — save it for a lower section

### Add: Trust Signals Section
- Logos of companies/partners using the product
- Security certifications, audit reports
- Uptime/SLA numbers
- "Backed by [notable investors/companies]"

### Skip: Code Examples in Hero
Move technical details below the fold. Lead with value prop + social proof.

### Add: ROI Calculator or Comparison Table
- Show concrete cost savings vs incumbent
- Use real numbers: "10,000 API calls/month at $0.01 = $100/mo vs $450/mo with Stripe"
- Annual savings prominently displayed

### Comparison Section
- Focus on business metrics: cost, time to implement, vendor lock-in, scalability
- Less about technical features, more about operational impact

### CTA Language
- "Schedule a Demo" or "Talk to Sales" for high-touch
- "Start Free Trial" for self-serve
- Avoid "Read the Docs" as primary CTA — that's developer language

### Accent Color
Professional, trustworthy: deep blue (#3b82f6), teal (#14b8a6), or brand-matched.

---

## Adapter: Consumer / End-User

**Use when:** Target audience is a regular person using a product (not building with it).

**Modifications to base template:**

### Hero
- Lead with the feeling or outcome ("Send money instantly, anywhere")
- Large visual or product screenshot
- No technical language whatsoever

### Skip: Code Examples, Protocol Details
Consumers don't care how it works under the hood.

### Add: Testimonials / Social Proof
- Real quotes from users
- Star ratings, review counts
- "Join X,000 people already using [product]"

### Add: FAQ Section
- Address concerns: "Is it safe?", "How do I get started?", "What does it cost?"
- Conversational tone

### CTA Language
- "Get Started Free", "Try It Now", "Download the App"
- Single, clear action — don't offer choices

### Accent Color
Warm, inviting: coral (#f97316), violet (#8b5cf6), or brand-matched.
