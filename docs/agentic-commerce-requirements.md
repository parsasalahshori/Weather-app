# Agentic Commerce & the Delivery Promise — Requirements & Constraints Plan

*Source: [Agentic commerce, six months in: the delivery promise is now part of the pitch](https://www.theretailbulletin.com/retail-solutions/agentic-commerce-six-months-in-the-delivery-promise-is-now-part-of-the-pitch-16-07-2026/) — Retail Bulletin, 16 Jul 2026*

## 1. What the article says

The "agents will do all our shopping" vision hasn't arrived — six months in, consumers still complete purchases on the merchant's own checkout, and merchants still own the delivery promise itself. What *has* changed is what happens **before** checkout:

- When a shopper uses an AI shopping assistant to compare stores, the agent weighs **delivery dates, fees, and returns terms** as ranking signals *before the shopper ever reaches the retailer's site*.
- Delivery has moved from a **post-purchase fulfillment detail** to a **pre-purchase ranking signal**, alongside price and product match.
- Agents can only weigh what they can parse. If delivery data isn't exposed as structured, machine-readable data (via an API-first / structured checkout), it may as well not exist to the agent.
- Retailers with narrow carrier options, vague delivery windows ("3-5 business days" instead of a date), or checkout stacks that aren't machine-readable are being **filtered out of agent recommendations** entirely — invisible, not just deprioritized.
- Practical implication: two merchants selling an identical product at an identical price are differentiated by an agent on **fulfillment data quality** — speed, cost, accuracy/reliability of the promise, returns policy, and increasingly sustainability score.

Related market context (from surrounding coverage, not this article alone): this is playing out against a backdrop of competing/overlapping standards — OpenAI + Stripe's **Agentic Commerce Protocol (ACP)**, Google's **Universal Commerce Protocol (UCP)** and **Agent Payments Protocol (AP2)** — none of which has "won" yet.

## 2. Framing the build

The article's thesis converts into one product question: **can an AI shopping agent read our delivery promise, and is that promise good enough to win the comparison?** That splits into two workstreams:

- **A. Exposure** — make delivery/fulfillment data structured, accurate, and machine-readable at the point agents evaluate it (pre-checkout).
- **B. Substance** — once agents *can* read the promise, the promise itself (speed/cost/reliability/returns/sustainability) has to actually be competitive.

Everything below is organized as a requirements set for a **Delivery Promise & Agentic Checkout Readiness** initiative.

## 3. Functional requirements

### 3.1 Structured delivery data (the core deliverable)
- Expose, per SKU / per delivery address (postcode-level, not just region-level): earliest delivery date, delivery window, cutoff time for same/next-day, carrier options, price per option, and confidence/accuracy of the estimate.
- Expose returns terms as structured data: window length, who pays return shipping, restocking fees, refund vs. exchange, drop-off vs. pickup.
- Expose a sustainability/carbon signal per delivery option if the business tracks one (increasingly used as a tiebreaker signal per the article).
- Real product feed, not a static one — availability and delivery promises must reflect live inventory and live carrier capacity, not a nightly batch that's stale by the time an agent reads it.

### 3.2 Agent-facing checkout surface
- Implement (or map existing checkout to) at least one agentic commerce protocol: OpenAI/Stripe **ACP** (product feed + agentic checkout + delegated payment/auth) and/or Google's **UCP**. Treat protocol choice as a build decision, not an afterthought — see constraints below.
- Product feed endpoint(s) matching protocol schema requirements (e.g., ACP's gzip JSONL/CSV/XML feed, field limits, required fields, ISO 4217 currency, availability enum).
- Cart / checkout session API that an agent can call to get a live, itemized quote including delivery options — not just a redirect to a human-facing checkout page.
- Delegated payment support (tokenized/shared payment credentials, e.g. Stripe's shared payment token model or Google AP2 payment mandates) so an agent can complete a purchase without handling raw card data.
- Delegated authentication (OAuth2-style) so an agent can act on a known customer's behalf where applicable, without owning the customer's password.

### 3.3 Delivery Promise Engine
- A service that computes the delivery promise per (SKU, quantity, destination, carrier, time-of-query) rather than a static "3-5 days" string — this is the thing agents are actually comparing.
- Multi-carrier rate/ETA aggregation, so the engine can offer (and be compared on) more than one fulfillment option.
- A promise-accuracy feedback loop: log promised-vs-actual delivery dates and feed that back into the confidence score exposed to agents (an agent that gets burned by a bad promise will down-rank the merchant next time — accuracy is itself a competitive input).

### 3.4 Observability / analytics
- Detect and tag agent-originated traffic and transactions separately from human browser traffic (agent user-agents, API-key/OAuth client IDs, protocol-specific request signatures).
- Dashboard: agent-referred impressions → comparisons won/lost → checkouts → completed deliveries, so the business can tell whether the exposed delivery data is actually winning agent comparisons.
- A/B or monitoring capability to test how changes to delivery promise data (e.g., adding a carrier, tightening a window) affect agent-driven conversion.

## 4. Non-functional requirements
- **Latency & availability**: agent calls happen synchronously inside a user's chat/shopping session; a slow or flaky feed/API means the merchant is skipped in that comparison. Target the same SLAs as a live checkout API (sub-second reads, high uptime), not batch-job tolerances.
- **Data freshness**: delivery promises must reflect real cutooff times and real inventory at query time — stale data risks broken promises, which damages both customer trust and the agent's confidence score of the merchant.
- **Security / PCI compliance**: delegated payment tokens still touch cardholder data flows; scope this as a PCI-DSS-relevant change, not a marketing integration.
- **Fraud controls**: agent-initiated checkout is a new abuse surface (token replay, scripted mass-checkout, promo abuse) — needs its own risk rules distinct from human-checkout fraud rules.
- **Versioning / protocol churn**: ACP, UCP, and AP2 are all young and evolving; the integration layer should be abstracted so a schema/protocol version bump doesn't require a checkout rewrite.
- **Regulatory accuracy**: delivery-date and returns claims exposed to agents are still consumer-protection-regulated (e.g., UK/EU distance-selling rules on delivery estimates) — an inaccurate machine-readable promise is a compliance issue, not just a UX one.

## 5. Constraints

**Standards fragmentation.** No single winning protocol yet — ACP (OpenAI/Stripe/Meta), Google's UCP, and AP2 overlap but aren't identical. Building against one exclusively risks being invisible to agents built on another. This is the single biggest architectural constraint right now.

**Legacy commerce/OMS/WMS stacks.** Most delivery-promise logic today lives in checkout templates, carrier contracts, and WMS systems that were never designed to expose postcode-level, real-time, machine-readable data via API — this is usually the largest engineering lift, not the agent-facing API itself.

**Carrier data gaps.** Many carriers don't expose real-time, granular SLA/ETA data via API at all; some delivery promises are still estimated from static tables. The Delivery Promise Engine is only as good as the weakest carrier integration feeding it.

**Cost of a promise-accuracy feedback loop.** Tracking promised-vs-actual delivery per order at scale, and feeding that into a live confidence score, is nontrivial data infrastructure most retailers don't already have.

**Attribution ambiguity.** There's no standardized "this visit/purchase came from an agent, and lost/won against these competitors" signal yet — measuring ROI on this investment is currently best-effort.

**Payment delegation risk & liability.** Delegated payment tokens shift some fraud and chargeback liability questions that need legal/finance sign-off, not just an engineering integration.

**Organizational silos.** Delivery/logistics data has historically been a back-office, post-purchase concern owned by ops; this reframes it as a pre-purchase, marketing/conversion-relevant asset — that's a cross-team (ops + digital/e-commerce + data) coordination problem, not just a dev task.

**Vendor lock-in risk.** Adopting a payment-processor-specific protocol (e.g., ACP via Stripe) may implicitly couple checkout/payments vendor choice to agentic-commerce readiness.

## 6. Phased roadmap

| Phase | Goal | Key work |
|---|---|---|
| 0 — Audit | Know where you stand | Inventory current delivery-promise sources (static copy vs. live calc), map existing checkout API surface, identify carrier API gaps |
| 1 — Expose (MVP) | Become machine-readable | Publish a structured product+delivery feed (ACP-schema shaped), even if delivery data is still relatively static/rule-based |
| 2 — Compute | Make the promise real-time | Build/extend the Delivery Promise Engine: live multi-carrier ETA + cost aggregation per destination |
| 3 — Transact | Let agents complete checkout | Implement agentic checkout session API + delegated payment/auth per chosen protocol(s); add agent-specific fraud rules |
| 4 — Measure | Prove it's working | Agent-traffic tagging, comparison-won/lost analytics, promise-accuracy feedback loop |
| 5 — Harden & abstract | De-risk standards churn | Abstraction layer so a second protocol (UCP, etc.) can be added without a rewrite; ongoing accuracy tuning |

## 7. Success metrics
- % of SKUs with structured, real-time delivery data exposed (vs. static text)
- Delivery promise accuracy rate (promised date vs. actual, tracked over time)
- Agent-attributed traffic/checkout share, and win rate in agent comparisons where measurable
- Reduction in "invisible to agent" failure cases (malformed feed entries, missing fields, timeouts)

## 8. Open questions to resolve before committing engineering time
1. Which protocol(s) do we target first — ACP, UCP, both, or a protocol-agnostic abstraction? (depends heavily on which AI shopping surfaces our customers actually use)
2. Do our current carrier contracts even support the real-time API access this requires, or is that a procurement/negotiation item first?
3. Who owns "delivery promise accuracy" as a metric — ops, e-commerce, or a new cross-functional owner?
4. What's our fraud/legal position on delegated payment tokens before we enable agent-completed checkout?
