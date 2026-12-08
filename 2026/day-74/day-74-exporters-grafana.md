# Day 74 -- Node Exporter, cAdvisor, and Grafana Dashboards

## Objective

Extend the Day 73 Prometheus setup so it monitors:

-   The Linux host: CPU, memory, disk, filesystem, and network.
-   Docker containers: CPU, memory, and network usage.
-   A visual dashboard in Grafana instead of relying only on raw PromQL
    queries.

The stack for this lab contains Prometheus, Node Exporter, cAdvisor,
Grafana, and the Notes App from Day 73.

------------------------------------------------------------------------

## 1. Understand the architecture

``` text
                 +----------------------+
                 |       Grafana        |
                 |   Dashboards/UI      |
                 +----------+-----------+
                            |
                            | Prometheus datasource
                            v
                 +----------------------+
                 |      Prometheus      |
                 | Scrapes and stores   |
                 | time-series metrics |
                 +----+--------+--------+
                      |        |
             scrapes  |        | scrapes
                      |        |
          +-----------v--+  +--v----------------+
          | Node Exporter|  |      cAdvisor     |
          | Host metrics |  | Container metrics|
          +--------------+  +-------------------+
```

**How data flows:**

1.  Node Exporter reads Linux host statistics and exposes them as
    Prometheus metrics.
2.  cAdvisor collects resource statistics about Docker containers and
    exposes container metrics.
3.  Prometheus periodically scrapes the exporters and stores the
    collected time-series data.
4.  Grafana queries Prometheus and displays the data in dashboards.

**Important distinction:** Prometheus collects and stores metrics.
Grafana visualizes those metrics. Node Exporter and cAdvisor expose
metrics from different layers.

------------------------------------------------------------------------

## 2. Task 1 -- Add Node Exporter for host metrics

### What is Node Exporter?

Node Exporter is a Prometheus exporter for Linux machine-level metrics.
It exposes information such as:

-   CPU activity
-   Memory usage
-   Disk and filesystem usage
-   Network traffic

Its metrics normally begin with the prefix `node_`.

### Docker Compose service

Add this service under `services:` in `docker-compose.yml`:

``` yaml
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--path.rootfs=/rootfs'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    restart: unless-stopped
```

### Why are these mounts needed?

  -----------------------------------------------------------------------
  Mount                               Purpose
  ----------------------------------- -----------------------------------
  `/proc:/host/proc:ro`               Gives Node Exporter read-only
                                      access to kernel and process
                                      information, including CPU and
                                      memory statistics.

  `/sys:/host/sys:ro`                 Gives access to system and hardware
                                      information.

  `/:/rootfs:ro`                      Gives access to filesystem
                                      information so disk usage can be
                                      measured.
  -----------------------------------------------------------------------

The `ro` suffix means **read-only**. Node Exporter can read the mounted
information but cannot modify it.

### Configure Prometheus to scrape Node Exporter

Add this job to `prometheus.yml`:

``` yaml
scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

The target uses `node-exporter:9100`, not `localhost:9100`, because
Prometheus and Node Exporter communicate over the Docker Compose
network. The service name works as the hostname inside that network.

### Start and verify

``` bash
docker compose up -d
```

Check that Node Exporter exposes metrics:

``` bash
curl http://localhost:9100/metrics | head -20
```

The output should contain Prometheus metric names such as
`node_cpu_seconds_total` and `node_memory_MemTotal_bytes`.

Then open Prometheus:

``` text
http://localhost:9090/targets
```

The `node-exporter` target should show **UP**.

### Useful Node Exporter PromQL queries

**CPU idle time per CPU core:**

``` promql
node_cpu_seconds_total{mode="idle"}
```

This is a cumulative counter showing the time each CPU core has spent
idle, in seconds. It is not itself a CPU usage percentage.

**Total memory:**

``` promql
node_memory_MemTotal_bytes
```

**Available memory:**

``` promql
node_memory_MemAvailable_bytes
```

**Memory usage percentage:**

``` promql
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

This calculates the percentage of memory that is not currently
available.

**Filesystem usage percentage:**

``` promql
(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100
```

This calculates used filesystem space as a percentage of total
filesystem size. In a dashboard, filter by a relevant `mountpoint` and
filesystem type to avoid displaying unwanted mounts.

**Network receive rate:**

``` promql
rate(node_network_receive_bytes_total[5m])
```

`rate()` calculates the average per-second increase of a counter over
the last five minutes.

------------------------------------------------------------------------

## 3. Task 2 -- Add cAdvisor for container metrics

### What is cAdvisor?

cAdvisor means **Container Advisor**. It collects resource usage and
performance information about running containers.

It helps answer questions such as:

-   Which container is consuming the most memory?
-   How much CPU is a container using?
-   How much network traffic is a container receiving?

Its metrics commonly begin with `container_`.

### Docker Compose service

Add this service under `services:`:

``` yaml
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    restart: unless-stopped
```

### Why are these mounts needed?

  ------------------------------------------------------------------------------------
  Mount                                            Purpose
  ------------------------------------------------ -----------------------------------
  `/var/run/docker.sock:/var/run/docker.sock:ro`   Allows cAdvisor to discover and
                                                   query Docker containers.

  `/sys:/sys:ro`                                   Provides kernel and cgroup
                                                   statistics used for container
                                                   resource monitoring.

  `/var/lib/docker/:/var/lib/docker:ro`            Provides container filesystem
                                                   information.
  ------------------------------------------------------------------------------------

The mounts are read-only in this configuration.

### Add cAdvisor to Prometheus

Add another scrape job in `prometheus.yml`:

``` yaml
  - job_name: "cadvisor"
    static_configs:
      - targets: ["cadvisor:8080"]
```

The complete relevant scrape configuration is:

``` yaml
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
```

### Start and verify

``` bash
docker compose up -d
```

Open the cAdvisor interface:

``` text
http://localhost:8080
```

You can explore Docker containers and their resource statistics there.

Check its metrics endpoint:

``` bash
curl -I http://localhost:8080/metrics
```

A successful HTTP response (such as `200 OK`) confirms that the endpoint
is responding.

Open Prometheus Targets and confirm that `cadvisor` is **UP**.

### Useful cAdvisor PromQL queries

**CPU usage per container:**

``` promql
rate(container_cpu_usage_seconds_total{name!=""}[5m])
```

The metric is a cumulative CPU-time counter. `rate()` converts it into
CPU-seconds per second over the last five minutes.

**Memory usage per container:**

``` promql
container_memory_usage_bytes{name!=""}
```

This reports memory usage in bytes.

**Network receive rate per container:**

``` promql
rate(container_network_receive_bytes_total{name!=""}[5m])
```

**Top three containers by memory usage:**

``` promql
topk(3, container_memory_usage_bytes{name!=""})
```

`topk(3, ...)` returns the three highest matching values.

**Why use `{name!=""}`?**

It filters out series whose `name` label is empty, helping focus the
query on named containers rather than empty-name or aggregated entries.

### Node Exporter vs cAdvisor

  -----------------------------------------------------------------------
  Feature                 Node Exporter           cAdvisor
  ----------------------- ----------------------- -----------------------
  Main purpose            Host-level monitoring   Container-level
                                                  monitoring

  Monitors                Linux machine           Docker containers

  CPU                     Host CPU statistics     CPU usage per container

  Memory                  Host memory             Container memory

  Disk                    Host filesystem         Container
                          statistics              filesystem/resource
                                                  information

  Network                 Host network interfaces Container network
                                                  statistics

  Typical metric prefix   `node_`                 `container_`

  Common use              Is the server running   Which container is
                          out of CPU, RAM, or     consuming resources?
                          disk?                   
  -----------------------------------------------------------------------

**When should you use each?**

-   Use **Node Exporter** when you need to understand the health and
    resource usage of the machine hosting your applications.
-   Use **cAdvisor** when you need to understand resource usage for
    individual containers.
-   Use **both together** when you want visibility into the host and the
    containers running on it.

------------------------------------------------------------------------

## 4. Task 3 -- Set up Grafana

### What is Grafana?

Grafana is an observability and visualization platform. It connects to
data sources such as Prometheus and displays their data through
dashboards, panels, and alerts.

Prometheus stores and serves the metrics. Grafana queries those metrics
and turns them into visual charts and gauges.

### Docker Compose service

Add Grafana under `services:`:

``` yaml
  grafana:
    image: grafana/grafana-enterprise:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    restart: unless-stopped
```

Add the named volume at the bottom of `docker-compose.yml`:

``` yaml
volumes:
  prometheus_data:
  grafana_data:
```

The `grafana_data` volume stores Grafana's data persistently. This means
dashboards and other Grafana data can survive container recreation.

### Start Grafana

``` bash
docker compose up -d
```

Open:

``` text
http://localhost:3000
```

For the lab configuration above, log in with:

-   Username: `admin`
-   Password: `admin123`

**Security note:** These are lab credentials from the assignment. Do not
use a simple hard-coded password in a production deployment. Use a
strong secret and protect it appropriately.

### Add Prometheus as a Grafana datasource

In Grafana:

1.  Open **Connections**.
2.  Go to **Data Sources**.
3.  Select **Add data source**.
4.  Choose **Prometheus**.
5.  Set the URL to:

``` text
http://prometheus:9090
```

6.  Click **Save & Test**.

A successful connection should display a message similar to:

``` text
Successfully queried the Prometheus API
```

**Why use `http://prometheus:9090` instead of `http://localhost:9090`?**

Grafana is running inside its own container. Inside that container,
`localhost` refers to Grafana itself, not the Prometheus container.
Docker Compose provides service-name DNS, so Grafana can reach
Prometheus using the service name `prometheus`.

------------------------------------------------------------------------

## 5. Task 4 -- Build a custom Grafana dashboard

Create a dashboard:

1.  Open **Dashboards**.
2.  Select **New Dashboard**.
3.  Choose **Add Visualization**.
4.  Select Prometheus as the datasource.
5.  Create the panels below.
6.  Save the dashboard as **DevOps Observability Overview**.

### Panel 1 -- CPU Usage

**PromQL:**

``` promql
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

**Panel settings:**

-   Visualization: Gauge
-   Title: `CPU Usage %`
-   Thresholds: green below 60, yellow below 80, red at or above 80

**Explanation:**

The query calculates the average idle CPU rate across CPU cores,
converts it into a percentage, and subtracts it from 100. The result
estimates overall CPU usage percentage.

### Panel 2 -- Memory Usage

**PromQL:**

``` promql
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

**Panel settings:**

-   Visualization: Gauge
-   Title: `Memory Usage %`

**Explanation:**

It compares available memory with total memory and calculates the
percentage that is not available.

### Panel 3 -- Container CPU Usage

**PromQL:**

``` promql
rate(container_cpu_usage_seconds_total{name!=""}[5m]) * 100
```

**Panel settings:**

-   Visualization: Time series
-   Title: `Container CPU Usage`
-   Legend: `{{name}}`

**Explanation:**

It displays the CPU-time rate for each named container. Multiplying by
100 expresses CPU usage in percentage-like units relative to one CPU
core; a value can exceed 100 when a container uses more than one core.

### Panel 4 -- Container Memory Usage

**PromQL:**

``` promql
container_memory_usage_bytes{name!=""} / 1024 / 1024
```

**Panel settings:**

-   Visualization: Bar chart
-   Title: `Container Memory (MB)`
-   Legend: `{{name}}`

**Explanation:**

The metric is in bytes. Dividing by 1024 twice converts bytes into
mebibytes (MiB), commonly labelled MB in dashboards.

### Panel 5 -- Disk Usage

**PromQL:**

``` promql
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100
```

**Panel settings:**

-   Visualization: Stat
-   Title: `Disk Usage %`

**Explanation:**

It calculates the percentage of the root filesystem that is used.

### Dashboard result

The dashboard brings together:

-   Overall CPU usage
-   Memory usage
-   CPU usage for individual containers
-   Memory used by individual containers
-   Root filesystem usage

This gives a quick view of host and container health without manually
running every PromQL query.

------------------------------------------------------------------------

## 6. Task 5 -- Automatically provision the Prometheus datasource

### What is datasource provisioning?

Datasource provisioning means configuring Grafana data sources through
YAML files instead of adding them manually through the Grafana UI.

This makes the configuration repeatable. When Grafana starts, it reads
the provisioning files and creates the configured datasource
automatically.

### Create the directory structure

From the project directory:

``` bash
mkdir -p grafana/provisioning/datasources
mkdir -p grafana/provisioning/dashboards
```

### Create `grafana/provisioning/datasources/datasources.yml`

``` yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
```

### Explanation of the YAML

  -----------------------------------------------------------------------
  Setting                             Meaning
  ----------------------------------- -----------------------------------
  `apiVersion: 1`                     Specifies the provisioning
                                      configuration format version.

  `name: Prometheus`                  Name displayed for the datasource
                                      in Grafana.

  `type: prometheus`                  Tells Grafana that the datasource
                                      is Prometheus.

  `access: proxy`                     Grafana's backend makes requests to
                                      the datasource.

  `url`                               Address of the Prometheus service
                                      on the Docker network.

  `isDefault: true`                   Makes Prometheus the default
                                      datasource.

  `editable: false`                   Prevents editing this provisioned
                                      datasource through the UI.
  -----------------------------------------------------------------------

### Mount the provisioning directory in Docker Compose

Update the Grafana service's `volumes` section:

``` yaml
  grafana:
    image: grafana/grafana-enterprise:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    restart: unless-stopped
```

The bind mount makes the local `grafana/provisioning` directory
available inside the container at `/etc/grafana/provisioning`.

### Restart Grafana

``` bash
docker compose up -d grafana
```

Open **Connections \> Data Sources**. Prometheus should appear
automatically, without manually adding it through the UI.

### Why is YAML provisioning better than manual configuration?

1.  **Repeatability:** The same datasource configuration can be
    recreated consistently.
2.  **Version control:** YAML files can be committed to Git so changes
    can be reviewed and tracked.
3.  **Automation:** Grafana can load the datasource when it starts,
    reducing manual setup.
4.  **Consistency across environments:** The same configuration can be
    reused in development, staging, and production.
5.  **Fewer manual mistakes:** There is less risk of configuring
    different datasource URLs or settings by hand.

This is useful in real DevOps environments where infrastructure and
application configuration should be automated and reproducible.

------------------------------------------------------------------------

## 7. Task 6 -- Import community dashboards

Grafana community dashboards provide ready-made visualizations for
common monitoring use cases.

### Import Node Exporter Full -- Dashboard ID 1860

1.  Open **Dashboards**.
2.  Select **New \> Import**.
3.  Enter dashboard ID:

``` text
1860
```

4.  Select your Prometheus datasource.
5.  Click **Import**.

The Node Exporter Full dashboard contains panels for host CPU, memory,
disk, filesystem, network, and other system metrics.

### Import Docker monitoring -- Dashboard ID 193

Repeat the import process using:

``` text
193
```

Select Prometheus as the datasource and import the dashboard.

Explore the container-level panels to understand how Docker resource
usage is visualized.

**Why import community dashboards?**

-   They save time compared with building every panel from scratch.
-   They provide useful examples of PromQL queries and dashboard design.
-   They help you understand which metrics are useful for monitoring.
-   They can be customized to suit a project's requirements.

------------------------------------------------------------------------

## 8. Final Docker Compose structure

The complete stack should contain these services:

``` text
observability-stack/
├── docker-compose.yml
├── prometheus.yml
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── datasources.yml
        └── dashboards/
```

The Compose file should define these services:

-   `prometheus`
-   `node-exporter`
-   `cadvisor`
-   `grafana`
-   `notes-app`

It should also define persistent named volumes such as `prometheus_data`
and `grafana_data`.

### Node Exporter service

``` yaml
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--path.rootfs=/rootfs'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    restart: unless-stopped
```

### cAdvisor service

``` yaml
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    ports:
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    restart: unless-stopped
```

### Grafana service

``` yaml
  grafana:
    image: grafana/grafana-enterprise:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    restart: unless-stopped
```

### Prometheus configuration

The relevant `prometheus.yml` scrape configuration is:

``` yaml
global:
  scrape_interval: 15s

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
```

Keep any other valid settings and jobs already present in your Day 73
configuration. The Notes App does not automatically become a Prometheus
metrics target simply because it is running; it needs to expose a
compatible metrics endpoint or have an exporter/instrumentation added.

### Validate and inspect the stack

``` bash
docker compose config
docker compose up -d
docker compose ps
```

-   `docker compose config` checks that the Compose configuration can be
    parsed and rendered.
-   `docker compose up -d` creates or updates the services in the
    background.
-   `docker compose ps` displays the service/container status.

Open Prometheus Targets:

``` text
http://localhost:9090/targets
```

The Prometheus, Node Exporter, and cAdvisor jobs should show **UP**.

Useful service endpoints:

  Component               URL
  ----------------------- ---------------------------------
  Prometheus              `http://localhost:9090`
  Prometheus Targets      `http://localhost:9090/targets`
  Node Exporter metrics   `http://localhost:9100/metrics`
  cAdvisor UI             `http://localhost:8080`
  cAdvisor metrics        `http://localhost:8080/metrics`
  Grafana                 `http://localhost:3000`

------------------------------------------------------------------------

## 9. Verification and troubleshooting notes

### Checks performed in this lab

The earlier terminal verification for the observability stack showed:

-   Prometheus target `prometheus` was **UP**.
-   Prometheus target `node-exporter` was **UP**.
-   Prometheus target `cadvisor` was **UP**.
-   The Prometheus targets API reported all three jobs healthy with no
    scrape errors.
-   `promtool check config /etc/prometheus/prometheus.yml` returned
    `SUCCESS`.
-   cAdvisor's `/metrics` endpoint returned HTTP 200.
-   Node Exporter exposed metrics on port `9100`.

The Notes App's `/metrics` endpoint returned HTTP 404. This is not the
same as a Node Exporter or cAdvisor failure: the Notes App image did not
expose that endpoint natively.

### Common issues and what they mean

  -----------------------------------------------------------------------
  Problem                             Meaning / what to check
  ----------------------------------- -----------------------------------
  Prometheus target is DOWN           Check that the exporter container
                                      is running, the target uses the
                                      correct Compose service name and
                                      port, and both services share a
                                      Docker network.

  Grafana shows `No data`             Check that the datasource is
                                      connected, the Prometheus target is
                                      UP, and the PromQL query returns
                                      data in Prometheus first.

  Grafana cannot connect to           From Grafana, use
  Prometheus                          `http://prometheus:9090`, not
                                      `http://localhost:9090`.

  Node Exporter metrics are missing   Check the container status, port
                                      `9100`, and read-only mounts for
                                      `/proc`, `/sys`, and `/`.

  cAdvisor metrics are missing        Check its container status, Docker
                                      socket mount, `/sys` mount, and
                                      port `8080`.

  Compose reports a YAML error        Check indentation, duplicate
                                      service keys, and whether services
                                      are nested under `services:`.

  Notes App `/metrics` returns 404    The app does not expose that
                                      endpoint by default; this does not
                                      mean the exporters are broken.
  -----------------------------------------------------------------------

### Useful diagnostic commands

``` bash
docker compose ps
docker compose logs prometheus
docker compose logs node-exporter
docker compose logs cadvisor
docker compose logs grafana
```

Check Prometheus configuration:

``` bash
promtool check config /etc/prometheus/prometheus.yml
```

Check targets through the Prometheus API:

``` bash
curl -s http://localhost:9090/api/v1/targets
```

------------------------------------------------------------------------

## 10. Screenshots to include in the GitHub documentation

Add your actual screenshots in this folder, for example:

``` text
2026/day-74/
├── day-74-exporters-grafana.md
└── screenshots/
    ├── prometheus-targets.png
    ├── custom-grafana-dashboard.png
    ├── node-exporter-full-1860.png
    └── docker-cadvisor-193.png
```

Recommended screenshots:

1.  **Prometheus Targets:** Show Prometheus, Node Exporter, and cAdvisor
    as UP.
2.  **Custom Grafana dashboard:** Show the CPU, memory, container CPU,
    container memory, and disk panels.
3.  **Node Exporter Full dashboard:** Show the imported dashboard with
    host metrics.
4.  **Docker/cAdvisor dashboard:** Show the imported container
    monitoring dashboard.

Insert the screenshots into this Markdown file using relative links, for
example:

``` markdown
![Prometheus targets](screenshots/prometheus-targets.png)

![Custom Grafana dashboard](screenshots/custom-grafana-dashboard.png)

![Node Exporter Full dashboard](screenshots/node-exporter-full-1860.png)

![Docker cAdvisor dashboard](screenshots/docker-cadvisor-193.png)
```

Use your real screenshots; the paths above are suggested filenames, not
screenshots generated by this document.

------------------------------------------------------------------------

## 11. Important concepts to remember

  -----------------------------------------------------------------------
  Term                                Simple explanation
  ----------------------------------- -----------------------------------
  Exporter                            A service that exposes metrics in a
                                      format Prometheus can scrape.

  Node Exporter                       Exposes Linux host metrics.

  cAdvisor                            Exposes container resource metrics.

  Prometheus                          Scrapes, stores, and lets you query
                                      metrics.

  Grafana                             Visualizes metrics using dashboards
                                      and panels.

  Scrape target                       An endpoint from which Prometheus
                                      collects metrics.

  Datasource                          A configured data source that
                                      Grafana queries.

  PromQL                              Prometheus Query Language, used to
                                      select and calculate metrics.

  Provisioning                        Creating Grafana configuration
                                      automatically from files.

  Time series                         A sequence of measurements for a
                                      metric over time.

  Gauge                               A metric that can go up or down,
                                      such as current memory usage.

  Counter                             A metric that normally increases
                                      over time, such as total CPU
                                      seconds.

  `rate()`                            Calculates the average per-second
                                      increase of a counter over a time
                                      range.
  -----------------------------------------------------------------------

### Quick metric-prefix revision

-   `node_` = host/system metrics from Node Exporter.
-   `container_` = container metrics from cAdvisor.

### Quick architecture revision

-   Need host CPU, RAM, disk, and network? Use **Node Exporter**.
-   Need per-container CPU and memory? Use **cAdvisor**.
-   Need to collect and query metrics? Use **Prometheus**.
-   Need charts, gauges, and dashboards? Use **Grafana**.
-   Need Grafana to recreate its datasource automatically? Use **YAML
    provisioning**.

------------------------------------------------------------------------

## 12. Interview questions and simple answers

**1. What is Node Exporter?**

Node Exporter is a Prometheus exporter that exposes Linux host metrics
such as CPU, memory, disk, filesystem, and network statistics.

**2. What is cAdvisor?**

cAdvisor collects resource usage and performance information for
containers, such as CPU, memory, and network usage.

**3. What is the difference between Node Exporter and cAdvisor?**

Node Exporter monitors the host machine. cAdvisor monitors individual
containers running on that machine.

**4. Why do we need Prometheus if we already have Node Exporter and
cAdvisor?**

Exporters expose metrics. Prometheus scrapes those endpoints, stores the
metrics, and allows us to query them using PromQL.

**5. Why do we need Grafana?**

Grafana turns metrics stored in Prometheus into dashboards, charts,
gauges, and alerts. It makes monitoring easier to understand.

**6. Why does Grafana use `http://prometheus:9090` instead of
`localhost:9090`?**

Grafana runs in a separate container. `localhost` inside Grafana refers
to the Grafana container itself. The Prometheus service name resolves
through the Docker Compose network.

**7. What is a Prometheus scrape target?**

A scrape target is an endpoint that Prometheus contacts at regular
intervals to collect metrics.

**8. What does a target status of UP mean?**

It means Prometheus can successfully scrape metrics from that target.

**9. What is PromQL?**

PromQL is the query language used to select, filter, and calculate data
stored in Prometheus.

**10. What does `rate()` do?**

It calculates the average per-second increase of a counter over a
selected time range. It is commonly used for CPU-time and network-byte
counters.

**11. Why is Grafana datasource provisioning useful?**

It allows data sources to be configured automatically using YAML. This
makes the setup repeatable, version-controllable, and easier to
automate.

**12. Why use a persistent Grafana volume?**

It keeps Grafana data, such as dashboards and configuration stored in
its data directory, when the container is recreated.

**13. What is a Grafana dashboard?**

A dashboard is a collection of panels that display information from one
or more data sources.

**14. Can Grafana collect metrics directly from Node Exporter?**

In this setup, Prometheus scrapes Node Exporter and stores the metrics.
Grafana queries Prometheus rather than scraping Node Exporter directly.

------------------------------------------------------------------------

## 13. Day 74 summary

In this lab, the observability stack was extended beyond monitoring
Prometheus itself:

-   **Node Exporter** provides host-level metrics.
-   **cAdvisor** provides container-level metrics.
-   **Prometheus** scrapes and stores metrics from the exporters.
-   **Grafana** visualizes the metrics through dashboards.
-   **Datasource provisioning** configures Prometheus in Grafana through
    YAML.
-   **Community dashboards** provide ready-made views for host and
    Docker monitoring.

The key lesson is that monitoring a server and monitoring the containers
running on it are two different levels of observability. Using Node
Exporter and cAdvisor together gives visibility into both.

## Submission

Save this file as:

``` text
2026/day-74/day-74-exporters-grafana.md
```

Then commit and push it:

``` bash
git add 2026/day-74/day-74-exporters-grafana.md
git commit -m "Complete Day 74: Node Exporter, cAdvisor and Grafana"
git push
```

## Learn in Public

Suggested LinkedIn post:

> Monitoring an application is not enough if we cannot see what is
> happening underneath it.
>
> Host-level and container-level metrics provide two different views of
> system health. Node Exporter exposes Linux machine metrics, while
> cAdvisor provides resource usage information for Docker containers.
>
> I extended my Prometheus observability stack with both exporters and
> connected Grafana to visualize CPU, memory, disk, and container usage.
> I also explored Grafana datasource provisioning through YAML and
> imported community dashboards for deeper monitoring.
>
> **The takeaway:** Prometheus collects the metrics, exporters expose
> them, and Grafana makes them easier to understand.
>
> #90DaysOfDevOps #DevOpsKaJosh #TrainWithShubham

------------------------------------------------------------------------

**Day 74 complete -- Node Exporter, cAdvisor, and Grafana Dashboards.**
