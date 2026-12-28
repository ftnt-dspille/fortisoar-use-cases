---
title: "Reconnect and close"
weight: 40
description: "Record the verdict of a threat, reconnect the computer and resolve the threat, after a person agrees."
---

**Playbook:** Release: Reconnect and Close

The work is done, but the computer is still off the network and the threat is still open.

## Before you start

Do the [setup]({{% relref "/sentinelone/setup" %}}). The service user needs `Threats.view`, `Threats.updateAnalystVerdict`, `Threats.updateIncidentStatus`, `Endpoints.view`, `Endpoints.abortScan` and `Endpoints.reconnectToNetwork`.

## What it does

1. Reads the threat and asks a person.
2. Records the verdict.
3. Stops a scan that is still running.
4. Reconnects the computer.
5. Resolves the threat.
6. Reads the computer and the threat again.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| SentinelOne threat ID | from the console, or the source ID of the ingested alert without `s1-` |
| Verdict | `True Positive`, `False Positive`, `Suspicious` or `Undefined` |

The person chooses **Reconnect and close** or **Stop, change nothing**.

![The finished run: the approval is given, the verdict is set and the computer is reconnected](run.png)

## The result

The computer is **connected**, and the threat is resolved with your verdict.

![The summary: WKS-HR-0233 is now connected and the threat is resolved as true positive](summary.png)

## When it stops

Nothing is changed when:

- the person chooses **Stop, change nothing**
- SentinelOne does not know the threat ID

{{% notice warning %}}
This playbook does not check that the computer is clean. Read the result of the scan in SentinelOne first.
{{% /notice %}}

## Undo it

Run [Isolate a computer]({{% relref "/sentinelone/isolate-a-computer" %}}) again. Change the verdict in SentinelOne.
