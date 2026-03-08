# Architecture

## Overview

`synthetic-uptime-monitor` is built on a clean four-stage pipeline architecture. Each component owns a single responsibility — probe, validate, alert, report. Data flows in one direction, making the system easy to extend, debug, and deploy in any environment.

---

## System Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                  synthetic-uptime-monitor                    │
│                                                             │
│  config/targets.json                                        │
│         │                                                   │
│         ▼                                                   │
│  ┌─────────────┐                                           │
│  │  prober.py  │  HTTP/HTTPS probe with retry logic        │
│  └─────────────┘                                           │
│         │                                                   │
│         ▼                                                   │
│  ┌───────────────┐                                         │
│  │ validator.py  │  Response validation & issue detection  │
│  └───────────────┘                                         │
│         │                                                   │
│         ├──────────────────────┐                           │
│         ▼                      ▼                           │
│  ┌─────────────┐      ┌──────────────┐                    │
│  │ alerter.py  │      │ reporter.py  │                    │
│  └─────────────┘      └──────────────┘                    │
│         │                      │                           │
│         ▼                      ▼                           │
│    AWS SNS                logs/report.json                 │
│    Email Alert            Structured Results               │
└─────────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### `prober.py`
The probe engine. Sends HTTP/HTTPS requests to each configured target and measures the response with millisecond precision.

**Key behaviors:**
- Supports GET, POST, and other HTTP methods
- Configurable timeout per probe cycle
- Automatic retry logic — retries up to N attempts before marking DOWN
- Captures status code, response time, and raw response body
- Handles connection errors, timeouts, and unexpected exceptions gracefully

**Outputs per target:**
- `status` — UP or DOWN
- `status_code` — HTTP response code
- `response_time_ms` — Elapsed time in milliseconds
- `keyword_found` — Boolean if keyword check configured
- `error` — Error message if probe failed

---

### `validator.py`
The validation layer. Evaluates each probe result against configured expectations and identifies specific issues.

**Validates:**
- **Status code** — Was the expected HTTP code returned?
- **Response time** — Did the response arrive within threshold?
- **Keyword presence** — Is the expected content in the response?
- **Error conditions** — Did the probe encounter an exception?

**Outputs per result:**
- `issues` — List of specific validation failures
- `healthy` — Boolean overall health flag

---

### `alerter.py`
The alert delivery engine. For every unhealthy result, fires a formatted alert via AWS SNS.

**Alert content includes:**
- Target name and URL
- Current status and status code
- Response time
- Specific issues detected
- UTC timestamp

**Key behaviors:**
- Only fires for targets where `healthy = False`
- Delivers to configured SNS topic
- Catches and logs SNS delivery failures without crashing the pipeline

---

### `reporter.py`
The reporting layer. Assembles all validated results into a structured JSON report and writes it to `logs/report.json`.

**Report includes:**
- `generated_at` — UTC ISO timestamp
- `summary` — Totals, counts, average response time, overall health
- `results` — Full detail for every probed target

---

### `config/targets.json`
The target registry. Defines every endpoint the monitor should probe — no URLs hardcoded anywhere in the codebase.

**Per target:**
- `name` — Human-readable identifier
- `url` — Full URL to probe
- `method` — HTTP method
- `expected_status` — Expected response code
- `keyword` — Optional content check
- `enabled` — Toggle without deleting

---

### `config/config.ini`
Single source of truth for all agent behavior — timeouts, retry counts, thresholds, AWS configuration.

---

## Probe Lifecycle
```
1. main.py loads targets from config/targets.json
2. prober.py sends HTTP request to target URL
3. If request fails → retry up to RETRY_ATTEMPTS times
4. Response time recorded in milliseconds
5. validator.py checks status code, response time, keyword
6. Issues list populated for any failures
7. healthy flag set based on issue count
8. alerter.py fires SNS alert for every unhealthy target
9. reporter.py assembles full results into JSON report
10. Summary printed to terminal
```

---

## Retry Logic
```
Attempt 1 → FAIL
  └── Wait 2 seconds
Attempt 2 → FAIL
  └── Wait 2 seconds
Attempt 3 → FAIL
  └── Mark as DOWN, record error
```

Retry logic prevents false positives from transient network blips — a hallmark of production-grade monitoring design.

---

## Design Principles

- **Proactive** — Finds problems before users report them
- **Config-Driven** — All targets and thresholds in config files
- **Resilient** — Retry logic handles transient failures gracefully
- **Extensible** — New targets added in `targets.json` — zero code changes
- **NOC-Ready** — Output and alerting designed for operational response