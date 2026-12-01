# Session 3 · 05 Sep 2026

**Context.** Professor discussed the "art of the possible", writing requirements in the stakeholder's own voice, turning vague business needs into a real AI/ML target, data and consent risk, and a case on **aspect-based sentiment analysis** of product reviews.

## Role and Responsibility of AI PM

- Knowing what AI can do today (vision, text-to-speech, etc.) so I can reimagine workflows rather than copy existing ones. Build a "category killer", not a clone.
- Writing the PRD in stakeholder language ("I as a ride-giver want…"), with one consistent set of terms across the team. System numbers (e.g. 10,000 concurrent users) belong in the product spec, not the PRD. Like a business glossary in data governance.
- Treating the system as a black box with inputs and outputs: question which inputs can be dropped, and which new inputs are now cheap enough to add.
- Acting as a custodian of customer data, not its owner: consent, purpose limits and deletion rights (DPDPA, GDPR, CCPA). This is very close to my data stewardship work.
- Using customer feedback in decisions: a sentiment dashboard for products already in market.

## Decisions to be made by AI PM

- Which stakeholder requests to serve and which segments to drop. I don't have to build everything that is asked.
- What the real AI/ML target is: e.g. "inventory available on the shelf", not "model accuracy". Optimising the wrong target beautifully is the main risk.
- Which data to collect first, and whether we have consent to use it for this purpose.
- Where to invest based on feature-level sentiment: extend a lead, catch up where we lag, or leave a strength alone. An opinion is a quintuple (object, feature, sentiment, holder, time), so simple positive/negative classifiers are not enough.

## Key Takeaways

- Start from the customer's problem and its value, not the technology.
- Hidden human signals matter: "my mother was angry I didn't tell her before buying" tells me the purchase is a significant, family-level decision.
- Stated needs are often not real needs. Dig deeper before modelling.
- Products built without consent and governance are "dead on arrival". This validates my governance-first approach.
- Marketing can't rescue a product with built-in adoption barriers. Fix the product first.
