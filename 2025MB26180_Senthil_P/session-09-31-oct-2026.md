# Session 9 · 31 Oct 2026

**Context.** Professor discussed on monetisation: how to price an AI product whose cost to serve grows with usage.

## Role and Responsibility of AI PM

- Owning **unit economics**: sunk vs. incremental cost, inference cost that grows with heavy use, overheads spread over volume, contribution margin by workflow path and by customer segment.
- Negotiating rate-limit and capacity terms with LLM and SMS providers before growth arrives.

## Decisions to be made by AI PM

- **Pricing approach.** Prefer target costing: start from what the customer will pay, subtract the margin, and get the maximum allowed cost. Avoid cost-plus.
- **Pricing model:** usage-based, subscription, hybrid (base + overage), API-call, or **outcome/gain-share**. Customers value outputs; our costs are inputs. Outcome pricing wins more deals and can earn more, but we carry the risk.
- What to do when the AI fails to deliver: still charge, or absorb the cost? Cap agent loops so they can't burn tokens endlessly.
- The latency × cost × quality × trust sweet spot, including model routing (cheap vs. frontier) and prompt size.
- Cross-subsidies (free patients, paying doctors), and offering a cheaper plan to keep customers who over-pay.
- Standalone AI product, premium AI tier, or a feature inside a larger product or ecosystem.

## Key Takeaways

- Customers buy the outcome (a safety net, health), not our product. Price around how they experience value.
- A product can be great and still commercially weak. A tsunami of inference costs can arrive just as adoption takes off.
- Economics shapes architecture: Oracle licensing per connection or per core drove database consolidation. Good architects need business sense.
- Platform value grows roughly with the square of users. Align with an ecosystem unless we can build one.
- Treat the project presentation as a VC pitch, with one slide on unit economics and one on competition.
