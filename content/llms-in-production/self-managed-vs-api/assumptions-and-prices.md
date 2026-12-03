# Assumptions and prices

## 2. Calculation assumptions

- Month of 730 hours, that is, the GPU is on 24 hours a day. Anyone who turns the machine off outside usage hours pays proportionally less on hourly-billed plans.
- Scenario A, 8-billion-parameter model: takes about 16 GB in FP16 and fits on a 24 GB GPU.
- Scenario B, 70-billion-parameter model in FP8: takes about 70 GB for the weights alone, requires at least one 80 GB GPU and, in practice, leaves little margin for context cache on a single GPU.
- Traffic scenario for per-token APIs: 5,000 conversations per day (150,000 per month), with 1,500 input tokens and 400 output tokens per conversation. This gives 225 million input tokens and 60 million output tokens per month, 285 million in total.
- Prices for Brazilian regions (São Paulo on AWS and Google Cloud, Brazil South on Azure) were not collected. The values below are from the US regions used in the sources and may differ in Brazil.

## 3. Collected prices

This section gathers the list prices collected for each provider, in three tables: single GPU per hour (3.1), nodes of 8 H100 GPUs (3.2) and per-token APIs (3.3). The first two apply to those who rent the machine and operate the model. The third applies to those who pay only for usage.

### 3.1 Single GPU, per hour and per month

The table below lists each provider's single-GPU instances, with the price per hour and the monthly equivalent for a machine kept on 730 hours. The columns show the provider, the instance name, the GPU model with its memory and the two dollar values. For RunPod, the table gives two values: Community Cloud (the lower one) and Secure Cloud.

| Provider | Instance or product | GPU | US$/hour | US$/month (730 h) |
| --- | --- | --- | --- | --- |
| AWS | g5.xlarge | A10G 24 GB | 1.006 | 734.38 |
| AWS | g6e.xlarge | L40S 48 GB | 1.861 | 1,358.53 |
| Google Cloud | g2-standard-4 | L4 24 GB | about 0.71 | about 518.30 |
| Google Cloud | a2-ultragpu-1g | A100 80 GB | about 5.03 | about 3,671.90 |
| Azure | NC24ads A100 v4 | A100 80 GB | 3.673 | 2,681.29 |
| Azure | NC40ads H100 v5 | H100 NVL 94 GB | 6.98 | 5,095.40 |
| RunPod | Pod L40S | L40S 48 GB | 0.79 (Community) to 1.09 (Secure) | 576.70 to 795.70 |
| RunPod | Pod A100 PCIe | A100 80 GB | 1.19 (Community) to 2.09 (Secure) | 868.70 to 1,525.70 |
| RunPod | Pod H100 PCIe | H100 80 GB | 1.99 (Community) to 2.89 (Secure) | 1,452.70 to 2,109.70 |
| RunPod | Pod H100 SXM | H100 80 GB | 2.69 (Community) to 4.39 (Secure) | 1,963.70 to 3,204.70 |
| Together AI | Dedicated endpoint | H100 80 GB | 5.49 | 4,007.70 |

**Note on AWS:** AWS has also rented a single H100 as the [p5.4xlarge](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-p5-single-gpu-instances-now-available/) since Aug 12, 2025, On-Demand in regions that include São Paulo, but the sources consulted give no reliable price for it, so the only on-demand H100 priced here is the 8-GPU node p5.48xlarge (section 3.2).

**Note on Google Cloud:** the only A3 configuration with H100 sold on demand is the 8-GPU node a3-highgpu-8g (section 3.2).

### 3.2 Nodes of 8 H100 GPUs

The table below shows the nodes of 8 H100 GPUs, which according to the sources consulted are the way to buy on-demand H100 on Google Cloud, and the only H100 option priced here for AWS (see the note on AWS in section 3.1). On Azure the 1-GPU version also exists, listed in section 3.1. For RunPod, the 8-GPU cluster is included. The cost per GPU-hour allows comparison with section 3.1, but the monthly value is charged for the whole node, even if the model uses only one GPU.

| Provider | Instance | US$/hour | US$/GPU-hour | US$/month (730 h) |
| --- | --- | --- | --- | --- |
| AWS | p5.48xlarge | 55.04 | 6.88 | 40,179.20 |
| Google Cloud | a3-highgpu-8g | 87.83 to 88.49 (see notice below) | 10.98 to 11.06 | 64,115.90 to 64,597.70 |
| Azure | ND96isr H100 v5 | 98.32 | 12.29 | 71,773.60 |
| RunPod | H100 SXM Cluster (8 GPUs) | 38.32 (4.79 per GPU) | 4.79 | 27,973.60 |

**Notice on Google Cloud:** most of the sources consulted list the a3-highgpu-8g between US$ 87.83 and US$ 88.49 per hour, but an aggregator with collection on Nov 26, 2026 reports US$ 43.04 per hour for the smallest A3 H100 node. This discrepancy was not resolved.

### 3.3 Per-token APIs

On APIs the cost depends on consumption, not on machine uptime. The table below gives the price per 1 million tokens, on the standard tier, with separate columns for input tokens (the text sent to the model) and output tokens (the text generated). It includes Llama 3.3 70B, an open model offered by Together AI, and five proprietary OpenAI models, from cheapest to most expensive.

| Provider | Model | Input | Output |
| --- | --- | --- | --- |
| Together AI | Llama 3.3 70B | 1.04 | 1.04 |
| OpenAI | GPT-6 Luna | 0.10 | 0.50 |
| OpenAI | GPT-5.4 nano | 0.20 | 1.25 |
| OpenAI | GPT-5.4 mini | 0.75 | 4.50 |
| OpenAI | GPT-6.1 Sol (up to 272K input tokens) | 2.00 | 10.00 |
| OpenAI | GPT-6 Astra | 10.00 | 50.00 |

**Note:** the GPT-5 family, GPT-5 mini and GPT-5 nano, has a shutdown announced for Dec 11, 2026. It should not be adopted in a new project.
