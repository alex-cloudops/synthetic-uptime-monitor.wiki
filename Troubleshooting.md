# Troubleshooting

> Common issues, error messages, and their resolutions for `synthetic-uptime-monitor`.

---

## Installation Issues

### `pip install` fails with permission error

**Error:**
```
ERROR: Could not install packages due to an OSError
```

**Resolution:**
Ensure your virtual environment is activated:
```bash
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
```

---

## Runtime Issues

### No targets loaded

**Symptoms:**
```
🎯 Loaded 0 monitoring target(s)
```

**Resolution:**
1. Verify `config/targets.json` exists and is valid JSON
2. Verify at least one target has `"enabled": true`
3. Validate JSON syntax — a missing comma or bracket will cause silent failure:
```bash
   python -c "import json; json.load(open('config/targets.json')); print('JSON valid')"
```

---

### All targets showing as DOWN

**Symptoms:** Every target returns DOWN on first run

**Resolution:**
1. Verify network connectivity:
```bash
   ping google.com
```
2. Verify the probe timeout isn't too short for your connection:
```ini
   [monitor]
   timeout_seconds = 10
```
3. Run a manual curl to confirm targets are reachable:
```bash
   curl -I https://www.google.com
```

---

### Unexpected DOWN on valid target

**Symptoms:** A target you know is up is showing as DOWN

**Common Causes & Resolutions:**

**Wrong expected status code:**
Some endpoints return 301, 302, or 404 by design. Verify the actual response:
```bash
curl -I https://your-target-url.com
```
Update `expected_status` in `targets.json` to match the real response code.

**Redirect not followed:**
The monitor follows redirects by default via `allow_redirects=True`. If a target redirects to HTTPS and your URL is HTTP, update the URL in `targets.json` to use HTTPS directly.

**Timeout too short:**
If the target is slow to respond, increase the timeout:
```ini
[monitor]
timeout_seconds = 30
```

---

### Response time alerts firing unexpectedly

**Symptoms:** Targets are UP but alerts fire for slow response

**Resolution:**
Your `response_time_ms` threshold may be too low for the targets being monitored. Review realistic response times in `logs/report.json` and adjust:
```ini
[thresholds]
response_time_ms = 3000
```

---

### Keyword check always failing

**Symptoms:** `keyword_found: false` despite target being UP

**Resolution:**
1. Manually fetch the response and search for your keyword:
```bash
   curl https://your-target-url.com | findstr "your-keyword"
```
2. Verify the keyword is an exact match — keyword check is case-sensitive
3. If the keyword appears in JavaScript or dynamically loaded content it won't be in the raw HTTP response — use a static HTML keyword instead

---

## AWS & Alerting Issues

### No alert email received

**Symptoms:** Terminal shows alert fired but no email arrives

**Resolution:**
1. Check spam/junk folder
2. Verify SNS subscription status is **Confirmed** in AWS Console
3. Test SNS directly:
```bash
   aws sns publish --topic-arn YOUR_TOPIC_ARN --message "Test" --subject "Test"
```
4. Verify `sns_topic_arn` in `config.ini` is the Topic ARN — not the subscription ARN

---

### SNS publish fails

**Error:**
```
❌ Failed to send alert: An error occurred (AuthorizationError)
```

**Resolution:**
1. Verify IAM user has `AmazonSNSFullAccess` policy attached
2. Verify AWS CLI is configured correctly:
```bash
   aws sts get-caller-identity
```
3. Verify region in `config.ini` matches the region your SNS topic is in

---

### `Invalid parameter: TopicArn`

**Resolution:**
Your Topic ARN is incorrect. Common mistake — using the subscription ARN instead of the topic ARN.

✅ Correct Topic ARN:
```
arn:aws:sns:us-east-2:123456789012:uptime-alerts
```

❌ Incorrect Subscription ARN:
```
arn:aws:sns:us-east-2:123456789012:uptime-alerts:8836f0af-4f63-4a07-abcc-94981d66ab1c
```

---

## Report Issues

### `logs/report.json` not generated

**Resolution:**
1. Verify `logs/` directory exists:
```bash
   dir logs
```
2. If missing, create it:
```bash
   mkdir logs
```
3. Verify `report_output` path in `config.ini` matches your directory structure

---

## Git & GitHub Issues

### `git push` fails — password rejected

**Resolution:**
GitHub requires a Personal Access Token instead of your account password:
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with `repo` scope
3. Use token as password when git prompts

> ⚠️ Never share your Personal Access Token anywhere — treat it like a password.