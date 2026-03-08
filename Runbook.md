# Runbook

> This runbook provides NOC-style operational procedures for monitoring, responding to, and escalating issues detected by `cloud-telemetry-agent`.

---

## Alert Response Procedures

### ALT-001 — CPU Threshold Breach

**Trigger:** `cpu_percent` exceeds configured threshold (default: 85%)

**Severity:** WARNING

**Initial Response:**
1. Verify alert is genuine — check CloudWatch for sustained high CPU vs. brief spike
2. SSH into affected host and run:
```bash
   top
```
3. Identify the top CPU-consuming process
4. Determine if process is expected (batch job, backup, deployment) or unexpected

**If Expected:**
- Document in incident log
- Monitor for return to normal
- No escalation required if CPU returns below threshold within 15 minutes

**If Unexpected:**
- Capture process list:
```bash
  ps aux --sort=-%cpu | head -20
```
- Escalate to Tier 2 if CPU remains above threshold for 15+ minutes
- Consider process restart if identified as runaway process

**Resolution:** Alert clears automatically when CPU drops below threshold on next collection cycle

---

### ALT-002 — Memory Threshold Breach

**Trigger:** `memory_percent` exceeds configured threshold (default: 90%)

**Severity:** WARNING → CRITICAL if sustained

**Initial Response:**
1. Verify alert in CloudWatch — check trend over last 30 minutes
2. Check memory usage on host:
```bash
   free -h
```
3. Identify top memory consumers:
```bash
   ps aux --sort=-%mem | head -20
```

**If Memory Leak Suspected:**
- Document process name and PID
- Check process uptime — long-running processes with growing memory are high indicators
- Escalate to application owner immediately

**If Expected Load:**
- Monitor trend — is memory still climbing or stabilizing?
- If stabilizing, document and continue monitoring
- If still climbing, escalate

**Resolution:** Alert clears when memory drops below threshold on next collection cycle

---

### ALT-003 — Disk Threshold Breach

**Trigger:** `disk_percent` exceeds configured threshold (default: 90%)

**Severity:** WARNING → CRITICAL above 95%

**Initial Response:**
1. Verify alert — disk issues rarely resolve on their own
2. Check disk usage immediately:
```bash
   df -h
```
3. Identify largest directories:
```bash
   du -sh /* 2>/dev/null | sort -rh | head -10
```

**Common Causes:**
- Log files not rotating — check `/var/log`
- Temp files accumulating — check `/tmp`
- Application data growth — check application directories
- Core dumps — check for `.core` files

**Immediate Actions:**
- Clear temp files if safe:
```bash
  sudo rm -rf /tmp/*
```
- Rotate logs if safe to do so
- **Do NOT delete files without identifying them first**

**Escalation Trigger:** Disk above 95% — escalate immediately regardless of cause

**Resolution:** Alert clears when disk drops below threshold on next collection cycle

---

## Agent Health Procedures

### AGT-001 — Agent Not Producing Output

**Symptoms:** No new entries in `logs/telemetry.log`, no CloudWatch metrics updating

**Diagnosis Steps:**
1. Verify agent is running
2. Check for Python errors:
```bash
   python main.py
```
3. Verify AWS credentials are valid:
```bash
   aws sts get-caller-identity
```
4. Check network connectivity to AWS:
```bash
   ping cloudwatch.us-east-2.amazonaws.com
```

---

### AGT-002 — CloudWatch Publish Failures

**Symptoms:** Log shows ERROR after 3 retry attempts on `publish_metrics`

**Diagnosis Steps:**
1. Verify IAM user has `CloudWatchFullAccess` policy attached
2. Verify region in `config.ini` matches your AWS region
3. Test CloudWatch access directly:
```bash
   aws cloudwatch list-metrics --namespace CloudTelemetryAgent
```

---

### AGT-003 — SNS Alert Delivery Failures

**Symptoms:** WARNING log shows alert triggered, but no email received

**Diagnosis Steps:**
1. Verify SNS Topic ARN in `config.ini` is correct
2. Verify email subscription is **Confirmed** in AWS SNS console
3. Check spam/junk folder
4. Test SNS directly:
```bash
   aws sns publish --topic-arn YOUR_TOPIC_ARN --message "Test" --subject "Test"
```

---

## Escalation Matrix

| Condition | Severity | Action |
|---|---|---|
| Single metric breach, resolves within 15min | LOW | Document, monitor |
| Single metric breach, sustained 15-30min | MEDIUM | Investigate, notify team |
| Multiple metrics breaching simultaneously | HIGH | Immediate investigation, escalate |
| Disk above 95% | CRITICAL | Immediate escalation |
| Agent not producing output for 30+ min | HIGH | Restart agent, investigate cause |
| AWS publish failures sustained | MEDIUM | Verify credentials, check AWS status |

---

## Log Review Procedure

Review `logs/telemetry.log` for patterns during an incident:
```bash
# View last 50 log entries
Get-Content logs\telemetry.log -Tail 50

# Search for WARNING entries
Select-String -Path logs\telemetry.log -Pattern "WARNING."

# Search for ERROR entries  
Select-String -Path logs\telemetry.log -Pattern "ERROR."
```

---

## Post-Incident Documentation

After every alert response, document the following:

- **Alert type** — Which metric triggered
- **Time of alert** — From SNS email timestamp
- **Peak value** — Highest recorded metric value
- **Duration** — How long the metric remained above the threshold
- **Root cause** — What caused the spike
- **Resolution** — What action was taken
- **Follow-up** — Any tickets, changes, or monitoring adjustments needed