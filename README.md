# Assignment 4 – Basic Monitoring & Alerts (Terraform on AWS)

This README explains **what the stack deploys**, the **exact steps to run it**, how to **verify**, how to **trigger test alerts**, and **what to submit**.

---

## 1) What this deploys

* **VPC** with 2 public subnets across **two AZs** (e.g., `ap-south-1a`, `ap-south-1b`).
* **Security Groups**: `ALB-SG` (HTTP 80), `EC2-SG` (HTTP from ALB + SSH), `RDS-SG` (MySQL from EC2).
* **2× EC2 instances** behind an **Application Load Balancer** (ALB).
* **RDS MySQL** instance (sample credentials via variables / tfvars).
* **CloudWatch**

  * **Dashboard** with EC2 CPU, ALB errors, RDS connections *(if you used the monitoring.tf blocks)*.
  * **Logs** for EC2 via CloudWatch Agent *(install via SSM Quick Setup or user data)*.
  * **3 Alarms**: High EC2 CPU, RDS DatabaseConnections, ALB HTTP 5XX *(if you used the monitoring.tf blocks)*.
* **SNS Topic + Email subscription** for alarm notifications.

> ⚠️ If your repo doesn’t yet include the CloudWatch dashboard/alarms/agent resources, add `monitoring.tf` (or merge into `main.tf`). The steps below still apply.

---

## 2) Architecture (high level)

```
VPC (10.0.0.0/16)
├─ Public Subnet A (10.0.1.0/24, ap-south-1a)
│  ├─ EC2 #1 (in EC2-SG)
│  └─ ALB (in ALB-SG)
└─ Public Subnet B (10.0.2.0/24, ap-south-1b)
   ├─ EC2 #2 (in EC2-SG)
   └─ ALB (same ALB)

Security:
- ALB-SG: Inbound 80 from 0.0.0.0/0
- EC2-SG: Inbound 80 from ALB-SG; SSH from your IP
- RDS-SG: Inbound 3306 from EC2-SG
```

---

## 3) Repository layout (recommended)

```
.
├── provider.tf          # provider + region
├── main.tf              # VPC, Subnets, SGs, EC2, ALB, RDS
├── monitoring.tf        # Dashboard, Logs (agent), Alarms, SNS (optional file)
├── variables.tf         # variable declarations
├── terraform.tfvars     # your values (NEVER commit real secrets in prod)
└── outputs.tf           # ALB DNS, RDS endpoint, etc.
```

---

## 4) Prerequisites

* AWS account with permissions for EC2, ELBv2, RDS, IAM, CloudWatch, SNS.
* **Terraform v1.5+** installed locally.
* **AWS CLI** configured (`aws configure`).
* **EC2 Key Pair** already created in the region (set its name in `terraform.tfvars`).
* Region: **ap-south-1** (change if needed).

---

## 5) Variables (edit in `terraform.tfvars`)

Example `terraform.tfvars` (adjust safely):

```hcl
# EC2
key_name      = "my-key"                # existing EC2 key pair name
ami           = "ami-0861f4e788f5069dd" # Amazon Linux 2 in ap-south-1
instance_type = "t2.micro"

# RDS
db_username = "admin"
db_password = "Asdf@123"                # demo only; don’t commit real secrets

# Networking
az1 = "ap-south-1a"
az2 = "ap-south-1b"

# Notifications
alert_email = "you@example.com"         # where SNS sends alerts
```

Make sure **all string values are quoted**.

---

## 6) How to deploy (step-by-step)

1. **Initialize**

   ```bash
   terraform init
   ```

2. **Format & validate**

   ```bash
   terraform fmt
   terraform validate
   ```

3. **Plan**

   ```bash
   terraform plan -out tfplan
   ```

4. **Apply**

   ```bash
   terraform apply tfplan
   ```

5. **Confirm SNS subscription**

   * Check your inbox for an email from **AWS Notifications**.
   * Click **Confirm subscription**.

6. **Outputs**
   After apply, Terraform prints values from `outputs.tf`:

   * **ALB DNS** → open in a browser; you should see the EC2 page.
   * **RDS endpoint** → use it for DB clients/tests.

---

## 7) Enabling CloudWatch Logs on EC2

**Option A: Systems Manager Quick Setup (recommended)**

1. Console → **Systems Manager** → **Quick Setup** → *Create*.
2. Select **CloudWatch agent** → target **All instances** (or specific tags).
3. Include metrics (CPU, mem, disk, net) and logs (e.g., `/var/log/messages`, `/var/log/httpd/access_log`).

**Option B: User data install (example)**

```bash
#!/bin/bash
yum update -y
yum install -y amazon-cloudwatch-agent httpd
systemctl enable httpd && systemctl start httpd
cat >/opt/aws/amazon-cloudwatch-agent/bin/config.json <<'CFG'
{
  "metrics": {"append_dimensions": {"InstanceId": "${aws:InstanceId}"}},
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {"file_path": "/var/log/messages", "log_group_name": "/ec2/messages"},
          {"file_path": "/var/log/httpd/access_log", "log_group_name": "/ec2/httpd/access"}
        ]
      }
    }
  }
}
CFG
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config \
  -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
```

> Attach IAM role `CloudWatchAgentServerPolicy` to EC2 for the agent to publish.

---

## 8) CloudWatch Dashboard & Alarms (what’s included / expected)

**Dashboard (example widgets):**

* EC2 `CPUUtilization` (Average, per-instance)
* ALB `HTTPCode_ELB_5XX_Count` (Sum)
* RDS `DatabaseConnections` (Average)

**Alarms (examples):**

* **High CPU**: `AWS/EC2:CPUUtilization` ≥ **70%** for **2×1min** → **SNS**
* **DB connections**: `AWS/RDS:DatabaseConnections` ≤ **0** for **5min** → **SNS**
* **HTTP 5XX**: `AWS/ApplicationELB:HTTPCode_ELB_5XX_Count` ≥ **1** for **1×5min** → **SNS**

> All alarms should have `alarm_actions = [sns_topic_arn]`.

---

## 9) How to test alarms quickly

* **CPU alarm** (on one EC2):

  ```bash
  sudo yum install -y stress || true
  stress --cpu 1 --timeout 120 || yes > /dev/null &
  ```

  Watch CloudWatch → Alarms → should flip to **ALARM**.

* **HTTP 5XX**: stop web server on one target:

  ```bash
  sudo systemctl stop httpd
  ```

  Send traffic to ALB DNS; 5XX errors should rise → **ALARM**.

* **DB connections**: set threshold to `<= 0` for 5 minutes (if no app connects, it will alarm).

* **SNS test message** (no alarms required):

  * SNS → Topic → **Publish message** → Subject `Test Alert` → send.

Check inbox for emails (take screenshots).

---

## 10) What to submit (deliverables)

1. **EC2/ALB/RDS**

   * EC2 Instances page (2 running)
   * Target group with both instances **Healthy**
   * ALB details (DNS visible)
   * RDS details (endpoint visible)
   * **Tags** tab showing `Project=Assignment4` (or your chosen tags)

2. **Monitoring**

   * CloudWatch **Dashboard** screenshot (widgets visible)
   * **Log groups** showing EC2 logs arriving
   * **3× Alarms** page (show OK and ALARM states during test)

3. **Notifications**

   * SNS **Topics** list (topic visible)
   * **Subscriptions** tab (email **Confirmed**)
   * **Email screenshot** of an alert/test notification

4. **(Optional) Outputs**

   * Terraform output showing `alb_dns` and `rds_endpoint`

5. **Short write-up**

   * 8–12 bullet points summarizing what you built + how you tested.

---

## 11) Common issues & quick fixes

* **ALB ValidationError**: “At least two subnets in two different AZs must be specified”

  * Fix: ensure ALB has **2 public subnets** in **different AZs**.

* **RDS/EC2 SG in different VPCs**

  * Fix: create SGs and RDS in the **same VPC** used by EC2/ALB.

* **Circular SG dependency**

  * Fix: only `RDS-SG` should allow MySQL **from** `EC2-SG`. EC2 SG doesn’t need to reference RDS SG.

* **Duplicate outputs**

  * Fix: keep outputs **only** in `outputs.tf`.

* **provider.tf region error**

  * Fix: `region = "ap-south-1"` (quotes required).

* **tfvars invalid character (email)**

  * Fix: `alert_email = "name@example.com"` (quotes required).

---

## 12) Cleanup (to avoid charges)

```bash
terraform destroy
```

Confirm the plan and destroy. Verify in Console that EC2/ALB/RDS are gone.

---

## 13) Notes on cost & security (brief)

* Use **t2.micro/db.t3.micro** and **free-tier** where possible.
* Keep RDS **non-public** for real workloads (use private subnets + NAT).
* Don’t commit real passwords—use environment variables or a secrets manager in production.

---

### 👍 You’re done!

Follow the steps above, capture the screenshots listed in **What to submit**, and you’ll have a complete, reviewer-friendly submission for Assignment 4.
