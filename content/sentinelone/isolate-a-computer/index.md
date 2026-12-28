---
title: "Isolate a computer"
weight: 30
description: "Isolate the computer of a threat, quarantine the file and start a full scan, after a person agrees."
---

**Playbook:** Contain: Isolate a Computer

A computer with an active threat must leave the network, and the file must stop.

## Before you start

Do the [setup]({{% relref "/sentinelone/setup" %}}). The service user needs `Threats.view`, `Threats.quarantine`, `Threats.updateIncidentStatus`, `Endpoints.view`, `Endpoints.disconnectFromNetwork` and `Endpoints.initiateScan`.

## What it does

1. Reads the threat and asks a person.
2. Isolates the computer. It keeps only its connection to SentinelOne.
3. Quarantines the file.
4. Starts a full scan.
5. Marks the threat as in progress.
6. Reads the computer and the threat again.

## Run it

Choose the playbook in the **Execute** menu in **Alerts**. No alert has to be selected.

| You enter | Example |
|---|---|
| SentinelOne threat ID | from the console, or the source ID of the ingested alert without `s1-` |

The person chooses **Isolate the computer** or **Stop, change nothing**.

![The finished run: the threat exists, the approval is given and the computer is isolated](run.png)

## The result

The summary says that the computer is **disconnected**, the threat is mitigated and in progress, and a scan was started.

![The summary: WKS-HR-0233 is now disconnected](summary.png)

## When it stops

Nothing is changed when:

- the person chooses **Stop, change nothing**
- SentinelOne does not know the threat ID

## Undo it

Run [Reconnect and close]({{% relref "/sentinelone/reconnect-and-close" %}}).
