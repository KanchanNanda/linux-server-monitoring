# Linux Server Monitoring and Alerting System

## Project Overview

This project implements a Linux Server Monitoring and Alerting System on **Red Hat Enterprise Linux (RHEL) 10** using Prometheus, Node Exporter, Grafana, and Alertmanager.

The system continuously monitors Linux server performance and collects important system metrics such as CPU utilization, memory usage, disk availability, system load, uptime, and network traffic.

Prometheus collects and stores metrics, Grafana provides real-time dashboards, and Alertmanager manages alerts and sends email notifications when configured thresholds are breached.

The project demonstrates practical Linux system administration, monitoring, alert configuration, service management, firewall security, and troubleshooting.

## Project Objectives

- Monitor Linux server health and performance.
- Collect system-level metrics using Node Exporter.
- Store and query metrics using Prometheus.
- Visualize server performance through Grafana dashboards.
- Configure CPU, memory, and disk usage alerts.
- Integrate Prometheus with Alertmanager.
- Send email notifications for firing and resolved alerts.
- Practice Linux administration and monitoring operations.

## Architecture

```text
              Linux Server (RHEL 10)
                       |
                       |
                Node Exporter
                   :9100
                       |
                       | Metrics
                       v
                  Prometheus
                    :9091
                       |
              +--------+--------+
              |                 |
              v                 v
           Grafana          Alert Rules
             :3000                |
                                 v
                            Alertmanager
                               :9093
                                 |
                                 v
                         Email Notifications
```

### Component Responsibilities

| Component | Purpose |
|---|---|
| RHEL 10 | Operating system being monitored |
| Node Exporter | Exposes Linux system metrics |
| Prometheus | Scrapes and stores metrics |
| Grafana | Visualizes metrics in dashboards |
| Alert Rules | Evaluates monitoring conditions |
| Alertmanager | Routes and manages alerts |
| Email | Delivers firing and resolved notifications |

## Technologies Used

| Technology | Version | Purpose |
|---|---|---|
| Red Hat Enterprise Linux | 10.0 | Operating system |
| Prometheus | 3.17.0 | Metrics collection and storage |
| Node Exporter | 1.13.1 | Linux system metrics |
| Grafana | 13.4.1 | Monitoring dashboards |
| Alertmanager | 0.35.1 | Alert management and email notifications |
| Git | 2.47.1 | Version control |

## Environment

- Platform: Oracle VirtualBox
- Operating System: RHEL 10.0
- Architecture: x86_64
- CPU: 2 vCPUs
- RAM: Approximately 3.6 GiB
- Prometheus retention: 3 days or 2 GB
- Prometheus scrape interval: 15 seconds
- Dashboard refresh interval: 30 seconds

## Installation and Configuration

### 1. Node Exporter

Node Exporter collects hardware and operating system metrics from the Linux server and exposes them through an HTTP metrics endpoint.

**Configuration:**

- Service name: `node_exporter`
- Listening address: `127.0.0.1:9100`
- Metrics endpoint: `/metrics`

**Verify Node Exporter:**

```bash
systemctl status node_exporter
curl -I http://127.0.0.1:9100/metrics
```

### 2. Prometheus

Prometheus collects metrics from Node Exporter at regular intervals and stores them as time-series data.

**Configuration file:**

`/etc/prometheus/prometheus.yml`

**Project configuration file:**

`prometheus/prometheus.yml`

**Important configuration details:**

- Scrape interval: 15 seconds
- Prometheus port: 9091
- Node Exporter target: `127.0.0.1:9100`
- Alertmanager target: `127.0.0.1:9093`

Port 9091 is used because port 9090 is already occupied by Cockpit on this server.

**Verify Prometheus:**

```bash
systemctl status prometheus
curl -I http://127.0.0.1:9091/-/healthy
```

Prometheus web interface:

`http://127.0.0.1:9091`

### 3. Grafana

Grafana provides a visual monitoring dashboard using Prometheus as its data source.

**Configuration:**

- Service name: `grafana-server`
- Listening port: 3000
- Prometheus data source URL: `http://127.0.0.1:9091`
- Dashboard refresh interval: 30 seconds

**Verify Grafana:**

```bash
systemctl status grafana-server
curl -I http://127.0.0.1:3000/api/health
```

Grafana web interface:

`http://SERVER-IP:3000`

The Grafana firewall rule restricts access to the configured host IP.

### 4. Alertmanager

Alertmanager receives alerts from Prometheus, groups and routes them, and sends email notifications through SMTP.

**Configuration file on the server:**

`/etc/alertmanager/alertmanager.yml`

**Example configuration in this repository:**

`alertmanager/alertmanager.yml.example`

The example file contains placeholder email addresses and SMTP credentials. Replace them with your own SMTP settings before using it.

**Important:** Never upload the actual Alertmanager configuration containing credentials to a public GitHub repository.

**Verify Alertmanager:**

```bash
systemctl status alertmanager
curl -I http://127.0.0.1:9093/-/healthy
```

## Monitoring Metrics and PromQL Queries

The following PromQL expressions are used in the Grafana dashboard.

### 1. CPU Usage (%)

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

Calculates CPU utilization percentage using the CPU idle time metric.

### 2. Available Memory (GiB)

```promql
node_memory_MemAvailable_bytes / 1024 / 1024 / 1024
```

Displays the available system memory in GiB.

### 3. Disk Available (%)

```promql
100 * node_filesystem_avail_bytes{mountpoint="/",fstype="xfs"} / node_filesystem_size_bytes{mountpoint="/",fstype="xfs"}
```

Calculates the available disk space percentage for the root filesystem.

### 4. System Load (1 Minute)

```promql
node_load1
```

Displays the system load average over the last minute.

### 5. Server Uptime

```promql
time() - node_boot_time_seconds
```

Calculates the time elapsed since the server was booted, in seconds.

### 6. Incoming Network Traffic (Mbps)

```promql
rate(node_network_receive_bytes_total{device="enp0s3"}[5m]) * 8 / 1000000
```

Measures incoming network traffic in Mbps.

### 7. Outgoing Network Traffic (Mbps)

```promql
rate(node_network_transmit_bytes_total{device="enp0s3"}[5m]) * 8 / 1000000
```

Measures outgoing network traffic in Mbps.

### 8. RAM Usage (%)

```promql
100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
```

Calculates the percentage of memory currently used.

## Grafana Dashboard

A dashboard named **Linux Server Monitoring Dashboard** was created to visualize Linux server performance.

It contains seven monitoring panels:

| Panel | Visualization | Metric |
|---|---|---|
| CPU Usage | Gauge | CPU utilization percentage |
| RAM Available | Stat | Available memory in GiB |
| Disk Available | Gauge | Available root disk percentage |
| System Load | Stat | One-minute load average |
| Server Uptime | Stat | Time since last boot |
| Network Traffic | Time series | Incoming and outgoing traffic |
| RAM Usage | Gauge | Memory utilization percentage |

Dashboard features:

- Real-time metric visualization.
- Automatic refresh every 30 seconds.
- Prometheus integration as the data source.
- Multiple visualization types for server metrics.

## Alerting and Notification Configuration

Three Prometheus alert rules are configured to monitor important server resource conditions.

| Alert Name | Condition | Duration | Severity |
|---|---|---|---|
| HighCPUUsage | CPU usage greater than 80% | 5 minutes | Warning |
| LowDiskSpace | Available root disk space below 15% | 5 minutes | Warning |
| LowMemory | Available memory below 15% | 5 minutes | Warning |

### Alert Rule Configuration

The alert rules are maintained in:

`prometheus/alerts.yml`

Prometheus evaluates these rules every 15 seconds.

The `for: 5m` setting ensures that the alert condition remains true for five minutes before the alert becomes firing.

### Alertmanager Email Notifications

Alertmanager is configured to send email notifications through SMTP.

The notification workflow is:

1. Prometheus continuously collects server metrics.
2. Prometheus evaluates configured alert rules.
3. When a condition remains true for the configured duration, an alert becomes firing.
4. Prometheus forwards the alert to Alertmanager.
5. Alertmanager routes the alert to the configured email receiver.
6. When the condition is no longer active, a resolved notification can also be sent.

The configuration uses:

```yaml
send_resolved: true
```

This enables notifications when an alert is resolved.

Email delivery requires valid SMTP credentials and a working SMTP connection.

## Service Management

The following systemd commands are useful for managing monitoring services.

### Check Service Status

```bash
systemctl status node_exporter
systemctl status prometheus
systemctl status alertmanager
systemctl status grafana-server
```

### Start Services

```bash
systemctl start node_exporter
systemctl start prometheus
systemctl start alertmanager
systemctl start grafana-server
```

### Restart Services

```bash
systemctl restart node_exporter
systemctl restart prometheus
systemctl restart alertmanager
systemctl restart grafana-server
```

### Enable Services at Boot

```bash
systemctl enable node_exporter
systemctl enable prometheus
systemctl enable alertmanager
systemctl enable grafana-server
```

## Configuration Validation

Before restarting monitoring services, configuration files should be validated.

### Prometheus Configuration

```bash
promtool check config /etc/prometheus/prometheus.yml
```

### Prometheus Alert Rules

```bash
promtool check rules /etc/prometheus/alerts.yml
```

### Alertmanager Configuration

```bash
amtool check-config /etc/alertmanager/alertmanager.yml
```

These validation commands help identify configuration errors before they affect running services.

## Security Configuration

Security measures implemented in this project include:

- SELinux remains in Enforcing
