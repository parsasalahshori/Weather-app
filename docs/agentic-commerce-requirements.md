# Agentic Commerce & the Delivery Promise — Research Summary & Requirements Plan

*Prepared 2026-07-24. Source: [Agentic commerce, six months in: the delivery promise is now part of the pitch](https://www.theretailbulletin.com/retail-solutions/agentic-commerce-six-months-in-the-delivery-promise-is-now-part-of-the-pitch-16-07-2026/), Retail Bulletin, 16 Jul 2026, plus supporting industry research.*

## 1. What the article says

Six months after "agentic commerce" became the industry buzzword, full end-to-end AI agents completing purchases wholesale on a shopper's behalf **hasn't materialized**. Instead the article describes an **"agentic inversion"**: AI has taken over *discovery and comparison* at the top of the funnel, while the transaction itself is still happening on the merchant's own checkout, under the merchant's own terms.

Key points:

- **Discovery moved, checkout didn't (yet).** When a shopper asks an AI assistant to compare retailers, the agent is weighing delivery dates, fees, and returns terms *before* the shopper ever lands on a site — meaning a retailer can lose the sale before its own storefront is even seen.
- **"If your delivery options can't be read by a machine, they're becoming invisible to one."** Agents parse whatever structured data they can find. Retailers without machine-readable delivery/returns data are effectively omitted from agent-driven comparisons, regardless of how good the offer actually is.
- **Case study:** Flying Tiger Copenhagen rebuilt its checkout delivery options around better pickup-point coverage and clearer presentation, and recorded a **20% increase in conversions** — cited as evidence that the delivery promise is now a competitive lever, not just a fulfillment detail.
- **Logistics infrastructure is consolidating underneath this shift:**
  - FedEx (with Advent International) agreed to acquire InPost, Europe's largest out-of-home/parcel-locker network, in a deal reported around **$9.2B / €7.8B**, expected to close H2 2026.
  - DHL's UK parcel business merged with Evri, creating a combined operator with 30,000+ couriers/drivers and an 8,000-vehicle fleet delivering 1B+ parcels a year.
  - This consolidation concentrates "last-mile choice" into fewer networks right as delivery options become a machine-parsed input to purchase decisions.
- **New regulatory friction:** EU customs duties now apply to parcels under €150, adding cost and complexity to cross-border delivery promises at exactly the moment they need to be simple enough for an agent to compare cleanly.

**Net implication for retailers:** the near-term battleground isn't "will an AI agent buy for my customer" — it's "will an AI agent even see my delivery promise accurately when it's comparing me to competitors." Winning agentic commerce today is mostly an SEO-like problem applied to logistics data, not a checkout-automation problem.

## 2. Wider landscape (supporting research)

The article's premise sits inside a fast-moving but still-fragmented protocol landscape for the *next* phase (agent-initiated checkout):

| Protocol / mechanism | Owner(s) | Status |
|---|---|---|
| **ACP** (Agentic Commerce Protocol) | OpenAI + Stripe | Live — powers "Instant Checkout" in ChatGPT (launched Feb 2026) via Stripe's Shared Payment Token (SPT); Etsy live, Shopify merchants (Glossier, Vuori, Spanx, SKIMS, etc.) rolling out |
| **AP2** (Agent Payments Protocol) | Google, open/vendor-neutral | Released Sep 2025, 60+ launch partners (Mastercard, Amex, PayPal, Coinbase, Salesforce). Uses signed W3C Verifiable Credential "Mandates" (Intent, Cart, Payment) |
| **Visa Trusted Agent Protocol** | Visa | Verified Agent ID + issuer-signed consent record; network-layer, plugs into AP2 as a funding instrument |
| **Mastercard Agent Pay** | Mastercard | "Agentic Tokens" framework; committed to AP2 interoperability (Jan 2026) |
| **UCP / A2A** | Various | Referenced as parallel/adjacent standards in the same interoperability push |

Consensus across sources: this will be **multi-protocol**, not winner-take-all, at least in the near term. ChatGPT alone is cited at 800–900M weekly active users and ~50M shopping-related queries/day — large enough that being invisible to it is a real revenue risk even before any checkout protocol is chosen.

The prerequisite layer underneath all of this — and the one the article says is decisive *right now* — is **structured data**: `Product`, `Offer`, `shippingDetails` / `ShippingDeliveryTime`, and `hasMerchantReturnPolicy` schema.org markup, kept in sync with real inventory and fulfillment data, so agents can answer policy-specific questions ("what ships before Saturday?") without guessing.

## 3. Scoping "it" — what we'd actually be building

Given the article's core finding, "building agentic commerce" for a retailer today breaks into two tiers that shouldn't be scheduled as equally urgent:

- **Tier 1 (near-term, high-confidence ROI): Make the delivery promise legible to agents.** This is a data/content/checkout-UX project, not a payments project. It's the Flying Tiger Copenhagen playbook.
- **Tier 2 (medium-term, speculative ROI): Support agent-initiated checkout.** This is a payments/protocol-integration project (ACP/AP2/network schemes), and the article's own thesis is that most volume isn't there yet — so it should be scoped as an option to de-risk, not a Q3 deliverable.

The requirements below are organized in that order.

## 4. Requirements plan

### Phase 0 — Foundation: machine-readable delivery & returns data
- Audit current structured data coverage (`Product`, `Offer`, `AggregateOffer`) across the catalog; identify gaps.
- Implement/extend `shippingDetails` (`OfferShippingDetails`) per SKU or shipping class: cost, carrier, transit time, origin/destination regions, order-value thresholds, cutoff times.
- Implement `hasMerchantReturnPolicy` at the store (or category) level: return window, who pays return shipping, restocking fees.
- Ensure delivery-date logic (cutoff times, blackout dates, holiday calendars) is computed server-side and reflected in the same structured data feed used at checkout — one source of truth, not two systems that can drift.
- Validate with Google's Rich Results Test / Merchant Center diagnostics and monitor for parsing errors.
- Expose a crawlable, agent-friendly product/inventory feed (and consider an `llms.txt`-style manifest) so assistants aren't forced to scrape rendered HTML.

### Phase 1 — Delivery promise UX and conversion optimization
- Rebuild checkout delivery-option presentation around clarity: fewer, clearer choices (home delivery vs. pickup point/locker), accurate ETAs, visible fees up front — mirroring the Flying Tiger Copenhagen change that drove the +20% conversion.
- Expand pickup-point/locker coverage; if relying on InPost/Evri/DHL-style networks, reassess contractual terms given the FedEx–InPost and DHL–Evri consolidation (fewer independent networks = less negotiating leverage and more shared-infrastructure risk).
- Build real-time delivery-date estimation into PDP and cart (not just at final checkout step) so it's available both to human shoppers and to whatever an agent scrapes/queries first.
- Add EU cross-border cost transparency: surface customs/duty costs for sub-€150 parcels at the point an agent or shopper would compare "landed cost," not after purchase.

### Phase 2 — Agent-channel readiness (checkout-adjacent, optional/parallel track)
- Stand up a small spike/PoC to evaluate ACP (via Stripe, if already a payments provider) vs. AP2 vs. doing nothing yet — decision criteria: existing payments stack, target markets, and where actual query/referral volume from agent channels shows up in analytics.
- If proceeding: implement Stripe Shared Payment Token support for ACP, or AP2 Mandate issuance/verification, behind a feature flag — do not couple this to Phase 0/1 delivery.
- Define fraud/identity requirements for agent-initiated orders: how an "Agentic Token" or Verified Agent ID is validated, what triggers step-up authentication, and how chargebacks/disputes are handled when the "buyer" is an agent acting under a mandate.

### Phase 3 — Post-purchase agent visibility
- Order status/tracking API (or structured data) that agents can query on behalf of the shopper without a human re-checking a tracking page.
- Returns-initiation exposed the same way returns *policy* is exposed in Phase 0 — machine-readable, not just a portal.

### Phase 4 — Measurement
- Add attribution for agent/assistant-referred traffic and purchases (referrer patterns, ACP/AP2 transaction metadata) — today's analytics stacks mostly can't distinguish "ChatGPT sent this shopper" from generic referral traffic.
- Track a "delivery-promise visibility" metric analogous to SEO rank: sample how major assistants (ChatGPT, Gemini, Copilot Shopping, Perplexity) represent your delivery/returns terms vs. actual policy, and vs. named competitors.
- A/B test delivery-option presentation changes against conversion rate, using Flying Tiger Copenhagen's result as the benchmark hypothesis.

## 5. Constraints

**Business**
- The article's own finding is that merchants still own the checkout — over-investing in speculative agent-checkout protocols ahead of real demand is a real risk; Phase 2 should stay small and reversible until agent-referred volume is measurable.
- Logistics-network consolidation (FedEx–InPost, DHL–Evri) reduces the number of independent locker/carrier partners — less pricing leverage, and concentration risk if a single consolidated network has an outage or renegotiates terms.

**Technical**
- No single winning protocol: ACP, AP2, Visa Trusted Agent, and Mastercard Agent Pay are all live or launching, and are expected to coexist rather than converge in the near term. Building against only one risks lock-in or wasted effort if it doesn't win adoption.
- Structured data must stay in sync with live inventory/fulfillment systems — stale `shippingDetails` is worse than none, since an agent may confidently quote a wrong delivery date.
- Delivery-date computation logic likely already exists in the checkout backend; Phase 0 requires exposing it as structured data without creating a second, divergent calculation path.

**Regulatory / compliance**
- EU customs duties now apply below the previous €150 de minimis threshold — landed-cost transparency is now a compliance issue as well as a UX one for cross-border EU sales.
- Agent-initiated payments raise open questions on consumer-protection liability (who is responsible when an agent purchases the wrong item or misreads a policy) that vary by jurisdiction and aren't fully settled — legal review needed before enabling any Phase 2 checkout integration, not after.
- PCI DSS / payment-tokenization requirements apply to Shared Payment Tokens / Mandates exactly as they do to card data — this is not a lighter-weight compliance path.

**Organizational**
- This is cross-functional: engineering (structured data, APIs), logistics/ops (carrier and locker contracts), legal/compliance (agent-liability, cross-border duties), and marketing/analytics (agent-referral attribution) all have Phase 0–4 dependencies. It shouldn't be scoped as a pure engineering project.
- Requires an owner for ongoing "agent visibility" monitoring the same way SEO has an owner today — this is not a one-time launch, since assistant behavior and parsing will keep changing.

## 6. Open questions
- Do we have *any* current signal on agent-referred traffic/queries, or is Phase 2 investment purely speculative right now?
- Which markets are actually cross-border-EU exposed by the sub-€150 customs change?
- Which existing carrier/locker contracts route through InPost or Evri and are therefore affected by the FedEx/DHL consolidation?
- If a payments provider is already in place (e.g., Stripe), does that make ACP the pragmatic Phase 2 default rather than a three-way protocol bet?

## 7. Suggested next step
Start with Phase 0 only, scoped as a 2–4 week audit + implementation of `shippingDetails`/`hasMerchantReturnPolicy` structured data and a Rich-Results validation pass. It's the lowest-risk, highest-confidence action item directly supported by the article's evidence (Flying Tiger Copenhagen), and it's a prerequisite for every later phase regardless of which checkout protocol (if any) gets adopted later.
