# Platform overview (fill in for your environment)

This page is a lightweight inventory so runbooks can reference shared components consistently.

## Core

- **Kubernetes**: `<cluster(s)>`, `<regions>`, `<managed provider?>`
- **GitOps**: FluxCD (Sources, Kustomizations, HelmReleases)
- **Applications**: `<list key services>`, `<namespaces>`, `<ingress domains>`

## Observability

- **Metrics**: Prometheus
- **Dashboards**: Grafana
- **Alerting** (commonly paired): Alertmanager (or Grafana Alerting)
- **Logging** (commonly added): Loki / Elasticsearch / OpenSearch
- **Tracing** (commonly added): Tempo / Jaeger
- **Uptime checks** (commonly added): blackbox exporter / synthetic monitoring

## Traffic & edge

- **Ingress controller**: NGINX / Traefik / HAProxy (fill in)
- **Service mesh** (optional): Linkerd / Istio
- **DNS**: ExternalDNS (optional)
- **Certificates**: cert-manager (optional)
- **WAF/CDN** (optional): `<provider>`

## Platform dependencies (often the real root cause)

- **Datastores**: Postgres/MySQL, Redis, Kafka/RabbitMQ, object storage
- **Identity**: OIDC provider (Keycloak/Okta/etc.)
- **Secrets management**: External Secrets Operator / Vault / SealedSecrets
- **Container registry**: `<ECR/GCR/ACR/Harbor/etc.>`

## Operational access

- **Kube contexts**: how engineers select the correct cluster
- **Break-glass**: who can do what during incidents
- **Communication**: Slack/Teams channels, on-call rotation, status page

