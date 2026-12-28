---
title: "Setup"
weight: 10
description: "Create a CrowdStrike API client, configure the CrowdStrike Falcon v2 connector, and bring Falcon alerts into FortiSOAR."
---

## 1. Install the connector

Get CrowdStrike Falcon v2 from [soarshelf](https://soarshelf.pages.dev/items/crowdstrike-falcon-v2) and install it in FortiSOAR. It
installs beside the CrowdStrike connector that ships with FortiSOAR, and brings the collection **Sample - CrowdStrike Falcon v2**.

## 2. Create an API client

1. In the Falcon console open **Support and resources** > **API clients and keys**. Your user needs the role Falcon
   Administrator.
2. Choose **Create API client** and tick the scopes. Each use case page lists the ones it needs. **Alerts: Read** and
   **Hosts: Read** are enough to start.
3. Copy the client ID, the secret and the base URL. Falcon shows the secret only once.

{{% notice warning %}}
The scopes come from CrowdStrike's API reference and were not tested one at a time. Tick only what you use: with write scopes,
these credentials can isolate hosts and run commands on them.
{{% /notice %}}

## 3. Configure the connector

| Field | Value |
|---|---|
| Cloud | the base URL that Falcon showed |
| Client ID | from step 2 |
| Client Secret | from step 2 |
| Member CID | empty, unless you use Falcon Flight Control and this is for one child account |
| Verify SSL | on |

The health check signs in and reads one alert or host. FortiSOAR must reach the base URL on port 443. If the API client has an
IP allowlist, add the address that FortiSOAR goes out with.

## 4. Allow real time response

Collecting evidence, scripts, looking a host over and cleaning up need it. In the response policy of the hosts, turn on **Real Time
Response**, and **Custom Scripts** for the scripts.

## 5. Bring in the alerts

Open the connector and choose **Configure CrowdStrike Falcon Alert Ingestion**. Choose the severity, check the preview and set a
schedule. Each Falcon alert becomes one FortiSOAR alert, with its host, user, file and process tree filled in.

## 6. Run a playbook

Open an alert and choose a playbook in the **Execute** menu. Start with **Investigate: Look into an Alert**: it changes nothing in
Falcon, and it shows whether the scopes are right.

Clone a playbook before you change it.

## If something fails

| What you see | What to do |
|---|---|
| CrowdStrike refused the sign-in | Check the ID and secret, and that **Cloud** is the right address |
| The API client lacks a scope | Tick the scope, then wait half an hour or save the configuration with a new secret |
| The host is offline | Try again later, or use a saved script, which waits for the host |
| More than one host has the name | Enter one of the host IDs in the message |
