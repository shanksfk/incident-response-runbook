# Error rate spike (5xx / exceptions / failed requests)

## Purpose

Identify the failing component and quickly reduce user impact (rollback, dependency mitigation, traffic shaping), using Grafana/Prometheus as the primary signal.

## Symptoms

- Alert: error rate above threshold
- Grafana: 4xx/5xx rising, exceptions rising, SLO burn
- Users: requests failing, “something went wrong”

## Triage (5–10 minutes)

1. Confirm **which** service(s) are erroring and **what type** (4xx vs 5xx).
2. Check if this is a **traffic spike** (rate increased) or a **quality drop** (success rate decreased).
3. Correlate with **recent changes** (Flux sync, new image tag, config rotation).
4. If 5xx began immediately after a deploy, prefer **rollback**.

## Diagnose with Grafana/Prometheus

### 1) Is it one service or many?

- If many services fail together: suspect **cluster/ingress**, **DNS**, **shared dependency** (DB/Redis/Kafka), or **platform rollout**.
- If one service: suspect **deploy/config**, **dependency from that service**, or **resource saturation**.

### 2) Identify top failing dimensions

In Grafana Explore / Prometheus, slice by common labels (adjust to your metrics):
- `service`, `app`, `namespace`, `pod`
- `status`, `code` (HTTP), `grpc_code`
- `route`, `handler`, `path`, `method`

Example query shapes (adjust metric names):

```promql
# error ratio (HTTP) per service
sum by (service) (rate(http_requests_total{status=~"5.."}[5m]))
/
sum by (service) (rate(http_requests_total[5m]))
```

```promql
# top routes by 5xx
topk(10, sum by (service, route) (rate(http_requests_total{status=~"5.."}[5m])))
```

```promql
# did traffic spike?
sum by (service) (rate(http_requests_total[5m]))
```

### 3) Correlate with deploy events

- Check Flux/Helm/Kustomization timestamps
- Check replica set changes and pod restarts

```bash
kubectl -n <namespace> rollout history deploy/<service>
kubectl -n <namespace> get rs --sort-by=.metadata.creationTimestamp
kubectl -n <namespace> get pods --sort-by=.status.startTime
```

### 4) Validate dependency health

If errors are timeouts or upstream failures:
- DB connection errors
- Redis timeouts
- queue backpressure
- external API failures

Check:
- dependency dashboards (latency, errors, saturation)
- app logs for upstream error codes

```bash
kubectl -n <namespace> logs deploy/<service> --since=30m
```

## Mitigate (reduce impact)

Choose the lowest-risk mitigation:

- **Rollback** (preferred if deploy-induced): revert Git change / roll back chart values / image tag.
- **Scale** if saturation-related:

```bash
kubectl -n <namespace> scale deploy/<service> --replicas=<n>
```

- **Rate limit / shed load** at the edge (if available).
- **Feature flag off** if a specific path is failing.
- **Fail open / degrade** (only if you understand correctness risks).

## Verify

- Error rate returns to baseline; alerts resolve
- Latency and saturation do not worsen as traffic returns
- Pods stable (no crash loops, no restart storms)

## Follow-ups

- Add better breakdown dashboards (route/status/upstream) for faster triage
- Add deploy correlation (annotations, events, or release markers in Grafana)
- Add automated rollback/canary if errors spike post-deploy

