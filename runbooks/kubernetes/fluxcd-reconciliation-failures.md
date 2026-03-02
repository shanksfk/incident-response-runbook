# FluxCD reconciliation failures (GitOps not applying / drift / stuck release)

## Purpose

Diagnose and restore FluxCD’s ability to apply the desired state (Sources → Kustomizations/HelmReleases) and safely recover from a bad rollout.

## Symptoms

- Alerts or dashboards show Flux controllers unhealthy
- `Kustomization` / `HelmRelease` stuck in non-ready state
- “drift” (cluster state differs from Git) or “no changes applying”
- New commits merged but not reflected in the cluster

## Triage (5–10 minutes)

1. Identify what is failing: **Source** (Git/OCI/Helm repo) vs **Kustomization** vs **HelmRelease**.
2. Confirm whether the platform is impacted (service down) vs “only deploy pipeline stuck”.
3. If service impact is ongoing and caused by a recent change, prepare to **rollback via Git**.

## Diagnose

### 1) Check Flux components

```bash
kubectl -n flux-system get pods
kubectl -n flux-system get deploy
kubectl -n flux-system get events --sort-by=.lastTimestamp
```

If controllers are CrashLooping or Pending:
- node pressure / scheduling issues
- image pull issues
- missing permissions (RBAC) / invalid args

### 2) Check Git/OCI sources

```bash
kubectl -n flux-system get gitrepositories,ocirepositories,helmrepositories
kubectl -n flux-system describe gitrepository/<name>
```

Common causes:
- auth/credentials expired
- repo URL or branch changed
- network/DNS/proxy issues from cluster
- artifact download errors

### 3) Check Kustomizations / HelmReleases

```bash
kubectl -n flux-system get kustomizations
kubectl -n flux-system describe kustomization/<name>

kubectl get helmreleases -A
kubectl -n <namespace> describe helmrelease/<release>
```

Look for:
- **health checks failing** (workloads not becoming Ready)
- **dependsOn** ordering issues
- invalid YAML / schema / Helm values
- missing CRDs (chart requires CRDs not installed)

### 4) Use flux CLI (if available)

```bash
flux get all -A
flux get kustomizations
flux get helmreleases -A
```

For a specific object:

```bash
flux reconcile kustomization <name> --with-source
flux reconcile helmrelease -n <namespace> <release>
```

## Mitigate / recover

### A) If a bad change is breaking prod (preferred rollback path)

- **Revert the Git commit** that introduced the change.
- Let Flux apply the known-good desired state.

This keeps the cluster consistent with Git and preserves auditability.

### B) If Flux is healthy but a single release is stuck

- Reconcile just that object (see commands above).
- If the object is repeatedly failing due to health checks, fix the underlying workload issue (crashloop, missing secret, etc.).

### C) If Flux controllers are unhealthy

- Treat it as a **platform incident**:
  - restore scheduling capacity / node health
  - fix image pulls (registry/DNS)
  - validate controller permissions
  - check `flux-system` namespace events

### D) If you must stop changes temporarily (use sparingly)

Suspend only the failing object(s) to prevent churn while you stabilize production:

```bash
flux suspend kustomization <name>
flux suspend helmrelease -n <namespace> <release>
```

Resume after mitigation:

```bash
flux resume kustomization <name>
flux resume helmrelease -n <namespace> <release>
```

## Verify

- Flux controllers are Running and Ready
- Sources are Ready (artifact fetched)
- Target Kustomization/HelmRelease reports Ready
- Workloads in the target namespace are stable and serving traffic

## Follow-ups

- Add deploy guards: canaries, progressive delivery, tighter health checks with clearer failure signals
- Add alerts on Source auth failures and controller health
- Document “known-good” rollback procedure (Git revert, not manual kubectl edits)

