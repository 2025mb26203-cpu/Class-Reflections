# Session 5 · 03 Oct 2026

**Context.** Professor discussed on using AI to build the product, starting with lessons from his own builds: coding agents (Claude, Codex) swing in quality, stop midway and make silent assumptions.

## Role and Responsibility of AI PM

- Telling apart model randomness (stable error rate; fix seed and temperature) from provider instability (quality changes behind the API). Track output quality continuously.
- Keeping every vendor and model pluggable. There are two main API standards, OpenAI-style and Anthropic-style. Gateways help but add latency.
- Watching for AI "assumption drift". Example: told to test with 3 banks, the agent assumed there would always be exactly 3.

## Decisions to be made by AI PM

- Go / no-go / conditional go / rework at each gate. Decide fast, and don't let governance become after-the-fact paperwork.
- How heavy the process should be: right-sized governance, not ISO-style bureaucracy. This is a balance I constantly look for in my own governance work.

## Key Takeaways

- Same input can give different output in production, and I won't know which customer got a bad answer. Build monitoring.
- A prototype is not a product. Things that work in demo often fail in pilot, and pilots often fail at scale. Each stage may need different people.
- An MVP needs a strong core, not complete plumbing. Manual steps are fine if the core decision is right.
- Don't keep adding requirements while waiting for a customer. Freeze a version.
