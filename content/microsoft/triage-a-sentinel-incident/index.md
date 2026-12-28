---
title: "Triage a Sentinel incident"
weight: 50
description: "Set a Microsoft Sentinel incident to active, escalate it when it is severe, note its evidence, and close it with a classification."
---

**Playbook:** Sentinel Incident Triage

Your team works in FortiSOAR, but the incident is in Microsoft Sentinel. Both must say the same.

## Before you start

Install the Microsoft Sentinel v2 connector from [soarshelf](https://soarshelf.pages.dev/items/manage-microsoft-sentinel-incidents-and-watchlists). If the
playbook is not in its collection, import [playbooks.json](https://github.com/ftnt-dspille/microsoft-sentinel-v2/blob/main/playbooks/playbooks.json).

1. In **Entra ID** > **App registrations**, register an app and create a client secret.
2. On the Sentinel workspace, give the app the Azure role **Microsoft Sentinel Contributor**.
3. Configure the Microsoft Sentinel v2 connector with the tenant ID, client ID and secret, and the subscription, resource group and name
   of the workspace.

{{% notice warning %}}
In our recorded test, the incident lost its description when the connector updated it. The update does not send the owner either, so
that may be cleared too. Try it on a test incident first, and copy the description if you need it.
{{% /notice %}}

## What it does

To triage:

1. Reads the incident.
2. Sets it to **Active**. An incident with high severity also gets the label `escalated`.
3. Checks whether bookmarks are linked to it.
4. Writes a comment that says how many.

To close, it reads the incident and closes it with your classification and comment.

## Run it

Choose **Run Sentinel Incident Triage** in the **Execute** menu in **Incidents**. No record has to be selected.

| You enter | Example |
|---|---|
| Incident ID | the ID at the end of the incident's Azure resource ID, not the short incident number |
| Action | `triage` or `close`. Empty means `triage` |
| Comment | empty for **Triaged by FortiSOAR** |
| Classification | to close: `TruePositive`, `BenignPositive`, `FalsePositive` or `Undetermined` |

![The start of a finished run: the incident was read, its severity is high and it is escalated](run.png)

## The result

The variable `outcome` says what happened:

| Outcome | Meaning |
|---|---|
| **triaged** | The incident is active and has a comment |
| **escalated** | The same, for an incident with high severity. It has the label `escalated` |
| **closed** | The incident is closed with your classification |
| **not_found** | The incident could not be read |

## When it stops

Nothing is changed when the incident cannot be read. The outcome is then **not_found**, also when the sign-in or the role is wrong, so check
the health check of the connector first.

The playbook does not ask before it closes an incident.

## Undo it

Set the status back and remove the label in Sentinel. Restore the description and owner if they are gone. The comment can be deleted there too.
