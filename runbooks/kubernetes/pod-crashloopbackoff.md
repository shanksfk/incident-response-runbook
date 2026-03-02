# Pod CrashLoopBackOff / restart storm

## Purpose

Stop repeated container crashes, restore service health, and determine whether the root cause is **app**, **config**, **dependency**, or **resource limits**.

## Symptoms

- `CrashLoopBackOff`, high restarts, pods never become Ready
- Error rate spikes after deploy
- Service endpoints drop (readiness failing)

## Triage (5–10 minutes)

1. Identify affected deployment(s) and blast radius (one pod vs all replicas).
2. Check the last rollout time and whether this started after a change.
3. Pull **previous container logs** and **termination reason**.
4. If a deploy caused it and production impact is high, **rollback via Git/Flux**.

## Diagnose

### 1) Find the failing pods and describe them

```bash
kubectl -n <namespace> get pods
kubectl -n <namespace> describe pod/<pod>
kubectl -n <namespace> get events --sort-by=.lastTimestamp
```

Look for:
- `OOMKilled`
- `Error` with non-zero exit code
- `Back-off restarting failed container`
- failed mounts / missing secrets
- probe failures (readiness/liveness)

### 2) Get logs (including previous container instance)

```bash
kubectl -n <namespace> logs pod/<pod> --since=30m
kubectl -n <namespace> logs pod/<pod> --previous --since=30m
```

### 3) Common root causes and what to check

- **Bad config / missing Secret/ConfigMap**
  - events show mount errors
  - app logs mention missing env var / key
  - confirm the referenced objects exist:

```bash
kubectl -n <namespace> get configmap,secret
```

- **Dependency not reachable**
  - timeouts to DB/Redis/other services
  - confirm DNS/service endpoints, network policies, dependency health

- **OOM / memory limit too low**
  - `OOMKilled` in `describe pod`
  - consider increasing memory limit/request and investigate leak/regression

- **Probe misconfiguration**
  - liveness too aggressive causes restart loops
  - verify the probe path/port, startup time, and thresholds

## Mitigate (restore stability)

Choose the safest mitigation:

- **Rollback** the change (preferred if deploy-induced):
  - revert Git commit / image tag / values and let Flux apply
- **Scale down** to stop churn if it’s causing cascading failures:

```bash
kubectl -n <namespace> scale deploy/<service> --replicas=0
```

- **Increase resources** if OOM/CPU starvation:
  - update requests/limits in Git and reconcile
- **Adjust probes** if clearly incorrect:
  - prefer fixing in Git; avoid ad-hoc changes that drift from GitOps

## Verify

- Pods become Ready and stay Ready
- Restarts stop
- Error rate decreases and endpoints return

## Follow-ups

- Add startup probe if the app is slow to start
- Add config validation to CI (schema checks, required env vars)
- Improve alerts on crash loops and OOM kills

