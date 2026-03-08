# Troubleshooting

> Common issues, error messages, and their resolutions for `cloud-telemetry-agent`.

---

## Installation Issues

### `pip install` fails with permission error

**Error:**
```
ERROR: Could not install packages due to an OSError
```

**Resolution:**
Ensure your virtual environment is activated before installing:
```bash
venv\Scripts\activate  # Windows
source venv/bin/activate  # macOS/Linux
pip install -r requirements.txt
```

---

### `aws` command not recognized

**Error:**
```
aws : The term 'aws' is not recognized as the name of a cmdlet
```

**Resolution:**
1. Download and install AWS CLI from [https://aws.amazon.com/cli/](https://aws.amazon.com/cli/)
2. **Fully close and reopen** your terminal or IDE
3. Verify installation:
```bash
   aws --version
```

> Note: If your IDE was open during installation, a full restart of the IDE is required to reload the system PATH.

---

## Authentication Issues

### `Unable to locate credentials`

**Error:**
```
botocore.exceptions.NoCredentialsError: Unable to locate credentials
```

**Resolution:**
Run AWS CLI configuration:
```bash
aws configure
```
Enter your Access Key ID, Secret Access Key, region, and output format.

---

### `InvalidClientTokenId`

**Error:**
```
botocore.exceptions.ClientError: An error occurred (InvalidClientTokenId)
```

**Resolution:**
Your Access Key ID is invalid or has been deleted.
1. Go to AWS Console → IAM → Users → your user
2. Security credentials tab → Create new access key
3. Re-run `aws configure` with new credentials

---

### `AccessDenied` on CloudWatch publish

**Error:**
```
botocore.exceptions.ClientError: An error occurred (AccessDenied)
```

**Resolution:**
Your IAM user is missing the required policy.
1. Go to AWS Console → IAM → Users → your user
2. Permissions tab → Add permissions
3. Attach `CloudWatchFullAccess` and `AmazonSNSFullAccess`

---

## Configuration Issues

### `Invalid parameter: TopicArn`

**Error:**
```
botocore.errorfactory.InvalidParameterException: Invalid parameter: TopicArn
```

**Resolution:**
Your SNS Topic ARN in `config.ini` is incorrect. Common mistakes:

1. **Wrong region in ARN** — ARN must match the region in `[aws]` section
2. **Subscription ARN used instead of Topic ARN** — The Topic ARN ends at the topic name, not a UUID:

   ✅ Correct:
```
   arn:aws:sns:us-east-2:123456789012:cloud-telemetry-alerts
```
   ❌ Incorrect (subscription ARN):
```
   arn:aws:sns:us-east-2:123456789012:cloud-telemetry-alerts:8836f0af-4f63-4a07-abcc-94981d66ab1c
```

---

### Config values not being read

**Symptoms:** Agent uses wrong hostname, region, or thresholds

**Resolution:**
Verify `config.ini` is in the correct location relative to where you run the agent:
```bash
# Must be run from the project root
cd cloud-telemetry-agent
python main.py
```

Running from a different directory will cause `config.read()` to silently fail.

---

## Runtime Issues

### `ModuleNotFoundError`

**Error:**
```
ModuleNotFoundError: No module named 'psutil'
```

**Resolution:**
Your virtual environment is not activated or dependencies aren't installed:
```bash
venv\Scripts\activate
pip install -r requirements.txt
```

---

### Agent runs but produces no output

**Symptoms:** Terminal returns to prompt immediately with no log entries

**Resolution:**
1. Verify you are running from the project root directory
2. Check that `main.py` contains the correct entry point code and not module code
3. Verify the `if __name__ == "__main__":` block is present in `main.py`

---

### No email received after alert fires

**Symptoms:** Terminal shows alert triggered but no email arrives

**Resolution:**
1. Check spam/junk folder
2. Verify SNS subscription status is **Confirmed** in AWS Console
3. Verify the email address in the subscription matches your inbox
4. Test SNS manually:
```bash
   aws sns publish --topic-arn YOUR_TOPIC_ARN --message "Test alert" --subject "Test"
```

---

### Retry warnings appearing in logs

**Symptoms:**
```json
{"level": "WARNING", "message": "publish_metrics failed (attempt 1/3) — retrying in 2s"}
```

**This is normal behavior** — the retry decorator is working as designed. If all 3 attempts fail, an ERROR will be logged. 

**If retries are frequent:**
1. Check AWS service health at [https://health.aws.amazon.com](https://health.aws.amazon.com)
2. Verify network connectivity
3. Verify IAM permissions are still intact

---

## Git & GitHub Issues

### `git push` prompts for password and fails

**Resolution:**
GitHub no longer accepts account passwords over HTTPS. Use a Personal Access Token:
1. GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token with `repo` scope
3. Use this token as your password when prompted by git

> ⚠️ Never share or paste your Personal Access Token in chat, email, or any public forum. Treat it like a password.

---

### Merge conflict after `git pull`

**Resolution:**
This occurs when GitHub repo has commits (like a LICENSE file) that don't exist locally:
```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```