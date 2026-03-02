# <Runbook title>

## Purpose

- What this runbook helps resolve.

## Symptoms (what you might see)

- Alerts / dashboards / user reports.

## Scope & impact questions (answer quickly)

- **Who is impacted?** (all users / subset / internal only)
- **What is impacted?** (one endpoint, entire service, multiple services)
- **Where is it happening?** (cluster, region, namespace)
- **When did it start?** (first seen time, correlated change)

## Preconditions

- Required access (Kubernetes, Grafana, Flux, etc.)
- Known service identifiers (`<namespace>`, `<service>`, `<labels>`)

## Triage (5–10 minutes)

1. Confirm the symptom in dashboards and/or logs.
2. Identify the blast radius (single pod vs deployment vs node vs cluster).
3. Check recent changes (Flux syncs, releases, config/secrets, images).
4. Apply the safest immediate mitigation if user impact is ongoing.

## Diagnose (iterate)

### Kubernetes quick checks

```bash
kubectl -n <namespace> get deploy,rs,po
kubectl -n <namespace> describe deploy/<service>
kubectl -n <namespace> get events --sort-by=.lastTimestamp | tail
```

### Workload logs

```bash
kubectl -n <namespace> logs deploy/<service> --since=30m
```

### Common root-cause buckets

- **Bad deploy** (image/config/env var) → rollback.
- **Dependency failure** (db/cache/queue) → check upstream health.
- **Capacity** (CPU/memory/disk) → scale/evictions/limits.
- **Networking** (DNS/ingress/service) → connectivity checks.

## Mitigate (restore service first)

- Preferred mitigations in order (lowest risk first).
- Include rollback steps and the command(s) used.

## Verify (prove it’s fixed)

- Metrics: error rate down, latency normal, saturation stable.
- Kubernetes: rollout stable, pods ready, no crash loops, no new evictions.
- User validation: synthetic check / key user flow.

## Escalation / handoff

- Who to page, what info to include (timeline, commands run, dashboards).

## Post-incident follow-ups

- Add missing alerts/dashboards.
- Add regression test / canary / rollout guardrails.
- Document the final root cause and permanent fix.

