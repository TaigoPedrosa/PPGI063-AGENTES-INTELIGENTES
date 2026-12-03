# Risks and costs not included in the numbers

The price comparisons in the previous sections leave out costs and risks that change the result in practice. This section lists the main ones: storage, GPU capacity, operations work, account balance, compliance, data handling, currency and price instability.

- Storage: on RunPod, network volume costs US$ 0.07 per GB per month below 1 TB. A 70B model in FP8 takes about 70 GB, that is, about US$ 4.90 per month. On the general clouds there is a separate charge for disk and, in general, for data egress.
- Capacity: on RunPod Community Cloud, cheap GPUs often appear as unavailable. For production, consider Secure Cloud.
- Operations: on a rented GPU, the team is responsible for the container image, inference server, updates, monitoring and restart on failure. On APIs, none of this.
- RunPod balance: Pods stop when the balance reaches zero. Pods without a network volume are terminated and lose their data. Enable automatic billing and low-balance alerts.
- Contracts and compliance: RunPod does not publish an SLA comparable to those of the three general clouds in the sources consulted. If there is a contractual requirement for SLA, certifications or data residency in Brazil (LGPD, Brazil's General Data Protection Law), this favors AWS, Google Cloud or Azure in a Brazilian region, at a higher cost.
- Data sent to APIs: Together AI and OpenAI process the prompts on third-party infrastructure. For students' personal data or other sensitive data, read the retention and data-use terms before adopting.
- Currency: all values are in dollars. Billing on an international card includes IOF and exchange-rate variation, not considered here.
- Price instability: AWS raised the price of GPU Capacity Blocks twice in 2026, and OpenAI retires models with a few months' notice. Plan a quarterly cost review.
