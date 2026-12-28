---
title: "Isolate a host"
weight: 50
description: "Take a compromised host off the network after a person agrees, and check that it worked."
---

**Playbook:** Contain: Isolate a Host

A compromised host must leave the network now, but not by accident.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Hosts: Read and Write, and Alerts: Write for the note in Falcon.

## What it does

1. Reads the host in CrowdStrike.
2. Shows a person the host, its system, its last user and whether it is online.
3. Contains the host and waits.
4. Reads the status back and notes it on the alert in Falcon.
5. Writes the result on the alert in FortiSOAR.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Host | empty, to take it from the alert, or `wks-bbrooks` |

The person gives a reason and chooses **Isolate** or **Cancel**.

To ask in Teams and open a ServiceNow incident as well, use [Isolate a host across products]({{% relref "/cross-product/isolate-a-host" %}}).

![The finished run: the host is known, the approval is given and the host is contained](run.png)

## The result

The host keeps only its connection to CrowdStrike. An offline host is contained as soon as CrowdStrike can reach it, and the summary says so.

![The summary: wks-bbrooks now has the status contained](summary.png)

The same host in the mock Falcon console:

![The host in the mock Falcon console, contained](falcon.png)

## When it stops

Nothing is changed when:

- the person chooses **Cancel**
- the host is contained already
- CrowdStrike has no such host, or more than one

![A second run for the same host: it is contained already and nothing was changed](already.png)

## Undo it

Run [Scan and reconnect a host]({{% relref "/crowdstrike/scan-and-reconnect-a-host" %}}), which gives the network back only when the host is clean.
