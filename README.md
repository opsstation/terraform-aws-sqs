# # 🏗️ Terraform-AWS-SES

[![OpsStation](https://img.shields.io/badge/Made%20by-OpsStation-blue?style=flat-square&logo=terraform)](https://www.opsstation.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Terraform](https://img.shields.io/badge/Terraform-1.13%2B-purple.svg?logo=terraform)](#)
[![CI](https://github.com/OpsStation/terraform-aws-ec2/actions/workflows/ci.yml/badge.svg)](https://github.com/OpsStation/terraform-aws-ec2/actions/workflows/ci.yml)

> 🌩️ **A production-grade, reusable AWS Ec2 module by [OpsStation](https://www.opsstation.com)**
> Designed for reliability, performance, and security — following AWS networking best practices.
---

## 🏢 About OpsStation

**OpsStation** delivers **Cloud & DevOps excellence** for modern teams:
- 🚀 **Infrastructure Automation** with Terraform, Ansible & Kubernetes
- 💰 **Cost Optimization** via scaling & right-sizing
- 🛡️ **Security & Compliance** baked into CI/CD pipelines
- ⚙️ **Fully Managed Operations** across AWS, Azure, and GCP

> 💡 Need enterprise-grade DevOps automation?
> 👉 Visit [**www.opsstation.com**](https://www.opsstation.com) or email **hello@opsstation.com**

---
## 🌟 Features

- ✅ Creates and manages **AWS SQS queues** (Standard and FIFO)
- ✅ Supports both **Standard** and **FIFO** queue types with configurable attributes
- ✅ Configures **Visibility Timeout**, **Message Retention Period**, and **Delivery Delay**
- ✅ Supports **Dead Letter Queues (DLQ)** with configurable redrive policies
- ✅ Enables **Server-Side Encryption (SSE)** using AWS-managed or customer-managed KMS keys
- ✅ Supports fine-grained **IAM policies** for secure access to SQS queues
- ✅ Integrates with **SNS** for message publishing and fan-out architectures
- ✅ Enables **long polling** to reduce empty responses and optimize cost
- ✅ Supports **queue access policies** for cross-account and service integrations
- ✅ Applies consistent **tags and naming conventions** using the Labels module
- ✅ Follows AWS best practices for **security**, **scalability**, and **high availability**
- ✅ Fully compatible with other **OpsStation Terraform SQS modules**

### Example : fifo
```hcl
module "sqs" {
  source      = "git::https://github.com/opsstation/terraform-aws-sqs?ref=v1.0.0"

  name        = "sqs-fifo"
  environment = "test"
  label_order = ["name", "environment"]

  enabled                     = true
  fifo_queue                  = true
  content_based_deduplication = true
  sqs_managed_sse_enabled     = false
}
```

### Example : standard
```hcl
module "sqs" {
  source      = "git::https://github.com/opsstation/terraform-aws-sqs?ref=v1.0.0"

  name        = "sqs"
  environment = "test"
  label_order = ["name", "environment"]

  enabled                   = true
  delay_seconds             = 90
  max_message_size          = 2048
  message_retention_seconds = 86400
  receive_wait_time_seconds = 10
  sqs_managed_sse_enabled   = true
  policy                    = data.aws_iam_policy_document.document.json
}

data "aws_iam_policy_document" "document" {
  version = "2012-10-17"
  statement {
    sid    = "First"
    effect = "Allow"
    principals {
      type        = "AWS"
      identifiers = ["*"]
    }
    actions = ["sqs:SendMessage"]
    resources = [
      format("arn:aws:sqs:eu-west-1:%s:test-opsstation-sqs", data.aws_caller_identity.current.account_id)
    ]
  }
}
```

### 🔐 Outputs (AWS SQS Module)

| Name                     | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `queue_id`               | The **ID of the SQS queue**.                                                 |
| `queue_arn`              | The **ARN of the SQS queue**.                                                |
| `queue_url`              | The **URL of the SQS queue** used by producers and consumers.               |
| `queue_name`             | The **name of the SQS queue**.                                               |
| `fifo_queue`             | Indicates whether the queue is a **FIFO queue**.                            |
| `visibility_timeout`     | The configured **visibility timeout** for the queue (in seconds).          |
| `message_retention`      | The **message retention period** for the queue (in seconds).               |
| `delay_seconds`          | The **delivery delay** configured for the queue.                            |
| `kms_key_id`             | The **KMS key ID** used for server-side encryption (if enabled).            |
| `dead_letter_queue_arn`  | The **ARN of the Dead Letter Queue (DLQ)**, if configured.                  |
| `redrive_policy`         | The **redrive policy** applied to the queue for message retries.            |
| `tags`                   | A map of **tags applied** to the SQS queue.                                 |

---
### ☁️ Tag Normalization Rules (AWS)

| Cloud | Case      | Allowed Characters | Example                            |
|--------|-----------|------------------|------------------------------------|
| **AWS** | TitleCase | Any              | `Name`, `Environment`, `CostCenter` |

---

### 💙 Maintained by [OpsStation](https://www.opsstation.com)
> OpsStation — Simplifying Cloud, Securing Scale.
