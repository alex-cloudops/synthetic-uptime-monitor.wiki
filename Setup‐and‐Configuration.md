# Setup & Configuration

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | 3.8+ | [Download](https://www.python.org/downloads/) |
| AWS CLI | Latest | [Download](https://aws.amazon.com/cli/) |
| AWS Account | Free Tier | [Create](https://aws.amazon.com) |
| Git | Latest | [Download](https://git-scm.com) |

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Alex-CloudOps/synthetic-uptime-monitor.git
cd synthetic-uptime-monitor
```

### 2. Create Virtual Environment
```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

---

## AWS Setup

### Step 1 — Create IAM User

1. AWS Console → search **IAM** → **Users** → **Create User**
2. Username: `uptime-monitor-agent`
3. **Attach policies directly:**
   - `AmazonSNSFullAccess`
4. Click **Create User**

### Step 2 — Generate Access Keys

1. Click your new user → **Security credentials** tab
2. **Create access key** → **Local code**
3. Download the `.csv` file immediately

> ⚠️ The Secret Access Key is only shown once. Save it securely.

### Step 3 — Configure AWS CLI
```bash
aws configure
```

Enter when prompted:
- **AWS Access Key ID** — from your CSV
- **AWS Secret Access Key** — from your CSV
- **Default region** — `us-east-2`
- **Default output format** — `json`

### Step 4 — Create SNS Topic

1. AWS Console → **SNS** → **Create topic**
2. Type: **Standard**
3. Name: `uptime-alerts`
4. Copy the **Topic ARN**

### Step 5 — Subscribe Your Email

1. SNS topic page → **Create subscription**
2. Protocol: **Email**
3. Endpoint: your email address
4. Confirm via the email AWS sends you

---

## Configuration Reference

### `config/config.ini`
```ini
[monitor]
interval_seconds = 60
timeout_seconds = 10
retry_attempts = 3

[thresholds]
response_time_ms = 2000
consecutive_failures = 2

[aws]
region = us-east-2
sns_topic_arn = arn:aws:sns:us-east-2:YOUR_ACCOUNT_ID:uptime-alerts

[logging]
log_level = INFO
log_file = logs/uptime.log

[reporting]
report_output = logs/report.json
```

#### `[monitor]`
| Key | Description | Default |
|---|---|---|
| `interval_seconds` | How often to run probe cycle | `60` |
| `timeout_seconds` | Max seconds to wait per probe | `10` |
| `retry_attempts` | Retries before marking DOWN | `3` |

#### `[thresholds]`
| Key | Description | Default |
|---|---|---|
| `response_time_ms` | Response time alert threshold | `2000` |
| `consecutive_failures` | Failures before escalation | `2` |

---

## Target Management

### `config/targets.json`

All monitoring targets are defined here. No URLs exist anywhere in the codebase.
```json
{
    "targets": [
        {
            "name": "My API",
            "url": "https://api.example.com/health",
            "method": "GET",
            "expected_status": 200,
            "keyword": "healthy",
            "enabled": true
        }
    ]
}
```

### Target Fields

| Field | Required | Description |
|---|---|---|
| `name` | ✅ | Human-readable identifier |
| `url` | ✅ | Full URL to probe |
| `method` | ✅ | HTTP method (GET, POST) |
| `expected_status` | ✅ | Expected HTTP response code |
| `keyword` | ❌ | String to search for in response body |
| `enabled` | ✅ | Toggle monitoring without deleting target |

### Adding a New Target

Simply add a new entry to `targets.json`:
```json
{
    "name": "Payment API",
    "url": "https://payments.example.com/ping",
    "method": "GET",
    "expected_status": 200,
    "keyword": "pong",
    "enabled": true
}
```

No code changes required. Changes take effect on the next run.

### Disabling a Target

Set `enabled` to `false` to pause monitoring without removing the target:
```json
{
    "name": "Staging API",
    "url": "https://staging.example.com",
    "method": "GET",
    "expected_status": 200,
    "keyword": null,
    "enabled": false
}
```

---

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `requests` | 2.31.0 | HTTP probing |
| `boto3` | 1.34.69 | AWS SDK |
| `botocore` | 1.34.69 | AWS SDK core |