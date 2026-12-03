# Real Costs, Troubleshooting and Frequently Asked Questions

## 1. Real Cost Analysis on Railway

Railway bills strictly by actual usage (per minute of vCPU and RAM use), plus a base fee on the Hobby plan (US$ 5/month, which includes US$ 5 in credits).

### Actual Metrics Recorded for the Project

| Resource | Accumulated Usage | Unit Rate | Actual Cost |
| :--- | :--- | :--- | :--- |
| **RAM** | 14,848.30 GB-minutes | $0.000231 / GB / minute | **$3.4371** |
| **CPU (vCPU)** | 1,697.41 vCPU-minutes | $0.000463 / vCPU / minute | **$0.7858** |
| **Egress (Network)** | 0.03 GB | $0.05 / GB | **$0.0013** |
| **Current Total** | — | — | **$4.21** |

- **Estimated monthly projection (if kept running):** $7.85 ($6.51 RAM + $1.33 CPU).
- **Cost of one presentation (6 to 8 hours of use):** ~$0.35 to $0.80.
- **FinOps note:** **RAM** accounts for more than 80% of the total cost, exceeding the CPU cost. When tests or classes end, pausing or removing the services stops the billing immediately.

---

## 2. Diagnosing Failures (Troubleshooting)

1. **OOM Killer (`signal: killed`) on the Free Plan (1 GB RAM):**
   - *Cause:* the weights of `llama3.2:1b` (~1.32 GB) exceed the 1 GB RAM limit, so the Linux kernel kills the process.
   - *Solution:* moving to the Hobby plan (8 GB RAM) and limiting the context with `OLLAMA_NUM_CTX=2048`.
2. **CPU Throttling in Shared Containers:**
   - *Cause:* CFS quota throttling on free plans, pushing the response time past 3 minutes.
   - *Solution:* using 8 vCPUs on the Hobby plan with a balanced parallelism setting (`OLLAMA_NUM_PARALLEL=2`).

---

## 3. Frequently Asked Questions (FAQ)

**Why not use vLLM or Hugging Face TGI instead of Ollama?**  
vLLM and TGI are optimized for GPU clusters (CUDA / PagedAttention in VRAM). For inference purely on x86_64 CPUs, Ollama's `llama.cpp` core is the most efficient option, exploiting vector instructions (such as AVX2) without the overhead of heavy frameworks.

**What is the practical limit of simultaneous users in this architecture?**  
With 8 vCPUs and 8 GB of RAM on CPU alone, the recommended limit is **2 to 4 simultaneous users**. Beyond that, the rate drops below 1 token/s per user; scaling past that level requires horizontal replicas or GPU nodes.

**Why use Open WebUI as the gateway instead of building an API with FastAPI?**  
Open WebUI provides both a ready-made web interface for end users and a complete **API Gateway** with Bearer Token, RBAC, an auditable history and native compatibility with the OpenAI SDK, saving weeks of development.
