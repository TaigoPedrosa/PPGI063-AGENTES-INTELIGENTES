# Quantized models

Quantization stores a model's weights in fewer bits, so the model needs less GPU memory and less memory traffic per token. We prepared **Qwen3.8-Flash-Next** in two quantized formats for a Pod with two RTX PRO 6000 GPUs (96 GB each, US$ 5.38/h for the pair).

**Main topics**

- The model: a Mixture of Experts with an n-gram table beside it.
- FP8 and INT4: what each build compresses and what it needs.
- Serving both builds with one command.
- What quantization costs in accuracy and speed.

## The model

Qwen3.8-Flash-Next is a Mixture of Experts with 125B parameters, of which 6B are active per token (10 of its 512 experts plus a shared one). Its 48 layers are 36 Gated DeltaNet layers and 12 sparse-attention layers. Beside them sit 4B parameters for multi-token prediction and a 51B-parameter n-gram table: embeddings for 20 million bigrams and trigrams that the model looks up instead of computing.

## FP8 and INT4

- **FP8** (W8A8) stores weights and activations as 8-bit floating point, 1 byte per weight. Ada Lovelace, Hopper and Blackwell GPUs compute in FP8 natively.
- **INT4 W4A16** stores weights as 4-bit integers and computes with 16-bit activations, expanding the weights on the fly. The build we chose was made by Intel with AutoRound, a method that tunes how each weight is rounded.

Both builds quantize only the routed experts, which hold most of the parameters: attention, the shared experts and the output layer stay in BF16. They differ on the n-gram table, which the FP8 build stores in FP8 and the INT4 build keeps in BF16.

| Format | Download | N-gram table in host RAM | Weights on GPU | RTX PRO 6000 GPUs | US$/h |
|---|---|---|---|---|---|
| BF16 | 335 GiB | 95 GiB | 240 GiB | 4 | 10.76 |
| FP8 | 173 GiB | 48 GiB | 125 GiB | 2 | 5.38 |
| INT4 W4A16 | 169 GiB | 95 GiB | 73 GiB | 2 (fits in 1) | 5.38 (2.69 on 1) |

The INT4 download is barely smaller than FP8's because its n-gram table stays in BF16, which also makes it need twice FP8's host RAM. On the GPU the gap is large: INT4's 73 GiB of weights fit in a single 96 GB card with room left for the KV cache, while FP8's 125 GiB need both cards.

## Serving both builds

vLLM reads the format from the checkpoint, so we start both builds with the same command and change only the model (`Intel/Qwen3.8-Flash-Next-W4A16-AutoRound` for INT4):

```bash
NCCL_P2P_DISABLE=1 vllm serve Qwen/Qwen3.8-Flash-Next-FP8 \
  --tensor-parallel-size 2 \
  --disable-custom-all-reduce \
  --max-model-len 32768 \
  --max-num-seqs 32 \
  --max-num-batched-tokens 8192 \
  --gpu-memory-utilization 0.92 \
  --kv-cache-dtype fp8 \
  --attention-config.indexer_kv_dtype fp8 \
  --engram-config '{"cpu_offload": true}' \
  --limit-mm-per-prompt '{"image": 0, "video": 0}' \
  --reasoning-parser qwen3
```

The RTX PRO 6000 has no NVLink either, and vLLM [is known to hang](https://discuss.vllm.ai/t/vllm-hangs-during-worker-initialization-on-blackwell-pcie-gpus-unless-disable-custom-all-reduce-is-used/2540) on PCIe Blackwell GPUs unless its own all-reduce is off, so our config uses the same two settings as our 4090 Pod in [Scaling across GPUs](../vllm/scaling-across-gpus.md). `--limit-mm-per-prompt` set to zero keeps vLLM from reserving memory for the vision encoder, since our benchmark prompts are text only. The memory flags are explained in [Context limit](context-limit.md).

## Accuracy and speed

Intel's evaluation of this INT4 build against the BF16 model:

| Benchmark | BF16 | INT4 W4A16 |
|---|---|---|
| GSM8K | 0.9673 | 0.9682 |
| MMLU | 0.8651 | 0.8560 |
| PIQA | 0.8193 | 0.8215 |
| HellaSwag | 0.6927 | 0.6873 |
| Average | 0.8362 | 0.8332 |

INT4 keeps 99.6% of the BF16 average. Qwen's FP8 card publishes no scores, only that its metrics are nearly identical to the original model's. Red Hat's evaluation of quantized Llama 3.1 models (8B, 70B and 405B, over half a million evaluations) found FP8 effectively lossless at every size and INT4 W4A16 competitive with 8-bit integer quantization.

On speed, the same study found W4A16 the most cost-efficient format when requests run one at a time, and also for batched serving on mid-tier GPUs, while 8-bit formats did best for mid- and large-size models batched on high-end GPUs. Generating a token for one request mostly means reading weights from memory, and on the GPU the two Qwen builds differ only in the routed experts, 4-bit against 8-bit, so INT4 reads fewer bytes per token. With many requests batched, the GPU's arithmetic becomes the limit, and FP8 runs on native FP8 tensor cores while W4A16 must first expand its weights to 16 bits.

## Further material

- Qwen3.8-Flash-Next: [model card](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) · [FP8 build](https://huggingface.co/Qwen/Qwen3.8-Flash-Next-FP8) · [Intel INT4 AutoRound build](https://huggingface.co/Intel/Qwen3.8-Flash-Next-W4A16-AutoRound) · [vLLM recipe](https://recipes.vllm.ai/Qwen/Qwen3.8-Flash-Next) · [LMSYS launch post](https://www.lmsys.org/blog/2026-08-26-qwen-flash-next)
- Quantization: [AutoRound](https://github.com/intel/auto-round) · Kurtic et al., ["Give Me BF16 or Give Me Death"? Accuracy-Performance Trade-Offs in LLM Quantization](https://arxiv.org/abs/2411.02355) · [Red Hat: we ran over half a million evaluations on quantized LLMs](https://developers.redhat.com/articles/2024/10/17/we-ran-over-half-million-evaluations-quantized-llms)
