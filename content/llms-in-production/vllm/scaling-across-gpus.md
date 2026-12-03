# Scaling across GPUs

Our Gemma Pod had two RTX 4090s. We timed the same 200 requests with Gemma 4 E4B on one GPU, split across both, and copied onto both.

**Main topics**

- Tensor parallelism: one copy of the model split across GPUs.
- The three setups we compared, and the flags two GPUs without P2P need.
- Results: one GPU against TP=2 and DP=2.
- How we measured.

## Tensor parallelism

**Tensor parallelism** (TP) splits every layer between the GPUs: each holds half of every weight matrix, computes its half, and the two combine their partial results inside every layer, after the attention and after the feed-forward block. It is how a model too large for one GPU is served, and it also leaves more memory for the KV cache.

## Three setups

Only a few flags change between the three setups we compared:

| Setup | GPUs | US$/h | Flags | Environment |
|---|---|---|---|---|
| 1 GPU | 1x RTX 4090 | 0.89 | `--tensor-parallel-size 1` | `CUDA_VISIBLE_DEVICES=0` |
| TP=2 | 2x RTX 4090 | 1.78 | `--tensor-parallel-size 2 --disable-custom-all-reduce` | `NCCL_P2P_DISABLE=1` |
| DP=2 | 2x RTX 4090 | 1.78 | `--data-parallel-size 2 --disable-custom-all-reduce` | `NCCL_P2P_DISABLE=1` |

The two 4090s are PCIe cards without NVLink, and the RTX 4090 does not support direct GPU-to-GPU transfers (P2P). `NCCL_P2P_DISABLE=1` makes NCCL, the library that moves data between GPUs, go through host memory instead, and `--disable-custom-all-reduce` turns off vLLM's own exchange kernel, which copies directly between GPUs and hung on our Pod.

## Results

Each setup answered the same 200 requests:

| Setup | Time to first token, median | Time to first token, p95 | Time to last token, median |
|---|---|---|---|
| 1 GPU | 0.52 s | 0.90 s | 2.07 s |
| TP=2 | 0.62 s | 1.04 s | 1.81 s |
| DP=2 | 0.51 s | 0.86 s | 2.04 s |

![Median time to first and last token for one GPU, TP=2 and DP=2](figures/latency-by-setup.png)

*Gemma 4 E4B on RTX 4090s: median latency per setup over 200 requests, 4 at a time.*

TP=2 finished answers 13% sooner (1.81 s against 2.07 s). Generating each token means reading the model's 4.5B effective parameters from GPU memory, and with TP each GPU reads only half of them. The first token came later (0.62 s against 0.52 s), most likely the cost of the exchanges between the GPUs inside every layer, which on our Pod go through host memory. For a model that fits on one GPU, TP=2 doubled the hourly price to finish answers 13% sooner. What DP=2 did is on [Scaling across instances](scaling-across-instances.md).

## How we measured

Our benchmark sent 10 prompts in Portuguese, 5 short (55 to 107 characters), 3 medium (410 to 568) and 2 long (about 1,900), 20 times each: 200 requests per setup, 4 at a time, streamed, with answers capped at 128 tokens and reasoning off. We put a random ID at the start of every message so that requests could not reuse each other's cached prompt (see [Prefix caching](../inference-optimization/prefix-caching.md)). We took the times at the client, through the RunPod proxy URL, so each one includes the network round trip. Prompt length barely moved them: on one GPU, the median time to first token was between 0.52 s and 0.53 s for every prompt size.

## Further material

- Scaling: [parallelism and scaling](https://docs.vllm.ai/en/latest/serving/parallelism_scaling/) · [engine arguments](https://docs.vllm.ai/en/latest/configuration/engine_args/)
- GPU-to-GPU links: [NCCL: troubleshooting GPU-to-GPU communication](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/troubleshooting/gpu_troubleshooting.html) · [vLLM hangs on PCIe GPUs without `--disable-custom-all-reduce`](https://discuss.vllm.ai/t/vllm-hangs-during-worker-initialization-on-blackwell-pcie-gpus-unless-disable-custom-all-reduce-is-used/2540)
- Gemma 4 E4B: [model card](https://huggingface.co/google/gemma-4-E4B-it) · [vLLM recipe](https://recipes.vllm.ai/Google/gemma-4-E4B-it)
