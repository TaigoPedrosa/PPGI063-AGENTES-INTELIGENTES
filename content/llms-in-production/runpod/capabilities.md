# Capabilities

RunPod rents GPUs by the second. For our class demo we served Gemma 4 E4B with vLLM on a RunPod Pod, and kept the model weights on a RunPod volume between sessions.

**Main topics**

- Pods: the parts of a Pod, and the ones we used.
- Cloud tiers and prices per GPU.
- Storage: where files live, and which outlive a Pod.
- Networking: public HTTPS URLs and TCP ports.
- Beyond Pods: Serverless endpoints and Instant Clusters.

## Pods

A Pod is a container on a rented machine with one or more GPUs, where you choose the software, the storage and the networking. These are the parts of a Pod and what we used:

| Part | Our setup |
|---|---|
| GPU type and count | 2x RTX 4090 for Gemma 4 E4B, and 2x RTX PRO 6000 configured for Qwen3.8-Flash-Next in our quantization notebook |
| Cloud | Secure Cloud |
| Image | A container with vLLM |
| Start command | `vllm serve` with the model's flags (see [OpenAI-compatible server](../vllm/openai-compatible-server.md)) |
| Environment variables | `CUDA_VISIBLE_DEVICES`, `NCCL_P2P_DISABLE` |
| Storage | The Global Volume `genai-demo`, where our setup downloads the weights of the three models |
| Exposed port | HTTP 8000 |

In the console, each Pod shows its GPUs, its start command (the same `vllm serve` line) and its connection options. The same fields can be set through RunPod's API, which is how our notebooks create their Pods.

## Cloud tiers and prices

- **Secure Cloud** runs in Tier 3 and Tier 4 data centers with high redundancy. **Community Cloud** runs on vetted third-party hosts, with variable reliability and lower prices.
- Billing is per second, with no fees for data in or out. Starting a Pod needs at least one hour of credit.

On-demand prices per GPU, December 2026:

| GPU | Memory | Community (US$/h) | Secure (US$/h) |
|---|---|---|---|
| RTX A5000 | 24 GB | 0.16 | 0.27 |
| RTX 3090 | 24 GB | 0.22 | 0.50 |
| RTX 4090 | 24 GB | 0.34 | 0.89 |
| RTX 5090 | 32 GB | 0.69 | 1.39 |
| A40 | 48 GB | 0.35 | 0.59 |
| RTX PRO 6000 | 96 GB | 1.69 | 2.69 |

At Secure Cloud prices, our Gemma Pod cost US$ 1.78/h (2x RTX 4090), and the Pod we configured for Qwen3.8-Flash-Next costs US$ 5.38/h (2x RTX PRO 6000). Every card in the table holds Gemma 4 E4B's 16 GB of weights on its own.

## Storage

| Storage | Where it lives | After the Pod stops | After the Pod is terminated | Price per GB per month |
|---|---|---|---|---|
| Container disk | Inside the Pod | Erased | Erased | US$ 0.10 while running |
| Volume disk (`/workspace`) | The Pod's machine | Kept | Erased | US$ 0.10 running, 0.20 stopped |
| Network volume | One data center | Kept | Kept | US$ 0.07 up to 1 TB, 0.05 above |
| Global Volume | Any region | Kept | Kept | 100 GB free, then US$ 0.09 plus request fees |

We kept the weights on a Global Volume, `genai-demo`. A Global Volume is meant for files written once and read many times, like model weights: any Pod in any region mounts it at `/workspace`, so a new Pod starts `vllm serve` without downloading the model again. The three models our setup downloads take about 380 GB, roughly US$ 25 a month at that rate.

## Networking

- Each exposed HTTP port gets a public HTTPS URL, `https://<pod-id>-<port>.proxy.runpod.net`, with no certificate or load balancer to set up. A request through it fails with error 524 if the server does not start responding within 100 seconds.
- A TCP port can be exposed on a public IP instead, but its external number changes when the Pod restarts, and the traffic is not encrypted by default.

## Beyond Pods

- **Serverless** endpoints run workers that scale to zero when idle. RunPod's vLLM worker serves the same OpenAI-compatible API, and a cold start (starting the container and loading the model) is billed.
- **Instant Clusters** join 2 to 8 machines (16 to 64 GPUs) with fast links between them, for models too large for one machine.

## Further material

- Pods: [overview](https://docs.runpod.io/pods/overview) · [choosing a Pod](https://docs.runpod.io/pods/choose-a-pod) · [pricing](https://docs.runpod.io/pods/pricing) · [managing Pods](https://docs.runpod.io/pods/manage-pods) · [exposing ports](https://docs.runpod.io/pods/configuration/expose-ports) · [templates](https://docs.runpod.io/pods/templates/manage-templates)
- Prices: [runpod.io/pricing](https://www.runpod.io/pricing)
- Storage: [network volumes](https://docs.runpod.io/storage/network-volumes) · [Global Volume](https://docs.runpod.io/storage/globalvolume)
- Beyond Pods: [Serverless vLLM](https://docs.runpod.io/serverless/vllm/overview) · [Instant Clusters](https://docs.runpod.io/instant-clusters)
- vLLM on RunPod: [vLLM's RunPod guide](https://docs.vllm.ai/en/latest/deployment/frameworks/runpod/)
