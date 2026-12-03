# Prefix caching

Requests often start with the same text: a system prompt, few-shot examples, the earlier turns of a chat, the same document in a RAG pipeline. Prefix caching keeps the KV cache of that text and reuses it instead of computing it again.

**Main topics**

- How vLLM caches and reuses prompt prefixes.
- How we kept it out of our benchmark.
- Its impact where prefixes repeat, from vLLM to API pricing.

## How it works

The KV cache of a text is the same every time the text opens a prompt, so vLLM keeps it after a request ends. The cache is split in blocks, each identified by a hash of its tokens and of everything before it, and a new request reuses the longest run of matching blocks and computes only the rest. Prefix caching is on by default (`--no-enable-prefix-caching` turns it off) and speeds up only the prompt phase, that is the time to first token, not the generation after it. Its hit rate is the ratio of the `vllm:prefix_cache_hits` and `vllm:prefix_cache_queries` metrics. A request can carry a `cache_salt` so that only requests with the same salt share its cached blocks, though vLLM's security guide says this is not an isolation boundary.

## Keeping it out of our benchmark

We defeated it on purpose in the benchmark behind our [vLLM measurements](../vllm/scaling-across-gpus.md). Each of its 10 prompts ran 20 times, and every run after the first would have found its prompt already cached, so we put a random ID in front of each message:

```python
messages = [
    {**m, "content": f"[{uuid.uuid4()}] {m['content']}"}
    for m in chat["messages"]
]
```

Blocks are reused only up to the first one that differs, and with the ID at the very start that is the first block, so every request paid for its full prompt and we compared the setups on the same work.

## Impact

Where prefixes repeat:

- vLLM V1's prefix cache costs less than 1% of throughput when nothing is reused, and speeds serving up several times when most of each prompt is.
- Prompt Cache (Gim et al., 2023), which reuses the attention states of repeated text segments, cut the time to first token by up to 8× on GPU and 60× on CPU, most on long prompts, without changing output accuracy.
- SGLang's RadixAttention (Zheng et al., 2023) shares prefixes between all requests through a radix tree; the whole system reached up to 6.4× the throughput of other serving systems on agent, few-shot, RAG and multi-turn chat workloads.
- Across several instances, routing matters too: llm-d's prefix-aware routing gave 3× the throughput and 2× faster first tokens than round-robin routing for Llama 3.1 70B on AMD MI300X GPUs.
- API providers price the same effect: on their recent models, Anthropic and OpenAI bill input tokens read from the cache at a tenth of the normal input price or less, and charge 1.25× the input price to write them at the default cache lifetime.

## Further material

- Prefix caching: [vLLM automatic prefix caching](https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/) · [design](https://docs.vllm.ai/en/latest/design/prefix_caching/) · [security guide](https://docs.vllm.ai/en/latest/usage/security/) · [vLLM V1 announcement](https://vllm.ai/blog/2025-01-27-v1-alpha-release) · [Prompt Cache](https://arxiv.org/abs/2311.04934) · [SGLang](https://arxiv.org/abs/2312.07104) · [llm-d](https://docs.vllm.ai/en/latest/deployment/integrations/llm-d/)
- API prompt caching: [Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching)
