# Roadmap

> Planned features, enhancements, and integrations for `cloud-telemetry-agent`.

---

## Currently Implemented

| Feature | Status |
|---|---|
| CPU metric collection | ✅ Complete |
| Memory metric collection | ✅ Complete |
| Disk metric collection | ✅ Complete |
| AWS CloudWatch publishing | ✅ Complete |
| AWS SNS threshold alerting | ✅ Complete |
| Structured JSON logging | ✅ Complete |
| Retry logic & error handling | ✅ Complete |
| Config-driven architecture | ✅ Complete |

---

## Near-Term

### Continuous Polling Loop
Replace single-cycle execution with a native continuous monitoring loop controlled by `interval_seconds` in config.ini.
```python
while True:
    metrics = collect_all_metrics()
    publish_metrics(metrics)
    check_and_alert(metrics)
    time.sleep(interval_seconds)
```

---

### Network I/O Metrics
Extend `collector.py` to capture network throughput metrics — bytes sent and received per interval — via `psutil.net_io_counters()`.

---

### Process-Level Monitoring
Add top-N process monitoring — capture the highest CPU and memory consuming processes on each collection cycle and include them in the telemetry payload.

---

### Graceful Shutdown Handler
Implement signal handling (`SIGINT`, `SIGTERM`) so the agent can shut down cleanly without losing the final log entry or leaving open connections.

---

## Mid-Term

### CloudWatch Logs Integration
Ship structured JSON log entries directly to AWS CloudWatch Logs for centralized log storage and querying — eliminating reliance on local log files in cloud deployments.

---

### Docker Containerization
Package the agent as a Docker container for portable, environment-agnostic deployment:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "main.py"]
```

---

### Multi-Host Configuration
Support monitoring profiles for multiple hosts from a single config file — enabling centralized management of distributed deployments.

---

### Alert Deduplication
Implement alert cooldown logic to prevent repeated SNS notifications for sustained threshold breaches — reducing alert fatigue in production environments.

---

## Long-Term

### Power BI Dashboard Integration
Export telemetry data to a format consumable by Power BI for executive-level observability dashboards. Part of the broader **observability-dashboard** portfolio project.

---

### Anomaly Detection
Implement baseline learning — the agent tracks metric averages over time and alerts on statistically significant deviations, not just static thresholds.

---

### REST API Endpoint
Expose a lightweight Flask API so telemetry data can be queried programmatically by external systems, dashboards, or other portfolio projects.

---

### Unit Test Coverage
Full pytest test suite covering:
- Metric collection accuracy
- Threshold evaluation logic
- Retry decorator behavior
- Config parsing edge cases

---

## Integration Roadmap

| Integration | Target Repo | Status |
|---|---|---|
| Log Intelligence Engine | `log-intelligence-engine` | 🔲 Planned |
| Synthetic Uptime Monitor | `synthetic-uptime-monitor` | 🔲 Planned |
| Incident Alert Pipeline | `incident-alert-pipeline` | 🔲 Planned |
| Observability Dashboard | `observability-dashboard` | 🔲 Planned |

---

*This agent is one component of a larger CloudOps observability ecosystem. Each portfolio repository is designed to integrate with the others — forming a complete, production-grade monitoring platform.*