## Prometheus, Loki, Alloy & Grafana

Monitoring stack for the Devteria deployment: Prometheus for metrics, Loki for logs, Grafana Alloy for shipping log files to Loki, and Grafana for visualization.

### Project structure

```
.
├── docker-compose.yml
├── alloy
│   └── config.alloy
├── grafana
│   └── datasource.yml
├── prometheus
│   └── prometheus.yml
├── .env
└── README.md
```

### Architecture

This compose file defines four services:

- **Prometheus** (`prom/prometheus:v3.16.0`) — scrapes and stores metrics time-series data
- **Loki** (`grafana/loki:3.7.11`) — stores logs
- **Alloy** (`grafana/alloy:v1.22.1`) — tails the services' JSON log files and pushes them to Loki (replaces the deprecated Promtail)
- **Grafana** (`grafana/grafana:13.2-slim`) — visualizes metrics and logs

All services share the `devteria-network` network, which is also used by the infrastructure (`deployment/infra/`) and application services (`deployment/services/`) compose files. This allows Prometheus to reach services like `identity-service` by container name.

### Prerequisites

Before deploying, make sure the following ports are available on the host:

| Service      | Host Port | Container Port |
|--------------|-----------|----------------|
| Prometheus   | 9090      | 9090           |
| Grafana      | 3500      | 3000           |
| Loki         | 3100      | 3100           |
| Alloy (UI)   | 127.0.0.1:12345 | 12345    |

> **Note:** Grafana is mapped to host port `3500` (instead of the default `3000`) to avoid conflict with the `web-app` service, which uses host port `3000`.

### Configuration

Create a `.env` file in this directory with the following variables:

```
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=<your-secure-password>
```

#### Prometheus scrape targets

Prometheus is configured to scrape the following targets:

| Job Name                | Target                      | Metrics Path                   |
|-------------------------|-----------------------------|--------------------------------|
| Prometheus (self)       | `localhost:9090`            | `/metrics`                     |
| Identity Service        | `identity-service:8080`     | `/identity/app-telemetry/prometheus` |

To add more scrape targets (e.g., web-app, MySQL, Nginx), edit `prometheus/prometheus.yml`.

#### Log collection (Alloy)

Alloy reads `*.log` files from the host log directory, which defaults to `/root/logs` (the same directory the services compose mounts into `identity-service`). Override it with `LOG_DIR` in `.env` if needed.

The pipeline in `alloy/config.alloy`:

- parses the Spring Boot Logstash-format JSON lines
- uses `@timestamp` as the log time
- adds `level` and `service` as Loki labels (per-request values such as `traceId` stay in the log line; query them with `| json`)
- pushes to `http://loki:3100`

File read positions are stored in the `alloy_data` volume, so restarts don't re-send old lines. The Alloy debug UI is at `http://localhost:12345` on the host.

#### Grafana datasource

Grafana is auto-provisioned via `grafana/datasource.yml` with two datasources. No manual datasource configuration is needed.

| Name       | Type       | URL                      | Default |
|------------|------------|--------------------------|---------|
| Prometheus | prometheus | `http://prometheus:9090` | Yes     |
| Loki       | loki       | `http://loki:3100`       | No      |

To view logs, open **Explore**, pick the **Loki** datasource and run a query such as `{service="identity-service"}`, or `{service="identity-service", level="ERROR"} | json` to filter on parsed fields.

### Deploy with Docker Compose

```bash
$ docker compose up -d
```

### Expected result

Listing containers should show four containers running with the correct port mapping:

```bash
$ docker ps
CONTAINER ID   IMAGE                          COMMAND                  CREATED        STATUS       PORTS                    NAMES
...            prom/prometheus:v3.16.0        "/bin/prometheus --c…"   …              Up …         0.0.0.0:9090->9090/tcp   prometheus
...            grafana/grafana:13.2-slim      "/run.sh"                …              Up …         0.0.0.0:3500->3000/tcp   grafana
...            grafana/loki:3.7.11            "/usr/bin/loki -conf…"   …              Up …         0.0.0.0:3100->3100/tcp   observability-loki-1
...            grafana/alloy:v1.22.1          "/bin/alloy run --se…"   …              Up …         127.0.0.1:12345->12345/tcp   alloy
```

### Access the dashboards

- **Grafana**: Navigate to `http://localhost:3500` and log in with the credentials from your `.env` file. Prometheus (default) and Loki are pre-configured as datasources.
- **Prometheus**: Navigate to `http://localhost:9090` to access the Prometheus web interface directly.

### Multi-compose deployment

This observability stack is designed to run alongside the other deployment compose files. All three share the `devteria-network` network:

1. **Infrastructure** (`deployment/infra/`) — Nginx, MySQL
2. **Services** (`deployment/services/`) — Web App, Identity Service
3. **Observability** (`deployment/observability/`) — Prometheus, Loki, Alloy, Grafana

Deploy them in order so that Prometheus can discover and scrape the application services.

### Cleanup

Stop and remove the containers. Add `-v` to remove volumes and erase all stored data:

```bash
$ docker compose down -v
```
