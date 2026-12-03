# Estimated monthly cost

This section converts the prices from [section 3](assumptions-and-prices.md) into monthly cost for the scenarios defined in [section 2](assumptions-and-prices.md): scenario A, 8B model (4.1), scenario B, 70B model in FP8 (4.2), and the traffic of 285 million tokens per month for per-token APIs (4.3). In general, the tables order the options from lowest to highest cost.

## 4.1 Scenario A, 8-billion-parameter model on a 24 GB GPU

The table below estimates the monthly cost of hosting an 8-billion-parameter model, which fits on a 24 GB GPU, with the machine on 24 hours a day. Each row is a combination of provider and GPU, and the value is the hourly price from [section 3.1](assumptions-and-prices.md) multiplied by 730 hours, rounded.

| Option | US$/month |
| --- | --- |
| Google Cloud, L4 24 GB | about 518 |
| RunPod, L40S 48 GB Community | 577 |
| AWS, g5.xlarge (A10G 24 GB) | 734 |
| RunPod, L40S 48 GB Secure | 796 |
| AWS, g6e.xlarge (L40S 48 GB) | 1,359 |

**Note:** Azure and Together AI are not in this table because the sources consulted do not give a 24 GB GPU with a comparable current price (the only reference for the Azure A10 is from March 2026 and was discarded as outdated).

## 4.2 Scenario B, 70-billion-parameter model in FP8

The table below estimates the monthly cost of hosting a 70-billion-parameter model in FP8, which requires at least one 80 GB GPU. The Note column points out the constraints of each option, such as the minimum of 8 GPUs per node on the AWS p5.48xlarge, Google Cloud and the Azure ND node.

| Option | US$/month | Note |
| --- | --- | --- |
| RunPod, H100 PCIe Community | 1,453 | No capacity guarantee ([section 7](risks-and-costs-not-included.md)) |
| RunPod, H100 PCIe Secure | 2,110 | Short memory margin for context cache |
| RunPod, H100 SXM Secure | 3,205 | |
| Together AI, dedicated H100 endpoint | 4,008 | |
| Azure, NC40ads H100 v5 (94 GB) | 5,095 | More memory per GPU |
| AWS, p5.48xlarge | 40,179 | Minimum of 8 GPUs, 7 of them idle if the model uses 1 |
| Google Cloud, a3-highgpu-8g | 31,419 to 64,598 | Minimum of 8 GPUs, price differs across sources |
| Azure, ND96isr H100 v5 | 71,774 | Minimum of 8 GPUs |

## 4.3 Traffic scenario (285 million tokens per month)

The table below compares the monthly cost of serving 285 million tokens per month (225 million input and 60 million output) through a per-token API and through a GPU rented 24 hours a day. The Calculation column shows the arithmetic, so the values can be redone with another volume.

| Option | Calculation | US$/month |
| --- | --- | --- |
| OpenAI GPT-6 Luna | 225 M × 0.10 + 60 M × 0.50 | 52.50 |
| OpenAI GPT-5.4 nano | 225 M × 0.20 + 60 M × 1.25 | 120.00 |
| Together AI, Llama 3.3 70B | 285 M × 1.04 | 296.40 |
| OpenAI GPT-5.4 mini | 225 M × 0.75 + 60 M × 4.50 | 438.75 |
| RunPod, H100 PCIe Community 24/7 | 730 h × 1.99 | 1,452.70 |
| RunPod, H100 PCIe Secure 24/7 | 730 h × 2.89 | 2,109.70 |
| Together AI, dedicated H100 endpoint 24/7 | 730 h × 5.49 | 4,007.70 |

**Note:** on per-token APIs the cost grows with usage and goes to zero without use. On GPUs rented by the hour the cost is fixed while the machine is on, regardless of the number of requests.
