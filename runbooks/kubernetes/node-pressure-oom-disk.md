# Node pressure (OOM / MemoryPressure / DiskPressure / evictions)

## Purpose

Stabilize the cluster when nodes are under resource pressure causing pod evictions, scheduling failures, or widespread degradation.

## Symptoms

- Pods evicted (`Evicted`), stuck Pending, frequent restarts
- Node conditions: `MemoryPressure`, `DiskPressure`, `PIDPressure`, `Ready=False`
- Many services degrade at once

## Triage (5–10 minutes)

1. Determine if this is **one node** or **many nodes**.
2. Identify impacted namespaces/workloads and whether critical system pods are affected.
3. If production impact is severe, prioritize restoring capacity (scale nodes, drain bad nodes).

## Diagnose

### 1) Check node conditions

```bash
kubectl get nodes
kubectl describe node/<node>
kubectl get events --all-namespaces --sort-by=.lastTimestamp
```

Look for:
- `NodeHasDiskPressure`, `NodeHasMemoryPressure`
- `Evicted` pods with reasons like `The node was low on resource: memory`
- image filesystem full

### 2) Identify evicted / pending pods

```bash
kubectl get pods -A --field-selector=status.phase=Pending
kubectl get pods -A | findstr /i "Evicted"
```

(If `findstr` isn’t available in your shell, just search for `Evicted` in your output.)

### 3) Resource usage (if metrics-server installed)

```bash
kubectl top nodes
kubectl top pods -A --sort-by=memory
kubectl top pods -A --sort-by=cpu
```

## Mitigate (restore capacity)

Choose the lowest-risk action that restores stability:

- **Scale the cluster** (add nodes / increase node pool size) if you have autoscaling or can do it manually.
- **Drain a bad node** (cordon + drain) if one node is misbehaving:

```bash
kubectl cordon <node>
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
```

- **Reduce load quickly**
  - scale down non-critical workloads
  - pause noisy batch jobs

```bash
kubectl -n <namespace> scale deploy/<service> --replicas=<n>
```

- **Fix memory/OOM problems**
  - increase memory requests/limits for the worst offenders (via GitOps)
  - investigate leaks or unbounded caches

- **Fix disk pressure**
  - common causes: excessive image pulls, large logs, emptyDir growth
  - long-term: log rotation, image GC tuning, storage expansion, better limits

## Verify

- Node conditions return to healthy
- Scheduling resumes; Pending pods reduce
- Evictions stop; services recover

## Follow-ups

- Add alerts on node disk/memory pressure and eviction rates
- Set realistic resource requests/limits and HPA targets
- Add quotas/limits for namespaces to prevent noisy-neighbor incidents

