# Day 75 -- Log Management with Loki and Promtail

## Objective

Metrics tell us **what** is broken. Logs help us understand **why**. In
Day 74, we built a metrics pipeline using Prometheus, Node Exporter,
cAdvisor, and Grafana. Today we add centralized logging with Loki and
Promtail.

By the end of this lab: - Promtail collects Docker container logs. -
Loki receives and stores log streams. - Grafana uses Loki as a
datasource. - LogQL queries search and analyze logs. - Metrics and logs
can be investigated together in Grafana.

## 1. Understand the logging pipeline

``` text
+-----------------------+
|   Docker containers   |
|  application logs     |
+-----------+-----------+
            | Docker JSON log files
            v
+-----------------------+
|       Promtail        |
| reads logs, adds      |
| labels, tracks reads  |
+-----------+-----------+
            | pushes log streams
            v
+-----------------------+
|         Loki          |
| stores logs and       |
| indexes labels        |
+-----------+-----------+
            | LogQL queries
            v
+-----------------------+
|        Grafana        |
| Explore and dashboards|
+-----------------------+
```

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Docker containers                   Generate application and container
                                      logs.

  Promtail                            Reads log files, attaches
                                      labels/metadata, and sends entries
                                      to Loki.

  Loki                                Receives and stores logs; indexes
                                      labels used to select streams.

  Grafana                             Queries Loki and displays logs.

  LogQL                               Query language for Loki.
  -----------------------------------------------------------------------

### Why does Loki index labels instead of full log text?

Loki indexes metadata labels such as `job` and `container_name`, rather
than building a full-text index of every word in every log line.

**Benefits:** less indexing work, lower storage/operating overhead for
many workloads, and a label model familiar to Prometheus users.

**Trade-off:** Loki first selects streams by labels and then filters the
log lines. It is not designed to replace a full-text search engine such
as Elasticsearch for every search-heavy use case.

Keep label cardinality low. Labels such as `job` and `container_name`
are useful. Unique values such as user IDs, request IDs, and session IDs
can create too many streams; keep those values in the log content
instead.

## 2. Task 1 -- Add Loki to the stack

Loki is Grafana's log aggregation system. It stores log streams and
allows them to be queried with LogQL.

Create its directory:

``` bash
mkdir -p loki
```

Create `loki/loki-config.yml`:

``` yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: inmemory
  replication_factor: 1
  path_prefix: /loki

schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

storage_config:
  filesystem:
    directory: /loki/chunks
```

### Configuration explained

  -----------------------------------------------------------------------
  Setting                             Meaning
  ----------------------------------- -----------------------------------
  `auth_enabled: false`               Disables authentication for this
                                      single-instance learning setup. Do
                                      not expose it publicly without
                                      appropriate security.

  `http_listen_port: 3100`            Loki's HTTP listening port.

  `instance_addr`                     Address used by this instance in
                                      the ring configuration.

  `kvstore.store: inmemory`           Keeps ring membership information
                                      in memory.

  `replication_factor: 1`             One copy for this single-instance
                                      lab; not highly available.

  `path_prefix: /loki`                Base path for Loki data.

  `store: tsdb`                       Uses Loki's TSDB index store.

  `object_store: filesystem`          Stores log chunks on local
                                      filesystem.

  `schema: v13`                       Storage schema version.

  `period: 24h`                       Index period.
  -----------------------------------------------------------------------

Add Loki under the existing `services:` section of `docker-compose.yml`:

``` yaml
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./loki/loki-config.yml:/etc/loki/loki-config.yml
      - loki_data:/loki
    command: -config.file=/etc/loki/loki-config.yml
    restart: unless-stopped
```

Add `loki_data` to the existing top-level volumes section:

``` yaml
volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

Start Loki:

``` bash
docker compose up -d loki
```

Verify readiness:

``` bash
curl http://localhost:3100/ready
```

Expected response:

``` text
ready
```

The readiness endpoint confirms that Loki is ready to receive requests.

## 3. Task 2 -- Add Promtail to collect container logs

Promtail is an agent that reads log files, attaches labels/metadata, and
pushes log entries to Loki.

Create its directory:

``` bash
mkdir -p promtail
```

Create `promtail/promtail-config.yml`:

``` yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: docker
    static_configs:
      - targets:
          - localhost
        labels:
          job: docker
          __path__: /var/lib/docker/containers/*/*-json.log
    pipeline_stages:
      - docker: {}
```

### Configuration explained

  -----------------------------------------------------------------------
  Setting                             Meaning
  ----------------------------------- -----------------------------------
  `http_listen_port: 9080`            Promtail's HTTP server port.

  `grpc_listen_port: 0`               Disables its gRPC listener in this
                                      configuration.

  `positions.filename`                File where Promtail records how far
                                      it has read in each log file.

  `clients.url`                       Loki push API endpoint.

  `job_name: docker`                  Name of this collection job.

  `job: docker`                       Adds the `job="docker"` label to
                                      streams.

  `__path__`                          File glob used to locate Docker
                                      JSON log files.

  `docker: {}`                        Parses Docker's JSON log format and
                                      extracts timestamp, stream, and
                                      message.
  -----------------------------------------------------------------------

### What is `positions.yaml`?

Think of it as a bookmark. It records how far Promtail has read in each
log file, so it can continue from the correct location after restarting.
If it is deleted, Promtail may read old log entries again and send
duplicates.

Add Promtail under `services:` in `docker-compose.yml`:

``` yaml
  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - ./promtail/promtail-config.yml:/etc/promtail/promtail-config.yml
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock
    command: -config.file=/etc/promtail/promtail-config.yml
    restart: unless-stopped
```

### Why these mounts?

-   `/var/lib/docker/containers`: gives Promtail read-only access to
    Docker JSON log files.
-   `/var/run/docker.sock`: provides access to Docker's API socket for
    container metadata discovery when Docker service discovery is
    configured.
-   The config bind mount makes the Promtail YAML available inside its
    container.

**Security note:** Docker socket access is powerful and can effectively
grant control over the Docker host. Protect it and avoid exposing it
unnecessarily. The static file-scraping configuration above does not
itself configure Docker service discovery, even though the assignment
includes the socket mount.

Start the stack:

``` bash
docker compose up -d
```

Generate Notes App activity:

``` bash
for i in $(seq 1 20); do
  curl -s http://localhost:8000 > /dev/null
done
```

Check containers and Promtail logs:

``` bash
docker compose ps
docker compose logs promtail
```

The assignment suggests checking Promtail targets at
`http://localhost:9080/targets`. To access this from the host, publish
port 9080 in Compose:

``` yaml
    ports:
      - "9080:9080"
```

The supplied Promtail service snippet does not publish that port, so
without this mapping use `docker compose logs promtail` for
troubleshooting.

**macOS / Docker Desktop note:** Docker runs inside a Linux VM. The
Docker log directory `/var/lib/docker/containers/` is inside that VM,
not normally on the macOS host. Running Promtail as a container allows
it to access the Docker environment, provided the path is correctly
mounted. If no logs appear, verify the mount and path from inside the
Promtail container.

## 4. Task 3 -- Add Loki as a Grafana datasource

Grafana will now have two datasources: - Prometheus for metrics. - Loki
for logs.

### Option A -- Provision using YAML (recommended)

Update `grafana/provisioning/datasources/datasources.yml`:

``` yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
    editable: false
```

The Loki datasource fields mean:

-   `name`: name displayed in Grafana.
-   `type`: identifies the datasource as Loki.
-   `access: proxy`: Grafana's backend sends requests to Loki.
-   `url`: Loki's address on the Docker network.
-   `editable: false`: prevents editing this provisioned datasource in
    the UI.

Restart Grafana:

``` bash
docker compose restart grafana
```

Open **Connections \> Data Sources**. Prometheus and Loki should both
appear.

### Option B -- Configure through the UI

1.  Open **Connections \> Data Sources \> Add data source**.
2.  Select Loki.
3.  Set the URL to `http://loki:3100`.
4.  Click **Save & Test**.

### Why use `http://loki:3100`?

Grafana and Loki are separate containers. Inside Grafana, `localhost`
means the Grafana container itself. Docker Compose service-name DNS
allows Grafana to reach Loki using `loki`.

## 5. Task 4 -- Query logs with LogQL

LogQL is Loki's query language. It selects log streams, filters log
lines, and can calculate metrics from logs.

Open **Grafana \> Explore**, select **Loki**, enter a query, and run it.

### Query 1 -- All Docker logs

``` logql
{job="docker"}
```

Selects all log streams carrying the `job="docker"` label.

### Query 2 -- Logs from Prometheus

``` logql
{container_name="prometheus"}
```

Selects streams with the `container_name="prometheus"` label. The exact
label depends on the collection configuration. Use Explore's label
browser to inspect the labels that actually exist.

### Query 3 -- Find error messages

``` logql
{job="docker"} |= "error"
```

`|=` keeps lines containing the specified text. This is case-sensitive.

Case-insensitive version:

``` logql
{job="docker"} |~ "(?i)error"
```

### Query 4 -- Exclude health-check messages

``` logql
{job="docker"} != "health"
```

`!=` excludes lines containing the literal text `health`.

### Query 5 -- Find HTTP 4xx and 5xx status codes

``` logql
{job="docker"} |~ "status=[45]\\d{2}"
```

`|~` applies a regular expression. This example looks for text such as
`status=404` or `status=500`. Adjust it if the application's log format
is different.

### Query 6 -- Count log lines over five minutes

``` logql
count_over_time({job="docker"}[5m])
```

Counts matching log entries in each five-minute range.

### Query 7 -- Rate of log lines per second

``` logql
rate({job="docker"}[5m])
```

Calculates the average number of matching log lines per second over five
minutes.

### Query 8 -- Top five containers by log volume

``` logql
topk(5, sum by (container_name) (rate({job="docker"}[5m])))
```

-   `rate(...[5m])` calculates the log-line rate over five minutes.
-   `sum by (container_name)` groups rates by container.
-   `topk(5, ...)` returns the five highest values.

This query requires a `container_name` label. Replace it if Explore
shows a different label name.

### Exercise -- Find Notes App errors in the last hour

Error log lines:

``` logql
{container_name="notes-app"} |= "error"
```

Set Grafana Explore's time picker to **Last 1 hour**. The time picker
sets the query time range.

Case-insensitive version:

``` logql
{container_name="notes-app"} |~ "(?i)error"
```

Count error lines per minute:

``` logql
sum(count_over_time({container_name="notes-app"} |= "error" [1m]))
```

This produces the count of matching error lines in each one-minute
range. Set the Explore time range to Last 1 hour to inspect that period.

**Important:** These selectors assume Loki has a
`container_name="notes-app"` label and that the Notes App generated log
lines containing `error`. If no such errors were generated, no matching
results is expected. Check actual labels and log content in Explore.

## 6. Task 5 -- Correlate metrics and logs in Grafana

Metrics can show an unusual event, such as a CPU spike. Logs can provide
context about what the application or container was doing at that time.

### Add a logs panel to the Day 74 dashboard

1.  Open the **DevOps Observability Overview** dashboard.
2.  Add a new panel.
3.  Select Loki as the datasource.
4.  Use this query:

``` logql
{job="docker"}
```

5.  Select the **Logs** visualization.
6.  Set the title to **Container Logs**.
7.  Save the dashboard.

### Use Explore split view

1.  Open Explore and select split view.
2.  In the left panel, select Prometheus and run:

``` promql
rate(container_cpu_usage_seconds_total{name="notes-app"}[5m])
```

3.  In the right panel, select Loki and run:

``` logql
{container_name="notes-app"}
```

Now CPU usage and log entries can be inspected side by side.

**Check the labels:** The Prometheus query assumes cAdvisor has a
`name="notes-app"` label. The Loki query assumes a
`container_name="notes-app"` label. Inspect the actual labels and adjust
the selectors if needed.

### Time synchronization

Set both panels to the same time range. Narrow the range to the period
around a metric spike to inspect the corresponding logs.

### Why does this help incident response?

1.  Metrics help identify when a problem started.
2.  Logs provide details about application and container events.
3.  Matching time ranges make it easier to compare the two signals.
4.  Engineers can move from an alert or metric anomaly to relevant log
    lines without switching between separate tools.
5.  This reduces context switching and can shorten troubleshooting time.

Metrics and logs answer different questions. Together they provide a
more complete view of system behavior.

## 7. Loki vs ELK

ELK commonly means Elasticsearch, Logstash, and Kibana. Modern Elastic
deployments may also use Beats or Elastic Agent for collection.

  -----------------------------------------------------------------------
  Area                    Loki stack              ELK stack
  ----------------------- ----------------------- -----------------------
  Main components         Loki, Promtail, Grafana Elasticsearch,
                                                  Logstash, Kibana (often
                                                  with Beats or Elastic
                                                  Agent)

  Indexing                Primarily indexes       Commonly indexes log
                          labels/metadata         fields and searchable
                                                  text

  Query approach          Select streams by       Search indexed fields
                          labels, then filter log and text
                          lines with LogQL        

  Strength                Label-based log         Powerful full-text
                          aggregation integrated  search and log
                          with Grafana            analytics

  Operational profile     Often simpler and more  Can require more
                          cost-conscious for      resources and
                          label-oriented          operational effort for
                          workloads               indexing and cluster
                                                  management

  Good fit                Teams already using     Workloads needing
                          Grafana/Prometheus      extensive full-text
                                                  search or Elastic
                                                  ecosystem features
  -----------------------------------------------------------------------

**Choose Loki when:** you already use Grafana and Prometheus,
label-based selection meets your needs, and you want centralized logs
integrated with your dashboards.

**Choose ELK when:** you need extensive full-text search, advanced log
analytics, or your organization already operates the Elastic ecosystem.

**Simple takeaway:** Loki emphasizes efficient label-based log
aggregation. ELK offers more extensive full-text indexing and search
capabilities, often with greater operational requirements.

## 8. Final project structure

The project now includes the earlier metrics stack and the new logging
components:

``` text
observability-stack/
├── docker-compose.yml
├── prometheus.yml
├── loki/
│   └── loki-config.yml
├── promtail/
│   └── promtail-config.yml
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── datasources.yml
        └── dashboards/
```

The Compose stack should contain the services built across Days 73--75:

-   `prometheus`
-   `node-exporter`
-   `cadvisor`
-   `grafana`
-   `notes-app`
-   `loki`
-   `promtail`

### Loki service

``` yaml
  loki:
    image: grafana/loki:latest
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./loki/loki-config.yml:/etc/loki/loki-config.yml
      - loki_data:/loki
    command: -config.file=/etc/loki/loki-config.yml
    restart: unless-stopped
```

### Promtail service

``` yaml
  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    volumes:
      - ./promtail/promtail-config.yml:/etc/promtail/promtail-config.yml
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock
    command: -config.file=/etc/promtail/promtail-config.yml
    restart: unless-stopped
```

### Named volumes

Keep the existing volumes and add `loki_data`:

``` yaml
volumes:
  prometheus_data:
  grafana_data:
  loki_data:
```

These are additions to the existing Compose file. Keep the Prometheus,
Node Exporter, cAdvisor, Grafana, and Notes App services from previous
days.

## 9. Verification and troubleshooting

Useful commands:

``` bash
docker compose ps
curl http://localhost:3100/ready
docker compose logs loki
docker compose logs promtail
docker compose logs grafana
```

Generate Notes App requests:

``` bash
for i in $(seq 1 20); do
  curl -s http://localhost:8000 > /dev/null
done
```

  -----------------------------------------------------------------------
  Problem                             What to check
  ----------------------------------- -----------------------------------
  Loki does not start                 Check YAML indentation, mounted
                                      config path, and Loki logs.

  `/ready` does not return `ready`    Inspect Loki logs and confirm it is
                                      healthy and listening on port 3100.

  Promtail ships no logs              Check the Docker log directory
                                      mount, file glob, Promtail logs,
                                      and Loki push URL.

  Grafana shows no Loki logs          Confirm Loki is ready, Promtail is
                                      running, and datasource URL is
                                      `http://loki:3100`.

  Promtail targets page is            Publish port 9080 in Compose if
  inaccessible                        host access is required.

  Container-name query returns no     Inspect actual Loki labels in
  results                             Explore and use the correct label
                                      name.

  Error query returns no results      Check the selected time range and
                                      whether error lines were actually
                                      generated.

  Old logs appear again               Check whether the positions file
                                      was removed or Promtail restarted
                                      without its previous position
                                      state.

  Promtail cannot read Docker logs on Docker runs in a Linux VM; verify
  macOS                               the Docker log path is mounted and
                                      accessible inside the Promtail
                                      container.
  -----------------------------------------------------------------------

## 10. Screenshots for GitHub documentation

Suggested folder layout:

``` text
2026/day-75/
├── day-75-loki-promtail.md
└── screenshots/
    ├── loki-ready.png
    ├── grafana-explore-loki-logs.png
    ├── grafana-metrics-and-logs-split.png
    └── grafana-datasources.png
```

Recommended screenshots:

1.  Loki readiness response showing `ready`.
2.  Grafana Explore with Loki selected and Docker log entries visible.
3.  Prometheus CPU query and Loki logs visible side by side.
4.  Grafana showing both Prometheus and Loki datasources.

Embed your actual screenshots using relative links:

``` markdown
![Loki ready](screenshots/loki-ready.png)

![Grafana Explore showing Loki logs](screenshots/grafana-explore-loki-logs.png)

![Metrics and logs side by side](screenshots/grafana-metrics-and-logs-split.png)

![Grafana datasources](screenshots/grafana-datasources.png)
```

The filenames are suggestions; add your real screenshots before pushing
the documentation.

## 11. Important concepts to remember

  -----------------------------------------------------------------------
  Term                                Simple explanation
  ----------------------------------- -----------------------------------
  Log                                 A record of an event produced by an
                                      application or system.

  Log aggregation                     Collecting logs from multiple
                                      services in one place.

  Loki                                Stores and queries log data;
                                      indexes labels.

  Promtail                            Reads log files and sends entries
                                      to Loki.

  LogQL                               Query language for Loki.

  Label                               Metadata used to identify and
                                      select a log stream.

  Label cardinality                   Number of distinct label
                                      combinations. High cardinality can
                                      affect performance.

  Positions file                      Tracks how far Promtail has read
                                      through each log file.

  Pipeline stage                      A processing step that parses or
                                      transforms log entries.

  Datasource                          A data source Grafana connects to
                                      for queries.

  Correlation                         Comparing related signals, such as
                                      metrics and logs, over the same
                                      time period.

  Full-text indexing                  Building an index that supports
                                      searching across document or log
                                      text.
  -----------------------------------------------------------------------

### Quick revision

-   Collect container log files: **Promtail**.
-   Store and query log streams: **Loki**.
-   Search logs: **LogQL**.
-   Visualize logs and metrics: **Grafana**.
-   Collect host and container metrics: **Node Exporter, cAdvisor, and
    Prometheus**.
-   Investigate a CPU spike: compare Prometheus metrics and Loki logs
    over the same time range.

## 12. Interview questions and simple answers

**1. What is Loki?**

Loki is a log aggregation system that stores logs and indexes their
labels so users can query log streams with LogQL.

**2. What is Promtail?**

Promtail is an agent that reads log files, adds labels and metadata, and
sends log entries to Loki.

**3. What is LogQL?**

LogQL is Loki's query language. It selects log streams, filters log
lines, and calculates metrics from logs.

**4. How is Loki different from Elasticsearch?**

Loki primarily indexes labels and filters log content after selecting
streams. Elasticsearch commonly indexes fields and text for more
extensive full-text search.

**5. Why does Loki use labels?**

Labels organize log streams and help select relevant groups of logs
without indexing every word in every log line.

**6. What is label cardinality?**

It is the number of distinct label combinations. High-cardinality labels
can create too many streams and increase resource use.

**7. What does `|=` mean in LogQL?**

It keeps log lines containing the specified text.

**8. What does `!=` mean in LogQL?**

It excludes log lines containing the specified text.

**9. What does `|~` mean in LogQL?**

It applies a regular-expression filter to log lines.

**10. Why does Promtail need a positions file?**

It remembers how far it has read in each log file so it can continue
from the correct location after restarting.

**11. Why does Grafana use `http://loki:3100`?**

The `loki` service name resolves to the Loki container through the
Docker Compose network. `localhost` inside Grafana would refer to
Grafana itself.

**12. Why view metrics and logs together?**

Metrics can show when a problem started, while logs can show what the
application or container was doing at that time.

**13. What is the difference between metrics and logs?**

Metrics are numerical measurements over time, such as CPU and memory
usage. Logs are timestamped records of events, errors, and application
activity.

**14. Why should request IDs generally not be Loki labels?**

They are often unique or high-cardinality values. Using them as labels
can create too many streams. Keep them in log content instead.

## 13. Day 75 summary

In this lab, the logging pillar was added to the existing metrics-based
observability stack:

-   **Promtail** reads Docker container log files and ships them to
    Loki.
-   **Loki** stores log data and indexes labels.
-   **LogQL** filters and analyzes log streams.
-   **Grafana** provides one place to explore Prometheus metrics and
    Loki logs.
-   **Metrics and logs together** help identify when a problem happened
    and investigate what was happening at that time.

The key lesson:

**Metrics tell you what is happening. Logs help explain why it is
happening.**

## Submission

Save this file as:

``` text
2026/day-75/day-75-loki-promtail.md
```

Commit and push:

``` bash
git add 2026/day-75/day-75-loki-promtail.md
git commit -m "Complete Day 75: Loki and Promtail log management"
git push
```

## Learn in Public

Suggested LinkedIn post:

> Metrics can show that something is wrong, but logs help us investigate
> why.
>
> I extended my observability stack by adding Loki and Promtail for
> centralized Docker container logging. Promtail collects and ships logs
> to Loki, while Grafana makes them searchable through LogQL.
>
> I also explored how to correlate container metrics with logs in
> Grafana, making it easier to investigate what happened around a CPU or
> memory spike.
>
> **The takeaway:** Metrics show the symptom. Logs provide the context.
>
> #90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham

------------------------------------------------------------------------

**Day 75 -- Log Management with Loki and Promtail.**
