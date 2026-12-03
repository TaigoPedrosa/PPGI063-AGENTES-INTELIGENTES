# Break-even and viability

## 5. Break-even between API and own GPU

Comparing price only, without considering whether the GPU can actually serve the volume, the monthly consumption above which a 24/7 GPU becomes cheaper than the Together AI API for Llama 3.3 70B (US$ 1.04 per million tokens) is:

| Rented GPU 24/7 | Monthly cost (US$) | Break-even (millions of tokens per month) |
| --- | --- | --- |
| RunPod H100 PCIe Community | 1,452.70 | about 1,397 |
| RunPod H100 PCIe Secure | 2,109.70 | about 2,029 |
| Together AI dedicated H100 | 4,007.70 | about 3,854 |

**Note:** the traffic scenario in this document (285 million) is between 5 and 14 times below these thresholds. As long as real consumption stays below them, the per-token API is cheaper. This calculation ignores the operations work, described in [section 7](risks-and-costs-not-included.md).

## 6. Viability by provider

The assessment below assumes a small team, without a corporate cloud contract and without a requirement to run more than one GPU per model. If any of these assumptions changes, the verdict changes.

| Provider | Verdict | Justification |
| --- | --- | --- |
| AWS | Viable with caveats | g5 and g6e serve scenario A for US$ 734 to US$ 1,359 per month. The 8-GPU H100 node, at US$ 40,179 per month, is unviable for a single model; the single-H100 p5.4xlarge was not priced in this comparison. |
| Google Cloud | Viable only with L4 | L4 at about US$ 518 per month is the lowest cost among the general clouds. H100 requires an 8-GPU node, with a price that differs across sources. |
| Azure | Viable only with existing credit or contract | A100 80 GB at US$ 2,681 and H100 NVL at US$ 5,095 per month; the H100 NVL is the most expensive single GPU in this comparison. The 8-GPU ND node, at US$ 71,774, is unviable. It is worth it when integration with already contracted Microsoft services weighs more than the price. |
| RunPod | Viable, lowest cost per GPU | H100 from US$ 1,453 to US$ 2,110 per month. Lowest cost on the list, with the support and capacity caveats from [section 7](risks-and-costs-not-included.md). |
| Together AI | Viable, best starting point for an open model | No server to manage and cost proportional to usage. The dedicated endpoint (US$ 4,008 per month) only pays off with constant, high traffic. |
| OpenAI | Viable, if the proprietary model suffices | Lowest cost at low volume (from US$ 52.50 to US$ 438.75 per month in the traffic scenario). Does not host open models or custom fine-tuned models outside what OpenAI offers. |
