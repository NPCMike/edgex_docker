# Monitoring Stack

This folder keeps the monitoring stack configuration separated by tool.

- `prometheus/prometheus.yml`: Prometheus scrape targets.
- `node-exporter/`: Host metrics exporter notes.
- `cadvisor/`: Container metrics collector notes.

Grafana is not included in this project because Wazuh manager will be the security event destination. Prometheus remains available for metrics collection and checking resource health.
