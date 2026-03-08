# Usage Guide

## Running the Monitor

Ensure your virtual environment is active and `config/config.ini` is properly configured before running.
```bash
python main.py
```

---

## Understanding the Output

The monitor prints real-time probe activity as it works through each target, followed by a clean summary.

### Sample Output — All Clear
```
=======================================================
  SYNTHETIC UPTIME MONITOR
=======================================================
🎯 Loaded 5 monitoring target(s)

📡 Probing targets...
  Probing: Google...
  Probing: GitHub...
  Probing: AWS Console...
  Probing: HTTPBin Health Check...
  Probing: HTTPBin Simulated Failure...

🔍 Validating results...

🚨 Processing alerts...
    🚨 Alert sent for HTTPBin Simulated Failure

📄 Generating report...
📄 Report written to: logs/report.json

=======================================================
  ✅ COMPLETE
  Targets Probed  : 5
  UP              : 4
  DOWN            : 1
  Alerts Fired    : 1
  Avg Response    : 353.9ms
  Overall Health  : DEGRADED
=======================================================
```

---

## Reading the Report

Every run writes a full structured JSON report to `logs/report.json`.

### Report Structure
```json
{
    "generated_at": "2026-03-08T16:00:00+00:00",
    "summary": {
        "total_targets": 5,
        "up": 4,
        "down": 1,
        "unhealthy": 1,
        "avg_response_time_ms": 353.9,
        "overall_health": "DEGRADED"
    },
    "results": [
        {
            "name": "Google",
            "url": "https://www.google.com",
            "status": "UP",
            "status_code": 200,
            "response_time_ms": 210.5,
            "healthy": true,
            "issues": []
        },
        {
            "name": "HTTPBin Simulated Failure",
            "url": "https://httpbin.org/status/503",
            "status": "DOWN",
            "status_code": 503,
            "response_time_ms": 285.3,
            "healthy": false,
            "issues": [
                "Target is DOWN — status code: 503"
            ]
        }
    ]
}
```

### Overall Health Values

| Status | Meaning |
|---|---|
| `HEALTHY` | All targets UP and within thresholds |
| `DEGRADED` | One or more targets DOWN or slow |

---

## Alert Emails

When a target fails validation an alert is immediately delivered via AWS SNS.

### Sample Alert Email
```
Subject: Uptime Alert — HTTPBin Simulated Failure is DOWN

⚠️ UPTIME ALERT: HTTPBin Simulated Failure

URL         : https://httpbin.org/status/503
Status      : DOWN
Status Code : 503
Response Time: None

Issues Detected:
  - Target is DOWN — status code: 503

Timestamp: 2026-03-08T16:00:00+00:00
```

---

## Testing Your Setup

### Test a Simulated Failure

The default `targets.json` includes a built-in simulated failure target:
```json
{
    "name": "HTTPBin Simulated Failure",
    "url": "https://httpbin.org/status/503",
    "method": "GET",
    "expected_status": 200,
    "keyword": null,
    "enabled": true
}
```

This target always returns a 503 — guaranteeing an alert fires on every run. Use it to verify your SNS alerting pipeline is working correctly.

### Test a Slow Response Threshold

Lower the response time threshold in `config.ini` to trigger a slow response alert:
```ini
[thresholds]
response_time_ms = 100
```

Any target responding slower than 100ms will trigger a validation issue. Restore after testing:
```ini
response_time_ms = 2000
```

---

## Adding Real-World Targets

Replace the sample targets with your own endpoints:
```json
{
    "targets": [
        {
            "name": "Production API",
            "url": "https://api.yourcompany.com/health",
            "method": "GET",
            "expected_status": 200,
            "keyword": "ok",
            "enabled": true
        },
        {
            "name": "Company Website",
            "url": "https://www.yourcompany.com",
            "method": "GET",
            "expected_status": 200,
            "keyword": null,
            "enabled": true
        }
    ]
}
```

---

## Continuous Operation

For continuous monitoring schedule the agent using:

**Windows Task Scheduler** — schedule `python main.py` every 60 seconds

**Linux cron:**
```bash
* * * * * /path/to/venv/bin/python /path/to/synthetic-uptime-monitor/main.py
```

> Native continuous polling loop is on the roadmap.