# Step-by-Step Deployment Guide for Railway

This guide describes the complete manual setup of the two services on Railway (Hobby plan — 8 vCPUs / 8 GB RAM).

> **Quick alternative:** you can also start from the [official Ollama + Open WebUI template](https://railway.com/deploy/ollama-openwebui--ollama-openwebui-or-self-host-your-own-c) in 1 click.

---

## Step 1: Create the Project
1. Open the [Railway dashboard](https://railway.com/dashboard) and click **New Project**.
2. Select **Empty Project**.

---

## Step 2: Configure the `ollama` Service
1. Click **+ Create** → **Docker Image** and enter `ollama/ollama:latest`.
2. Rename the service to `ollama`.
3. In the **Variables** tab, add the production and concurrency variables:
   ```env
   OLLAMA_HOST=0.0.0.0:11434
   OLLAMA_NUM_PARALLEL=2
   OLLAMA_NUM_CTX=2048
   OLLAMA_KEEP_ALIVE=5m
   ```
