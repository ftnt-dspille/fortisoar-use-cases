---
title: "Scan and reconnect a host"
weight: 60
description: "Give a contained host its network back only after a clean scan and an approval."
---

**Playbook:** Recover: Scan a Host and Give Its Network Back

A contained host should come back only when it is clean.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Hosts: Read and Write, and On-demand scans (ODS): Read and Write.

## What it does

1. Checks that the host is contained.
2. Scans the paths you name and waits for the scan.
3. Goes on only when the scan finished, looked at files and found none malicious.
4. Asks a person.
5. Lifts the containment and reads the status back.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Host | empty, to take it from the alert, or `wks-bbrooks` |
| What to scan | `C:\Users\*` |

The person gives a reason and chooses **Lift Containment** or **Cancel**.

![The start of a finished run: the host is contained and a scan is started](run.png)

## The result

The summary says how many files were scanned and that the host has the status **normal**.

![The summary: wks-bbrooks is clean and has the status normal](summary.png)

The scans in the mock Falcon console. One was clean, the other found a malicious file:

![The two scans in the mock Falcon console](falcon.png)

## When it stops

The host stays contained when:

- the scan finds something malicious, does not finish, or looked at no files
- the person chooses **Cancel**

A host that is not contained is not scanned.

![A run that found one malicious file: the host stays contained](malicious.png)

## Undo it

Run [Isolate a host]({{% relref "/crowdstrike/isolate-a-host" %}}) again.
