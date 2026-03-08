# Usage Guide

## Running the Agent

Ensure your virtual environment is active and your `config/config.ini` is properly configured before running.
```bash
python main.py
```

---

## Understanding the Output

A successful run produces structured JSON log entries in the terminal followed by a summary of alert activity.

### Sample Output — All Clear
```
Running telemetry collection test...

{"timestamp": "2026-03-07T07:13:09.260119+00:00", "level": "INFO", "message": "Starting metric collection cycle", "module": "collector"}
{"timestamp": "2026-03-07T07:13:10.261839+00:00", "level": "INFO", "message": "Collected cpu_percent: 4.9%", "module": "collector"}
{"timestamp": "2026-03-07T07:13:10.263920+00:00", "level": "INFO", "message": "Collected memory_percent: 86.5%", "module": "collector"}
{"timestamp": "2026-03-07T07:13:10.264925+00:00", "level": "INFO", "message": "Collected disk_percent: 17.9%", "module": "collector"}

Publishing to AWS CloudWatch...
{"timestamp": "2026-03-07T07:13:10.534326+00:00", "level": "INFO", "message": "CloudWatch publish complete — HTTP 200", "module": "publisher"}

Checking alert thresholds...
{"timestamp": "2026-03-07T07:13:10.539335+00:00", "level": "INFO", "message": "Alert check complete — 0 alert(s) fired", "module": "alerter"}

✅ All metrics within normal thresholds.
```

### Sample Output — Alert Triggered
```
{"timestamp": "2026-03-07T07:03:11.481159+00:00", "level": "WARNING", "message": "ALERT TRIGGERED: memory_percent at 91.0% (threshold: 90.0%)", "module": "alerter"}

⚠️  1 alert(s) fired!
   - memory_percent: 91.0%
```

---

## Log File

Every run appends structured JSON entries to `logs/telemetry.log`.

### Log Entry Structure
```json
{
    "timestamp": "2026-03-07T07:13:09.260119+00:00",
    "level": "INFO",
    "message": "Starting metric collection cycle",
    "module": "collector"
}
```

### Log Levels

| Level | Meaning |
|---|---|
| `INFO` | Normal operation — metric collected, published, checked |
| `WARNING` | Alert threshold breached or retry attempt triggered |
| `ERROR` | Operation failed after all retry attempts exhausted |

---

## Verifying CloudWatch Metrics

After running the agent, verify metrics are appearing in AWS CloudWatch:

1. Log into AWS Console → search **CloudWatch**
2. Click **Metrics** → **All metrics**
3. Look for namespace **CloudTelemetryAgent**
4. You should see `cpu_percent`, `memory_percent`, `disk_percent`
5. Filter by **Host** dimension to see your specific hostname

---

## Verifying SNS Alerts

When a threshold is breached:

1. Terminal will show a `WARNING` level log entry
2. Terminal will show `⚠️ X alert(s) fired!`
3. An email will be delivered to your SNS subscription address within seconds

### Sample Alert Email
```
Subject: CloudTelemetryAgent Alert - memory_percent

⚠️ ALERT: memory_percent is at 91.0% on my-server-01 (threshold: 90.0%)
Environment: production
Timestamp: 2026-03-07T07:03:10.193033+00:00
```

---

## Adjusting Thresholds

All thresholds are controlled in `config/config.ini` — no code changes required.
```ini
[thresholds]
cpu_percent = 85
memory_percent = 90
disk_percent = 90
```

Lower a threshold to test alerting:
```ini
memory_percent = 80
```

Restore after testing:
```ini
memory_percent = 90
```

---

## Changing the Hostname

Update the hostname in `config/config.ini` to reflect the actual machine being monitored:
```ini
[agent]
hostname = prod-web-server-01
environment = production
```

This value appears in CloudWatch dimensions and SNS alert messages — make it meaningful.

---

## Continuous Operation

The current implementation runs a single collection cycle per execution. For continuous monitoring, run the agent on a schedule using:

**Windows Task Scheduler** — schedule `python main.py` to run every 60 seconds

**Linux cron:**
```bash
* * * * * /path/to/venv/bin/python /path/to/cloud-telemetry-agent/main.py
```

> Continuous polling loop is on the roadmap as a native feature.