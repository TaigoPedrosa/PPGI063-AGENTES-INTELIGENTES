# Recommendation by scenario

This section associates each usage profile with the most suitable option, based on the costs in sections [4](estimated-monthly-cost.md) and [5](break-even-and-viability.md) and the caveats in [section 7](risks-and-costs-not-included.md). The volume limits are approximate and must be recalculated with the project's real consumption.

- Prototype or volume below about 300 million tokens per month: per-token API. OpenAI if a proprietary model suffices. Together AI if an open model is needed.
- Open 8B model with constant traffic: Google Cloud L4 (about US$ 518 per month) or RunPod L40S (US$ 577 to US$ 796 per month).
- Open 70B model with constant traffic above 1.4 to 2 billion tokens per month: RunPod H100, preferring Secure Cloud in production.
- Requirement for SLA, audit or data residency: AWS, Google Cloud or Azure in a Brazilian region, with its own quote instead of the public list price.
- One-off training or fine-tuning: RunPod by the hour, turning the Pod off when finished.
