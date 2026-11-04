# GPT-OSS calibration (RHOAI 3.6 GA)

The llm-d router's `prefix-cache-affinity-filter` plugin favors model replicas that already have a request's prompt cached. If those replicas are busy, it can let the router consider other replicas. To make that comparison, the plugin uses `peakPrefillThroughput`—the rate at which a replica processes input tokens—to estimate how long a request will wait for its first output token. This rate depends on the model and hardware, so the plugin's default may not fit GPT-OSS-120B on H200.

This guide measures that rate for one H200-backed `openai/gpt-oss-120b` replica with tensor parallelism 2 (TP=2). Keep other traffic off the replica during calibration. The manifest requires a persistent volume claim (PVC) already containing the model in the chosen namespace.

```bash
NAMESPACE=replace-with-your-namespace
oc apply -n "$NAMESPACE" -f manifest/gpt-oss-120b-llmisvc.yaml
```

Once deployed, verify the model pod is running. Replace `MODEL_POD_NAME` with the pod name shown:

```bash
oc get pods -n "$NAMESPACE" | grep llm-d-calibration-gpt-oss-120b
oc logs -n "$NAMESPACE" MODEL_POD_NAME | grep -E 'max_num_batched_tokens|Initializing a V1 LLM engine'
```

In [upstream vLLM 0.31.0](https://docs.vllm.ai/en/v0.31.0/api/vllm/engine/arg_utils/), the default `max_num_batched_tokens` is `8192` for an OpenAI API server on an H200. Confirm the effective value in the model pod's log. The [calibration script](../../../../llm-d/guides/recipes/router/calibration/calibrate.sh) sends prompts of `CHUNK_SIZE` tokens, so set it to the effective `max_num_batched_tokens`. If the log shows `8192`, run:

```bash
NAMESPACE="$NAMESPACE" \
GUIDE_NAME=gpt-oss-120b \
MODEL_NAME=openai/gpt-oss-120b \
CHUNK_SIZE=8192 \
VLLM_ENDPOINT="https://llm-d-calibration-gpt-oss-120b-kserve-workload-svc.${NAMESPACE}.svc.cluster.local:8000" \
bash ../../../../llm-d/guides/recipes/router/calibration/calibrate.sh
```

The script sends uncached prompts directly to the model's workload service (no Gateway/EPP). It calculates `PEAK_PREFILL_THROUGHPUT = CHUNK_SIZE / median time to first token` in tokens per second. Set the reported value as `prefix-cache-affinity-filter.parameters.peakPrefillThroughput` in the router recipe; the script does not change the recipe.

