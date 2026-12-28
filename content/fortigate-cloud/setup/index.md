---
title: "Setup"
weight: 10
description: "Create a FortiCloud API user and configure the FortiGate Cloud connector in FortiSOAR."
---

## 1. Install the connector

Get FortiGate Cloud from [soarshelf](https://soarshelf.pages.dev/items/fortigate-cloud) and install it in FortiSOAR. It brings the collection
**Sample - FortiGate Cloud**, with the playbooks of all these use cases. You need version 1.4.2 or later.

## 2. Create an API user

In the FortiCloud IAM portal, create an API user and give it **Admin** permissions for **FortiGate Cloud**. Keep its API ID and password.

## 3. Configure the connector

| Field | Value |
|---|---|
| Region | the region of your FortiGate Cloud account |
| Server URL | empty, unless the region is **Custom** |
| API ID | from step 2 |
| Password | from step 2 |
| Client ID | `fortigatecloud` |
| Verify SSL | on |

The health check reads the list of your FortiGates, so it also shows whether the permissions are right.

## 4. Check your FortiGates

Two things decide what a playbook can do on a FortiGate:

| The FortiGate | Read | Change |
|---|---|---|
| is online, with a paid subscription | yes | yes |
| is online, without a subscription | yes | no |
| is offline in FortiGate Cloud | no | no |

The playbooks that work on every FortiGate skip the ones they cannot change, and name them in the summary.

## 5. Run a playbook

Start with [Find an address on a FortiGate]({{% relref "/fortigate-cloud/find-an-address" %}}). It changes nothing. Clone a playbook before you change
it.

## If something fails

| What you see | What to do |
|---|---|
| `401 invalid_client` | Give the API user **Admin** permissions for FortiGate Cloud, and check the region |
| `403 permission_deny` | The FortiGate has no paid subscription, so it can only be read |
| `500 tunnel not connected` | The FortiGate is offline in FortiGate Cloud |
| A FortiGate is missing from the list | It may be in another region. One configuration sees one region |
| `invalid_grant` after several tries | FortiCloud locks the user for a while. Wait 30 minutes before you try again |
