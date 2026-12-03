# OpenAI-compatible server

vLLM is the inference server we ran on RunPod for our class demo: it loads an open model onto the GPU and answers through the same HTTP API as OpenAI, so any OpenAI client works with it unchanged.

**Main topics**

- What makes vLLM fast: PagedAttention and continuous batching.
- One command to serve Gemma 4 E4B, flag by flag.
- Calling the server with the OpenAI SDK.

## PagedAttention and continuous batching

Two techniques make vLLM fast:

- **PagedAttention** stores each conversation's KV cache (the attention keys and values of every token it has seen) in fixed-size blocks, like virtual-memory pages. Memory is taken as a conversation grows instead of being reserved up front for the longest one, so many more conversations fit at once.
- **Continuous batching** lets requests join and leave the running batch at every generation step, so a new request does not wait for a whole batch to finish.

## Serving Gemma 4 E4B

We served **Gemma 4 E4B**, Google's small multimodal model (4.5B effective parameters, 8B counting its per-layer embeddings; text, image and audio input; about 16 GB of weights in BF16), on one RTX 4090 with 24 GB:

```bash
CUDA_VISIBLE_DEVICES=0 vllm serve google/gemma-4-E4B-it \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.90 \
  --limit-mm-per-prompt '{"image": 1, "audio": 0}' \
  --reasoning-parser gemma4 \
  --tensor-parallel-size 1 \
  --api-key "$VLLM_API_KEY"
```

| Flag | What it does |
|---|---|
| `google/gemma-4-E4B-it` | The model's Hugging Face repository. Its weights were already on our Pod's volume. |
| `CUDA_VISIBLE_DEVICES=0` | Our Pod has two GPUs; this server sees only the first. |
| `--max-model-len 8192` | Longest conversation in tokens, prompt plus answer. It bounds the KV cache one conversation can take. |
| `--gpu-memory-utilization 0.90` | Share of the GPU's memory this vLLM instance may use in total. The KV cache gets what the weights and working memory leave. |
| `--limit-mm-per-prompt` | At most one image and no audio per request, which also caps the memory vLLM sets aside for processing media. |
| `--reasoning-parser gemma4` | Returns the model's reasoning in its own `reasoning` field, apart from the answer. |
| `--tensor-parallel-size 1` | The whole model on one GPU. |
| `--api-key` | Requires this key on the `/v1` API, since our Pod's URL is public. Some other vLLM routes do not check it (see [Disadvantages](../runpod/disadvantages.md) of RunPod). |

## Calling it with the OpenAI SDK

vLLM listens on port 8000, the port our Pod exposes, and our client is the official OpenAI SDK pointed at the Pod:

```python
from openai import OpenAI

client = OpenAI(base_url="https://<pod-id>-8000.proxy.runpod.net/v1", api_key=API_KEY)

stream = client.chat.completions.create(
    model="google/gemma-4-E4B-it",
    messages=[{"role": "user", "content": "Explain in three sentences, for an undergraduate class, what vLLM is."}],
    max_tokens=300,
    stream=True,
)
for chunk in stream:
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="", flush=True)
```

The same call takes an image as an `image_url` part of the message, and turns reasoning on with `extra_body={"chat_template_kwargs": {"enable_thinking": True}}`: the reply then carries the reasoning in `message.reasoning` and the answer in `message.content`. Our notebook's examples send a photo to describe and a word problem about two trains to reason through.

## Further material

- vLLM: [OpenAI-compatible server](https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/) · [reasoning outputs](https://docs.vllm.ai/en/latest/features/reasoning_outputs/) · [engine arguments](https://docs.vllm.ai/en/latest/configuration/engine_args/) · [security guide](https://docs.vllm.ai/en/latest/usage/security/)
- Gemma 4 E4B: [model card](https://huggingface.co/google/gemma-4-E4B-it) · [vLLM recipe](https://recipes.vllm.ai/Google/gemma-4-E4B-it)
- PagedAttention: Kwon et al., [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180), SOSP 2023
