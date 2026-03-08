# Architecture

## Overview

`cloud-telemetry-agent` is built on a modular, single-responsibility architecture. Each component owns one job and does it well — a design principle that makes the agent easy to extend, debug, and deploy in production environments.

---

## System Diagram
```
┌─────────────────────────────────────────────────────────┐
│                    Host Machine                         │
│                                                         │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────┐   │
│  │collector │───▶│publisher │───▶│  AWS CloudWatch │   │
│  │          │    └──────────┘    └──────────────────┘   │
│  │ psutil   │                                           │
│  │          │    ┌──────────┐    ┌──────────────────┐   │
│  │cpu/mem/  │───▶│ alerter  │───▶│    AWS SNS      │   │
│  │disk      │    └──────────┘    └──────────────────┘   │
│  └──────────┘                                           │
│       │           ┌──────────┐                          │
│       └──────────▶│  logger  │───▶ telemetry.log       │
│                   └──────────┘                          │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │              config/config.ini                  │    │
│  │  Controls all behavior — zero hardcoded values  │    │
│  └─────────────────────────────────────────────────┘    │ 
└─────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### `collector.py`
The metric collection engine. Uses `psutil` to gather real-time host-level data on every collection cycle.

**Collects:**
- CPU utilization percentage
- Memory utilization percentage  
- Disk utilization percentage

**Outputs:** Structured telemetry dictionary with hostname, environment, UTC timestamp, and metric array.

---

### `publisher.py`
Responsible for shipping telemetry to AWS CloudWatch. Formats metric data with host and environment dimensions for proper CloudWatch organization.

**Key behaviors:**
- Decorated with `@retry` — automatically retries up to 3 times on AWS API failures
- Publishes under a configurable CloudWatch namespace
- Logs publish status with HTTP response code

---

### `alerter.py`
Threshold evaluation and SNS alert engine. Compares each collected metric against configured thresholds and fires alerts when breached.

**Key behaviors:**
- Evaluates CPU, memory, and disk independently
- Decorated with `@retry` — resilient SNS publishing
- Logs WARNING level entries for every alert triggered
- Delivers formatted alert messages via AWS SNS email subscription

---

### `logger.py`
Custom JSON log formatter. Every event across all modules is logged in structured JSON format — machine-readable and ready for ingestion by any log aggregator.

**Log fields:**
- `timestamp` — UTC ISO format
- `level` — INFO, WARNING, ERROR
- `message` — Human-readable event description
- `module` — Source module name

**Outputs to:** Console + `logs/telemetry.log`

---

### `utils.py`
Production resilience utility. Contains the `@retry` decorator used by `publisher.py` and `alerter.py`.

**Retry behavior:**
- Max attempts: 3 (configurable)
- Delay between attempts: 2 seconds (configurable)
- Logs WARNING on each failed attempt
- Logs ERROR and re-raises after max attempts exceeded

---

### `config/config.ini`
The single source of truth for all agent behavior. No values are hardcoded anywhere in the codebase.

**Sections:** `[aws]`, `[agent]`, `[thresholds]`, `[logging]`

---

## Data Flow
```
1. main.py triggers collection cycle
2. collector.py gathers CPU, memory, disk via psutil
3. Telemetry dict built with hostname, environment, timestamp
4. publisher.py formats and ships metrics to CloudWatch
5. alerter.py evaluates each metric against thresholds
6. If threshold breached → SNS alert fired → email delivered
7. logger.py writes JSON log entry for every event
8. Process repeats on next cycle
```

---

## Design Principles

- **Single Responsibility** — Every module owns exactly one concern
- **Config-Driven** — All behavior controlled via config.ini
- **Resilient** — Retry logic protects against transient AWS failures
- **Observable** — Structured JSON logs make every event traceable
- **Extensible** — New metric collectors or publishers can be added without touching existing modules