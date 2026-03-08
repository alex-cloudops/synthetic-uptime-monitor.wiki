# synthetic-uptime-monitor

> A production-grade synthetic monitoring agent that probes HTTP and HTTPS endpoints for availability, response time, and health status — firing real-time alerts via AWS SNS the moment something goes wrong.

---

## What Is This?

In a real NOC environment, you don't wait for users to report outages. You know before they do.

`synthetic-uptime-monitor` is a configurable, deployable Python agent that continuously probes any HTTP or HTTPS endpoint, measures response times with millisecond precision, validates status codes and content, and fires immediate alerts through AWS SNS when targets go down or respond too slowly.

This is not a ping tool. This is a synthetic monitoring agent built the way production teams actually build them — config-driven, resilient, and wired directly into a cloud alerting infrastructure.

---

## Wiki Navigation

| Page | Description |
|---|---|
| [Architecture](Architecture) | System design, component breakdown, and probe lifecycle |
| [Setup & Configuration](Setup-and-Configuration) | Environment setup, AWS configuration, and target management |
| [Usage Guide](Usage-Guide) | Running the monitor, interpreting results, and managing targets |
| [Runbook](Runbook) | NOC-style response procedures for uptime incidents |
| [Troubleshooting](Troubleshooting) | Common issues, error messages, and fixes |
| [Roadmap](Roadmap) | Planned features and future integrations |

---

## Quick Stats

| Property | Detail |
|---|---|
| Language | Python 3.x |
| Cloud Provider | AWS (Free Tier compatible) |
| Key Services | SNS, IAM |
| Probe Timeout | Configurable (default: 10s) |
| Retry Attempts | Configurable (default: 3) |
| Alert Delivery | Email via AWS SNS |
| Report Format | Structured JSON |

---

## At a Glance
```
config/targets.json
        │
        ▼
  prober.py    ──▶  validator.py  ──▶  alerter.py  ──▶  AWS SNS  ──▶  Email Alert
                         │
                         ▼
                   reporter.py  ──▶  logs/report.json
```

---

## Sample Run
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

🚨 Processing alerts...
    🚨 Alert sent for HTTPBin Simulated Failure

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

## Why Synthetic Monitoring?

Real monitoring doesn't wait for symptoms — it creates controlled, repeatable test conditions and measures outcomes. Synthetic monitoring is the difference between:

- **Reactive NOC** — Users call in. You investigate.
- **Proactive NOC** — Your agent calls it. You're already on it.

`synthetic-uptime-monitor` puts you in the proactive camp. 😤

---

*Part of the Alex-CloudOps observability portfolio — built to demonstrate production-grade synthetic monitoring and NOC engineering practices.*