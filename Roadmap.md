# Roadmap

> Planned features, enhancements, and integrations for `synthetic-uptime-monitor`.

---

## Currently Implemented

| Feature | Status |
|---|---|
| HTTP/HTTPS endpoint probing | ✅ Complete |
| Response time measurement | ✅ Complete |
| Status code validation | ✅ Complete |
| Keyword presence validation | ✅ Complete |
| Retry logic on probe failure | ✅ Complete |
| AWS SNS alert delivery | ✅ Complete |
| Structured JSON reporting | ✅ Complete |
| Config-driven target management | ✅ Complete |
| Simulated failure test target | ✅ Complete |

---

## Near-Term

### Continuous Polling Loop
Replace single-cycle execution with a native continuous monitoring loop — probe all targets on a configurable interval without requiring external scheduling.
```python
while True:
    results = probe_all_targets(targets)
    validated = validate_results(results)
    process_alerts(validated)
    generate_report(validated)
    time.sleep(interval_seconds)
```

---

### Response Time History
Track response time trends across multiple runs — store historical data per target and surface degradation patterns before they become outages.

---

### Consecutive Failure Tracking
Implement `consecutive_failures` threshold from config — only alert after N consecutive failures to reduce noise from transient blips.

---

### SSL Certificate Expiry Monitoring
Check SSL certificate expiry dates on HTTPS targets and alert when certificates are within a configurable number of days of expiration.

---

## Mid-Term

### POST Request Support with Payload
Extend probing to support POST requests with configurable JSON payloads — enabling API health checks that require authentication or request bodies.

---

### Response Time Trending
Calculate rolling averages and standard deviations per target — alert on statistical anomalies rather than just static thresholds.

---

### Multi-Region Probing
Probe targets from multiple geographic locations to distinguish between regional outages and global failures.

---

### Slack Integration
Add Slack as an alert delivery channel alongside AWS SNS — routing alerts to specific channels based on target criticality.

---

## Long-Term

### Power BI Dashboard Integration
Feed uptime history, response time trends, and availability percentages into the `observability-dashboard` Power BI dataset — enabling executive-level SLA reporting and visualization.

---

### REST API Endpoint
Expose a lightweight Flask API for real-time uptime status queries:
```
GET /api/status
GET /api/status/{target_name}
GET /api/report/latest
```

---

### Docker Containerization
Package the monitor as a Docker container for portable, cloud-native deployment:
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "main.py"]
```

---

### Unit Test Coverage
Full pytest test suite covering:
- Probe result structure validation
- Validator logic for all failure conditions
- Alert firing conditions
- Report structure and content
- Config parsing edge cases

---

## Integration Roadmap

| Integration | Target Repo | Status |
|---|---|---|
| Incident Alert Pipeline | `incident-alert-pipeline` | 🔲 Planned |
| Observability Dashboard | `observability-dashboard` | 🔲 Planned |
| Log Intelligence Engine | `log-intelligence-engine` | 🔲 Planned |

---

*`synthetic-uptime-monitor` is one component of a larger CloudOps observability ecosystem. Uptime data feeds directly into the observability dashboard — contributing to ecosystem-wide health scoring and Power BI visualizations.*