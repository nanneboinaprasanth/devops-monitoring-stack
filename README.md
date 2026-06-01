# DevOps Monitoring Stack

A ready-to-run monitoring lab with Prometheus, Grafana, and Node Exporter. The repository includes a Docker Compose setup for local use and Kubernetes manifests for cluster deployment.

## Stack

- Prometheus for metrics collection and querying
- Grafana for dashboards and visualization
- Node Exporter for Linux host metrics
- Pre-provisioned Grafana datasource and dashboard
- Optional Kubernetes deployment manifests

## Repository Layout

```text
devops-monitoring-stack/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
├── grafana/
│   ├── dashboards/
│   │   └── node-exporter-overview.json
│   └── provisioning/
│       ├── dashboards/dashboard-provider.yml
│       └── datasources/prometheus.yml
├── kubernetes/
│   ├── namespace.yml
│   ├── prometheus.yml
│   ├── grafana.yml
│   └── node-exporter.yml
└── docs/screenshots/
```

## Run With Docker Compose

```bash
docker compose up -d
```

Open the services:

- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- Alertmanager: http://localhost:9093
- Loki: http://localhost:3100
- Node Exporter: http://localhost:9100/metrics

Grafana login:

- Username: `admin`
- Password: `admin`

Stop the stack:

```bash
docker compose down
```

Remove persistent Grafana and Prometheus data:

```bash
docker compose down -v
```

## Run On Kubernetes

Apply all manifests:

```bash
kubectl apply -f kubernetes/
```

Access Grafana:

```bash
kubectl -n monitoring port-forward svc/grafana 3000:3000
```

Access Prometheus:

```bash
kubectl -n monitoring port-forward svc/prometheus 9090:9090
```

Clean up:

```bash
kubectl delete -f kubernetes/
```

## Dashboard Screenshots

Grafana Node Exporter overview:

![Grafana Node Exporter Overview](docs/screenshots/grafana-node-overview.svg)

Prometheus targets view:

![Prometheus Targets](docs/screenshots/prometheus-targets.svg)

## Prometheus Targets

The Compose setup scrapes:

- `prometheus:9090`
- `node-exporter:9100`

For Kubernetes, Prometheus discovers the Node Exporter DaemonSet through Kubernetes service discovery.

## Useful PromQL

CPU usage:

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Memory usage:

```promql
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100
```

Filesystem usage:

```promql
100 - ((node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"} * 100) / node_filesystem_size_bytes{fstype!~"tmpfs|overlay"})
```

Network receive throughput:

```promql
rate(node_network_receive_bytes_total{device!~"lo"}[5m])
```

## Notes

- Node Exporter runs with host mounts in Docker Compose so it can expose host-level metrics.
- The Grafana dashboard is provisioned automatically from `grafana/dashboards/node-exporter-overview.json`.
- For production, replace the default Grafana password and add authentication, persistent storage classes, alerting rules, and TLS.
entication, persistent storage classes, alerting rules, and TLS.
n, persistent storage classes, alerting rules, and TLS.
