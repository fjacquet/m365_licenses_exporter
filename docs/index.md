# Microsoft 365 Licenses Exporter

A **Microsoft 365** license exporter for the Prometheus/Grafana stack. It polls the
Microsoft Graph API (`subscribedSkus`) for one or more tenants and normalizes seat/entitlement data into the shared `license_` Prometheus schema,
exposed via **both** a Prometheus `/metrics` endpoint and an OTLP metric push, fed from a
single shared snapshot.

Part of the `licenses_exporter` family, built on
[`licenses-exporter-core`](https://github.com/fjacquet/licenses-exporter-core); see
[ADR-0010](adr/0010-consume-licenses-exporter-core.md).

## Metrics

One `license_` prefix is shared across the family; vendors are distinguished by labels:
`license_seats_total`, `license_seats_used`, `license_expiration_timestamp_seconds`,
`license_up`, `license_collector_last_success_timestamp_seconds`,
`license_scrape_duration_seconds` and `license_build_info`.

Raw facts only: unlimited or perpetual entitlements omit the sample rather than emit a
`0`/`9999` sentinel, and expiry or compliance verdicts are derived in PromQL. See the
[Metrics Reference](metrics.md) for details.

## Quick start

```bash
make cli
./bin/m365_licenses_exporter --config config.yaml
# metrics: http://localhost:9105/metrics   health: http://localhost:9105/health
# probes:  http://localhost:9105/livez     http://localhost:9105/readyz
```

`--once --debug` runs a single collection cycle and dumps every sample instead of serving.

The collector is toggled in `config.yaml` (`m365.enabled`). Secrets are `${ENV}`
placeholders inside `config.yaml` (or `clientSecretFile` for file-based secrets).

## Required permissions

The collector calls `GET /v1.0/subscribedSkus` as the Entra app registration configured by
`tenantId`/`clientId`/`clientSecret`. Grant it the Microsoft Graph **application permission
`Organization.Read.All`** (or the broader `Directory.Read.All`), with **admin consent
granted** in Entra ID.

## Demo stack

```bash
docker compose up
```

Brings up the exporter (`:9105`), Prometheus and Grafana, auto-provisioned. See
[Deployment › Docker](deployment/docker.md) and [Dashboards](dashboards.md).
