# Lab 8 Walkthrough — Prometheus + Grafana Monitoring

## 1) What `docker-compose.yaml` does

- **Prometheus**: periodically **scrapes** (pulls) metrics endpoints (e.g., node-exporter `:9100/metrics`, kafka-monitoring `:8765/metrics`), stores them as time-series data, and provides **PromQL** querying.
- **node-exporter**: exposes **host-level** OS/hardware metrics (CPU/memory/disk/network). It’s not “per job,” and it’s not application request metrics.
- **Grafana**: uses Prometheus as a datasource and visualizes metrics (dashboards/panels) using PromQL.

Extra note: we adjusted node-exporter volume mounts/`--path.*` to avoid only seeing container-level metrics.

## 2) What `kafka-monitoring.py` does

- This script is a custom **exporter**: it reads Kafka topic `movielog27`, then exposes Prometheus-format metrics at `http://localhost:8765/metrics`.
- Metrics defined:
  - **`REQUEST_COUNT`**: `request_count_total{http_status="..."}` counter (counts requests by HTTP status)
  - **`REQUEST_LATENCY`**: `request_latency_seconds` histogram (buckets enable p95 computation)
- In the main loop: for each “recommendation request” event, it updates the counter and histogram.

## 3) What to verify after everything is running

- You run:
  - `docker compose up -d` (starts Prometheus/Grafana/node-exporter)
  - `./.venv/bin/python kafka-monitoring.py` (starts the custom exporter)
- In Prometheus: `http://localhost:9090` → **Status → Targets**
  - `prometheus`, `node_exporter`, and `kafka-monitoring` should all be **UP** (meaning Prometheus can scrape them).
- In Prometheus **Query**: you can run PromQL queries (rate, p95, etc.) to inspect metrics.

## 4) What to do in Grafana

- Add Prometheus datasource (URL: `http://prometheus:9090`)
- Create a dashboard with the 4 required panels:
  - total successful (200) requests
  - request rate over time (5 min)
  - node CPU usage (system mode)
  - p95 request latency
- Make sure titles/units are clearly labeled.

## PromQL used for the 4 panels (reference)

- **Panel 1 — Total successful requests (200)**

```promql
sum(request_count_total{http_status="200"})
```

- **Panel 2 — Request rate over time (5 min)**

```promql
sum(rate(request_count_total[5m]))
```

- **Panel 3 — Node CPU usage (system mode)**

```promql
sum(rate(node_cpu_seconds_total{mode="system"}[5m]))
```

- **Panel 4 — p95 request latency**

```promql
histogram_quantile(0.95, sum(rate(request_latency_seconds_bucket[5m])) by (le))
```

## How to run (TA demo checklist)

### 0) Start Docker services

From `Labs/mlip-lab-monitoring/`:

```bash
docker compose up -d
```

(Optional reset)

```bash
docker compose down && docker compose up -d
```

### 1) Start SSH tunnel (Kafka)

```bash
ssh -L 9092:localhost:9092 tunnel@128.2.220.241 -NT
```

- No output is normal; the terminal “hangs” because the tunnel stays open.

### 2) Run Kafka exporter (new terminal)

```bash
./.venv/bin/python kafka-monitoring.py
```

### 3) Quick checks

- `http://localhost:8765/metrics` (see `request_count_total`, `request_latency_seconds_bucket`)
- `http://localhost:9090` → Status → Targets (all **UP**)
- `http://localhost:3000` (Grafana dashboard shows data)

