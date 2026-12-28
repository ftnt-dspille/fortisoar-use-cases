---
title: "Setup"
weight: 10
description: "Create a SentinelOne service user, configure the SentinelOne v2 connector, and bring threats into FortiSOAR."
---

## 1. Install the connector

Get SentinelOne v2 from [soarshelf](https://soarshelf.pages.dev/items/sentinelone-v2) and install it in FortiSOAR. It installs beside
the SentinelOne connector that ships with FortiSOAR, and brings the sample playbooks on these pages.

## 2. Create a service user

1. In the SentinelOne console open **Settings** > **Users** > **Service Users** and create a service user.
2. Give it a role with the permissions of the use cases you want. Each page lists them.
3. Choose the scope, account or site. It limits what FortiSOAR can see.
4. Copy the API token. SentinelOne shows it once, and it has an expiry date.

{{% notice note %}}
The permissions come from SentinelOne's API reference and were not tested one at a time.
{{% /notice %}}

## 3. Configure the connector

| Field | Value |
|---|---|
| Server URL | `https://example.sentinelone.net` |
| API Token | the token from step 2 |
| Timeout | `60` |
| Verify SSL | on |

The health check needs the permission `Threats.view`.

## 4. Bring in the threats

Open **Data Ingestion** on the configuration and set a schedule. Each run reads the threats that were created or changed since the
last one. The status that an analyst set in FortiSOAR is never overwritten.

## 5. Run a playbook

Open **Alerts** and choose the playbook in the **Execute** menu. Start with **Investigate: Explain a Threat**: it only adds a note.
The result is in the `summary` in the executed playbook logs.

Clone a playbook before you change it.
