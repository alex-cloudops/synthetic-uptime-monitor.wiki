# Runbook

> NOC-style operational procedures for responding to, investigating, and escalating uptime incidents detected by `synthetic-uptime-monitor`.

---

## Alert Response Procedures

### UPT-001 — Target DOWN

**Trigger:** Target returns unexpected HTTP status code after all retry attempts

**Severity:** HIGH → CRITICAL if business-critical endpoint

**Initial Response:**
1. Identify the affected target from the SNS alert email
2. Attempt manual verification immediately:
```bash
   curl -I https://affected-target-url.com
```
3. Determine scope — is it one endpoint or multiple?

**If Single Target Down:**
1. Check if the service has a known maintenance window
2. Attempt to reach the target from a different network
3. Check the service's own status page if available
4. If no maintenance window — escalate to service owner immediately

**If Multiple Targets Down:**
1. Check your own network connectivity first:
```bash
   ping 8.8.8.8
```
2. If network is healthy — escalate immediately, likely a systemic issue
3. Check AWS service health at [https://health.aws.amazon.com](https://health.aws.amazon.com)
4. Document all affected targets and timestamps

**Escalation Trigger:** Any business-critical endpoint DOWN for 5+ minutes

---

### UPT-002 — Slow Response Detected

**Trigger:** Target response time exceeds `response_time_ms` threshold (default: 2000ms)

**Severity:** MEDIUM → HIGH if sustained or worsening

**Initial Response:**
1. Note the response time from the alert email
2. Run the monitor again immediately to confirm:
```bash
   python main.py
```
3. Check if slowness is isolated to one target or widespread

**If Isolated Slowness:**
- Check the target's server load if accessible
- Review if a deployment or batch job is running
- Monitor trend — is it getting worse or stabilizing?

**If Widespread Slowness:**
- Likely a network or infrastructure issue
- Check your network path to the targets
- Escalate if response times continue to climb

**Escalation Trigger:** Response time above 5000ms or sustained above threshold for 3+ consecutive runs

---

### UPT-003 — Keyword Not Found

**Trigger:** Expected keyword missing from response body despite HTTP 200

**Severity:** MEDIUM — Service is responding but content may be incorrect

**Initial Response:**
1. Manually fetch the URL and inspect the response:
```bash
   curl https://affected-target-url.com
```
2. Determine if:
   - The page content has changed legitimately
   - A partial deployment is serving incorrect content
   - A CDN is serving a cached error page

**If Content Changed Legitimately:**
- Update the keyword in `config/targets.json`
- Document the change

**If Unexpected Content Change:**
- Escalate to application owner immediately
- This often indicates a failed deployment or compromised content

---

## Operational Procedures

### Running an Immediate Health Check

At any time run an unscheduled probe cycle:
```bash
python main.py
```

Review terminal output and `logs/report.json` for full results.

---

### Verifying a Target Has Recovered

After an incident is resolved:

1. Run the monitor manually:
```bash
   python main.py
```
2. Confirm the target shows `UP` in terminal output
3. Confirm `healthy: true` in `logs/report.json`
4. Document recovery time in incident log

---

### Adding an Emergency Target

When a new critical service needs immediate monitoring:

1. Open `config/targets.json`
2. Add the new target:
```json
   {
       "name": "Emergency Target",
       "url": "https://critical-service.com/health",
       "method": "GET",
       "expected_status": 200,
       "keyword": null,
       "enabled": true
   }
```
3. Save and run the monitor immediately
4. Verify the target is being probed in terminal output

---

### Temporarily Disabling a Target

During planned maintenance disable a target to suppress false alerts:

1. Open `config/targets.json`
2. Set `enabled` to `false` for the target
3. Save — takes effect on next run
4. Re-enable after maintenance window closes

---

## Escalation Matrix

| Condition | Severity | Action |
|---|---|---|
| Single non-critical target DOWN | MEDIUM | Investigate, notify owner |
| Single critical target DOWN | HIGH | Immediate escalation |
| Multiple targets DOWN | CRITICAL | All-hands, systemic issue |
| Slow response, isolated, stabilizing | LOW | Monitor trend |
| Slow response, sustained above 5000ms | HIGH | Escalate |
| Keyword missing, unexpected | MEDIUM | Escalate to app owner |
| Monitor not producing output | HIGH | Restore service, investigate |

---

## Post-Incident Documentation

After every uptime incident document the following:

- **Target affected** — Which endpoint went down or degraded
- **Alert received** — Timestamp from SNS email
- **Verified down at** — When you confirmed the outage
- **Recovery time** — When target returned to healthy
- **Total downtime** — Duration of the incident
- **Root cause** — What caused the outage
- **Action taken** — Steps taken to resolve
- **Follow-up** — Any monitoring adjustments, tickets raised, or preventive measures