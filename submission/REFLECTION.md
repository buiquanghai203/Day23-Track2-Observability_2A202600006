# Day 23 Lab Reflection

**Student:** Bùi Quang Hải
**Submission date:** 2026-05-11
**Student ID:**  2A202600006

This submission uses a mix of screenshots and text/json evidence. Screenshots are in `submission/`; text evidence is listed in the notes below.

---

## 1. Hardware + setup output

Output of `python 00-setup/verify-docker.py` is saved in `00-setup/setup-report.json` and `submission/setup-report.json`.

```json
{
  "docker": {"ok": true, "version": "29.4.0"},
  "compose_v2": {"ok": true, "version": "5.1.1"},
  "ram_gb_available": 9.65,
  "ram_ok": true,
  "required_ports": [8000, 9090, 9093, 3000, 3100, 16686, 4317, 4318, 8888],
  "bound_ports": [],
  "all_ports_free": true
}
```

---

## 2. Track 02 - Dashboards & Alerts

### 6 essential panels

Evidence files:

- `submission/01_AI_Service_Overview.png`
- `submission/evidence-metrics.txt`
- `submission/evidence-dashboards.txt`

The app exposes the required AI service metric families: `inference_requests_total`, `inference_latency_seconds_bucket`, `inference_active_gauge`, `inference_tokens_total`, `inference_quality_score`, and `gpu_utilization_percent`. During the final check, `/metrics` showed 51 successful inference requests, 204 input tokens, 1902 output tokens, quality score 0.82, GPU utilization around 79%, and active requests returned to 0.

### Burn-rate panel

Evidence files:

- `submission/02_SLO_Burn_Rate.png`
- `submission/evidence-alert.txt`

The SLO dashboard populated burn-rate windows. During the alert test, `ServiceDown` fired after 75 seconds while `day23-app` was stopped and resolved 30 seconds after the app was restarted.

### Cost and tokens

Evidence files:

- `submission/03_Cost_&_Token.png`
- `submission/evidence-metrics.txt`

The cost dashboard showed non-zero token throughput and estimated cost. The exported metrics sample also confirms token counters are moving for both input and output directions.

### Alert fire + resolve

| When | What | Evidence |
|---|---|---|
| T0 | stopped `day23-app` | `submission/evidence-alert.txt` |
| T0+75s | `ServiceDown` active in Alertmanager | `submission/evidence-alert.txt` |
| T1 | restarted `day23-app` | `submission/evidence-alert.txt` |
| T1+30s | alert resolved | `submission/evidence-alert.txt` |

### One thing surprised me about Prometheus / Grafana

The useful part was not just having many panels; it was having the right low-cardinality labels so the panels stayed readable under load. For example, using `model` and `status` was enough to explain request rate, latency, and error behavior without turning every prompt or request ID into a Prometheus label.

---

## 3. Track 03 - Tracing & Logs

### One trace from Jaeger

Evidence file: `submission/evidence-trace.txt`.

Jaeger retained trace `7a7d1bcdbbf5de45ff34d55934ade775` for service `inference-api`. It contains parent span `predict` and three child spans:

- `embed-text`
- `vector-search`
- `generate-tokens`

The trace also includes GenAI-style attributes such as `gen_ai.request.model=llama3-mock`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, and `gen_ai.response.finish_reason=stop`.

### Log line correlated to trace

Evidence file: `submission/evidence-logs.txt`.

```json
{"model":"llama3-mock","input_tokens":5,"output_tokens":11,"quality":0.787,"duration_seconds":0.0815,"trace_id":"7a7d1bcdbbf5de45ff34d55934ade775","event":"prediction served","level":"info","timestamp":"2026-05-11T08:48:14.585165Z"}
```

This log line carries the same `trace_id` as the Jaeger trace, so it can be correlated from logs back to the distributed trace.

### Tail-sampling math

The configured policy is:

- keep 100% of traces with `status_code == ERROR`
- keep 100% of traces slower than 2 seconds
- keep 1% of healthy traces

For a healthy traffic rate of 10 traces/sec, the expected retained healthy volume is:

```text
10 traces/sec * 1% = 0.1 traces/sec
0.1 traces/sec * 60 sec = about 6 healthy traces/min
```

This keeps storage and UI noise low while still preserving all error and slow traces, which are the traces most useful during incident response.

---

## 4. Track 04 - Drift Detection

### PSI scores

Generated file: `04-drift-detection/reports/drift-summary.json`.

```json
{
  "prompt_length": {
    "psi": 3.461,
    "kl": 1.7982,
    "ks_stat": 0.702,
    "ks_pvalue": 0.0,
    "drift": "yes"
  },
  "embedding_norm": {
    "psi": 0.0187,
    "kl": 0.0324,
    "ks_stat": 0.052,
    "ks_pvalue": 0.133853,
    "drift": "no"
  },
  "response_length": {
    "psi": 0.0162,
    "kl": 0.0178,
    "ks_stat": 0.056,
    "ks_pvalue": 0.086899,
    "drift": "no"
  },
  "response_quality": {
    "psi": 8.8486,
    "kl": 13.5011,
    "ks_stat": 0.941,
    "ks_pvalue": 0.0,
    "drift": "yes"
  }
}
```

### Which test fits which feature?

For `prompt_length`, I would use PSI for dashboard alerting because it is easy to explain to operators and works well when the feature is bucketed into stable ranges. KS is a good secondary check because prompt length is numeric and we may want to detect shape changes without choosing bins first.

For `embedding_norm`, I would use KS for the one-dimensional norm because it compares two numeric distributions directly. For the full embedding vector, I would move to MMD because it can compare high-dimensional distributions without reducing the vector to one scalar.

For `response_length`, I would use PSI for operational monitoring and KS for statistical validation. The feature is numeric, but PSI is friendlier for dashboards because the alert can say which length bucket shifted.

For `response_quality`, I would use KS when the score is continuous in `[0,1]`, and PSI when the score is bucketed into quality bands. In this run, the quality distribution drifted heavily, so either PSI or KS catches the change.

---

## 5. Track 05 - Cross-Day Integration

### Which prior-day metric was hardest to expose? Why?

I did not have all prior-day services running locally at the same time, so the cross-day dashboard was treated as a fail-soft integration surface. The dashboard JSON is `05-integration/full-stack-dashboard.json`, with panels for Day 16 cloud hosts, Day 17 Airflow, Day 18 Spark, Day 19 Qdrant, Day 20 llama.cpp, and Day 22 DPO eval pass rate.

The hardest real metric would be Day 19 Qdrant because it depends on a separate service from a previous lab being reachable from the Day 23 Docker network. The metric itself is not complex, but the networking path (`host.docker.internal`, exposed ports, and scrape target naming) is exactly where local observability labs tend to break.

---

## 6. The single change that mattered most

The single change that mattered most was treating tokens and quality as first-class metrics instead of stopping at classic RED metrics. Request rate, errors, and duration tell me whether the API is alive, but `inference_tokens_total` and `inference_quality_score` tell me whether the AI service is still economically and behaviorally useful. That is the difference between "the endpoint returns 200" and "the model is still worth serving."

This connects directly to the deck's idea of AI observability as a fourth pillar layered on top of metrics, logs, and traces. The dashboard became more actionable when latency, token throughput, estimated cost, and quality lived next to each other. If latency rises while output tokens spike, I investigate generation behavior; if quality drops while infrastructure metrics stay healthy, I look at data drift or model behavior instead of wasting time on CPU and container health.
