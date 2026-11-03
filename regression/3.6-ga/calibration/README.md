# GPT-OSS calibration (RHOAI 3.6 GA)

Measure `peakPrefillThroughput` for one H200-backed `openai/gpt-oss-120b` replica (TP=2). Keep other traffic off the replica. The manifest requires a populated model PVC in the chosen namespace. Run from this directory; `kubectl`, `envsubst`, and a sibling `llm-d` checkout are required.

```bash
NAMESPACE=replace-with-your-namespace
oc apply -n "$NAMESPACE" -f manifest/gpt-oss-120b-llmisvc.yaml
```

Once deployed, verify the model pod is running. Replace `MODEL_POD_NAME` with the pod name shown:

```bash
oc get pods -n "$NAMESPACE" | grep llm-d-calibration-gpt-oss-120b
oc logs -n "$NAMESPACE" MODEL_POD_NAME | grep -E 'max_num_batched_tokens|Initializing a V1 LLM engine'
```

In [upstream vLLM 0.31.0](https://docs.vllm.ai/en/v0.31.0/api/vllm/engine/arg_utils/), the default `max_num_batched_tokens` is `8192` for an OpenAI API server on an H200. Confirm the effective value in the model pod's log. The [calibration script](../../../../llm-d/guides/recipes/router/calibration/calibrate.sh) requires `CHUNK_SIZE` to match it. If the log shows `8192`, run:

```bash
NAMESPACE="$NAMESPACE" \
GUIDE_NAME=gpt-oss-120b \
MODEL_NAME=openai/gpt-oss-120b \
CHUNK_SIZE=8192 \
VLLM_ENDPOINT="https://llm-d-calibration-gpt-oss-120b-kserve-workload-svc.${NAMESPACE}.svc.cluster.local:8000" \
bash ../../../../llm-d/guides/recipes/router/calibration/calibrate.sh
```

The script sends requests directly to the workload service (no Gateway/EPP) and prints `PEAK_PREFILL_THROUGHPUT` for `prefix-cache-affinity-filter.parameters.peakPrefillThroughput`. It does not change the recipe.

