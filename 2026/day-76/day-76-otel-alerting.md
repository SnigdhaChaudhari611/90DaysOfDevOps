# Day 76 – OpenTelemetry and Alerting

## Goal

On Day 76, I extended the observability stack by adding OpenTelemetry and alerting.

Before this task, the stack already collected:

- **Metrics** with Prometheus, Node Exporter, and cAdvisor.
- **Logs** with Promtail and Loki.
- **Dashboards and exploration** with Grafana.

For Day 76, I added the OpenTelemetry Collector, sent test traces and metrics through OTLP, configured Prometheus alert rules, and created a Grafana alert rule and contact point.

---

## 1. What is OpenTelemetry?

**OpenTelemetry (OTel)** is an open-source, vendor-neutral framework used to generate, collect, and export telemetry data.

Telemetry has three main types:

| Type | What it tells us | Example |
|---|---|---|
| Metrics | What is happening? | CPU usage is 85% |
| Logs | What happened? | An application returned an error |
| Traces | Where did a request go, and how long did each step take? | A request travelled through an API, service, and database |

OpenTelemetry is **not a storage or visualization backend**. It collects and sends telemetry to systems such as Prometheus, Jaeger, Grafana Tempo, and other observability platforms.

### What is the OpenTelemetry Collector?

The OpenTelemetry Collector is a service that receives, processes, and exports telemetry data.

Its pipeline has three main parts:

1. **Receivers** – accept telemetry data. Examples: OTLP and Prometheus.
2. **Processors** – process the data before sending it. For example, the batch processor groups data to reduce overhead.
3. **Exporters** – send the processed data to another system. Examples: Prometheus exporter and debug exporter.

### What is OTLP?

**OTLP (OpenTelemetry Protocol)** is the standard protocol used to send telemetry data to the Collector.

- `4317` – OTLP over gRPC.
- `4318` – OTLP over HTTP.

### What is a distributed trace?

A trace follows one request as it travels through an application or multiple services.

Each individual operation in a trace is called a **span**. A span can contain a trace ID, span ID, parent span ID, start time, duration, and attributes.

Example:

```text
User request
    |
    v
API Gateway (Span 1)
    |
    v
Authentication Service (Span 2)
    |
    v
Database (Span 3)
```

The trace shows the complete request journey, while each span represents one part of that journey.

---

## 2. Project directory

The work was carried out inside the `observability-stack` directory.

```text
observability-stack/
├── alert-rules.yml
├── docker-compose.yml
├── prometheus.yml
├── grafana/
│   └── provisioning/
│       ├── datasources/
│       │   └── datasources.yml
│       └── dashboards/
├── loki/
│   └── loki-config.yml
├── promtail/
│   └── promtail-config.yml
└── otel-collector/
    └── otel-collector-config.yml
```

The directory also contains the configuration files used for Prometheus, Grafana, Loki, Promtail, and the OpenTelemetry Collector.

---

## 3. OpenTelemetry Collector configuration

File: `otel-collector/otel-collector-config.yml`

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:

exporters:
  prometheus:
    endpoint: "0.0.0.0:8889"
  debug:
    verbosity: detailed

service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

### Understanding this configuration

- The **OTLP receiver** accepts data over gRPC on port `4317` and HTTP on port `4318`.
- The **batch processor** groups telemetry data before exporting it.
- The **Prometheus exporter** exposes collected metrics on port `8889`.
- The **debug exporter** prints traces and logs to the Collector's output.

The pipelines decide which receiver, processor, and exporter are used for each telemetry type.

In this setup:

- Metrics are exposed for Prometheus to scrape.
- Traces are printed to the Collector logs.
- Logs received through OTLP are also printed to the Collector logs.

The debug exporter is useful for learning and testing. A production tracing setup would normally export traces to a tracing backend such as Jaeger or Grafana Tempo.

### Docker Compose service

The Collector was added to `docker-compose.yml`:

```yaml
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    container_name: otel-collector
    ports:
      - "4317:4317"
      - "4318:4318"
      - "8889:8889"
    volumes:
      - ./otel-collector/otel-collector-config.yml:/etc/otelcol-contrib/config.yaml
    restart: unless-stopped
```

The `contrib` image includes additional Collector components and is useful for this learning setup.

### Prometheus scrape target

The following target was added to `prometheus.yml`:

```yaml
  - job_name: "otel-collector"
    static_configs:
      - targets: ["otel-collector:8889"]
```

This allows Prometheus to scrape metrics exposed by the Collector.

---

## 4. Sending a test trace

I sent a sample trace to the Collector's OTLP HTTP endpoint:

```bash
curl -X POST http://localhost:4318/v1/traces \
  -H "Content-Type: application/json" \
  -d '{
    "resourceSpans": [{
      "resource": {
        "attributes": [{
          "key": "service.name",
          "value": { "stringValue": "my-test-service" }
        }]
      },
      "scopeSpans": [{
        "spans": [{
          "traceId": "5b8efff798038103d269b633813fc60c",
          "spanId": "eee19b7ec3c1b174",
          "name": "test-span",
          "kind": 1,
          "startTimeUnixNano": "1544712660000000000",
          "endTimeUnixNano": "1544712661000000000",
          "attributes": [{
            "key": "http.method",
            "value": { "stringValue": "GET" }
          },
          {
            "key": "http.status_code",
            "value": { "intValue": "200" }
          }]
        }]
      }]
    }]
  }'
```

To look for the test span in the Collector output:

```bash
docker logs otel-collector 2>&1 | grep -A 10 "test-span"
```

The Collector's debug exporter prints received trace information to its standard output, which can be inspected with `docker logs`.

**Trace flow:**

```text
Test curl request
      |
      v
OTLP HTTP receiver (4318)
      |
      v
Batch processor
      |
      v
Debug exporter
      |
      v
OpenTelemetry Collector logs
```

---

## 5. Sending test metrics through OTLP

I also sent a test metric named `test_requests_total` to the Collector:

```bash
curl -X POST http://localhost:4318/v1/metrics \
  -H "Content-Type: application/json" \
  -d '{
    "resourceMetrics": [{
      "resource": {
        "attributes": [{
          "key": "service.name",
          "value": { "stringValue": "my-test-service" }
        }]
      },
      "scopeMetrics": [{
        "metrics": [{
          "name": "test_requests_total",
          "sum": {
            "dataPoints": [{
              "asInt": "42",
              "startTimeUnixNano": "1544712660000000000",
              "timeUnixNano": "1544712661000000000"
            }],
            "aggregationTemporality": 2,
            "isMonotonic": true
          }
        }]
      }]
    }]
  }'
```

The metric can be queried in Prometheus using:

```promql
test_requests_total
```

**Metric flow:**

```text
OTLP metrics request
      |
      v
OpenTelemetry Collector
      |
      v
Batch processor
      |
      v
Prometheus exporter (8889)
      |
      v
Prometheus scrapes and stores the metric
```

This demonstrates how the Collector can receive telemetry in OTLP format and expose metrics in a format Prometheus can scrape.

---

## 6. Prometheus alerting rules

Prometheus alerting rules allow Prometheus to evaluate conditions and change an alert's state when a condition remains true.

File: `alert-rules.yml`

```yaml
groups:
  - name: system-alerts
    rules:
      - alert: HighCPUUsage
        expr: 100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage detected"
          description: "CPU usage has been above 80% for more than 2 minutes. Current value: {{ $value }}%"

      - alert: HighMemoryUsage
        expr: (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 > 85
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage detected"
          description: "Memory usage is above 85%. Current value: {{ $value }}%"

      - alert: ContainerDown
        expr: absent(container_last_seen{name="notes-app"})
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Container is down"
          description: "The notes-app container has not been seen for over 1 minute"

      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Scrape target is down"
          description: "{{ $labels.job }} target {{ $labels.instance }} is unreachable"

      - alert: HighDiskUsage
        expr: (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100 > 90
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Disk space running low"
          description: "Root filesystem usage is above 90%. Current value: {{ $value }}%"
```

### Understanding the five alerts

| Alert | Condition | Meaning |
|---|---|---|
| `HighCPUUsage` | CPU usage above 80% | The host CPU is heavily used |
| `HighMemoryUsage` | Memory usage above 85% | Available memory is getting low |
| `ContainerDown` | The selected container metric is absent | Prometheus cannot find the expected container time series |
| `TargetDown` | `up == 0` | A Prometheus scrape target is unreachable |
| `HighDiskUsage` | Root filesystem usage above 90% | Disk space is running low |

### Important PromQL expression: `absent()`

The expression used for the container alert is:

```promql
absent(container_last_seen{name="notes-app"})
```

`absent()` checks whether a matching time series exists.

- If the matching series exists, the expression returns no result.
- If the matching series is missing, it returns a value of `1`.

This makes it useful for detecting when an expected metric disappears.

**Important:** This checks whether the metric is absent. It does not independently prove every possible kind of container failure. The metric name and labels must also match what the monitoring system actually exposes.

### Understanding the alert rule fields

- `alert` – the name of the alert.
- `expr` – the PromQL condition that is evaluated.
- `for` – how long the condition must remain true before the alert fires.
- `labels` – additional information such as severity.
- `annotations` – a readable summary and description.

The `for` duration helps avoid alerts firing because of very brief spikes.

### Loading the rules into Prometheus

The following configuration was used in `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alert-rules.yml

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]

  - job_name: "cadvisor"
    static_configs:
      - targets: ["cadvisor:8080"]

  - job_name: "otel-collector"
    static_configs:
      - targets: ["otel-collector:8889"]
```

The alert rules file was mounted in the Prometheus service in `docker-compose.yml`:

```yaml
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - ./alert-rules.yml:/etc/prometheus/alert-rules.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    restart: unless-stopped
```

Prometheus was started again after the configuration changes:

```bash
docker compose up -d prometheus
```

The rules can be viewed in the Prometheus UI under **Status → Rules**. Alert states can be viewed under **Alerts**.

### Alert states

| State | Meaning |
|---|---|
| Inactive | The alert condition is not currently true |
| Pending | The condition is true, but its `for` duration has not completed |
| Firing | The condition has remained true for the required duration |

### Testing a container failure

The task included testing an alert by stopping the Notes App:

```bash
docker compose stop notes-app
```

After observing the alert state, the application was started again:

```bash
docker compose start notes-app
```

During the final check, the container was found stopped/exited and was brought back up using:

```bash
docker compose up -d notes-app
```

---

## 7. Grafana alerting

Grafana provides its own alerting system. It can evaluate queries and send notifications through configured contact points.

### Contact point

In Grafana:

1. Open **Alerting → Contact points**.
2. Select **Add contact point**.
3. Set the name to `DevOps Team`.
4. Choose an integration such as email.
5. Enter the email address and save.

### Alert rule

The Day 76 task used the following example:

- **Rule name:** `High Container Memory`
- **Query:**

```promql
container_memory_usage_bytes{name="notes-app"} / 1024 / 1024
```

- **Condition:** IS ABOVE `100`
- **Evaluation interval:** Every `1m`
- **Pending period:** `2m`
- **Label:** `severity = warning`
- **Contact point:** `DevOps Team`

This rule checks whether the Notes App container's memory usage exceeds 100 MB.

### Notification policies

In Grafana:

1. Open **Alerting → Notification policies**.
2. Set `DevOps Team` as the default contact point.
3. Add a nested policy matching `severity=critical` if critical alerts need separate routing.

Grafana alert states include Normal, Pending, and Firing.

### Prometheus alerts vs Grafana alerts

| Prometheus alerting | Grafana alerting |
|---|---|
| Rules are written in Prometheus rule files | Rules can be created in the Grafana UI |
| Uses PromQL to evaluate conditions | Can evaluate queries from configured data sources |
| Alert states are visible in Prometheus | Alert states are visible in Grafana |
| Alertmanager is normally used for notification routing | Grafana contact points and notification policies handle notifications |

**When to use them:**

- Use Prometheus alerting for alerts closely connected to Prometheus metrics and PromQL rules.
- Use Grafana alerting when you want to manage alert rules, contact points, and notification policies through Grafana.

Prometheus alert rules can show alert states without Alertmanager, but sending notifications from Prometheus requires notification handling through Alertmanager. Grafana has its own notification system.

---

## 8. Complete observability architecture

The observability stack now covers metrics, logs, and traces.

```text
                         METRICS PIPELINE

[Node Exporter] -----------+
                           |
[cAdvisor] ----------------+----> [Prometheus] ----> [Grafana Dashboards]
                           |            |
[OTEL Collector :8889] ----+            +----> [Prometheus Alert Rules]
                                                |
                                                v
                                           [Notifications]


                           LOGS PIPELINE

[Docker Containers] ---> [Promtail] ---> [Loki] ---> [Grafana Explore]
                                                        |
                                                        v
                                                  [Dashboards]


                           TRACES PIPELINE

[OTLP curl / Application]
             |
             v
     [OTEL Collector]
             |
             v
       [Debug Exporter]
             |
             v
     [Collector Logs]

```

### Services and ports

| Service | Port | Purpose |
|---|---:|---|
| Prometheus | 9090 | Metrics storage, querying, and alert evaluation |
| Node Exporter | 9100 | Host system metrics |
| cAdvisor | 8080 | Container metrics |
| Grafana | 3000 | Dashboards, data exploration, and alerting |
| Loki | 3100 | Log storage |
| Promtail | 9080 | Log collection agent |
| OpenTelemetry Collector | 4317 | OTLP gRPC receiver |
| OpenTelemetry Collector | 4318 | OTLP HTTP receiver |
| OpenTelemetry Collector | 8889 | Prometheus metrics exporter |
| Notes App | 8000 | Sample application |

---

## 9. Commands used during the practical

The following are the main commands from my terminal history, grouped by purpose. I have removed repeated edits and duplicate start/stop commands to make the workflow easier to follow.

### Docker installation and setup

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER
newgrp docker

docker version
docker compose version
```

### Start and inspect the stack

```bash
docker compose up -d
docker ps
docker ps -a
docker compose ps
docker compose down
```

### Validate Prometheus configuration

```bash
docker compose config

docker logs prometheus --tail 50

docker compose exec prometheus \
  promtool check config /etc/prometheus/prometheus.yml

docker compose restart prometheus
```

### Inspect Prometheus scrape targets

```bash
curl -s http://localhost:9090/api/v1/targets | python3 -c '
import json, sys
data = json.load(sys.stdin)
for t in data["data"]["activeTargets"]:
    print("Job:", t["labels"]["job"])
    print("Endpoint:", t["scrapeUrl"])
    print("Health:", t["health"])
    print("Error:", t["lastError"])
    print("-" * 40)
'
```

### Check application and exporter endpoints

```bash
curl http://localhost:8000
curl -I http://localhost:8000/metrics
curl -I http://localhost:8080/metrics
curl http://localhost:3100/ready
```

### Generate application requests

```bash
for i in $(seq 1 20); do
  curl -s http://localhost:8000 > /dev/null
done
```

### OpenTelemetry Collector

```bash
mkdir -p otel-collector

vim otel-collector/otel-collector-config.yml
vim docker-compose.yml
vim prometheus.yml

docker compose up -d

docker logs otel-collector 2>&1 | tail -5
docker logs otel-collector 2>&1 | grep -A 10 "test-span"
```

The OTLP trace and metric requests are documented in Sections 4 and 5.

### Prometheus alert rules and application recovery

```bash
vim alert-rules.yml
vim prometheus.yml
vim docker-compose.yml

docker compose up -d prometheus
docker compose stop notes-app
docker compose up -d notes-app

docker ps -a
```

---

## 10. Final verification and observations

The final `docker ps -a` output showed these eight containers:

| Container | Image | Final observed status |
|---|---|---|
| prometheus | `prom/prometheus:latest` | Up |
| loki | `grafana/loki:latest` | Up |
| node-exporter | `prom/node-exporter:latest` | Up |
| grafana | `grafana/grafana-enterprise:latest` | Up |
| otel-collector | `otel/opentelemetry-collector-contrib:latest` | Up |
| cadvisor | `gcr.io/cadvisor/cadvisor:latest` | Up (healthy) |
| promtail | `grafana/promtail:latest` | Up |
| notes-app | `trainwithshubham/notes-app:latest` | Up after restart |

**Note about the Notes App:** It had previously exited with status `137`. I started it again using `docker compose up -d notes-app`, and the final `docker ps -a` output showed it as `Up`.

The terminal history confirms that I:

- Created and edited the OpenTelemetry Collector configuration.
- Added the Collector to Docker Compose and Prometheus scrape configuration.
- Sent OTLP test trace and metric requests.
- Checked the Collector logs for `test-span`.
- Edited the Prometheus alert rules and configuration.
- Restarted Prometheus and recovered the Notes App.
- Checked the final container statuses.

The terminal history alone does not preserve the actual screenshots or the final Prometheus/Grafana alert UI states. Those should be added separately if required by the submission.

---

## 11. Key learnings

1. **Metrics tell us what is happening.** Prometheus collects and stores numeric measurements.
2. **Logs help explain what happened.** Loki stores logs collected by Promtail.
3. **Traces show the journey of a request.** OpenTelemetry provides a standard way to collect and export trace data.
4. **The Collector connects telemetry systems.** Receivers accept data, processors prepare it, and exporters send it onward.
5. **Prometheus alert rules detect problems.** PromQL expressions define conditions that can trigger alerts.
6. **Grafana can manage notifications.** Contact points and notification policies help route alerts.
7. **A complete observability setup is more useful than dashboards alone.** It helps monitor a system, investigate problems, and notify the team when something goes wrong.

## Conclusion

Day 76 extended my observability stack with OpenTelemetry and alerting. I configured the OTEL Collector, sent test traces and metrics using OTLP, added Prometheus alerting rules, and worked with Grafana alerting.

The stack now brings together all three observability pillars:

- Metrics – Prometheus
- Logs – Loki and Promtail
- Traces – OpenTelemetry Collector

This completes the Day 76 practical work for OpenTelemetry and Alerting.

---

**Topics:** `#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham`
