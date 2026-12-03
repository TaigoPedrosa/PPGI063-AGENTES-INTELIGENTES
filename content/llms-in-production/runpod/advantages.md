# Advantages

What RunPod did well for serving our demo model.

**Main topics**

- Price: the cheapest single H100 in the cost comparison.
- Per-second billing: a class session cost a few dollars.
- Weights that outlive Pods: new GPUs or flags without a new download.
- Plain containers: the same `vllm serve` as anywhere else.
- A wide range of GPUs, from 24 GB cards to the 288 GB B300.

## Price

In the [cost comparison](../self-managed-vs-api/estimated-monthly-cost.md), RunPod was the cheapest way to rent a single H100: US$ 1,453 to 2,110 a month, against US$ 4,008 for Together AI's dedicated endpoint and US$ 5,095 for Azure's H100 NVL.

## Per-second billing

Our Gemma Pod cost US$ 1.78 an hour, so a class session cost us a few dollars, and a stopped Pod costs only its storage.

## Weights that outlive Pods

With the weights on a volume, changing GPUs or flags means restarting `vllm serve`, not downloading the model again. We ran our three Gemma setups on the same Pod, one after another.

## Plain containers

A Pod runs any Docker image, so the server is the same `vllm serve` that runs anywhere else, and leaving RunPod means moving a container and a command.

## A wide range of GPUs

RunPod rents GPUs from 24 GB cards at US$ 0.16/h to the H100, H200, B200 and 288 GB B300, in multi-GPU Pods and clusters.

## Further material

- Prices: [runpod.io/pricing](https://www.runpod.io/pricing) · [Pod pricing](https://docs.runpod.io/pods/pricing)
- Storage: [Global Volume](https://docs.runpod.io/storage/globalvolume) · [network volumes](https://docs.runpod.io/storage/network-volumes)
- Containers: [templates](https://docs.runpod.io/pods/templates/manage-templates) · [vLLM's RunPod guide](https://docs.vllm.ai/en/latest/deployment/frameworks/runpod/)
- GPUs: [choosing a Pod](https://docs.runpod.io/pods/choose-a-pod) · [Instant Clusters](https://docs.runpod.io/instant-clusters)
