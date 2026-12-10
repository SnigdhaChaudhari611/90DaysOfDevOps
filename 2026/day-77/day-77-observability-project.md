# Day 77 – Observability Project: Full Stack with Docker Compose

## Objective

Bring the observability components built during Days 73–76 together into one Docker Compose environment. The goal is to monitor infrastructure and containers, collect application logs, receive traces, and view the system through a unified Grafana dashboard.

## Architecture

```mermaid
flowchart TB
    subgraph App["Application"]
        APP["Notes App"]
    end

    subgraph Metrics["Metrics pipeline"]
        NE["Node Exporter"]
        CAD["cAdvisor"]
        OTEL["OpenTelemetry Collector"]
        PROM["Prometheus"]
        GRAF["Grafana"]
    end

    subgraph Logs["Logs pipeline"]
        PT["Promtail"]
        LOKI["Loki"]
    end

    APP -->|"Application metrics / OTLP data, when instrumented"| OTEL
    NE -->|"Host metrics :9100"| PROM
    CAD -->|"Container metrics :8080"| PROM
    OTEL -->|"Exposes metrics"| PROM
    APP -->|"Container stdout/stderr"| PT
    PT -->|"Pushes log streams"| LOKI
    PROM -->|"Prometheus datasource"| GRAF
    LOKI -->|"Loki datasource"| GRAF
    APP -->|"OTLP traces :4317 / :4318"| OTEL
```

### What each service does

| Service | Purpose |
|---|---|
| Prometheus | Collects and stores time-series metrics. |
| Node Exporter | Exposes host-level metrics such as CPU, memory, and disk usage. |
| cAdvisor | Exposes container resource usage metrics. |
| Grafana | Displays metrics and logs in dashboards and Explore. |
| Loki | Stores and queries log streams. |
| Promtail | Reads Docker container log files and forwards them to Loki. |
| OpenTelemetry Collector | Receives and processes telemetry such as OTLP traces and metrics. |
| Notes App | Sample application used to generate traffic and telemetry. |

> Alertmanager and Tempo may also be present in the working environment. They are additional components beyond the eight services listed in the Day 77 reference task.

## 1. Launch the reference stack

The reference repository used for this exercise:

```bash
git clone https://github.com/LondheShubham153/observability-for-devops.git
cd observability-for-devops
```

Inspect the project:

```bash
tree -I 'node_modules|build|staticfiles|__pycache__'
```

Start the services:

```bash
docker compose up -d
docker compose ps
```

Useful service endpoints:

| Component | Endpoint |
|---|---|
| Prometheus | `http://localhost:9090` |
| Prometheus targets | `http://localhost:9090/targets` |
| Node Exporter | `http://localhost:9100/metrics` |
| cAdvisor | `http://localhost:8080` |
| Grafana | `http://localhost:3000` |
| Loki readiness | `http://localhost:3100/ready` |
| Promtail targets | `http://localhost:9080/targets` |
| OTEL OTLP HTTP receiver | `http://localhost:4318` |
| Notes App | `http://localhost:8000` |

Check service logs when a container is unhealthy:

```bash
docker compose logs --tail=50 <service-name>
```

## 2. Validate the metrics pipeline

Open Prometheus Targets:

```text
http://localhost:9090/targets
```

Check that the configured scrape jobs are healthy. The reference exercise expects jobs for Prometheus, Node Exporter, cAdvisor/container metrics, and the OTEL Collector.

Run these PromQL queries in Prometheus or Grafana:

**Check target health**

```promql
up
```

**Host CPU usage (%)**

```promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

**Host memory usage (%)**

```promql
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

**Container CPU usage**

```promql
rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100
```

**Top three containers by memory usage**

```promql
topk(3, container_memory_usage_bytes{name!=""})
```

### How to understand the metrics flow

1. Node Exporter exposes operating-system metrics.
2. cAdvisor exposes container resource metrics.
3. Prometheus periodically scrapes the configured endpoints.
4. Grafana queries Prometheus and turns the returned time-series data into panels.

## 3. Validate the logs pipeline

Generate application traffic so that the application has requests to log:

```bash
for i in $(seq 1 50); do
  curl -s http://localhost:8000 > /dev/null
  curl -s http://localhost:8000/api/ > /dev/null
done
```

In Grafana, open **Explore**, select **Loki**, and test the following LogQL queries. A query only works when its labels exist on the ingested streams; check the available Loki labels before assuming a label such as `container_name` is present.

**All Docker logs**

```logql
{job="docker"}
```

**Notes App logs** (requires the `container_name` label)

```logql
{container_name="notes-app"}
```

**Lines containing the word `error`**

```logql
{job="docker"} |= "error"
```

**Application request lines** (requires the `container_name` label and request text in the logs)

```logql
{container_name="notes-app"} |= "GET"
```

**Log-line rate by container** (requires the `container_name` label)

```logql
sum by (container_name) (rate({job="docker"}[5m]))
```

Check Loki readiness and Promtail targets:

```bash
curl -s http://localhost:3100/ready
curl -s http://localhost:9080/targets | head -30
```

Check the Promtail logs if streams do not appear in Loki:

```bash
docker logs --since=5m promtail 2>&1 | tail -50
```

### Important troubleshooting note

Promtail and Loki must be able to communicate over a shared Docker network. If Promtail cannot resolve the hostname `loki`, check the networks attached to both containers:

```bash
docker inspect promtail --format '{{json .NetworkSettings.Networks}}'
docker inspect loki --format '{{json .NetworkSettings.Networks}}'
docker network ls
```

If they are on different networks, connect Promtail to Loki's network (replace the network name with the actual network used by Loki):

```bash
docker network connect <loki-network-name> promtail
docker restart promtail
```

A manual network connection may not survive container recreation. For a permanent fix, declare the shared network in Compose and attach the relevant services to it.

Also note: the provided Promtail static file configuration may only create the `job` label. Queries grouped or filtered by `container_name` require that label to be added through Docker service discovery/relabeling or another supported labeling method. If it is not present, start with `{job="docker"}`.

## 4. Validate the traces pipeline

The OTEL Collector receives telemetry using OTLP. The reference task sends a sample trace containing two related spans: an HTTP request span and a database query span.

Send the sample trace to the OTLP HTTP receiver:

```bash
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [{
      "resource": {
        "attributes": [{
          "key": "service.name",
          "value": { "stringValue": "notes-app" }
        }]
      },
      "scopeSpans": [{
        "spans": [{
          "traceId": "aaaabbbbccccdddd1111222233334444",
          "spanId": "1111222233334444",
          "name": "GET /api/notes",
          "kind": 2,
          "startTimeUnixNano": "1700000000000000000",
          "endTimeUnixNano": "1700000000150000000",
          "attributes": [
            {"key": "http.method", "value": {"stringValue": "GET"}},
            {"key": "http.route", "value": {"stringValue": "/api/notes"}},
            {"key": "http.status_code", "value": {"intValue": "200"}}
          ],
          "status": {"code": 1}
        }, {
          "traceId": "aaaabbbbccccdddd1111222233334444",
          "spanId": "5555666677778888",
          "parentSpanId": "1111222233334444",
          "name": "SELECT notes FROM database",
          "kind": 3,
          "startTimeUnixNano": "1700000000020000000",
          "endTimeUnixNano": "1700000000120000000",
          "attributes": [
            {"key": "db.system", "value": {"stringValue": "sqlite"}},
            {"key": "db.statement", "value": {"stringValue": "SELECT * FROM notes"}}
          ]
        }]
      }]
    }]
  }'
```

Inspect the Collector output:

```bash
docker logs otel-collector 2>&1 | grep -A 20 "GET /api/notes"
```

The example represents a parent-child relationship:

- `GET /api/notes` is the parent HTTP span.
- `SELECT notes FROM database` is the child database span.
- Both spans share the same trace ID.
- The child span's `parentSpanId` points to the HTTP span ID.

A successful HTTP response from the receiver confirms that the request was accepted at the endpoint; inspect Collector/exporter output or the configured trace backend to verify downstream processing and storage.

## 5. Build the unified Grafana dashboard

Create a dashboard named:

**Production Overview – Observability Stack**

Use the Prometheus datasource for metrics panels and the Loki datasource for log panels.

### Row 1 – System Health

| Panel | Visualization | Query |
|---|---|---|
| CPU Usage | Gauge | `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` |
| Memory Usage | Gauge | `(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100` |
| Disk Usage | Gauge | `(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100` |
| Targets Up | Stat | `sum(up)` |

For the Targets Up panel, a useful companion query is:

```promql
count(up)
```

This lets you compare the number of healthy targets (`sum(up)`) with the total number of discovered targets (`count(up)`).

### Row 2 – Container Metrics

| Panel | Visualization | Query |
|---|---|---|
| Container CPU | Time series | `rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100` |
| Container Memory | Bar chart | `container_memory_usage_bytes{name!=""} / 1024 / 1024` |
| Container Count | Stat | `count(container_last_seen{name!=""})` |

Use `{{name}}` as the legend where the metric exposes the `name` label.

### Row 3 – Application Logs

| Panel | Visualization | Query |
|---|---|---|
| App Logs | Logs | `{container_name="notes-app"}` |
| Error Rate | Time series | `sum(rate({job="docker"} |= "error" [5m]))` |
| Log Volume | Time series | `sum by (container_name) (rate({job="docker"}[5m]))` |

If `container_name` is not one of the labels available in Loki, use `{job="docker"}` for the initial log panel and configure container labels before using the container-specific queries.

### Row 4 – Service Overview

| Panel | Visualization | Query |
|---|---|---|
| Prometheus Scrape Duration | Time series | `prometheus_target_interval_length_seconds{quantile="0.99"}` |
| OTEL Metrics Received | Stat | `otelcol_receiver_accepted_metric_points` (if exposed by the Collector configuration/version) |

Set the dashboard time range to **Last 30 minutes** and enable **10-second auto-refresh**.

## 6. Compare the learning stack with the reference stack

Use the actual files from both versions when completing this comparison. The reference exercise identifies the following files to compare:

| Component | Learning work | Reference repository file | What to compare |
|---|---|---|---|
| Prometheus | Day 73–74 | `prometheus.yml` | Scrape jobs, targets, scrape intervals |
| Loki | Day 75 | `loki/loki-config.yml` | Storage, schema, retention settings |
| Promtail | Day 75 | `promtail/promtail-config.yml` | Log paths, labels, pipeline stages |
| OTEL Collector | Day 76 | `otel-collector/otel-collector-config.yml` | Receivers, processors, exporters, pipelines |
| Grafana datasources | Day 74 | `grafana/provisioning/datasources/datasources.yml` | Prometheus and Loki datasource definitions |
| Docker Compose | Days 73–76 | `docker-compose.yml` | Services, ports, volumes, networks, dependencies |

Do not assume the configurations are identical. Record the actual differences after inspecting both files.

## 7. Production-readiness improvements

The reference exercise highlights these improvements for a more production-ready deployment:

- **Alert routing:** Configure Alertmanager to send alerts to Slack, PagerDuty, or another on-call destination.
- **Trace storage:** Use Grafana Tempo or another trace backend instead of relying only on Collector debug output.
- **Transport security:** Enable HTTPS/TLS for endpoints that need network access.
- **Authentication:** Protect Grafana and Prometheus; avoid exposing internal monitoring endpoints publicly.
- **Retention and storage:** Define log retention, storage limits, and backup policies.
- **High availability:** Plan replicas and durable storage for critical Prometheus and Loki deployments.
- **Configuration management:** Keep Compose and service configuration files version-controlled, and avoid committing secrets.
- **Dashboard as code:** Export Grafana dashboards as JSON and provision them through configuration management.

## 8. Managed observability vs. self-hosted observability

| Area | Self-hosted stack | Managed services (Datadog, New Relic, AWS CloudWatch) |
|---|---|---|
| Infrastructure | You operate the servers, containers, storage, and upgrades. | Provider operates much of the platform. |
| Cost model | Software may be open source, but compute, storage, and maintenance still cost money. | Usually usage-based or subscription pricing. |
| Control | More control over configuration and deployment. | Convenient integrations, with some platform-specific constraints. |
| Maintenance | Your team handles scaling, upgrades, backups, and reliability. | Provider handles much of the underlying service maintenance. |
| Flexibility | Components can be selected and customized independently. | Integrated experience, but greater dependence on the provider. |

A self-hosted stack is useful for learning how telemetry components work and for controlling the architecture. A managed platform can reduce operational effort, but cost, data requirements, and vendor dependence should be considered.

## 9. Five-day observability learning summary

| Day | Concepts and components |
|---|---|
| 73 | Prometheus, metrics fundamentals, PromQL |
| 74 | Node Exporter, cAdvisor, Grafana dashboards |
| 75 | Loki, Promtail, LogQL, log collection |
| 76 | OpenTelemetry Collector, traces, alerting rules |
| 77 | Full-stack integration, end-to-end validation, unified dashboard |

### Key takeaways

1. **Metrics show what is happening.** Prometheus collects numeric measurements over time, and PromQL helps query them.
2. **Logs help explain why something happened.** Promtail collects log files and sends them to Loki, where LogQL can filter and analyze log streams.
3. **Traces show how a request moves through services.** OpenTelemetry provides a standard way to receive and process telemetry.
4. **Grafana brings telemetry together.** Multiple datasources can be viewed through dashboards and Explore.
5. **Networking and labels matter.** Containers need working network connectivity, and queries depend on the labels actually attached to the data.
6. **A green container is not the same as a working pipeline.** Validate each hop: collection, transport, ingestion, querying, and visualization.

## 10. Evidence and screenshots

Add your own screenshots to this section before committing the documentation.

| Evidence | Screenshot to add |
|---|---|
| Prometheus targets | Targets page showing configured scrape jobs and their actual health |
| Loki logs | Grafana Explore showing log streams returned by Loki |
| Unified dashboard | Production Overview dashboard with populated panels |
| OTEL trace | Collector output showing the sample trace or trace backend showing the spans |

Suggested folder layout:

```text
2026/day-77/
├── day-77-observability-project.md
└── screenshots/
    ├── prometheus-targets.png
    ├── loki-explore.png
    ├── production-overview.png
    └── otel-trace.png
```

## 11. Configuration files

Include the actual configuration files used in your project, or link to them in the repository. Do not paste secrets into this document.

- `docker-compose.yml`
- `prometheus.yml`
- `loki-config.yml`
- `promtail-config.yml`
- `otel-collector-config.yml`
- Grafana datasource and dashboard provisioning files, if used

## 12. Cleanup

Only run this when you are finished with the environment and no longer need the stored monitoring data:

```bash
docker compose down -v
```

The `-v` option removes Compose-managed volumes, which can delete stored Prometheus, Grafana, and Loki data. To stop and remove containers while retaining named volumes, use:

```bash
docker compose down
```

## Submission

Save this file as:

```text
2026/day-77/day-77-observability-project.md
```

Then commit and push it to your fork:

```bash
git add 2026/day-77/day-77-observability-project.md
git commit -m "Complete Day 77 observability project"
git push
```

---

**Reference repository:** https://github.com/LondheShubham153/observability-for-devops

**Learning track:** 90DaysOfDevOps – Day 77
