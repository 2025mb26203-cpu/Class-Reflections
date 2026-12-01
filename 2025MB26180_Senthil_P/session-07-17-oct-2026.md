# Session 7 · 17 Oct 2026

**Context.** Professor covered pillar 3, AI inside the product, and what happens as it scales: more users, data, models, workflow complexity and AI cost.

## Role and Responsibility of AI PM

- Keeping a **customer-promise matrix** per segment (e.g. Uber: "cab at your door in 3 minutes") and stress-testing answer quality under load, not just uptime and latency.

## Decisions to be made by AI PM

- When to use a small model (SLM), a large model or a frontier model, and how to route (a tiny router model, caching, tiering), keeping privacy limits on caching in mind.
- Team design: "commandos" for sprints vs. a "regular army" for steady operations. Don't measure everyone the same way.

## Key Takeaways

- User expectations harden faster than infrastructure can catch up. Legal disclaimers won't protect us once people depend on the product.
- A great demo can cost \$20–40 in API calls. If every trial costs that much, growth will expose broken unit economics.
- Governance must scale faster than the number of agents we run. This is the most important point for my AI governance work.
- Semantic versioning (semver.org) is necessary but not enough for AI. Versioning is risk control, not bookkeeping.
