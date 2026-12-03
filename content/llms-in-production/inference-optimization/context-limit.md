# Context limit

Every token a conversation has seen keeps its keys and values in the KV cache, so GPU memory is split between the weights and the conversations in flight.

**Main topics**

- How vLLM sizes the KV cache at startup.
- The flags we set for Gemma 4 E4B and Qwen3.8-Flash-Next.
- What each token costs in each model.
- Other levers: an FP8 KV cache, freeing GPU memory, chunked prefill.

## How vLLM sizes the KV cache

At startup vLLM loads the weights, measures the working memory a full batch needs, gives what is left within `--gpu-memory-utilization` to the KV cache, and logs the result as a token count and as how many full-length conversations fit at once (lines such as `GPU KV cache size: 643,232 tokens` and `Maximum concurrency for 40,960 tokens per request: 15.70x` in vLLM's docs).

A longer `--max-model-len` reserves nothing per conversation, because PagedAttention takes blocks as a conversation grows, but fewer conversations of the full length fit at once, a request longer than the limit is rejected, and vLLM refuses to start if a single conversation of that length does not fit in the KV cache.

## The flags we set

These are the memory flags in our commands for Gemma 4 E4B (see [OpenAI-compatible server](../vllm/openai-compatible-server.md)) and Qwen3.8-Flash-Next (see [Quantized models](quantized-models.md)):

| Flag | Gemma 4 E4B | Qwen3.8-Flash-Next | What it controls |
|---|---|---|---|
| `--max-model-len` | 8192 | 32768 | Longest conversation, prompt plus answer |
| `--gpu-memory-utilization` | 0.90 | 0.92 | Share of the GPU's memory the instance may use; the KV cache gets what is left |
| `--max-num-seqs` | default | 32 | Conversations processed at once |
| `--max-num-batched-tokens` | default | 8192 | Tokens processed per step, which caps the memory peak of long prompts |
| `--kv-cache-dtype` | auto (BF16) | fp8 | Bytes per cached value: fp8 halves them, so twice the tokens fit |
| `--attention-config.indexer_kv_dtype` | | fp8 | The same for the cache of the sparse-attention indexer |
| `--engram-config` | | `{"cpu_offload": true}` | Keeps the n-gram table in host RAM instead of on the GPU |

## What each token costs

It depends on the architecture:

- **Gemma 4 E4B:** 35 of its 42 layers attend only to the last 512 tokens, so their cache stops growing there, and its last 18 layers reuse the cache of earlier layers instead of keeping their own. That leaves 4 global layers whose cache grows with the conversation.
- **Qwen3.8-Flash-Next:** its 36 Gated DeltaNet layers keep a fixed-size state per conversation instead of a growing cache, and only the 12 sparse-attention layers store keys and values for every token. Each conversation holds that state whatever its length, so every conversation in flight costs memory even when it is short, and `--max-num-seqs` (32 in our config) caps how many there are.

## Other levers

- **FP8 KV cache** halves the memory per cached token, which the Gemma 4 E4B vLLM recipe lists as a 50% KV saving. Without calibration vLLM uses scales of 1.0, so its docs recommend calibrated checkpoints, and they flag sliding-window layers as more sensitive (`--kv-cache-dtype-skip-layers` leaves layers out).
- **Freeing GPU memory** buys context. Serving the BF16 model with SGLang on four H200s, offloading the n-gram table to host memory cut the weights per GPU from 83.9 to 60.5 GiB and raised the KV cache from 1.84 million to 3.28 million tokens.
- **`--max-num-batched-tokens`** sets the per-step budget of chunked prefill: vLLM schedules the next token of every running conversation first and fills the rest of the budget with chunks of new prompts. A smaller budget keeps streams smooth, a larger one gives new requests their first token sooner.

## Further material

- vLLM memory: [optimization and tuning](https://docs.vllm.ai/en/latest/configuration/optimization/) · [quantized KV cache](https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/) · [engine arguments](https://docs.vllm.ai/en/latest/configuration/engine_args/)
- Models: [Gemma 4 E4B config](https://huggingface.co/google/gemma-4-E4B-it/blob/main/config.json) · [Gemma 4 E4B vLLM recipe](https://recipes.vllm.ai/Google/gemma-4-E4B-it) · [Qwen3.8-Flash-Next vLLM recipe](https://recipes.vllm.ai/Qwen/Qwen3.8-Flash-Next) · [LMSYS launch post](https://www.lmsys.org/blog/2026-08-26-qwen-flash-next)
