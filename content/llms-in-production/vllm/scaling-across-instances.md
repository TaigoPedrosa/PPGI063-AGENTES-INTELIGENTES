# Scaling across instances

When one copy of a model cannot serve all the traffic, more copies share it: on other GPUs of the same machine, or on other machines.

**Main topics**

- Data parallelism: copies of the model behind one endpoint.
- What DP=2 changed on our Pod.
- More instances on more machines.
- How to split a model, and when to add copies.

## Data parallelism

**Data parallelism** (DP) runs independent copies of the whole model, one per GPU, each with its own KV cache. With `--data-parallel-size 2`, vLLM starts both copies behind one endpoint and sends each request to the less busy one.

## DP=2 on our Pod

DP=2 answered as fast as one GPU (2.04 s against 2.07 s) at twice the price. Each generation step reads a copy's 4.5B effective parameters once, whether it serves two requests or four, so halving the requests per copy does not shorten any answer. What a second copy adds is room for more simultaneous requests, since each copy batches its own. The flags, the full results and how we measured them are on [Scaling across GPUs](scaling-across-gpus.md).

## More instances

The same pattern scales past one machine: identical vLLM instances on separate Pods behind a load balancer. vLLM documents a plain nginx setup for it, and Kubernetes stacks such as vLLM's production-stack and llm-d add routing that sends a request to the instance already holding its prompt prefix (see [Prefix caching](../inference-optimization/prefix-caching.md)).

## Choosing a split

vLLM's parallelism guide sums up how to split one copy of the model:

| Situation | Choice |
|---|---|
| The model fits on one GPU | No splitting: run it on that GPU |
| The model does not fit on one GPU | TP across the GPUs of one machine |
| The GPUs have no NVLink | Pipeline parallelism (PP), which splits the layers instead, rather than TP, for higher throughput and less communication |
| The model does not fit on one machine | TP inside each machine, PP across machines |

Traffic beyond what one copy can serve takes more copies, with DP or more instances.

## Further material

- Scaling: [parallelism and scaling](https://docs.vllm.ai/en/latest/serving/parallelism_scaling/) · [data parallel deployment](https://docs.vllm.ai/en/latest/serving/data_parallel_deployment/)
- More instances: [nginx](https://docs.vllm.ai/en/latest/deployment/nginx/) · [production-stack](https://docs.vllm.ai/en/latest/deployment/integrations/production-stack/) · [llm-d](https://docs.vllm.ai/en/latest/deployment/integrations/llm-d/)
