# Setup & Configuration

## Prerequisites

Before running `cloud-telemetry-agent` ensure the following are in place:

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
git clone https://github.com/Alex-CloudOps/cloud-telemetry-agent.git
cd cloud-telemetry-agent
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

1. Log into AWS Console → search **IAM**
2. Click **Users** → **Create User**
3. Username: `your-project-agent` (or any meaningful name)
4. Select **Attach policies directly**
5. Attach the following policies:
   - `CloudWatchFullAccess`
   - `AmazonSNSFullAccess`
6. Click **Create User**

### Step 2 — Generate Access Keys

1. Click on your newly created user
2. Go to **Security credentials** tab
3. Click **Create access key**
4. Select **Local code**
5. Download the `.csv` file — store it securely

> ⚠️ You will only see the Secret Access Key once. Download the CSV immediately.

### Step 3 — Configure AWS CLI
```bash
aws configure
```

Enter when prompted:
- **AWS Access Key ID** — from your CSV
- **AWS Secret Access Key** — from your CSV
- **Default region** — `us-east-2` (or your preferred region)
- **Default output format** — `json`

### Step 4 — Verify Authentication
```bash
aws sts get-caller-identity
```

Expected output:
```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/your-project-agent"
}
```

### Step 5 — Create SNS Topic

1. AWS Console → search **SNS**
2. Click **Create topic**
3. Type: **Standard**
4. Name: `cloud-telemetry-alerts`
5. Click **Create topic**
6. Copy the **Topic ARN** — you'll need it for config.ini

### Step 6 — Subscribe Your Email

1. On the SNS topic page click **Create subscription**
2. Protocol: **Email**
3. Endpoint: your email address
4. Click **Create subscription**
5. Confirm the subscription via the email AWS sends you

---

## Configuration Reference

All agent behavior is controlled via `config/config.ini`. No values are hardcoded in the codebase.
```ini
[aws]
region = us-east-2
cloudwatch_namespace = CloudTelemetryAgent
sns_topic_arn = arn:aws:sns:us-east-2:YOUR_ACCOUNT_ID:cloud-telemetry-alerts

[agent]
hostname = your-hostname
interval_seconds = 60
environment = production

[thresholds]
cpu_percent = 85
memory_percent = 90
disk_percent = 90

[logging]
log_level = INFO
log_file = logs/telemetry.log
```

### Configuration Options

#### `[aws]`
| Key | Description | Example |
|---|---|---|
| `region` | AWS region for CloudWatch and SNS | `us-east-2` |
| `cloudwatch_namespace` | CloudWatch metrics namespace | `CloudTelemetryAgent` |
| `sns_topic_arn` | Full ARN of your SNS topic | `arn:aws:sns:...` |

#### `[agent]`
| Key | Description | Example |
|---|---|---|
| `hostname` | Identifier for the monitored host | `prod-server-01` |
| `interval_seconds` | Collection interval in seconds | `60` |
| `environment` | Environment label | `production` |

#### `[thresholds]`
| Key | Description | Default |
|---|---|---|
| `cpu_percent` | CPU alert threshold | `85` |
| `memory_percent` | Memory alert threshold | `90` |
| `disk_percent` | Disk alert threshold | `90` |

#### `[logging]`
| Key | Description | Example |
|---|---|---|
| `log_level` | Logging verbosity | `INFO` |
| `log_file` | Log output path | `logs/telemetry.log` |

---

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `psutil` | 5.9.8 | System metric collection |
| `boto3` | 1.34.69 | AWS SDK for Python |
| `botocore` | 1.34.69 | AWS SDK core engine |