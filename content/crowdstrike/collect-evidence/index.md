---
title: "Collect evidence"
weight: 90
description: "Save the processes, connections and one file of a host before the evidence is gone."
---

**Playbook:** Collect: Evidence from a Host

Evidence disappears when a host is switched off or rebuilt.

## Before you start

Do the [setup]({{% relref "/crowdstrike/setup" %}}). The API client needs Hosts: Read, and Real time response: Read and Write. The response policy of the host must allow real time response.

## What it does

1. Lists the running processes.
2. Lists the network connections.
3. Closes the session on the host.
4. Copies one file into FortiSOAR as an attachment.

## Run it

Open an alert and choose the playbook in the **Execute** menu. You can also run it without an alert and fill in the form.

| You enter | Example |
|---|---|
| Host | empty, to take it from the alert, or `wks-bbrooks` |
| Full path of the file | empty, to take the file of the alert |

![The finished run: processes, connections and the file were collected](run.png)

## The result

The file arrives as a 7z archive with the password `infected`. The summary has its SHA256. If the file is not there, the processes and connections are still saved.

![The summary: 2 processes, 1 connection and the attached file](summary.png)

## When it stops

Nothing is collected when the host is unknown or offline, or does not allow real time response.

![A run for an unknown host: nothing was collected](not-reached.png)

## Undo it

Nothing is changed on the host. Delete the attachment in FortiSOAR when you no longer need it.
