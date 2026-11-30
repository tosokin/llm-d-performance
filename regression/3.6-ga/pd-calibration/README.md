# P/D GPT-OSS calibration (RHOAI 3.6)

This setup mirrors Forge's [`pd-p.tp1-p.x8-d.tp4-d.x2`](https://github.com/openshift-psap/forge/blob/main/projects/llm_d/orchestration/presets.d/xks.yaml#L21-L24) LLMInferenceService, selected by the [`xks-pd` preset](https://github.com/openshift-psap/forge/blob/main/projects/llm_d/orchestration/presets.d/xks.yaml#L16-L28), which inherits the [GPT-OSS model preset](https://github.com/openshift-psap/forge/blob/main/projects/llm_d/orchestration/presets.d/models.yaml#L3-L12) and is realized by Forge's [RHOAI 3.6 P/D deployment definition](https://github.com/tosokin/forge/blob/3.6-EA2-reproduce/projects/llm_d/orchestration/config.d/deployments.yaml#L123-L131): GPT-OSS 120B, 8 prefill replicas at TP=1, 2 decode replicas at TP=4, the same model PVC, composite GPU/NIC claims, and NIXL settings.

The only intentional difference is that the [P/D EndpointPickerConfig used by this calibration](manifests/pd-epp-config.yaml), based on Forge's [default RHOAI 3.6 P/D recipe](https://github.com/tosokin/forge/blob/3.6-EA2-reproduce/projects/llm_d/orchestration/manifests/scheduler_config/default-3.6GA-pd.yaml#L1-L34), is supplied explicitly through a ConfigMap reference. The [`prefix-cache-affinity-filter`](https://github.com/llm-d/llm-d-router/blob/main/pkg/epp/framework/plugins/scheduling/filter/prefixcacheaffinity/README.md#config) uses `peakPrefillThroughput`, which is model- and hardware-specific; the [router calibration procedure](https://github.com/llm-d/llm-d/blob/main/guides/recipes/router/calibration/README.md) should be used to measure it. This deployment leaves the value unset so the router's built-in default is used during calibration. Record the measured value; integrating the measured value into Forge's default recipe is a separate follow-up change.

The calibration request must go through the internal inference gateway URL so it exercises the complete P/D route, including KV transfer. This follows the [P/D router preset's full-path calibration guidance](https://github.com/llm-d/llm-d/blob/main/guides/pd-disaggregation/router/pd-disaggregation.values.yaml#L33-L40), which includes the NIXL KV transfer and sidecar hop. Do not point it at a prefill workload service.

## Run it

Run each command from a terminal logged into the target cluster. Set `NAMESPACE` to the project containing the model PVC.

```bash
export NAMESPACE=your-project
export LLMISVC_NAME=llm-d-pd-calibration-gpt-oss-120b
export CAL_DIR=/path/to/llm-d-performance/regression/3.6-ga/pd-calibration
export LLMD_DIR=/path/to/llm-d
```

1. Confirm the active cluster and that the model PVC is available. The PVC should show `Bound`.

```bash
oc get pvc llm-d-model-openai-gpt-oss-120b-7ab79ddecd -n "$NAMESPACE"
```

2. Check existing DRA allocations before deploying. This service requests 16 `composite.dra.io/gpu-nic-pair` devices in total: 8 for prefill and 8 for decode. Make sure existing workloads are not holding devices needed for this run.

```bash
oc get resourceclaims -A -o json | jq -r '
.items[] as $claim
| ($claim.status.allocation.devices.results // [])[]
| [$claim.metadata.namespace, $claim.metadata.name,
   (($claim.status.reservedFor // []) | map(.name) | join(",")),
   .pool, .device] | @tsv'
```

3. Apply the copied default P/D recipe, then the Forge-shaped LLMInferenceService that references it.

```bash
oc apply -n "$NAMESPACE" -f "$CAL_DIR/manifests/pd-epp-config.yaml"
```

```bash
oc apply -n "$NAMESPACE" -f "$CAL_DIR/manifests/llmisvc.yaml"
```

4. Wait for KServe to report all model and router workloads ready. This can take a while.

```bash
oc wait -n "$NAMESPACE" --for=condition=WorkloadsReady "llmisvc/$LLMISVC_NAME" --timeout=60m
```

5. Check that the replica counts match Forge's deployment: 8 prefill, 2 decode, and 1 scheduler.

```bash
oc get deployments -n "$NAMESPACE" | grep "$LLMISVC_NAME"
```

6. Check the prefill worker logs for the effective `max_num_batched_tokens`. Use the value reported by this deployment for `CHUNK_SIZE`.

```bash
oc logs -n "$NAMESPACE" "deployment/${LLMISVC_NAME}-kserve-prefill" -c main --tail=300 | grep -E 'max_num_batched_tokens|Initializing a V1 LLM engine'
```

7. Confirm the LLMInferenceService's internal gateway URL. Use the URL with the `openshift-ingress.svc.cluster.local` hostname, not the external load-balancer URL.

```bash
oc get llmisvc "$LLMISVC_NAME" -n "$NAMESPACE" -o jsonpath='{range .status.addresses[*]}{.url}{"\n"}{end}'
```

For Janus, the calibration Job must use the hostname on the Gateway's TLS
certificate. The generated Job template pins that hostname to the ClusterIP of
the `openshift-ai-inference` Service, because normal DNS for the certificate
hostname points to a different Gateway. 
Confirm the Service ClusterIP is still
`172.30.3.46` before running calibration:

```bash
oc -n openshift-ingress get svc openshift-ai-inference-data-science-gateway-class -o wide
export VLLM_ENDPOINT="https://data-science-gateway-data-science-gateway-class.openshift-ingress.svc.cluster.local/${NAMESPACE}/${LLMISVC_NAME}"
```

8. Enter the `max_num_batched_tokens` value from the prefill logs. The script deletes and recreates a Job named `calibrate-peak-throughput` in that namespace, so check that name isn't being used by another calibration run.

```bash
read "CHUNK_SIZE?Enter max_num_batched_tokens from the prefill log: "
export CHUNK_SIZE
```

Run the calibration script from the local llm-d checkout. It creates a short-lived Job in the target namespace, sends requests through the P/D gateway, and prints `PEAK_PREFILL_THROUGHPUT=...`.

```bash
NAMESPACE="$NAMESPACE" \
GUIDE_NAME="$LLMISVC_NAME" \
MODEL_NAME=openai/gpt-oss-120b \
CHUNK_SIZE="$CHUNK_SIZE" \
VLLM_ENDPOINT="$VLLM_ENDPOINT" \
bash "$LLMD_DIR/guides/recipes/router/calibration/calibrate.sh"
```

9. Record the printed `PEAK_PREFILL_THROUGHPUT` value. Leave this calibration deployment on the default recipe; the measured value will be integrated into Forge's default recipe separately.

## Result

The Janus calibration completed on 2026-11-29 and measured:

```text
PEAK_PREFILL_THROUGHPUT=31011
```

The full terminal command and output are saved in [calibration-gpt-oss-120b.log](calibration-gpt-oss-120b.log).

This was measured with `openai/gpt-oss-120b`, `CHUNK_SIZE=8192`, and the Forge-matched P/D topology (8 prefill replicas at TP=1 and 2 decode replicas at TP=4). The calibration Job sent requests through the `openshift-ai-inference` Gateway to the full P/D path. For a Forge P/D run, pass `runtime.router.peak_prefill_throughput: 31011` so it uses this P/D measurement rather than the general GPT-OSS preset value.

The LLMInferenceService manifest is based on the Forge-generated source manifest from the P/D regression run. Its only deployment-level addition is `spec.router.scheduler.config.ref`, which makes the default P/D recipe explicit for this standalone calibration deployment.
