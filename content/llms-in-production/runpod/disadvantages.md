# Disadvantages

What we had to work around on RunPod, and what to plan for before serving from it in production.

**Main topics**

- GPU-to-GPU links: no P2P between our RTX 4090s.
- A public URL that vLLM's API key only partly guards.
- Capacity: a stopped Pod can lose its GPU.
- The account balance: Pods stop when it runs out.
- No SLA on Pods.

## GPU-to-GPU links

RunPod's docs do not say which Pods have NVLink. On our 2x RTX 4090 Pod the GPUs talk over PCIe, the RTX 4090 does not support direct GPU-to-GPU transfers (P2P), and vLLM's own exchange kernel hung. We got vLLM running only with `NCCL_P2P_DISABLE=1` and `--disable-custom-all-reduce`, which route the exchange through host memory, and splitting Gemma across both 4090s delayed its first token (see [Scaling across GPUs](../vllm/scaling-across-gpus.md)).

## A public URL

Anyone who knows a Pod's proxy URL can reach it; the Pod ID only obscures it. vLLM's `--api-key` guards only some of its routes: its [security guide](https://docs.vllm.ai/en/latest/usage/security/) warns that `/invocations` and others run inference without the key, and recommends a reverse proxy that lets through only the routes you choose. The server must also start answering within the proxy's 100 seconds, so long answers have to be streamed.

## Capacity

A stopped Pod can lose its GPU to another customer and fail to restart, and a network volume ties its Pods to the GPUs of its data center.

## The account balance

Pods stop when the balance reaches zero. A Pod without a network volume is then terminated and its data lost, and a Global Volume is deleted 15 days after the balance runs out. Auto-pay and low-balance notifications, in the billing console, guard against both.

## No SLA on Pods

RunPod holds ISO 27001 certification and has completed a SOC 2 Type II examination, but advertises SLA-backed uptime only for its reserved clusters, not for Pods. The [cost comparison](../self-managed-vs-api/risks-and-costs-not-included.md) weighs what a missing SLA means for contracts and data residency.

## Further material

- GPU-to-GPU links: [hangs on PCIe GPUs without `--disable-custom-all-reduce`](https://discuss.vllm.ai/t/vllm-hangs-during-worker-initialization-on-blackwell-pcie-gpus-unless-disable-custom-all-reduce-is-used/2540) · [NCCL: troubleshooting GPU-to-GPU communication](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting/gpu_troubleshooting.html)
- A public URL: [vLLM's security guide](https://docs.vllm.ai/en/latest/usage/security/) · [exposing ports](https://docs.runpod.io/pods/configuration/expose-ports)
- Capacity and balance: [managing Pods](https://docs.runpod.io/pods/manage-pods) · [Pod pricing](https://docs.runpod.io/pods/pricing) · [network volumes](https://docs.runpod.io/storage/network-volumes) · [Global Volume](https://docs.runpod.io/storage/globalvolume)
- Compliance: [RunPod compliance](https://www.runpod.io/legal/compliance)
