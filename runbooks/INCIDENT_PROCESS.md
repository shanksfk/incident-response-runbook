# Incident response process (framework)

This is the “how we run incidents” page. The other runbooks are the “how we fix specific symptoms” pages.

## Goals

- Restore customer impact quickly and safely
- Keep stakeholders informed with a clear cadence
- Capture a timeline and root cause for learning and prevention

## Severity (example rubric)

Adjust to your org, but keep it simple:

- **SEV-1**: widespread outage / major data correctness or security risk / urgent exec visibility
- **SEV-2**: significant degradation, partial outage, major feature broken
- **SEV-3**: limited user impact, workaround exists, non-urgent

## Roles (minimum set)

- **Incident Commander (IC)**: owns coordination, comms cadence, decisions
- **Primary Responder**: drives technical investigation and mitigation
- **Communications Lead** (optional): updates stakeholders/status page
- **Scribe** (optional): maintains timeline, links, commands, key decisions

In small incidents, one person may cover multiple roles, but keep IC responsibilities explicit.

## Timeline template (copy/paste)

- `<time>` Alert triggered / report received
- `<time>` Incident declared (SEV-x), roles assigned
- `<time>` Triage findings
- `<time>` Mitigation applied (what + why)
- `<time>` Impact reduced / recovered
- `<time>` Root cause identified (if known)
- `<time>` Follow-ups assigned

## Incident flow (step-by-step)

### 1) Declare and stabilize

- Pick severity and open an incident channel/thread.
- Assign roles (IC + Primary at minimum).
- Confirm impact and customer symptoms.
- If active user impact: focus on **mitigation first**, not perfect diagnosis.

### 2) Triage quickly

- Identify the failing service(s) and blast radius.
- Check “recent changes” first (Flux syncs, image tags, config/secrets).
- Use dashboards/logs to decide the first branch:
  - service down/5xx → `kubernetes/service-unavailable.md`
  - error spike → `observability/error-rate-spike.md`
  - high latency → `observability/high-latency.md`
  - deploy/GitOps stuck → `kubernetes/fluxcd-reconciliation-failures.md`
  - crash loops → `kubernetes/pod-crashloopbackoff.md`
  - widespread instability → `kubernetes/node-pressure-oom-disk.md`

### 3) Mitigate safely

Preferred mitigation order:

1. **Rollback/revert** the breaking change (GitOps-friendly)
2. **Scale** or restore capacity if saturation-driven
3. **Reduce load** (rate limit, shed traffic, disable heavy features)
4. **Targeted config fix** (only when understood and low risk)

Capture what you changed and how you verified it.

### 4) Verify recovery

- Metrics: error rate/latency/saturation back to baseline
- Kubernetes: rollouts stable, pods Ready, endpoints present
- User validation: key flow or synthetic checks

### 5) Wrap-up

- Write a short summary: impact, duration, root cause (or best hypothesis), mitigation, next steps.
- Create follow-ups: alerts, dashboards, tests, rollout guardrails, capacity.

