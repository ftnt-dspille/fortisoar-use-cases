---
title: "Open a case"
weight: 160
description: "Put all open alerts of a host into one Falcon case and give it to an analyst."
---

**Playbook:** Escalate: Open a Case for a Host

Several alerts of one host belong together.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Alerts: Read and Write, Cases: Read and Write, and User management: Read.

## What it does

1. Finds the open alerts of the host.
2. Finds the analyst in Falcon.
3. Opens a case with the alerts as evidence and gives it to the analyst.
4. Sets the alerts to **In Progress**.
5. Reads the case back.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Hostname | empty, to take the host of the alert |
| Email address of the analyst | `alice.adams@contoso.example` |

![The finished run: the alerts and the analyst are found, and the case is opened](run.png)

## The result

The case has a name, a severity and an owner.

![The summary: the case for srv-files01 is open and 2 alerts are in progress](summary.png)

The new case is the first one in the mock Falcon console:

![The cases in the mock Falcon console, with the new one on top](falcon.png)

## When it stops

No case is opened when the host has no open alerts, or when Falcon does not know the analyst.

![A run for a host without open alerts: no case was opened](no-alerts.png)

## Undo it

Run [Close a case]({{% relref "/crowdstrike/close-a-case" %}}).
