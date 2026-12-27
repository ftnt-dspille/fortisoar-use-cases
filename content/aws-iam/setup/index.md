---
title: "Setup"
weight: 10
description: "Create the AWS policy and credentials, and configure the AWS IAM connector in FortiSOAR."
---


## 1. Install the connector

Get the AWS IAM connector from [soarshelf](https://soarshelf.pages.dev/items/aws-iam) and install it in FortiSOAR. It
brings the collection **Sample - AWS IAM** with the playbooks on these pages.

## 2. Create the AWS policy

1. In the AWS console open **IAM** > **Policies** > **Create policy** > **JSON**.
2. Paste one of the connector's two policies:
   [read-only.json](https://github.com/ftnt-dspille/connector-aws-iam/blob/main/aws-iam/policies/read-only.json) to
   investigate and audit, or
   [respond.json](https://github.com/ftnt-dspille/connector-aws-iam/blob/main/aws-iam/policies/respond.json) to also
   contain and restore.
3. Name it `fortisoar-iam`.

{{% notice warning %}}
The response policy lets FortiSOAR write inline policies, and AWS cannot limit what an inline policy says. Protect
these credentials like an administrator's.
{{% /notice %}}

## 3. Give FortiSOAR credentials

**With an access key:** create an IAM user without console access, attach `fortisoar-iam`, and create an access key of
the type **Third-party service**. AWS shows the secret once.

**With a role, when FortiSOAR runs on EC2:** create a role for EC2 with the policy, and attach it to the FortiSOAR
instance with **Actions** > **Security** > **Modify IAM role**. No key is stored.

## 4. Configure the connector

| Field | Access key | Instance role |
|---|---|---|
| Configuration Type | Access Credentials | IAM Role |
| Credentials | the access key ID and secret | the name of the role |
| AWS Region | `us-east-1` | `us-east-1` |
| Verify SSL | on | on |

GovCloud uses `us-gov-west-1` and China `cn-north-1`.

The health check proves the credentials, not the permissions: AWS lets everyone make that call. Run
**Investigate: IAM User** on a test user to prove the permissions.

## 5. Run a playbook

Open **Alerts**, choose the playbook in the **Execute** menu, and fill in the form. No alert has to be selected. The
result is in the `summary` of the last step before **End**, in the executed playbook logs.
