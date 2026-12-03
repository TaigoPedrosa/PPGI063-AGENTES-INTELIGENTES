# Concurrency Engineering and Tuning on CPU

In CPU-only environments, serving several simultaneous users calls for attention to two critical bottlenecks: **splitting the vCPUs (threads)** and **partitioning the KV cache in RAM**.

---

## 1. Model Sizing Comparison (8 GB RAM)

When Ollama enables simultaneous requests, it allocates **independent KV cache slots** for each user. Larger models run out of memory quickly:

| Model | Weights (GGUF) | Base RAM | KV Cache / User (2048 ctx) | RAM (2 Users) | Single-User Speed (CPU) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`llama3.2:1b`** | **~1.32 GB** | **~1.8 GB** | **~128 MB** | **~2.1 GB (Safe)** | **~1.5 to 3.0 tokens/s** |
| `llama3.2:3b` | ~2.0 GB | ~3.2 GB | ~320 MB | ~4.0 GB | ~0.5 to 1.0 tokens/s |
| `llama3:8b` | ~4.7 GB | ~6.5 GB | ~800 MB | ~8.1 GB (OOM Risk) | < 0.2 tokens/s (Not Viable) |

### Memory Safety Calculation

Total RAM = model weights + (number of users × KV cache) + OS overhead

For `llama3.2:1b` with 2 simultaneous users:

1.32 GB + (2 × 128 MB) + 400 MB ≈ 2.0 GB

This keeps the server running at about **25% of its total capacity (8 GB)**, removing the risk of a *crash* from running out of memory.

---

## 2. The 4 Critical Server Settings

| Variable | Value | Technical Role |
| :--- | :--- | :--- |
| `OLLAMA_NUM_PARALLEL` | `2` (or `3`) | By default, Ollama handles 1 request at a time (a FIFO queue). This variable creates parallel slots in `llama.cpp`. |
| `OLLAMA_NUM_CTX` | `2048` | Llama 3.2 natively supports up to 128k tokens, which would exhaust the RAM in seconds. Capping it at 2048 limits the KV cache to ~128 MB per slot. |
| `OLLAMA_KEEP_ALIVE` | `5m` | Keeps the model resident in RAM for 5 minutes after each request, eliminating the *cold start* (~17 seconds). |
| **Thread Balancing** | 3–4 threads/slot | Keeps 2 requests from competing for 16 threads on 8 vCPUs, preventing *context switch thrashing* in the Linux scheduler. |
