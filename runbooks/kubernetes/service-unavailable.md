# Service unavailable (timeouts / 5xx / can’t reach endpoint)

## Purpose

Restore availability for a service exposed via Kubernetes (Ingress/Service) and identify whether the issue is **deploy**, **capacity**, **dependency**, or **networking/edge**.

## Symptoms

- Users report “site down” / timeouts
- Alerts: high 5xx, high latency, low availability, probe failures
- Grafana: request rate drops or error rate spikes

## Scope questions (answer fast)

- **Which service + namespace?**
- **Which entrypoint?** (ingress host/path, internal service, API gateway)
- **Is it all traffic or a subset?** (one route, one AZ/region, specific tenants)
- **When did it start?** correlate with Flux sync or config change

## Triage (5–10 minutes)

1. Confirm impact in Grafana (RED signals if available: Rate/Errors/Duration).
2. Check if the service has healthy pods and endpoints.
3. Check edge/ingress health (ingress controller pods and events).
4. If this coincides with a deploy, be ready to **rollback** (via Git revert / Flux).

## Diagnose

### 1) Workload health

```bash
kubectl -n <namespace> get deploy,rs,po
kubectl -n <namespace> describe deploy/<service>
kubectl -n <namespace> get events --sort-by=.lastTimestamp
```

Look for:
- **Pods not Ready**, restarts, CrashLoopBackOff
- **ImagePullBackOff**
- **Failed mounts** (ConfigMap/Secret missing)
- **OOMKilled**

### 2) Service + endpoints

```bash
kubectl -n <namespace> get svc <service>
kubectl -n <namespace> get endpoints <service> 2>$null
kubectl -n <namespace> get endpointslices -l kubernetes.io/service-name=<service>
```

If there are **no endpoints**:
- selector mismatch (labels changed)
- pods not Ready (readiness failing)
- wrong port name/number

### 3) Ingress path (if external)

```bash
kubectl -n <namespace> get ingress
kubectl -n <namespace> describe ingress <ingress-name>
kubectl -n <ingress-namespace> get pods -l app.kubernetes.io/name=<ingress-controller>
kubectl -n <ingress-namespace> get events --sort-by=.lastTimestamp
```

Common causes:
- Ingress controller degraded
- TLS/cert issues
- wrong service name/port in Ingress backend
- NetworkPolicy blocking ingress → pods

### 4) Quick “in-cluster” connectivity check

If you have a debug pod or can exec into an existing pod:

```bash
kubectl -n <namespace> exec -it <some-pod> -- sh
# inside:
nslookup <service>
wget -S -O- http://<service>.<namespace>.svc.cluster.local:<port>/healthz
```

### 5) Dependency failures

If pods are running but returning 5xx/timeouts:
- check app logs for upstream timeouts (DB/Redis/API)
- check dependency dashboards
- verify Secrets/config are correct (recent rotations, missing keys)

## Mitigate (restore service first)

Pick the lowest-risk option that matches what you saw:

- **Rollback recent change** (preferred if deploy-related):
  - revert the Git change and let Flux apply
  - or temporarily suspend + pin to a known-good revision (see Flux runbook)
- **Scale up** if resource saturation:

```bash
kubectl -n <namespace> scale deploy/<service> --replicas=<n>
```

- **Disable/shift traffic** at edge (if available): route around a bad region/cluster
- **Fix readiness** if it’s too strict (only if you understand the blast radius)

## Verify

- 5xx down, latency normalizing, success rate back to baseline
- `kubectl -n <namespace> get pods` shows Ready pods stable
- endpoints exist for the Service / Ingress backends

## Follow-ups

- Add/adjust probes or canary checks for this failure mode
- Add alerts for “no endpoints” and ingress/controller health
- Capture the final root cause (deploy, dependency, capacity, edge)

