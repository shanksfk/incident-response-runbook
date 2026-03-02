# High latency (slow requests / timeouts increasing)

## Purpose

Find where time is being spent (app, dependency, network/edge, or saturation) and restore acceptable latency.

## Symptoms

- Alert: p95/p99 latency above threshold
- Rising timeouts, queueing, or upstream latency
- Users report “slow” even if requests succeed

## Triage (5–10 minutes)

1. Confirm whether latency affects **all routes** or **specific endpoints**.
2. Check if latency correlates with **traffic increase** or **resource saturation**.
3. Check if errors are also rising (latency + errors often indicates overload).
4. If this started right after a deploy, suspect **code/config change**.

## Diagnose with RED + saturation

### 1) Rate, Errors, Duration

- **Rate**: did request volume spike?
- **Errors**: are failures increasing alongside latency?
- **Duration**: which percentile and which route?

Example query shapes (adjust metric names):

```promql
# p95 duration (histogram) per service (common pattern)
histogram_quantile(0.95,
  sum by (le, service) (rate(http_request_duration_seconds_bucket[5m]))
)
```

```promql
# top routes by p95 (if route label exists)
topk(10,
  histogram_quantile(0.95,
    sum by (le, service, route) (rate(http_request_duration_seconds_bucket[5m]))
  )
)
```

### 2) Saturation signals

Check:
- CPU throttling / high CPU usage
- memory pressure / OOM risk
- thread/connection pool exhaustion
- queue backlog (if async processing)

```bash
kubectl -n <namespace> top pods
kubectl -n <namespace> get hpa
kubectl -n <namespace> describe deploy/<service>
```

### 3) Upstream dependency latency

If the service calls DB/cache/other services:
- check dependency latency dashboards
- check if connection pools are saturated
- check timeouts/retries (excessive retries amplify latency)

### 4) Kubernetes / networking / edge

If only some clients/regions affected:
- ingress/controller saturation
- DNS issues, packet loss
- misconfigured timeouts (ingress proxy, service mesh, app)

```bash
kubectl -n <ingress-namespace> top pods
kubectl -n <ingress-namespace> get pods
kubectl -n <namespace> get ingress
```

## Mitigate (restore acceptable latency)

Pick based on what you found:

- **Scale up** if saturation-driven (and verify dependency capacity too)
- **Rollback** if deploy-induced
- **Reduce load** (rate limit, disable expensive endpoints, shed traffic)
- **Increase timeouts** only as a short-term mitigation (can hide overload)
- **Tune retries** if retry storms are occurring

## Verify

- p95/p99 latency returns to baseline
- timeouts decrease
- saturation returns to safe range (CPU/mem, queues, pools)

## Follow-ups

- Add dashboards for saturation (CPU throttling, GC pauses, connection pools)
- Add route-level latency breakdown
- Implement canaries/progressive delivery for latency regressions

