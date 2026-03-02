# Incident Response Runbook (Kubernetes + FluxCD)

This repo is a practical, step-by-step runbook set for debugging and fixing production incidents on a Kubernetes platform managed with FluxCD and observed with Grafana/Prometheus.

## How to use this runbook

- Start at `runbooks/INDEX.md` and pick the closest matching symptom.
- Follow **Triage → Diagnose → Mitigate → Verify**.
- If you’re unsure, pick the *most visible symptom* first (e.g., **Service down**, **Error spike**, **High latency**), then branch into platform/deploy/network as you learn more.

## Incident basics (quick checklist)

### 1) Stabilize and communicate

- **Acknowledge** the alert / report and take ownership.
- **Define impact**: who is affected, which endpoints, how severe, since when.
- **Start a timeline**: what happened, when, what changed.
- **Mitigate first** if user impact is ongoing (rollback, scale, disable feature flag).

### 2) Gather the minimum context

- **Service name**, **namespace**, **cluster**, **environment**.
- **Dashboards**: error rate, latency, saturation, traffic.
- **Recent changes**: Flux syncs, HelmRelease/Kustomization changes, config/secrets, image tags.

### 3) Fix safely

- Prefer **lowest-risk mitigations** first (scale up, rollback, traffic shift).
- Make **one change at a time**, verify with metrics, then proceed.
- Capture **commands run** and **links** used in the timeline.

## Standard tooling assumptions

- `kubectl` configured with correct context(s)
- `flux` CLI available (optional but recommended)
- Grafana access (dashboards + Explore)
- Prometheus/Alertmanager (or equivalent) for alert details

## Conventions used in runbooks

- Replace placeholders like `<namespace>`, `<service>`, `<cluster>`, `<release>` with your values.
- Commands are written to be copy-paste friendly but may require permissions.

## Runbooks

See `runbooks/INDEX.md`.

