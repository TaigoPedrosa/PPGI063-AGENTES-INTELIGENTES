# Architecture and Fundamentals: LLMs in Production on Railway

In this section, we present the architecture we used to serve an open-source language model (`llama3.2:1b`) on a PaaS cloud (**Railway**), running on CPU only (8 vCPUs / 8 GB RAM), with security, persistence and support for several simultaneous users.

> **Live service:** [open-webui-production-5df40.up.railway.app](https://open-webui-production-5df40.up.railway.app/)  
> **Supporting material:** [Presentation slides](pdfs/slides-ollama-railway.pdf)

---

## 1. Motivation: Why Self-Host on CPU?

In corporate and academic settings, relying only on proprietary APIs (OpenAI, Anthropic) imposes constraints on **data sovereignty**, privacy and cost predictability. On the other hand, keeping instances with a dedicated GPU running 24/7 in the cloud is expensive.

LLM inference on CPU is limited by matrix computation (≈ 2 × *P* FLOPs per token, where *P* is the number of parameters) and, above all, by **memory bandwidth** (it is *memory-bandwidth bound*). To make running on CPU viable, we use:

- **The `llama.cpp` engine (via Ollama):** a C/C++ implementation highly optimized for the CPU's vector instructions.
- **The GGUF format and quantization:** lowers the precision of the weights (e.g., from 16 bits to 8 or 4 bits), cutting RAM use by more than 50% without a meaningful loss of semantic coherence.

---

## 2. Choosing the Model: `llama3.2:1b`

For a cloud machine with 8 vCPUs and 8 GB of RAM, Meta's **Llama 3.2 1B** model (1.23 billion parameters) is the sweet spot:

- **Size on disk (GGUF):** ~1.32 GB
- **RAM when idle:** ~1.8 GB to 2.0 GB
- **Advantages:** it does not saturate the memory channels, streams fluent Portuguese, and supports several concurrent users without risk of running *out of memory* (OOM).

---

## 3. Layered Topology and Security

We adopted a **decoupled microservices** pattern with **defense in depth**. Since Ollama has no strong built-in authentication, it is **not exposed to the public internet**.

```mermaid
flowchart TD
    Client["Web Client / Python Script"]
    Gateway["Open WebUI (API Gateway + Frontend)<br/>HTTPS / Bearer Token"]
    Engine["Ollama (Inference Engine)<br/>Private Network: ollama.railway.internal:11434"]
    VolWeb["Persistent Volume<br/>/app/backend/data (2 GB)"]
    VolOllama["Persistent Volume<br/>/root/.ollama (10 GB)"]

    Client -->|"HTTPS (public domain)"| Gateway
    Gateway -->|"Private Networking"| Engine
    Gateway <--> VolWeb
    Engine <--> VolOllama
```
